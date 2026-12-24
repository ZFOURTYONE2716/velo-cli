# cli

Command-line option parser and argv helpers for Velocodex, in pure Velo.

## Installation

Use the official registry alias:

```powershell
velocodex add cli
```

Or declare it manually in your project's `velo.toml`:

```toml
# your project's velo.toml
[dependencies]
cli = "github:ZFOURTYONE2716/velo-cli"
```

Then import the modules you need:

```velo
import "pkg:cli" as cli
import "pkg:cli/args" as args
```

## Quick start

```velo
import "pkg:cli" as cli

let spec = cli.spec("mytool", "1.0.0", "Short description")
cli.add(spec, cli.flag("verbose", "v", "Enable verbose output"))
cli.add(spec, cli.opt_value("output", "o", "out.txt", "Output file"))
cli.add(spec, cli.opt_int("count", "c", 3, "Number of items"))
cli.add(spec, cli.opt_required_value("token", "t", "API token"))

let res = cli.parse_process(spec)   # real process args(); or cli.parse(spec, ["--flag", ...])

if cli.help_requested(res):
    cli.print_help(spec)
elif cli.version_requested(res):
    println(cli.version_text(spec))
elif cli.has_errors(res):
    cli.print_errors(res)
    println(cli.usage(spec))
else:
    println(cli.command(res))            # first positional
    println(cli.value(res, "output"))    # option value
    println(str(cli.int_value(res, "count")))
    println(str(cli.is_set(res, "verbose")))
```

## Modules

| import | contents |
| --- | --- |
| `pkg:cli` | spec/option builders, argv parser, help text, structured errors |
| `pkg:cli/args` | low-level `[Str]` argv helpers |

## pkg:cli

Builder option: `flag`, `opt_value`, `opt_int`, `opt_required_value`, `opt_required_int`.

Result accessors: `is_set`/`has`, `value`, `int_value`, `command`, `command_args`, `positional`,
`positional_count`, `positionals`, `has_errors`, `error_count`, `error`, `errors_text`,
`version_text`, `usage`, `help_text`, `print_help`, `print_errors`.

Option names may be long (`--output`), short (`-o`), or plain (`output`).

Supported argv forms:

- `--name value`, `--name=value`
- `-n value`, `-n=value`, `-nvalue`
- combined short flags: `-vac2` (`v`, `a` flags, `c` takes `2`)
- `--` ends option parsing; remaining tokens become positionals
- built-in per spec: `-h`/`--help` and `--version` (bypass required-option validation)
- structured errors: unknown option, option needs a value, flag given a value,
  non-integer value, missing required option
- duplicate options: last value wins; `int_value` falls back to `0` when invalid

## pkg:cli/args

```velo
import "pkg:cli/args" as args

let av = args.argv()
println(str(args.count(av)))
println(args.first(av))
println(args.value_after(av, "--output", "out.txt"))
```

Functions: `argv`, `count`, `is_empty`, `first`, `last`, `drop`, `take`, `tail`, `rest`,
`contains`, `index_of`, `has_flag`, `value_after` (supports `--flag value` and
`--flag=value`), `join_all`.

## Repository layout

```text
src/
  cli.velo          # pkg:cli
  args.velo         # pkg:cli/args
tests/
  test_cli.velo     # unit tests (std:test)
examples/
  demo.velo         # sample CLI built with this package
velo.toml
velo.lock
```

## Testing

Run from the package root:

```powershell
velocodex run tests/test_cli.velo alpha beta
# -> all cli unit tests passed
```

## Demo

```powershell
velocodex run examples/demo.velo --help
velocodex build examples/demo.velo -o demo-cli.exe
.\demo-cli.exe Ada --token s3cr3t -c 2
```

Example output of `demo-cli.exe Ada --token s3cr3t`:

```text
Hello, Ada!
token=s3cr3t
output=out.txt
count=3
item 1
item 2
item 3
```
