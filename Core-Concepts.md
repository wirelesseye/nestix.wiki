# Core Concepts

Nestix separates UI structure from platform rendering. It provides elements,
props, reactive values, layout composition, and lifecycle callbacks. Renderer
components translate those callbacks into host operations.

## Element

An `Element` represents a component instance in a Nestix tree. Application code
usually creates elements with `layout!`, while renderer code may also use
`Element` lifecycle hooks and host handles.

Cloning an `Element` gives you another handle to the same component instance.

## Component

A component is a type implementing `Component`. Most components are written as
functions with `#[component]`:

```rust
#[component]
fn Label() -> Element {
    layout! { Text("Hello") }
}
```

When a component is mounted, Nestix calls the component function and mounts the
returned output under the current element.

## Props

Props are named-field structs annotated with `#[props]`. The macro lets you:

- use plain Rust field types in your prop definitions;
- read normal fields as `PropValue<T>` inside components;
- define required fields, default fields, positional start fields, grouped
  setters, and nested fields.

## PropValue

`PropValue<T>` is either:

- a plain value;
- a signal-backed value.

Component code reads props with `.get()`:

```rust
let class_name = props.class.get();
```

When that read happens inside an effect or computed value, signal-backed props
participate in reactive updates.

## Signal

Signals are readable reactive values. `State<T>`, `Computed<T>`, and
`Readonly<T>` implement `Signal`.

Reading a signal inside an effect or computed value makes that value update
when the signal changes.

## Layout

`Layout` represents zero, one, or many elements. The `layout!` macro builds
elements, prop values, child layouts, conditionals, and keyed lists using a
component-oriented syntax.

```rust
layout! {
    Div {
        Text("One")
        Text("Two")
    }
}
```

## Renderer Boundary

Nestix does not know what a host node is. A renderer component should:

- create a platform object such as a DOM node;
- register `element.on_place(...)` to insert or move that object;
- call `element.provide_handle(...)` so children can find their host parent or
  predecessor;
- register `element.on_unmount(...)` to clean up;
- use effects to synchronize reactive props to the host object.

This boundary is what makes `nestix` reusable for different UI targets.
