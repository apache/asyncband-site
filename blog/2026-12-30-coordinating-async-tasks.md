---
title: "Coordinating Async Tasks with Latch, WaitGroup, Barrier, and Phaser"
description: "Choose between Latch, WaitGroup, Barrier, and Phaser in Apache Asyncband™ by lifecycle, membership, and cancellation semantics, and compose them for stop signals and graceful drain."
authors: [nanami]
tags: [latch, waitgroup, barrier, phaser]
---

Asynchronous tasks often need to wait for one another without exchanging values: holding workers until startup finishes, draining active sessions before closing a journal, or keeping parallel stages moving in lockstep. Reaching for the wrong primitive turns ordinary lifecycle changes into friction. You end up maintaining manual counts for dynamically spawned subtasks, retrying a cancelled barrier wait that releases a round early, or carrying multi-round machinery when a one-shot countdown was enough.

Two questions separate four task-coordination primitives in Apache Asyncband™: **does coordination happen once or across repeated rounds, and is membership a fixed count or owned by dynamic handles?** This post compares [`Latch`](https://docs.rs/asyncband/0.9.0/asyncband/latch/struct.Latch.html), [`WaitGroup`](https://docs.rs/asyncband/0.9.0/asyncband/waitgroup/struct.WaitGroup.html), [`Barrier`](https://docs.rs/asyncband/0.9.0/asyncband/barrier/struct.Barrier.html), and [`Phaser`](https://docs.rs/asyncband/0.9.0/asyncband/phaser/struct.Phaser.html), highlights how they diverge under cancellation and worker failure, and shows how they compose into stop signals and multi-session drains at the call site.

<!-- truncate -->

_The Asyncband APIs below are from version 0.9.0, with the `latch`, `waitgroup`, `barrier`, `phaser`, and `mpsc` features enabled. The examples spawn tasks on Tokio, while the primitives themselves are runtime-independent._

## Four primitives on two axes

Each primitive occupies one cell of the lifecycle-by-membership matrix:

| Primitive                                                                                | Rounds     | Membership          | Distinct strengths                                                                                                                                                                                                                                             |
| ---------------------------------------------------------------------------------------- | ---------- | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`Latch`](https://docs.rs/asyncband/0.9.0/asyncband/latch/struct.Latch.html)             | One-shot   | Fixed `u32` count   | `const fn` construction, batch [`arrive(n)`](https://docs.rs/asyncband/0.9.0/asyncband/latch/struct.Latch.html#method.arrive), no heap allocation on creation.                                                                                                 |
| [`WaitGroup`](https://docs.rs/asyncband/0.9.0/asyncband/waitgroup/struct.WaitGroup.html) | One-shot   | Dynamic RAII handle | Cloning registers work; dropping completes it on early return or panic; cloneable [`Wait`](https://docs.rs/asyncband/0.9.0/asyncband/waitgroup/struct.Wait.html) observers.                                                                                    |
| [`Barrier`](https://docs.rs/asyncband/0.9.0/asyncband/barrier/struct.Barrier.html)       | Repeatable | Fixed `u32` count   | `const fn` construction, elects one [`is_leader()`](https://docs.rs/asyncband/0.9.0/asyncband/barrier/struct.BarrierWaitResult.html#method.is_leader) task per generation.                                                                                     |
| [`Phaser`](https://docs.rs/asyncband/0.9.0/asyncband/phaser/struct.Phaser.html)          | Repeatable | Dynamic RAII handle | Split [`arrive`](https://docs.rs/asyncband/0.9.0/asyncband/phaser/struct.PhaserParticipant.html#method.arrive) and `wait`, non-participating observers, permanent [`close`](https://docs.rs/asyncband/0.9.0/asyncband/phaser/struct.Phaser.html#method.close). |

None of the four subsumes the others. Fixed-count primitives avoid handle bookkeeping and can live inline inside an existing struct or `static`. Handle-based primitives bind participation to Rust ownership so membership can change at runtime and release on drop.

## One-shot coordination: Latch and WaitGroup

When coordination runs once and never resets, decide whether participants are tracked by an explicit counter or by owned handles.

### Latch: known count, manual countdown

A [`Latch`](https://docs.rs/asyncband/0.9.0/asyncband/latch/struct.Latch.html) starts with a fixed `u32` count. Tasks call [`count_down`](https://docs.rs/asyncband/0.9.0/asyncband/latch/struct.Latch.html#method.count_down) to subtract one or [`arrive(n)`](https://docs.rs/asyncband/0.9.0/asyncband/latch/struct.Latch.html#method.arrive) to subtract a batch, saturating at zero. Once the count reaches zero, all current and future waits complete immediately, and writes before the zero transition happen-before those returns:

```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};

use asyncband::latch::Latch;

async fn warm_batches() {
    let ready = Arc::new(Latch::new(4));
    let loaded = Arc::new(AtomicUsize::new(0));

    for batch in [1, 3] {
        let ready = Arc::clone(&ready);
        let loaded = Arc::clone(&loaded);
        tokio::spawn(async move {
            loaded.fetch_add(batch as usize, Ordering::Relaxed);
            ready.arrive(batch);
        });
    }

    ready.wait().await;
    assert_eq!(loaded.load(Ordering::Relaxed), 4);
}
```

Because `Latch::new` is `const fn`, a latch can live in a `static` or directly inside a shared state struct without its own heap allocation. `Latch::new(1)` also serves as an irreversible start or stop gate. The tradeoff is manual accounting: if a worker returns early, panics, or is aborted before decrementing, the latch stays nonzero unless you guard the decrement on drop.

### WaitGroup: dynamic membership tied to Drop

A [`WaitGroup`](https://docs.rs/asyncband/0.9.0/asyncband/waitgroup/struct.WaitGroup.html) handle represents one live participant. Cloning registers another participant, and dropping completes it, including on early return, panic, or task abort. Existing handles can register nested subtasks until the last participant finishes.

Converting a handle via `IntoFuture` produces a [`Wait`](https://docs.rs/asyncband/0.9.0/asyncband/waitgroup/struct.Wait.html) future and immediately completes that handle's participation before the first poll. Cloning `Wait` adds observers without registering new participants:

```rust
use std::future::IntoFuture;
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};

use asyncband::waitgroup::WaitGroup;

async fn fan_out_work() {
    let group = WaitGroup::new();
    let completed = Arc::new(AtomicUsize::new(0));

    for id in 0..3 {
        let worker = group.clone();
        let completed = Arc::clone(&completed);
        tokio::spawn(async move {
            if id == 0 {
                let child = worker.clone();
                let child_completed = Arc::clone(&completed);
                tokio::spawn(async move {
                    child_completed.fetch_add(1, Ordering::Relaxed);
                    drop(child);
                });
            }
            completed.fetch_add(1, Ordering::Relaxed);
            drop(worker);
        });
    }

    let wait = group.into_future();
    let second_observer = wait.clone();
    tokio::join!(wait, second_observer);
    assert_eq!(completed.load(Ordering::Relaxed), 4);
}
```

Choose `Latch` when the count is known upfront, decremented in batches, or used as an inline `Latch::new(1)` gate. Choose `WaitGroup` when subtasks join dynamically or when completion must follow handle lifetime through early exits and panics.

## Repeated rounds: Barrier and Phaser

One-shot primitives cannot reset. When tasks advance through multiple synchronized stages, choose between a fixed-size rendezvous and a dynamic phase coordinator.

### Barrier: fixed group with leader election

A [`Barrier`](https://docs.rs/asyncband/0.9.0/asyncband/barrier/struct.Barrier.html) releases tasks in fixed-size generations and immediately starts collecting arrivals for the next round. Like `Latch`, `Barrier::new` is `const fn` with compact state. Its unique feature is per-round leader election: exactly one task per completed generation receives `true` from [`BarrierWaitResult::is_leader`](https://docs.rs/asyncband/0.9.0/asyncband/barrier/struct.BarrierWaitResult.html#method.is_leader).

`is_leader()` guarantees that one task runs the leader branch for a round, not that other workers pause until that branch finishes. When workers must read state published by the leader before entering the next step, synchronize on a second barrier after the leader publishes:

```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};

use asyncband::barrier::Barrier;

async fn sum_rounds() {
    let workers = 3;
    let barrier = Arc::new(Barrier::new(workers));
    let slots = Arc::new((0..workers).map(|_| AtomicUsize::new(0)).collect::<Vec<_>>());
    let published = Arc::new(AtomicUsize::new(0));
    let mut handles = Vec::with_capacity(workers as usize);

    for id in 0..workers as usize {
        let barrier = Arc::clone(&barrier);
        let slots = Arc::clone(&slots);
        let published = Arc::clone(&published);
        handles.push(tokio::spawn(async move {
            for round in 1..=2 {
                slots[id].store((id + 1) * round, Ordering::Relaxed);
                if barrier.wait().await.is_leader() {
                    let total: usize = slots.iter().map(|s| s.load(Ordering::Relaxed)).sum();
                    published.store(total, Ordering::Relaxed);
                }
                // Wait for the leader to publish before reading `published`.
                barrier.wait().await;
                assert_eq!(published.load(Ordering::Relaxed), 6 * round);
            }
        }));
    }

    for handle in handles {
        handle.await.unwrap();
    }
}
```

`Barrier` fits a fixed pool of symmetrical tasks where nobody joins, leaves, or cancels mid-round. It cannot shrink if a worker exits early, and it has no `close()` method to unblock peers on failure.

### Phaser: dynamic rounds, split arrival, and close

A [`Phaser`](https://docs.rs/asyncband/0.9.0/asyncband/phaser/struct.Phaser.html) separates observers from participants. Cloning `Phaser` creates an observer that awaits phase changes without slowing workers. Calling [`register_one`](https://docs.rs/asyncband/0.9.0/asyncband/phaser/struct.Phaser.html#method.register_one) or atomic batch [`register`](https://docs.rs/asyncband/0.9.0/asyncband/phaser/struct.Phaser.html#method.register) yields non-cloneable [`PhaserParticipant`](https://docs.rs/asyncband/0.9.0/asyncband/phaser/struct.PhaserParticipant.html) handles, each owning one arrival obligation per phase until it calls [`deregister`](https://docs.rs/asyncband/0.9.0/asyncband/phaser/struct.PhaserParticipant.html#method.deregister) or is dropped.

Three capabilities distinguish `Phaser` from `Barrier`:

* **Dynamic membership:** participants join the current phase or withdraw between rounds. Keeping a coordinator participant registered during setup prevents fast workers from advancing phase zero before slower siblings register.
* **Split `arrive()` and `wait()`:** a worker can call `participant.arrive()?` once its shared output is ready, run independent work while peers finish, and then call `participant.wait().await?` to observe that arrival's phase even if it has already advanced.
* **Observers and `close()`:** a non-participating task can call `phaser.wait(observed).await` to track progress without holding up workers (it may skip intermediate phases; `Phaser` is not an event stream). Calling [`Phaser::close`](https://docs.rs/asyncband/0.9.0/asyncband/phaser/struct.Phaser.html#method.close) permanently freezes the unfinished phase and wakes blocked waits with [`Closed`](https://docs.rs/asyncband/0.9.0/asyncband/phaser/struct.Closed.html).

```rust
use asyncband::phaser::{Closed, Phaser, PhaserParticipant};

async fn worker(mut participant: PhaserParticipant, rounds: usize) -> Result<(), Closed> {
    for _ in 0..rounds {
        let phase = participant.arrive()?;
        tokio::task::yield_now().await;
        let next = participant.wait().await?;
        assert_ne!(phase, next);
    }
    participant.deregister()?;
    Ok(())
}

async fn run_dynamic_rounds() -> Result<(), Closed> {
    struct CloseOnDrop(Phaser);
    impl Drop for CloseOnDrop {
        fn drop(&mut self) {
            self.0.close();
        }
    }

    let phaser = Phaser::new();
    let mut coordinator = phaser.register_one()?;
    // Closes the phaser on normal exit, error, panic, or cancellation so the observer exits.
    let _close_on_drop = CloseOnDrop(phaser.clone());
    let first = tokio::spawn(worker(phaser.register_one()?, 2));

    let observer_handle = phaser.clone();
    let observer = tokio::spawn(async move {
        let mut observed = observer_handle.phase();
        while let Ok(next) = observer_handle.wait(observed).await {
            observed = next;
        }
        observed
    });

    coordinator.wait().await?;
    // Coordinator has not arrived in round 1 yet, so a second worker joins round 1.
    let second = tokio::spawn(worker(phaser.register_one()?, 1));
    coordinator.wait().await?;

    first.await.unwrap()?;
    second.await.unwrap()?;
    coordinator.deregister()?;
    phaser.close();
    assert!(observer.await.unwrap() >= 2);
    Ok(())
}
```

An empty phaser remains open and dormant rather than closing automatically. Holding a drop guard on the coordinator ensures the spawned observer exits even if `run_dynamic_rounds` is cancelled before reaching `phaser.close()`. See Asyncband's [`phaser_rounds`](https://github.com/apache/asyncband/blob/4661f978456dc7763a111a529fefdc617aee6f11/examples/src/phaser_rounds.rs) example for start gates and additional round patterns.

## Cancellation and failure semantics

In async Rust, `select!`, timeouts, and task aborts can drop a pending wait future at any suspension point. This is where superficially similar primitives diverge most sharply:

| Primitive                                                                                | Dropping a pending wait future                                                                  | Retrying a cancelled wait                                                                | Worker exits early or panics                                                           |
| ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| [`Latch`](https://docs.rs/asyncband/0.9.0/asyncband/latch/struct.Latch.html)             | Unregisters only this wait; count unchanged.                                                    | Safe; waits for the same countdown.                                                      | Count stays nonzero unless guarded on drop; waiters may hang.                          |
| [`WaitGroup`](https://docs.rs/asyncband/0.9.0/asyncband/waitgroup/struct.WaitGroup.html) | `Wait` drop unregisters only this observer; `into_future` already completed its participant.    | Safe on a cloned `Wait`; never re-registers a participant.                               | Handle drop marks that participant complete; group still finishes.                     |
| [`Barrier`](https://docs.rs/asyncband/0.9.0/asyncband/barrier/struct.Barrier.html)       | Unregisters waker, **does not retract the arrival** recorded on first poll.                     | **Records another arrival**, possibly in the same generation, risking premature release. | Never retracts or closes; peers may hang in this or a later generation.                |
| [`Phaser`](https://docs.rs/asyncband/0.9.0/asyncband/phaser/struct.Phaser.html)          | Participant wait keeps its committed arrival and pending phase; observer wait only unregisters. | Safe; `participant.wait()` observes the **same** phase without arriving in the next.     | Participant drop withdraws it without certifying success; call `close()` to fail fast. |

The sharpest contrast is between `Barrier::wait()` and `PhaserParticipant::wait()` inside a `select!` loop.

Once a `Barrier::wait()` future is polled once, its arrival is committed to the current generation. Dropping that future stops the caller from learning when the generation completes, and calling `barrier.wait()` again records _another_ arrival in whichever generation is current on the new future's first poll. If the earlier generation is still open, that second arrival can release it before all `n` distinct tasks arrive. To select on a `Barrier`, keep polling the same pinned future instead of constructing a fresh one.

`PhaserParticipant::wait()` avoids that trap by storing the committed phase on the participant handle. Cancelling the wait drops only its waker registration; retrying `participant.wait().await` observes the same round without arriving in the next one:

```rust
use std::future::ready;

use asyncband::phaser::{Closed, Phaser};

async fn retry_cancelled_phaser_wait() -> Result<(), Closed> {
    let phaser = Phaser::new();
    let mut participant = phaser.register_one()?;
    let mut peer = phaser.register_one()?;
    let start_phase = phaser.phase();

    tokio::select! {
        biased;
        result = participant.wait() => panic!("peer has not arrived: {result:?}"),
        _ = ready(()) => {}
    }
    assert_eq!(phaser.arrived_parties(), 1);

    peer.arrive()?;
    assert_ne!(phaser.phase(), start_phase);

    assert_eq!(participant.wait().await?, phaser.phase());
    assert_eq!(phaser.arrived_parties(), 0);
    Ok(())
}
```

## Composing protocols at the call site

Asyncband keeps these primitives focused on core synchronization mechanisms instead of bundling application policy such as deadlines, task aborts, or multi-stage drain choreography. Several coordination patterns that look like missing primitives compose cleanly from these four building blocks.

### Drop-triggered one-shot signals

Suppose a query result stream wants to tell a background connection driver to stop buffering rows as soon as the caller drops the stream, without carrying a payload or letting the driver trigger the signal itself. Wrapping `Arc<Latch>` initialized to `1` in its own module keeps the inner latch private and separates signaling authority from observation:

```rust
use std::sync::Arc;

use asyncband::latch::Latch;

#[derive(Clone)]
pub struct DropSignal(Arc<Latch>);

impl DropSignal {
    pub fn is_signaled(&self) -> bool {
        self.0.try_wait().is_ok()
    }

    pub async fn wait(&self) {
        self.0.wait().await;
    }
}

pub struct DropNotifier(Arc<Latch>);

impl DropNotifier {
    pub fn new() -> (Self, DropSignal) {
        let latch = Arc::new(Latch::new(1));
        (Self(Arc::clone(&latch)), DropSignal(latch))
    }
}

impl Drop for DropNotifier {
    fn drop(&mut self) {
        self.0.count_down();
    }
}
```

When you have a single notifier and also want to distinguish explicit completion from drop abandonment, or attach a typed reason, [`Completion`](https://docs.rs/asyncband/0.9.0/asyncband/completion/struct.Completion.html) already separates a non-cloneable `Completer<T>` from cloneable `Completion<T>` observers and wakes every observer with `Abandoned` when the completer drops. When the gate must reset and reopen, use [`ManualResetEvent`](https://docs.rs/asyncband/0.9.0/asyncband/event/struct.ManualResetEvent.html).

### Multi-session graceful drain

Draining a group of active sessions combines two orthogonal jobs: broadcasting a stop request and waiting for every session to finish its closing work before shutting down downstream resources. Once the accept loop stops spawning new sessions, pairing `Latch::new(1)` with `WaitGroup` keeps both concerns explicit, as in Asyncband's [`drain_sessions`](https://github.com/apache/asyncband/blob/4661f978456dc7763a111a529fefdc617aee6f11/examples/src/drain_sessions.rs) example:

```rust
use std::sync::Arc;

use asyncband::latch::Latch;
use asyncband::mpsc;
use asyncband::waitgroup::WaitGroup;

#[derive(Debug, PartialEq)]
enum Record {
    Disconnected(u32),
    Offline,
}

async fn drain_sessions() {
    let (journal, mut records) = mpsc::bounded(1);
    let writer = tokio::spawn(async move {
        let mut entries = Vec::new();
        while let Ok(record) = records.recv().await {
            entries.push(record);
        }
        entries
    });

    let stop = Arc::new(Latch::new(1));
    let sessions = WaitGroup::new();
    for id in 1..=3 {
        let session = sessions.clone();
        let stopping = stop.clone().wait_owned();
        let journal = journal.clone();
        tokio::spawn(async move {
            let _session = session;
            stopping.await;
            journal.send(Record::Disconnected(id)).await.unwrap();
        });
    }

    stop.count_down();
    sessions.await;
    journal.send(Record::Offline).await.unwrap();
    drop(journal);

    let entries = writer.await.unwrap();
    assert_eq!(entries.last(), Some(&Record::Offline));
}
```

Keeping the pieces separate adapts naturally as policies change:

* **Non-participating observers** clone `Arc<Latch>` without cloning `WaitGroup`.
* **Deadlines and task errors** stay at the call site: wrap `sessions` in your runtime's timeout, and retain task `JoinHandle`s when you need to abort overdue workers or distinguish a clean drain from a worker panic (a panicking worker drops its `WaitGroup` guard during unwinding too).
* **Failure-driven stop** swaps `Latch` for a `Completion<Error>` so sibling components see _why_ work stopped, as in [`component_failure`](https://github.com/apache/asyncband/blob/4661f978456dc7763a111a529fefdc617aee6f11/examples/src/component_failure.rs).
* **Fail-fast rounds** wrap `PhaserParticipant` behind a drop guard field declared ahead of the participant and registered before constructing the task future. Dropping an armed wrapper calls `Phaser::close()` before withdrawing the participant, waking waits for the unfinished phase with `Closed` while leaving already-completed phases successful. Asyncband's [`phaser_completion`](https://github.com/apache/asyncband/blob/4661f978456dc7763a111a529fefdc617aee6f11/examples/src/phaser_completion.rs) example walks through this pattern in full.

## When to reach for a different family

These four primitives coordinate _when_ tasks proceed; they do not transfer payloads, bound concurrency, or track versioned state.

* To send one value from one producer to one consumer, use [`oneshot`](https://docs.rs/asyncband/0.9.0/asyncband/oneshot/index.html); to share one result with many current and future observers, use [`Completion`](https://docs.rs/asyncband/0.9.0/asyncband/completion/struct.Completion.html).
* To gate tasks on a condition that turns off and on again, use [`ManualResetEvent`](https://docs.rs/asyncband/0.9.0/asyncband/event/struct.ManualResetEvent.html); to observe the latest state and detect unseen revisions (coalescing intermediate updates), use [`watch`](https://docs.rs/asyncband/0.9.0/asyncband/watch/index.html).
* To bound how many operations run at the same time rather than waiting for a cohort to meet, use [`Semaphore`](https://docs.rs/asyncband/0.9.0/asyncband/semaphore/struct.Semaphore.html).

Start with the smallest primitive whose lifecycle and ownership model match your protocol: `Latch` or `WaitGroup` for one-shot completion, `Barrier` or `Phaser` for repeated rounds. Compose stop signals, drain deadlines, and failure propagation explicitly at the call site so the policy remains visible.
