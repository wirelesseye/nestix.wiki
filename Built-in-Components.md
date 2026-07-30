# Built-in Components

Nestix core includes a small set of structural components. It does not include
platform widgets such as buttons, labels, views, or inputs.

## Fragment

`Fragment` renders a child `Layout` without adding its own host node.

```rust
layout! {
    Fragment {
        Text("A")
        Text("B")
    }
}
```

Props:

```rust
#[props(debug)]
#[derive(Debug)]
pub struct FragmentProps {
    pub children: Layout,
}
```

Renderer components commonly return a `Fragment` to render their children after
creating a host object.

## DetachedTree

`DetachedTree` mounts and owns a logical subtree without exposing that subtree's
host handles to the surrounding renderer tree. It is useful for content rendered
out of band, such as a managed document hosted inside a web view.

```rust
use nestix::ComponentOutput;

#[component]
fn RemoteSurface(_props: &RemoteSurfaceProps, element: &Element) -> Element {
    let logical_tree = layout! {
        DetachedTree {
            RemoteDocumentRoot {
                RemoteContent
            }
        }
    };
    logical_tree.mount(Some(element));

    // This remains the component's sole visual output, so its placement is
    // resolved from RemoteSurface's position in the surrounding list.
    layout! { WebView }
}
```

Descendants are mounted, updated, and unmounted normally. Within the detached
tree, descendants can still resolve parent and predecessor handles created by
other descendants. At the boundary:

- `last_handle()` on the `DetachedTree` element returns `None`;
- descendants cannot resolve parent or predecessor handles outside the tree;
- surrounding elements skip handles produced inside the tree when resolving
  placement.

Context inheritance is unchanged. A detached tree continues to inherit context
values from its logical parent and can provide additional contexts to its
descendants.

Props:

```rust
#[props(debug)]
#[derive(Debug)]
pub struct DetachedTreeProps {
    #[props(default)]
    pub children: Layout,
}
```

## For

`For` renders a keyed list. Most users create it through the `layout!` `for`
syntax rather than directly.

```rust
layout! {
    for item in items.clone() where key = |item| item.id {
        Row(.item = item)
    }
}
```

Keys should be stable for the lifetime of each logical item. The child factory
receives each item as `Readonly<Item>`.

## ContextProvider

`ContextProvider<T>` provides an `Rc<T>` value to descendant elements.

```rust
use std::rc::Rc;

layout! {
    ContextProvider::<Theme>(theme) {
        AppContent
    }
}
```

Descendants can read the nearest provided value by type:

```rust
#[component]
fn ThemedLabel(_props: &LabelProps) -> Element {
    let theme = use_context::<Theme>();
    layout! { Text(theme.unwrap().label.clone()) }
}
```

## Layout

`Layout` is not a component, but it is the child container used by built-ins and
host components.

It can contain zero, one, or many elements and supports:

- `len()`;
- `get(index)`;
- `iter()`;
- `into_elements()`;
- indexing with `layout[index]`;
- iteration by value or by reference.
