# Props

The `#[props]` macro turns a named-field struct into a Nestix prop container.

```rust
#[props(debug)]
#[derive(Debug)]
pub struct ButtonProps {
    #[props(default)]
    disabled: bool,
    on_click: Option<Shared<dyn Fn()>>,
}
```

Every normal field is read as `PropValue<T>` inside the component. Component
code reads the current value with `.get()`.

```rust
if props.disabled.get() {
    // disabled
}
```

Use `#[props(raw)]` to keep a non-nested field as its declared type instead of
wrapping it in `PropValue<T>`.

```rust
#[props]
pub struct WorkerProps {
    #[props(raw)]
    runtime: RuntimeHandle,
}

// `runtime` is a `RuntimeHandle`, not `PropValue<RuntimeHandle>`.
let runtime = &props.runtime;
```

## Required Fields

Fields are required unless they are `Option<T>` or marked with
`#[props(default)]` or `#[props(start)]`.

```rust
#[props]
pub struct TextProps {
    text: String,
}

layout! {
    Text(.text = "Hello".to_string())
}
```


## Optional Fields

`Option<T>` fields default to `None` automatically.

```rust
#[props]
pub struct LinkProps {
    href: String,
    target: Option<String>,
}
```

Callers may omit `.target`.

## Value Conversion

In `layout!`, a value passed to a prop does not have to be exactly the prop's
declared type. Any value that implements `Into<T>` can be passed to a prop of
type `T`; the macro converts it automatically.

For example, `String` implements `Into<Option<String>>`, so an optional string
prop does not need to be wrapped in `Some`:

```rust
#[props]
pub struct LinkProps {
    href: String,
    target: Option<String>,
}

layout! {
    Link(
        .href = "/docs".to_string(),
        .target = "_blank".to_string(),
    )
}
```

The same conversion applies to the output of a signal passed as a reactive prop.

## Default Fields

Use `#[props(default)]` to default through `Default::default()`.

```rust
#[props]
pub struct InputProps {
    #[props(default)]
    value: String,
}
```

Use `#[props(default = expr)]` for a custom default.

```rust
#[props]
pub struct BadgeProps {
    #[props(default = "neutral".to_string())]
    tone: String,
}
```

Use container-level `#[props(default)]` when every field has a default or is an
`Option<T>`.

```rust
#[props(default)]
pub struct PanelProps {
    #[props(default)]
    title: String,
    subtitle: Option<String>,
}
```

## Start Fields

Use `#[props(start)]` for positional arguments in `layout!` and `build_props!`.

```rust
#[props(debug)]
#[derive(Debug)]
pub struct TextProps {
    #[props(start)]
    text: String,
}

layout! {
    Text("Hello")
}
```

Start fields are passed before named properties.

## Debug Props

`#[props(debug)]` uses the struct's `Debug` implementation when props are
formatted for debugging.

```rust
#[props(debug)]
#[derive(Debug)]
pub struct PanelProps {
    #[props(default)]
    children: Layout,
}
```

Without `debug`, props use a compact fallback debug format.

## Inspector Values

With the `nestix/inspector` feature enabled, every `#[props]` type exposes
structured field metadata through `InspectableProps`. Ordinary fields must
implement `InspectableValue`; application types can derive it:

```rust
#[derive(Debug, nestix::InspectableValue)]
enum Placement {
    Leading,
    Center,
}

#[props]
struct PanelProps {
    placement: Placement,
}
```

Inspection is opt-out. Use `#[props(inspect(skip))]` for opaque handles, or
`#[props(inspect(with = formatter))]` for a field-specific formatter.
`#[props(inspect)]` is accepted but redundant.

The derive macro can be used unconditionally. It emits no implementation when
the inspector feature is disabled. See [Inspection](Inspection) for feature
configuration, supported standard values, and the structured metadata API.

## Children

`children` is a conventional special prop name used by `layout!`. When callers
write braces after a component, the macro fills that component's `.children`
prop.

```rust
#[props]
pub struct PanelProps {
    #[props(default)]
    children: Layout,
}

layout! {
    Panel {
        Text("Title")
        Button { Text("Close") }
    }
}
```

For most container components, `children: Layout` is the right type. `Layout`
accepts zero, one, or many elements. Add `#[props(default)]` when callers should
be allowed to omit the braces entirely.

Use a narrower type when the component has a narrower contract:

```rust
#[props]
pub struct SlotProps {
    children: Element,
}

#[props]
pub struct OptionalSlotProps {
    children: Option<Element>,
}
```

`Element` means exactly one child. `Option<Element>` means zero or one child.

A component whose `children` prop is `Layout` can receive one or more
`PropValue<Element>` values through expression splices. Read each value inside
the child layout and prefix the splice with `yield`:

```rust
layout! {
    ContextProvider<AppContext>(context) [content, menu] {
        yield $(content.get())
        yield $(menu.get())
    }
}
```

Here, `content` and `menu` are `PropValue<Element>`. The capture list makes them
available to the child layout, while `yield` creates each splice inside that
layout's reactive computation. When either prop changes, its current element is
therefore passed to `ContextProvider` as part of the new child `Layout`.

Do not omit `yield` in this situation. A plain `$(content.get())` is created
outside the reactive computation, so later changes to the `PropValue` do not
replace the child. See [Yielded Items](Layout-Macro#yielded-items) for the
general `layout!` rule.

Some components receive a children factory instead of a stored child value. Use
a callback type for that shape:

```rust
#[props]
pub struct MenuProps {
    children: Shared<dyn Fn(Readonly<MenuItemData>) -> PropValue<Layout>>,
}
```

The callback must return `PropValue<...>` so callers can provide plain or
reactive child output. The output can be `PropValue<Layout>`,
`PropValue<Element>`, or `PropValue<Option<Element>>`, depending on whether the
factory should return many children, exactly one child, or zero-or-one child.

## Generic Bounds

Use `#[props(bounds(...))]` to provide bounds needed by generic props.

```rust
#[props(bounds(I: IntoIterator + 'static, K: 'static))]
pub struct ForProps<I: IntoIterator, K> {
    data: I,
    key: Shared<dyn Fn(&I::Item) -> K>,
}
```

## Grouped Builder Methods

Use `#[props(group(name => [field_a, field_b]))]` to generate a builder method
that sets several normal prop fields to the same value.

```rust
#[props(
    group(margin => [margin_left, margin_right, margin_top, margin_bottom]),
    group(margin_vertical => [margin_top, margin_bottom]),
)]
pub struct ViewProps {
    #[props(default)]
    margin_left: Dimension,
    #[props(default)]
    margin_right: Dimension,
    #[props(default)]
    margin_top: Dimension,
    #[props(default)]
    margin_bottom: Dimension,
}

layout! {
    View(
        .margin = Dimension::Points(8.0),
        .width = Dimension::Points(200.0),
    )
}
```

Grouped fields must all have the same type. They cannot be `#[props(start)]`
fields.

## Nested Props

Use `#[props(nested)]` to embed another props type without wrapping that field
in `PropValue<T>`. Use `#[props(nested(args...))]` when the nested props type
has positional start fields.

```rust
#[props]
pub struct ViewProps {
    #[props(start)]
    x: i32,
    #[props(start)]
    y: f32,
    #[props(default)]
    margin: f32,
}

#[props]
pub struct ButtonProps {
    #[props(nested(x: i32, y: f32))]
    view_props: ViewProps,

    #[props(default)]
    title: String,
}

let props = build_props!(ButtonProps(
    .view_props(
        10,
        20.0,
        .margin = 3.0,
    ),
    .title = "Click".to_string(),
));
```

Nested fields cannot be `#[props(start)]` fields or grouped fields. Raw fields
cannot also be nested fields.

## build_props!

`build_props!` creates props with the same syntax used by `layout!`.

```rust
let props = build_props!(ButtonProps(
    .disabled = false,
    .on_click = callback!(|| log::info!("clicked")),
));
```

Positional arguments fill start fields:

```rust
let props = build_props!(TextProps("Hello"));
```

Named values are converted with `prop_value!`, so plain values, signals, and
existing `PropValue<T>` values are accepted.

For `#[props(nested)]` fields, replace `=` with parentheses to build the nested
props:

```rust
let props = build_props!(ButtonProps(
    .view_props(
        10,
        20.0,
        .margin = 3.0,
    ),
));
```

## prop_value!

`prop_value!` converts:

- plain values to `PropValue::from_plain`;
- signals to `PropValue::from_signal`;
- existing `PropValue<T>` values unchanged.

```rust
let plain = prop_value!("Hello".to_string());
let reactive = prop_value!(computed!([count] || count.get().to_string()));
```
