# Inspection

Nestix can generate structured, read-only metadata for component props. A
renderer or developer tool can use this metadata to display the Nestix
component tree without depending on its backend layout implementation.

## Enabling Inspection

Enable the `inspector` feature on `nestix`:

```toml
[dependencies]
nestix = { git = "https://github.com/wirelesseye/nestix.git", features = ["inspector"] }
```

Libraries that expose their own inspector feature should forward it:

```toml
[features]
inspector = ["nestix/inspector"]
```

When the feature is enabled, `#[props]` implements `InspectableProps` for every
generated props type and exposes it through `Props::as_inspectable`. When the
feature is disabled, this metadata and its value-formatting implementations are
not generated.

## Inspectable Values

Ordinary prop fields use `InspectableValue` by default. Application-defined
types can derive it using their `Debug` representation:

```rust
#[derive(Debug, nestix::InspectableValue)]
enum Placement {
    Leading,
    Center,
    Trailing,
}

#[props]
struct PanelProps {
    placement: Placement,
}
```

No field-level opt-in is necessary. The derive can remain unconditional: when
`nestix/inspector` is disabled, the derive macro is still available but emits
no implementation.

The derive adds `Debug` bounds for generic type parameters. Implement
`InspectableValue` manually when a type needs a more concise or stable
representation:

```rust
struct ClassList(Vec<String>);

impl nestix::InspectableValue for ClassList {
    fn inspect_value(&self) -> nestix::InspectValue {
        let mut classes = self.0.clone();
        classes.sort();
        nestix::InspectValue::Display(classes.join(" "))
    }
}
```

## Standard Value Support

Nestix provides `InspectableValue` implementations for:

- all integer and floating-point primitives;
- `bool`, `String`, and `&'static str`;
- `Option<T>` when `T` is inspectable;
- `Vec<T>`, displayed as an item count;
- tuples with one through nine elements, with every element formatted
  recursively;
- `Rc<T>` and `Shared<T>`, displayed as opaque values or callbacks;
- `Element`, displayed using its element ID;
- `Layout`, displayed using its element count.

Tuples preserve the representation of their elements:

```text
("leading",)
(1, 2, 3, 4, 5, 6, 7, 8, 9)
```

## Field Overrides

Use `inspect(skip)` for operational values that should remain opaque, such as
backend handles or imperative controllers:

```rust
#[props]
struct SurfaceProps {
    #[props(inspect(skip))]
    controller: SurfaceController,
}
```

Use `inspect(with = path)` to format one field without implementing the trait
for its type:

```rust
fn inspect_user(user: &User) -> nestix::InspectValue {
    nestix::InspectValue::Display(format!("{} ({})", user.name, user.id))
}

#[props]
struct ProfileProps {
    #[props(inspect(with = inspect_user))]
    user: User,
}
```

`#[props(inspect)]` is accepted for compatibility but is redundant because
inspection is opt-out.

If an inspector-enabled build reports that a field type does not implement
`InspectableValue`, derive or implement the trait for a displayable value. Use
`inspect(skip)` only when the field is intentionally opaque, or `inspect(with =
path)` when its representation belongs to that particular prop.

Raw fields are represented as opaque values. Nested props are inspected
recursively and retain their parent/child relationship.

## Component Identity and Visibility

Every element has a stable process-local `ElementId` for its mounted lifetime:

```rust
let id = element.id();
println!("element {}", id.get());
```

`element.component_id()` returns a `ComponentID`, which identifies the Rust
component type and exposes its fully qualified name. `component_id::<C>()`
returns the same type identity without requiring an element instance.

Framework components that should normally be hidden from a user-facing tree
can use `#[component(internal)]`:

```rust
#[component(internal)]
fn CollectionNode(props: &CollectionNodeProps) -> Element {
    // ...
}
```

This sets `Component::IS_INTERNAL`. Inspectors can query either
`ComponentID::is_internal()` or `Element::is_internal()`. The element method
also accounts for renderer-created elements marked as internal by Nestix
infrastructure.

## Observing the Component Tree

`Element::observe_tree` invokes a callback when the mounted structure beneath
an element changes. It accepts element IDs for subtrees that should not trigger
the callback, which lets an inspector exclude its own UI:

```rust
let observer = root.observe_tree([inspector_element.id()], move || {
    refresh_component_tree();
});
```

Keep the returned `TreeObserverHandle` alive while observing. Dropping it or
calling `cancel()` unregisters the callback. `Element::parent()` and
`Element::children()` provide snapshots for traversing the mounted component
tree.

## Structured Metadata

`InspectableProps::inspect_props` returns `Vec<InspectProp>`. Each entry
contains:

- the field name and Rust type name;
- an `InspectPropSource`: `Plain`, `Reactive`, `Raw`, or `Nested`;
- an `InspectValue` suitable for display;
- child entries for nested props.

`InspectValue` distinguishes empty values, booleans, numbers, text, callbacks,
elements, layouts, custom display strings, and opaque types. Its `summary`
method produces a compact display string.

Reactive props are read without establishing a reactive dependency. An
inspector can therefore obtain the current value without subscribing its own
rendering computation to the inspected prop.

An inspector should treat this API as component metadata. Backend-specific
layout trees and renderer handles remain implementation details.
