# Macro Reference

Most Nestix syntax is implemented by procedural macros from `nestix-macros` and
re-exported by `nestix`.

## #[component]

Turns a function into a component type.

```rust
#[component]
fn App() -> Element {
    layout! { Text("Hello") }
}
```

Supported function parameters:

- none;
- `&Props`;
- `&Props, &Element`.

Generic component type parameters are supplied with `generics(...)`:

```rust
#[component(generics(T))]
fn Show<T: Clone + 'static>(props: &ShowProps<T>) -> Element {
    todo!()
}
```

Use `#[component(internal)]` for an implementation component that inspectors
should hide by default. 

## #[props]

Turns a named-field struct into component props and generates a builder.

Container attributes:

- `debug`: use the struct's `Debug` implementation when formatting props for
  debugging.
- `default`: allow the props type to default when every field is defaulted or
  an `Option<T>`.
- `bounds(...)`: bounds needed by generic props.
- `group(name => [field_a, field_b, ...])`: add a prop setter that sets
  multiple normal fields to the same value.

Field attributes:

- `default`: use `Default::default()`.
- `default = expr`: use a custom default.
- `start`: make the field positional.
- `raw`: keep the field as its declared type instead of wrapping it in
  `PropValue<T>`.
- `nested`: keep the field as its declared props type for recursive
  `build_props!` syntax.
- `nested(args...)`: declare typed positional arguments for the nested props.
- `inspect`: explicitly use `InspectableValue`; accepted for compatibility but
  redundant because inspection is opt-out.
- `inspect(skip)`: expose the field as an opaque value without requiring
  `InspectableValue`.
- `inspect(with = path)`: format the field with a function that accepts `&T`
  and returns `InspectValue`.

When `nestix/inspector` is enabled, `#[props]` also implements
`InspectableProps`. Normal fields use `InspectableValue`, raw fields remain
opaque, and nested props are inspected recursively. See [Inspection](Inspection).

## #[derive(InspectableValue)]

Implements `InspectableValue` using the type's `Debug` representation.

```rust
#[derive(Debug, nestix::InspectableValue)]
enum Placement {
    Leading,
    Center,
}
```

The derive macro is always available. Without `nestix/inspector`, it emits no
implementation, so `cfg_attr` is not required.

## layout!

Creates elements and layouts.

```rust
layout! {
    Div(.class = "main".to_string()) {
        Button$(existing_props)
        Text("Hello")
        if visible.get() {
            Panel
        }
        match status.get() {
            Status::Ready(item) => {
                Row(.item = item)
            },
            _ => {},
        }
        for item in items.clone() where key = |item| item.id {
            Row(.item = item)
        }
    }
}
```

Special forms:

- `$(expr)`: splice an element or iterable of elements.
- `Component`: create a component whose props type is `()`.
- `Component(...)`: build the component's props; use `Component()` when its
  props type is not `()` but no prop values need to be supplied.
- `Component$(props)`: pass an existing props value without `build_props!`.
- `match expr { pat [if guard] => { ... } }`: select reactive DSL branches
  using Rust patterns and guards.
- `yield Component`: create the item inside the reactive part of a conditional
  or list.
- `binding @ Component`: write the component handle into a state.
- `[captures] |args| { ... }`: child factory syntax.

## build_props!

Builds a props struct using Nestix prop syntax.

```rust
let props = build_props!(TextProps("Hello"));

let props = build_props!(ButtonProps(
    .disabled = false,
    .on_click = callback!(|| log::info!("clicked")),
));
```

Named values are converted through `prop_value!`.

## prop_value!

Converts a value into `PropValue<T>`.

```rust
let value = prop_value!("Hello".to_string());
let value = prop_value!(computed!([state] || state.get()));
```

## closure!

Builds a closure after cloning requested captures.

```rust
let handler = closure!([count] || count.set(count.get() + 1));
let named = closure!([label: props.label] || label.get());
```

When a capture list is present and the closure is not already `move`, the macro
adds `move` so the closure owns the cloned locals.

Capture forms:

- `[name]`: clone `name` into a local with the same name.
- `[alias: expr]`: clone `expr` into `alias`.

For simple path, field, method call, reference, cast, and unary expressions,
the macro can infer the local name. Complex expressions need `alias: expr`.

## callback!

Builds a `Shared<dyn Fn(...) -> _>` from closure syntax.

```rust
let on_click = callback!([count] || count.mutate(|value| *value += 1));
let remove = callback!([items] |key: &str| items.mutate(|items| {
    items.shift_remove(key);
}));
```

Use it for prop callbacks and renderer event adapters.

## computed!

Creates a reactive computed signal after applying `closure!` capture handling.

```rust
let label = computed!([count] || format!("Count: {}", count.get()));
```

## destructure!

Creates multiple computed signals from one signal or `PropValue`.

```rust
destructure!((key, value) <- props.data);
destructure!(User { id, name } <- props.user);
destructure!(Point(x, y) <- props.point);
```

Each identifier bound by the pattern becomes a computed signal. Wildcards and
struct rest patterns are ignored.

## effect!

Registers an effect after applying `closure!` capture handling.

```rust
effect!([element] || {
    log::debug!("{:?}", element.handle());
});
```

The effect runs immediately and reruns when tracked signal reads change. It
returns an effect handle; call `cancel()` on the handle to stop future reruns.

## scoped_effect!

Registers an effect that is canceled automatically when the current component
element unmounts.

```rust
scoped_effect!([props.value] || {
    log::debug!("{:?}", value.get());
});
```

The input uses the same capture-handled closure syntax as `effect!`.
