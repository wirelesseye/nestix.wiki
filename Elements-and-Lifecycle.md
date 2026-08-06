# Elements and Lifecycle

`Element` represents a component instance. It is used by both application
components and renderer components.

## Creating and Mounting

`create_element::<C>(props)` creates an element for a component type.

```rust
let props = build_props!(ButtonProps(
    .disabled = false,
    .on_click = None,
));
let element = create_element::<Button>(props);
```

Most code uses `layout!` instead.

`mount_root(&element)` mounts an element without a parent:

```rust
mount_root(&layout! { App });
```

## Unmounting

`element.unmount()` removes an element tree and runs registered unmount
callbacks.

```rust
element.on_unmount(|| {
    log::debug!("removed");
});
```

`unmount_root()` unmounts the root previously passed to `mount_root`:

```rust
use nestix::unmount_root;

unmount_root()?;
```

It returns an error if no root is currently mounted. Calling
`Element::unmount()` directly on the mounted root clears the tracked root as
well, so a later call to `unmount_root()` returns an error.

Renderer components use this hook to remove host objects and event listeners.

## Host Handles

A renderer component can attach a host object to an element:

```rust
element.provide_handle(html_element);
```

Callers can inspect or downcast host handles:

```rust
if let Some(handle) = element.handle() {
    if let Ok(input) = handle.downcast::<HtmlInputElement>() {
        // use input
    }
}
```

Handles let renderer components work with their nearest host parent or
predecessor even when some Nestix components, such as `Fragment`, do not create
host objects.

## Placement

`on_place` registers a callback that receives `Placement`:

```rust
element.on_place(closure!([node] |placement| {
    if let Some(pred) = &placement.pred {
        // insert after predecessor
    } else if let Some(parent) = &placement.parent {
        // append to parent
    }
}));
```

`Placement` contains:

- `pred`: the previous host handle in the nearest list, if any;
- `parent`: the nearest ancestor host handle, if any;
- `index`: this element's index in the nearest list, if any.

Nestix notifies placement when a host object should be inserted or moved.

## after_mount

`after_mount` runs once after the component's output has mounted.

```rust
element.after_mount(|| {
    log::debug!("mounted");
});
```

## Context

Context values can be provided by `ContextProvider`. 
See [[Built-in Components]] for details.

```rust
layout! {
    ContextProvider::<Theme>(theme) {
        AppContent
    }
}
```

Inside a component function, `use_context::<T>()` reads the nearest provided
value from the current element. Code that already has an element reference can
use `element.context::<T>()` directly.

## Tree Navigation Used by Renderers

The following methods support placement:

- `handle()`: this element's host handle, if any;
- `parent_handle()`: nearest ancestor host handle;
- `pred_handle()`: previous host handle in the nearest list;
- `last_handle()`: last host handle in this element's subtree;
- `index()`: index in the nearest list.

For component inspection and diagnostics, elements also expose:

- `id()`: a stable process-local `ElementId`;
- `component_id()`: the element's component type identity and name;
- `is_internal()`: whether an inspector should hide the element by default;
- `props()`: the element's type-erased props;
- `parent()` and `children()`: mounted component-tree snapshots;
- `observe_tree(...)`: structural-change observation with excluded subtrees.

See [[Inspection]] for the observation lifecycle and structured props metadata.

Most application code does not need these methods.
