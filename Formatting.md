# Formatting

[`nestix-fmt`](https://github.com/wirelesseye/nestix-fmt) is the recommended
formatter for projects that use Nestix. It formats the Nestix DSL inside
`layout!` macro invocations in addition to the surrounding Rust source.

## Installation

Install the formatter directly from its repository:

```console
cargo install --git https://github.com/wirelesseye/nestix-fmt.git
```

## Usage

Format all packages in the current workspace and their local path dependencies:

```console
nestix-fmt --all
```

To format a source directory directly, pass its path:

```console
nestix-fmt src
```

Use `--check` in CI to report files that need formatting without rewriting
them:

```console
nestix-fmt --check --all
```

## VS Code

To use `nestix-fmt` when formatting Rust files in VS Code, add this setting to
your `settings.json`:

```json
{
    "rust-analyzer.rustfmt.overrideCommand": ["nestix-fmt"]
}
```

The `nestix-fmt` executable must be available on the `PATH` inherited by VS
Code. The setting can be added to either your user settings or the project's
`.vscode/settings.json`.

By default, `nestix-fmt` also runs `rustfmt`, so one command formats both normal
Rust code and `layout!` syntax. It respects the nearest `rustfmt.toml` or
`.rustfmt.toml`; `max_width`, `tab_spaces`, and `hard_tabs` also control the
layout DSL. Use `--no-rustfmt` when only the Nestix DSL should be formatted.

See the [`nestix-fmt` repository](https://github.com/wirelesseye/nestix-fmt) for
the complete command-line reference.
