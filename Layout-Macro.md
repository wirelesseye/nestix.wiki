# Layout Macro

`layout!` is Nestix's component tree syntax. It is the usual way to create
components, pass props, compose children, branch conditionally, and render
lists.

## Element Syntax

Create an element by naming a component type. The bare form is only for a
component whose props type is `()`:

```rust
layout! {
    Foo
}
```

Use parentheses when the component has a props struct, even when no prop values
need to be supplied. In other words, `Foo` passes `()` as the props value,
whereas `Foo()` builds `Foo`'s props:

```rust
layout! {
    Foo()
}
```

Add prop values inside the parentheses:

```rust
layout! {
    Button(.disabled = false)
}
```

Pass an existing props value with `$` before the parentheses:

```rust
let props = build_props!(ButtonProps(.title = "Click".to_string()));

layout! {
    Button$(props)
}
```

Add children with braces:

```rust
layout! {
    Div {
        Text("Hello")
        Button { Text("Click") }
    }
}
```

If a component has children, `layout!` sets a `.children` prop automatically.
The component's props type must include a compatible `children` field.

## Element Attributes

Rust outer attributes can be placed directly on elements. This is especially
useful for including platform-specific components with `#[cfg(...)]`:

```rust
layout! {
    FlexView {
        #[cfg(target_os = "macos")]
        AppKitToolbar(
            .identifier = "dev.nestix.example.sidebar",
            .style = AppKitToolbarStyle::Unified,
        )
    }
}
```

Apply the same `cfg` attribute to any platform-specific imports:

```rust
#[cfg(target_os = "macos")]
use nestix_native::appkit::{AppKitToolbar, AppKitToolbarStyle};
```

Unlike `if cfg!(...)`, `#[cfg(...)]` removes the element at compile time. Types,
props, and expressions inside a disabled element therefore do not need to exist
on the current target. If a disabled element is the layout's only item, the
layout is empty.

## Expression Splices

Use `$(expr)` to splice an existing element or iterable of elements into a
layout.

```rust
layout! {
    Fragment {
        $(props.children.clone())
    }
}
```

The expression is converted through `ToElements` when the surrounding layout
contains multiple items.

## Conditionals

Use normal `if` and `else` branches.

```rust
layout! {
    if count.get() % 2 == 0 {
        Text("Even")
    } else {
        Text("Odd")
    }
}
```

Conditionals are reactive when they read signals, so the selected branch updates
when those signals change.

Branches can contain one or many elements:

```rust
layout! {
    Div {
        if logged_in.get() {
            Header
            Dashboard
        } else {
            LoginForm
        }
    }
}
```

For a condition that applies to a single element, use the layout-only `$if`
directive:

```rust
layout! {
    Div {
        Dashboard(
            .user = user.clone(),
            $if = logged_in.get(),
        )
    }
}
```

This is equivalent to:

```rust
layout! {
    Div {
        if logged_in.get() {
            Dashboard(.user = user.clone())
        }
    }
}
```

`$if` is part of `layout!` syntax rather than a component prop, so it is not
available in `build_props!`.

## Matches

Use Rust patterns and optional guards in `match` arms. Each arm body contains
layout items rather than a regular Rust expression:

```rust
layout! {
    match status.get() {
        Status::Ready(item) if item.is_visible() => {
            Header
            Content(.item = item)
        },
        Status::Loading => {
            Spinner
        },
        Status::Ready(_) | Status::Hidden => {}
    }
}
```

Arm bodies must use braces and may contain zero, one, or many layout items. A
comma after an arm is optional. Like `if`, a match is reactive when its
scrutinee or guards read signals.

Non-`yield` elements in arms without pattern bindings are created once and
reused when the arm is selected again. Use `yield` to recreate an element on
each reactive evaluation. Arms with bindings such as `Some(item)` are created
inside the selected arm so the bound values remain in scope and props do not
reuse stale values.

## Wrappers

Use the layout-only `$wrapper` directive to wrap one element in another
component:

```rust
layout! {
    FlexView($wrapper = ThemeProvider(theme)) {
        Content
    }
}
```

This is equivalent to:

```rust
layout! {
    ThemeProvider(theme) {
        FlexView {
            Content
        }
    }
}
```

For multiple wrappers, use a bracketed list. The first wrapper is outermost:

```rust
layout! {
    FlexView(
        $wrapper = [
            ThemeProvider(theme),
            StyleProvider(styles),
        ],
    ) {
        Content
    }
}
```

This produces `ThemeProvider { StyleProvider { FlexView { Content } } }`.
Like `$if`, `$wrapper` is available only in `layout!`, not `build_props!`.

## Keyed Lists

Use `for item in data` to render a signal-backed list. If no key is supplied,
the item itself is used as the key.

```rust
layout! {
    for item in items.clone() {
        Text(item)
    }
}
```

For non-identity keys, add `where key = ...`.

```rust
layout! {
    for item in items.clone() where key = |item| item.0.clone() {
        TodoListItem(.data = item)
    }
}
```

The child layout receives each item as a `Readonly<Item>`, so child props can
react when an existing keyed item changes.

List data must be a signal whose output is cloneable and iterable. Keys must be
stable, `Eq`, and `Hash`.

## Yielded Items

Prefix an element or splice with `yield` when that item must be created inside
the reactive part of a conditional or list.

```rust
layout! {
    yield Text(count.get().to_string())
}
```

This is an advanced escape hatch for cases where an element needs to be created
from the latest reactive values.

## Binding Host Handles

The `name @ Component` syntax binds `name` to the `last_handle()` of
`Component`. The state is set immediately and updated whenever the last host
handle in the component's subtree changes.

```rust
let (input_handle, set_input_handle) = create_state(None);

layout! {
    set_input_handle @ Input(.value = "Hello".to_string())
}
```

This is useful when renderer components expose host handles. It also works for
transparent components that do not provide a handle themselves, because the
binding follows the last host handle in their subtree.

## Child Closures

Some components accept a child factory rather than a static `Layout`. The layout
parser supports closure arguments after an element's optional capture list.

```rust
layout! {
    SomeComponent [items] |item| {
        Text(item)
    }
}
```

Use this when a component needs to build child content from values it provides
to the closure.

## Capture Lists

Bracketed captures clone values for child layouts. They work with child layout
closures:

```rust
layout! {
    Menu [selected, label: props.label] |item| {
        MenuItem(.selected = selected.clone(), .label = label.clone())
    }
}
```

They also work with normal children:

```rust
layout! {
    Menu [selected, label: props.label] {
        MenuItem(.selected = selected.clone(), .label = label.clone())
    }
}
```

Capture syntax matches `closure!` and `callback!`:

- `[name]` clones `name`;
- `[alias: expr]` clones `expr` into a local named `alias`.

## Output Shape

Depending on its contents, `layout!` may return:

- `()`;
- a single `Element`;
- `Vec<Element>`;
- a reactive layout produced by a conditional or list.

Components usually return the macro expression directly.
