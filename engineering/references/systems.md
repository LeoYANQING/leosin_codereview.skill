# APIs and systems

English · [简体中文](systems.zh-CN.md)

Use the sections relevant to the change.

## APIs and module boundaries

- Start with a normal call and a counterexample. Define input types, units, ranges, defaults, explicit nulls, precedence between fields, return values, errors, side effects, and retry semantics. Let validation, execution, and billing share the same resolved values.
- Check positional arguments, serialization, configuration keys, persisted state, CLI flags, and old clients. Adapt established external names at the boundary. Keep the public protocol stable when renaming internal concepts.
- When adding a backend, identify which shared modules must change. Keep backend-specific configuration, state, and policies within the implementation. Extract a small interface once implementations share real behavior. Prefer composition and explicit dependencies so the common layer can stay independent of concrete backends.
- Separate long-lived shared objects, per-request state, and per-call overrides. Identify who may mutate a value, who can observe it, and when to release it. Pass temporary settings as arguments so they cannot leak into another request.
- Separate observations from conclusions. Dispatch, receipt, and completion can be three distinct states. If an acknowledgment is missing, preserve uncertainty. Treating a timeout or an unchanged screen as proof of failure can cause duplicate writes.

## Concurrency and scaling

- Trace a request through admission, queuing, execution, completion, and cancellation. Identify who releases each resource on success, error, timeout, and interruption. Bound or evict entries in queues, caches, and retained histories.
- Prefer a single writer, immutable snapshots, or message passing. Document thread and coroutine assumptions for shared mutable state. Keep critical sections small. Avoid blocking I/O, device synchronization, and waiting on callbacks under a lock. Check for stale state when committing work done outside a lock.
- Reproduce races with controlled events, barriers, or scheduling points. Canceling a request may leave an external effect intact. Check idempotency, duplicate submissions, and late acknowledgments before retrying a side effect. Under load, measure queue depth, throughput, and tail latency, and verify behavior under overload.

## Performance and machine learning systems

- State a baseline, a bottleneck hypothesis, and a success metric. Keep versions, models, hardware, precision, input distributions, batch sizes, concurrency, warmup, repetitions, and timing methods comparable. Separate startup from steady-state cost and throughput from per-request latency.
- For tensors, check shape, layout, strides, device, dtype, broadcasting, aliasing, and lifetime. Where relevant, inspect masks, indices, gradients, cache reuse, stream dependencies, and communication order across ranks. Justify in-place changes against ownership and later reads.
- Check hot paths for per-element Python loops, device transfers, implicit synchronization, repeated construction, and unnecessary copies. Inspect the device and call frequency of `.item()`, `.cpu()`, and `.tolist()`. Add cache flushing or synchronization only for a demonstrated need.
- Compare reference outputs or accuracy metrics and specify tolerances. Use timing methods appropriate to asynchronous execution. For inference, consider time to first token, time per output token, throughput, peak device memory, and P95/P99 latency. When conditions differ, report observations and limitations without claiming a speedup.
