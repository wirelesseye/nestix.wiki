# Components

Components are the reusable units of a Nestix tree. Most are written with the
`#[component]` macro.

## Function Components

A component function can accept:

- no arguments;
- `&Props`;
- `&Props` and `&Element`.

```rust
#[component]
fn NoProps() -> Element {
    layout! { Text("Hello") }
}

#[component]
fn WithProps(props: &TextProps) -> Element {
    layout! { Text(props.label.clone()) }
}

#[component]
fn WithElement(props: &BoxProps, element: &Element) -> Element {
    element.after_mount(|| log::debug!("mounted"));
    layout! { Fragment(.children = props.children.clone()) }
}
```

The props argument must be passed by reference. Components with no props use
`()`.

## Return Values

Component functions return any `ComponentOutput`:

- `()`: produces no child output;
- `Element`: mounts a single element;
- `Option<Element>`: mounts the element when present.

In practice, most components return `Element` or a `layout!` expression.

```rust
#[component]
fn DebugLabel() -> Option<Element> {
    if cfg!(debug_assertions) {
        Some(layout! { Text("Debug") })
    } else {
        None
    }
}
```

That shape is only appropriate when the decision is static for the lifetime of
the component. If the condition reads a reactive prop or signal, use a layout
conditional so the output can update:

```rust
#[component]
fn MaybeLabel(props: &MaybeLabelProps) -> Element {
    layout! {
        if props.visible.get() {
            Text("Visible")
        }
    }
}
```

## Generic Components

Use `#[component(generics(...))]` when a component needs generic parameters.

```rust
#[component(generics(T))]
fn Show<T: Clone + ToString + 'static>(props: &ShowProps<T>) -> Element {
    layout! { Text(computed!([props.value] || value.get().to_string())) }
}
```

The built-in `For` and `ContextProvider` components use this pattern.

## Internal Components

Use `#[component(internal)]` for framework implementation components that a
component inspector should hide by default:

```rust
#[component(internal)]
fn InternalWrapper(props: &WrapperProps) -> Element {
    layout! { Fragment(.children = props.children.clone()) }
}
```

This affects inspector presentation only; mounting and rendering behavior are
unchanged. See [[Inspection]] for component identity and tree traversal APIs.

## Host Components

Renderer components often return child layouts and use lifecycle hooks:

```rust
#[component]
pub fn Div(props: &DivProps, element: &Element) -> Element {
    let html_element = create_dom_div();

    element.on_place(closure!([html_element] |placement| {
        // insert relative to placement.parent or placement.pred
    }));

    element.on_unmount(closure!([html_element] || {
        html_element.remove();
    }));

    element.provide_handle(html_element);

    layout! {
        Fragment(.children = props.children.clone())
    }
}
```

Host components are the bridge between the Nestix tree and the platform.
