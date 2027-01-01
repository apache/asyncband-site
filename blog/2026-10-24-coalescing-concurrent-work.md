---
title: "Coalescing Concurrent Work with Singleflight and OnceMap"
description: "Use Apache Asyncband™'s singleflight::Group and OnceMap to coalesce concurrent work by key, understand their core contracts and happens-before boundaries, and avoid depending on incidental scheduling details."
authors: [nanami, tison]
tags: [singleflight, once]
---

Concurrent callers sometimes need the same expensive result at the same time: a short-lived credential that several requests must refresh, a remote directory that several operations need to exist, or a parsed schema that several queries want loaded. Running the work once per caller multiplies load on whatever produces the result, and every caller waits for its own duplicate execution.

Apache Asyncband™ provides two keyed work-coalescing primitives for this pattern: [`singleflight::Group`](https://docs.rs/asyncband/0.9.0/asyncband/singleflight/struct.Group.html) shares an in-flight execution without retaining its result, and [`OnceMap`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceMap.html) shares an in-flight execution and caches the result until evicted. This post explains their shared model, what contracts and happens-before guarantees they actually provide (and what they deliberately leave unspecified), and how real callers compose them.

<!-- truncate -->

_The Asyncband APIs below are from version 0.9.0, with the `singleflight` and `once-map` features enabled. For single-slot initialization without a key table (`Once`, `OnceCell`, and `LazyCell`), see [Designing Asyncband's Once Family](/blog/2027/01/01/once-family-design)._

## Share one execution per key

Both [`singleflight::Group`](https://docs.rs/asyncband/0.9.0/asyncband/singleflight/struct.Group.html) and [`OnceMap`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceMap.html) organize work into per-key entries. While an entry for a key is in flight, callers arriving for an equivalent key join that entry and wait for its result instead of running a second copy:

```rust
use asyncband::singleflight::Group;

struct Credentials {
    refreshes: Group<&'static str, String>,
}

impl Credentials {
    async fn refresh_token(&self) -> String {
        self.refreshes
            .work("token", async || {
                // One round trip to the issuer while calls overlap.
                issue_token().await
            })
            .await
    }
}
```

Keys are independent: calls with different keys never wait on one another. Neither primitive limits overall concurrency across distinct keys; use a [`Semaphore`](https://docs.rs/asyncband/0.9.0/asyncband/semaphore/struct.Semaphore.html) when you need a global concurrency budget. Because shared results may be delivered to multiple callers, `V` must implement `Clone`; wrap large or non-`Clone` payloads in `Arc<T>`.

## Retain or release after completion

The single essential difference between the two primitives is what happens to the entry after a computation succeeds:

| Primitive                                                                                         | After completion                               | Detaching an entry                                                                                                                                                                            | Use                                                                                  |
| ------------------------------------------------------------------------------------------------- | ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| [`singleflight::Group`](https://docs.rs/asyncband/0.9.0/asyncband/singleflight/struct.Group.html) | Entry is detached; later calls run again.      | [`forget`](https://docs.rs/asyncband/0.9.0/asyncband/singleflight/struct.Group.html#method.forget)                                                                                            | Collapse overlapping calls, optionally backed by your own cache or TTL policy.       |
| [`OnceMap`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceMap.html)                   | Value stays cached until removed or discarded. | [`remove`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceMap.html#method.remove) / [`discard`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceMap.html#method.discard) | Compute once per key and keep serving the cached value until explicitly invalidated. |

[`OnceMap`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceMap.html) exposes [`compute`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceMap.html#method.compute) and [`try_compute`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceMap.html#method.try_compute) alongside non-waiting [`get`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceMap.html#method.get), [`discard`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceMap.html#method.discard), and [`remove`](https://docs.rs/asyncband/0.9.0/asyncband/once/struct.OnceMap.html#method.remove). Even though `OnceMap` lives under `asyncband::once` because it retains completed values, its keyed generation table and detachment model belong directly beside `singleflight::Group` rather than the single-slot [`Once` family](/blog/2027/01/01/once-family-design).

## Core contracts and happens-before boundaries

Rather than freezing internal data structures or scheduling details into public promises, `singleflight::Group` and `OnceMap` guarantee a small set of observable contracts:

* **One active attempt per entry**: At most one `func` runs at a time for a given entry. Joining callers wait for that entry rather than starting a concurrent duplicate.
* **Retryable failure and cancellation**: If the active attempt returns `Err` (in `try_work` / `try_compute`), panics, or its future is dropped, no value is published and the entry is not poisoned. Waiting or subsequent callers on that entry can run their own attempt. Errors from `try_work` / `try_compute` go only to the caller whose function returned them; to share errors with joined callers, use `work` / `compute` with `Result<T, E>`. If all callers on an uncompleted entry drop, the abandoned entry is removed.
* **Publication happens-before**: Every memory write performed by the winning `func` before it returns happens-before any caller observes its published result through `work` / `try_work` (`Group`) or `compute` / `try_compute` / `get` / `remove` (`OnceMap`).
* **Detachment isolation**: Calling `Group::forget`, `OnceMap::discard`, or `OnceMap::remove` detaches the current entry from the table. Callers that already joined the detached entry continue unaffected (and for `OnceMap`, its eventual result is not cached in the map), while later calls for the same key start a fresh entry independently. `OnceMap::remove` returns `Some(value)` only if the entry had already completed before eviction, and `None` when the key was absent or still in flight.
* **Reentrancy boundary**: Key hashing, equality, and `Borrow::borrow` run under the internal table lock and must not reenter the same map or group. The computation `func` runs outside the lock, and must not await `work` / `compute` for an equivalent key on the same active entry.

## What is deliberately not guaranteed

Callers should not rely on incidental implementation behaviors that are outside the contract above:

* **Exact overlap cutover**: When a `singleflight` entry is finishing or racing with `forget` / `remove`, Asyncband does not promise a global wall-clock boundary for whether a concurrent arrival joins the finishing entry or starts a new one.
* **Waiter promotion order on retry**: When an active attempt fails, panics, or is cancelled, another waiting caller may take over, but callers should not depend on a specific selection order among waiting tasks.
* **Whether a returned value is moved or cloned**: Both primitives require `V: Clone` and may avoid cloning when no other caller still holds the entry, but whether a given call moves or clones depends on concurrent reference release timing and is not a contract.
* **Visibility of writes made after `try_work` returns**: `singleflight::Group` synchronizes the winning `func` with callers that joined the same flight. It does not synchronize writes performed after `try_work` returns with a later flight that started after the entry detached.

## In production: why the happens-before boundary matters

Two real production users illustrate the last point directly.

Reqsign signs Azure Storage requests with [user delegation keys](https://github.com/apache/reqsign/blob/92dd0187ba788bca2e380bce95c469c2b2557241/services/azure-storage/src/user_delegation_sas.rs#L770-L796). When a cached key expires, a burst of signing requests can miss at the same time and enter `try_work` under a key covering the cache entry and validity window. The closure re-checks the cache before calling Azure, and a failed request returns its error to the executing caller while letting a joined caller retry. Because Reqsign writes the fetched key to the cache [after `try_work` returns](https://github.com/apache/reqsign/blob/92dd0187ba788bca2e380bce95c469c2b2557241/services/azure-storage/src/user_delegation_sas.rs#L842-L845), there is a window after the flight detaches and before the cache write lands where a new caller misses both the flight and the cache and issues a second request.

OpenDAL's Google Drive backend [creates directories on demand](https://github.com/apache/opendal/blob/9addb73a93f48a2dacd3ceed922ead98f28d0ed3/core/services/gdrive/src/path_index.rs#L288-L306) with the same pattern, keying a group by parent directory ID and entry name. Crucially, OpenDAL inserts the resolved ID into its path index **inside `try_work` before returning**: because the write completes before the flight detaches, any subsequent caller that starts a new flight and re-checks the index observes the published ID without a gap.

When you only need to collapse overlapping work and manage retention yourself, compose `singleflight::Group` with cache updates inside `func`. When you want keyed caching tied directly to the coalescing table, use `OnceMap`. When you only need single-slot initialization without a key table, see [Designing Asyncband's Once Family](/blog/2027/01/01/once-family-design).
