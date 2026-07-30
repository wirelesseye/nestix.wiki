# Signals

The `nestix-signal` crate provides the reactive APIs used by Nestix. The main
`nestix` crate re-exports these APIs.

## State

Create mutable reactive state with `create_state`.

```rust
let (count, set_count) = create_state(0);

set_count.set(1);
set_count.update(|value| value + 1);
set_count.mutate(|value| *value += 1);
```

Getter methods (`State<T>`):

- `borrow()`: borrow the current value and track the read.
- `get()`: clone the current value and track the read. Requires `T: Clone`.
- `into_readonly()`: expose the state as `Readonly<T>`.

Setter methods (`StateSetter<T>`):

- `set(value)`: replace the value and notify dependents only if it changed. Requires `T: PartialEq`.
- `set_unchecked(value)`: replace and always notify.
- `update(|prev| next)`: compute a replacement from the previous value.
- `mutate(|value| ...)`: mutate in place and notify.

## Batching

Use `batch` to group multiple updates and rerun dependent effects once after the
outermost batch finishes.

```rust
batch(|| {
    set_count.set(1);
    set_count.set(2);
});
```

Computed values are still invalidated immediately, so reading a computed value
inside the batch returns the current value.

## Computed

Computed values are lazy, cached derivations of other signals.

```rust
let (count, set_count) = create_state(0);
let label = computed!([count] || format!("Count: {}", count.get()));

assert_eq!(label.get(), "Count: 0");
```

The first read runs the closure and caches the result. When any signal read by
the closure changes, the computed value is marked dirty. The next read
recomputes it.

Use the function form when you do not need capture cloning:

```rust
let doubled = nestix::computed(move || count.get() * 2);
```

Use the macro form for ergonomic cloning:

```rust
let doubled = computed!([count] || count.get() * 2);
```

## Effects

Effects run immediately and rerun whenever a signal they read changes.

```rust
let (count, set_count) = create_state(0);

effect!([count] || {
    log::debug!("count is {}", count.get());
});
```

If an effect reads different signals after a branch changes, future reruns
follow the latest reads.

Keep the returned handle when an effect should be stopped later:

```rust
let handle = effect!([count] || {
    log::debug!("count is {}", count.get());
});

handle.cancel();
```

Dropping the handle does not cancel the effect.

Use `scoped_effect` inside a component when an effect should automatically stop
after the component's element unmounts:

```rust
scoped_effect(closure!([count] || {
    log::debug!("count is {}", count.get());
}));
```

When an element is already available outside a component function, call
`element.scoped_effect(...)` instead.

The macro form accepts the same closure syntax as `effect!`:

```rust
scoped_effect!([count] || {
    log::debug!("count is {}", count.get());
});
```

## Readonly

`Readonly<T>` wraps any signal and exposes only `get`.

```rust
let (editable, set_editable) = create_state(String::new());
let readonly = editable.clone().into_readonly();
```

This is useful for list items and child APIs that should react to updates
without mutating the original state.

## Untracked Reads

Use `untrack` when a read should not subscribe the current effect or computed
value.

```rust
let snapshot = untrack(|| count.get());
```

## Shared

`Shared<T>` is a shared pointer type that compares and hashes by pointer
identity. It is used by callbacks, host handles, and other
values that need to be cheaply cloned.

```rust
let callback: Shared<dyn Fn()> = callback!(|| log::info!("clicked"));
```

## Debug Configuration

`debug_signals` configures debug-only checks. In release builds it has no
effect.

```rust
debug_signals(DebugConfig {
    detect_cyclic: true,
});
```

When `detect_cyclic` is enabled in debug builds, Nestix logs a warning if an
effect tries to trigger itself while it is already running.
