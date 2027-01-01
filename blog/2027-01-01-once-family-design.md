---
title: "Designing Asyncband's Once Family: Once, OnceCell, and LazyCell"
description: "How Apache Asyncband™ designed Once, OnceCell, and LazyCell around a single OnceState state machine, how Asyncband's OnceCell evolved beyond Tokio's semaphore-based design, and where single-slot initialization ends and keyed coalescing begins."
authors: [tison]
tags: [once, tokio]
---

One-time initialization in async Rust looks simple until cancellation, retries, and concurrent observers enter the picture. Should a cancelled caller abandon initialization or keep the in-flight future alive? Should a panic leave the slot retryable or poison it permanently? Do waiting tasks only want to observe completion, or are they willing to supply an initializer if the leader fails?

Apache Asyncband™ answers these questions with three small, orthogonal single-slot primitives in `asyncband::once`: [`Once`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.Once.html), [`OnceCell`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceCell.html), and [`LazyCell`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.LazyCell.html). This post walks through their design, how Asyncband's `OnceCell` evolved from an early Tokio-derived starting point into a distinct `OnceState`-based design, how downstream projects use them in production, and why keyed work coalescing (`OnceMap` and `singleflight::Group`) is best understood separately.

<!-- truncate -->

_The Asyncband APIs below reflect version 0.9.0 and the upcoming 0.10.0 release, with the `once`, `once-cell`, and `lazy-cell` features enabled independently. For keyed work coalescing (`OnceMap` and `singleflight::Group`), see [Coalescing Concurrent Work with Singleflight and OnceMap](/blog/2026/10/24/coalescing-concurrent-work)._

## Three orthogonal single-slot primitives

Asyncband mirrors the distinction in `std::sync` (`Once` vs `OnceLock` vs `LazyLock`) while making async cancellation and failure contracts explicit:

| Primitive                                                                         | Stores value | Initializer supplied at | On caller cancellation of leader              | On panic or error                                          |
| --------------------------------------------------------------------------------- | ------------ | ----------------------- | --------------------------------------------- | ---------------------------------------------------------- |
| [`Once`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.Once.html)         | No           | Call site (`call_once`) | Abandons attempt; another caller may retry.   | Not poisoned; another caller may retry.                    |
| [`OnceCell`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceCell.html) | Yes (`T`)    | Call site (`get_or_*`)  | Abandons attempt; another caller may retry.   | Error/panic leaves cell empty; retryable; supports `take`. |
| [`LazyCell`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.LazyCell.html) | Yes (`T`)    | Construction (`new`)    | Preserves the same in-flight future in place. | Panic drops the panicked future and poisons the cell.      |

Each primitive is gated behind its own Cargo feature (`once`, `once-cell`, `lazy-cell`) so callers pay only for what they enable, while all three share one internal state machine (`OnceState`).

### `Once`: side effects without a value

[`Once`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.Once.html) runs an infallible async initialization step once and lets observers await completion without providing an initializer via [`wait`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.Once.html#method.wait). Because `Once` stores no value and never poisons, its public wrapper is only a few dozen lines of safe code over `OnceState`:

```rust
use asyncband::once::Once;

static READY: Once = Once::new();

async fn ensure_ready() {
    READY.call_once(async || setup_subsystem().await).await;
}
```

### `OnceCell`: access-time, retryable initialization

[`OnceCell`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceCell.html) stores one value from an initializer supplied at access time. Every failure mode (returning `Err` from `get_or_try_init`, panicking, or dropping the active future) leaves the cell empty so another caller can try again.

Unlike a write-once cell that permanently closes its internal lock, Asyncband's `OnceCell` supports:

* Single `const fn new()` and `const fn from_value(value)` constructors without separate `const_*` variants.
* Pure observation with [`wait`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceCell.html#method.wait), which waits for publication without starting an initializer.
* Asynchronous [`set`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceCell.html#method.set) and [`try_insert`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceCell.html#method.try_insert), which wait for an in-flight initializer instead of failing immediately with a separate `InitializingError` state.
* Reusable exclusive [`take`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceCell.html#method.take) and [`get_mut_or_try_init`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceCell.html#method.get_mut_or_try_init), allowing an owner with `&mut self` to clear and reinitialize the slot.

### `LazyCell`: cancellation-resilient, cell-owned initialization

[`LazyCell`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.LazyCell.html) solves the opposite problem from `OnceCell`: the initializer is owned by the cell itself and may represent unrepeatable work (such as opening a connection or consuming a one-shot closure). If the task currently driving `LazyCell::force` or `LazyCell::force_pin` is cancelled in a `select!`, the in-flight future stays pinned in the cell and the next caller resumes that exact future instead of restarting it from scratch.

Because a panicked future cannot be polled again safely, `LazyCell` is the one member of the family that poisons on panic, consistent with Asyncband's design guideline of reserving poisoning strictly for single-use initialization that consumes an unrepeatable closure. On unwind, `LazyCell` drops the panicked attempt future in place before publishing the poisoned state and waking waiting callers, so resources captured across `.await` points are released immediately even in a `static LazyCell`.

## How Asyncband's `OnceCell` evolved beyond Tokio's design

Early in Asyncband's history, `OnceCell` started from Tokio 1.47.0's `tokio::sync::OnceCell`: an `AtomicBool` paired with a 1-permit `Semaphore` that closed on completion. That design works well inside Tokio, where `Semaphore` already carries closed-state machinery, tracing hooks, and `const_new` split constructors.

As Asyncband's own architecture matured around runtime-agnostic, minimal primitives, that semaphore-based model stopped fitting:

1. **Separating exclusive leadership from broadcast completion**: Closing a semaphore couples completion with a closed-semaphore error path, and a plain semaphore cannot distinguish retryable candidate initializers (which must wake one-by-one on cancellation or error) from pure observers like `wait()` (which should wake only on completion). Asyncband replaced the semaphore with `OnceState`, an `AtomicU8` state machine with an uncontended lock-free fast path, an inline first-waiter slot, FIFO candidate handoff on abort, and single-pass broadcast wakeup on completion.
2. **Eliminating redundant state across the family**: Instead of pairing a closed semaphore with an external `AtomicBool` (and another `AtomicBool` for `LazyCell` poisoning), `OnceState` now packs `UNINIT`, `RUNNING`, `HAS_WAITERS`, `COMPLETE`, and `POISONED` into a single `AtomicU8`. The internal `OnceCell<T>` stores `UnsafeCell<MaybeUninit<T>>` inline beside `OnceState` and serves both public `OnceCell<T>` and `LazyCell<T, Fut, F>` (keeping `LazyCell`'s drop-check bounds independent of the initializer type).
3. **Divergent API and lifecycle semantics**: Asyncband dropped `SetError`, `const_new` / `const_new_with`, and `loom` / tracing plumbing, adopted `AsyncFnOnce`, added `wait()`, made `set()` wait on in-flight initializers, and made `take()` reset the state for reinitialization.

By the 0.10.0 cycle, none of Tokio's `OnceCell` synchronization model, error model, or documentation remained in Asyncband's implementation; only a brief historical note in the source records that early lineage (see [apache/asyncband#606](https://github.com/apache/asyncband/pull/606)).

## Core contracts and happens-before

Across `Once`, `OnceCell`, and `LazyCell`, callers rely on two essential synchronization guarantees:

* **Publication happens-before**: Writes performed by the completing initializer before returning happen-before any caller observes completion (`Once::is_completed`, `Once::wait`, `Once::call_once`) or reads the published value (`OnceCell::get`, `OnceCell::wait`, `OnceCell::get_or_*`, `LazyCell::get`, `LazyCell::force*`).
* **Exclusive initialization**: At most one initializer runs at a time; an initializer must not recursively await completion on the same cell (which would deadlock waiting for itself).

## In production

Downstream codebases tend to converge on four concrete patterns with `asyncband::once`, and almost all of them hinge on the exact semantics above: retryable `get_or_try_init`, `const fn` static slots, `OnceCell<()>` for fallible side effects, and non-triggering `get()`.

### Deferred async clients behind synchronous builders

Apache OpenDAL™ exposes synchronous `Builder::build` APIs, so storage backends whose clients or caches require async setup cannot connect during construction. Backends such as [`postgresql`](https://github.com/apache/opendal/blob/2aa21794fcdddc24f2ea4c5a128af8debac1d3ea/rust/services/postgresql/src/core.rs#L28-L65) (`pool: OnceCell<PgPool>`, along with `mysql`, `sqlite`, `mongodb`, `tikv`, and `surrealdb`) and the [`foyer` hybrid-cache backend](https://github.com/apache/opendal/blob/2aa21794fcdddc24f2ea4c5a128af8debac1d3ea/rust/services/foyer/src/core.rs#L287-L426) (`cache: Arc<OnceCell<Arc<HybridCache<FoyerKey, FoyerValue>>>>`) keep an empty `OnceCell` in their core state and initialize it on the first request with `get_or_try_init`. Concurrent requests share one in-flight setup, transient connection errors leave the cell empty for retry, and the `foyer` backend also uses `OnceCell::from_value` when a caller supplies a pre-built cache instance.

### Per-reader handles, cached fallbacks, and fallible side effects

OpenDAL also uses `OnceCell` at per-operation scope when several concurrent streams or writes share one resource:

* **Shared lazy handles**: [`PositionReader`](https://github.com/apache/opendal/blob/2aa21794fcdddc24f2ea4c5a128af8debac1d3ea/rust/core/src/raw/oio/read/position_read.rs#L51-L87) stores `Arc<OnceCell<R::Handle>>` so concurrent range streams open the underlying handle once and share it (a pattern also used in [`HdfsNativeReader`](https://github.com/apache/opendal/blob/2aa21794fcdddc24f2ea4c5a128af8debac1d3ea/rust/services/hdfs-native/src/reader.rs#L41-L66)).
* **Caching `Option<T>` outcomes**: [`HfReader`](https://github.com/apache/opendal/blob/2aa21794fcdddc24f2ea4c5a128af8debac1d3ea/rust/services/hf/src/reader.rs#L125-L184) pairs `resolved: OnceCell<Option<XetFileResponse>>` with `xet_group: OnceCell<XetDownloadStreamGroup>`. Storing `Option` inside `OnceCell` lets concurrent range reads cache even a `None` HTTP fallback while keeping transient resolution errors retryable.
* **Fallible one-time side effects**: [`AzdlsLazyPositionWriter`](https://github.com/apache/opendal/blob/2aa21794fcdddc24f2ea4c5a128af8debac1d3ea/rust/services/azdls/src/writer.rs#L34-L53) keeps `created: OnceCell<()>` and runs `get_or_try_init(async || self.inner.create_if_needed().await)` before writing. Choosing `OnceCell<()>` over `Once` directly reflects the infallibility boundary: a failed remote `CreateFile` call must leave the slot empty so a later write can retry.

### Process-wide `static` probes and per-instance checks

Because `OnceCell::new` is `const fn`, callers can deduplicate expensive external probes in `static` slots without extra runtime setup. In the Git hook runner `prek`, [`haskell.rs`](https://github.com/j178/prek/blob/02305d8a99fce51cd0725e339e14d1cf68628c99/crates/prek/src/languages/haskell.rs#L17-L82) declares `static CABAL_UPDATE_ONCE: OnceCell<()>` so slow `cabal update` runs at most once per process while remaining retryable on subprocess errors, and [`lua.rs`](https://github.com/j178/prek/blob/02305d8a99fce51cd0725e339e14d1cf68628c99/crates/prek/src/languages/lua.rs#L25-L36) caches the parsed `lua -v` probe in a function-local `static OnceCell<LuaInfo>`. At instance scope, [`CachedInstallInfo`](https://github.com/j178/prek/blob/02305d8a99fce51cd0725e339e14d1cf68628c99/crates/prek/src/cli/run/install.rs#L174-L214) uses `health: OnceCell<bool>` with `get_or_init` so concurrent hooks sharing an installed environment run its async health check only once.

Similarly, [GooseDB](https://github.com/GeeseLabs/goosedb/blob/521d405bb7af8168eff2d30a6b26a5319fc1b325/crates/goose-io/src/cache/caching/suffix.rs#L48-L59) keeps `persisted: OnceCell<bool>` on its lazy cache tier and populates it via `get_or_init` to probe once asynchronously whether an on-disk cache file already exists, avoiding both repeated filesystem metadata calls and accidental cold cache creation on unversioned reads.

### Lazy cluster state with non-triggering inspection

In ScopeDB, the distributed resource manager used `OnceCell<RwLock<Arc<PeerSnapshot>>>` when cluster membership was fetched lazily from the metadata service on first query demand. Query paths called `get_or_try_init` so concurrent queries coalesced behind one initial fetch while transient metadata errors stayed retryable, whereas background peer eviction called non-blocking `OnceCell::get` so it would never kick off a remote fetch before peer state existed:

```rust
use std::sync::Arc;

use asyncband::once::OnceCell;
use asyncband::rwlock::RwLock;

struct ResourceManager {
    peer_store: OnceCell<RwLock<Arc<PeerSnapshot>>>,
}

impl ResourceManager {
    async fn peer_snapshot(&self) -> Result<Arc<PeerSnapshot>, Error> {
        let store = self
            .peer_store
            .get_or_try_init(|| self.fetch_initial_peers())
            .await?;
        Ok(store.read().await.clone())
    }

    async fn evict_peer(&self, node_id: &str) {
        // Eviction only applies to initialized state; never trigger a fetch here.
        let Some(store) = self.peer_store.get() else {
            return;
        };
        remove_peer(store, node_id).await;
    }
}
```

When ScopeDB later moved initial membership loading to eager server startup, that `OnceCell` collapsed back to a plain `RwLock`: a useful reminder to reserve `OnceCell` for genuinely demand-driven initialization rather than state already known at boot.

## Where the `Once` family ends and keyed coalescing begins

Although [`OnceMap`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceMap.html) sits in the `asyncband::once` module because it retains completed values per key, its mental model is much closer to [`singleflight::Group`](https://docs.rs/asyncband/0.9.0/asyncband/singleflight/struct.Group.html) than to `Once` or `LazyCell`. A single-slot primitive manages one fixed lifetime; a keyed table manages dynamic entry creation, detachment (`remove` / `discard` / `forget`), and independent per-key generations.

To explore keyed work coalescing, its happens-before boundaries with external caches, and what it deliberately does not guarantee, see [Coalescing Concurrent Work with Singleflight and OnceMap](/blog/2026/10/24/coalescing-concurrent-work).
