# cli.gsa (`geisha-lang/cli.gsa`)

Pure-Geisha declarative command-line argument parser with zero external C dependencies. Portable across `native` (Linux / macOS / Windows), `wasm32`, and `js`.

## Features

- **Declarative `App` / `Command` / `Subcommand` builder** with arbitrary subcommand nesting.
- **Flags & short-flag clusters**: `--verbose`, `-v`, `-abc`, repeated counting (`-vvv`), and POSIX-style cluster-ending options (`-ap8080`, `-ap 8080`).
- **Typed options & defaults**: `--opt val`, `--opt=val`, `-o val`, `-o=val`, `-oval` with `String`, `Int`, `Float`, and `Bool` (`true`/`false`/`1`/`0`/`yes`/`no`/`on`/`off`) parsing, defaults, required checks, and repeatable multi-value options.
- **Positional arguments & `--` terminator**: required, optional, default-valued, typed, and variadic (`<FILES>...`) positionals; `--` treats all subsequent tokens as positional arguments.
- **Auto-generated `--help` / `-h` & `--version` / `-V`**: aligned columns, usage line, defaults, and per-subcommand help (`myapp build --help`).
- **Friendly diagnostics**: structured `CliError` + `formatError` with Levenshtein fuzzy spelling suggestions for unknown flags and subcommands.

## Installation

Add `cli.gsa` to your `geisha.toml`:

```toml
[deps]
cli = { git = "github.com/geisha-lang/cli.gsa", version = "0.1.0" }
```

## Quick Start

```geisha
use cli.{
    app, command, withVersion, withAbout, withFlag, withOpt, withArg, withSubcommand,
    flag, flagShort, flagHelp,
    intOpt, optShort, optDefault, optHelp,
    arg, argRequired, argHelp,
    runOrExit, getFlag, getInt, getString, subcommandName, subcommandMatches
}
use std.option.{Some, None}
use std.str.{intToStr}

def main(): Void = {
    let buildCmd = withArg(
        withOpt(
            withAbout(command("build"), "Build the project"),
            optHelp(optDefault(optShort(intOpt("jobs"), "j"), "4"), "Parallel jobs")
        ),
        argHelp(argRequired(arg("target")), "Target to build")
    );

    let cli = withSubcommand(
        withFlag(
            withAbout(withVersion(app("mytool"), "0.1.0"), "Example CLI tool"),
            flagHelp(flagShort(flag("verbose"), "v"), "Enable verbose output")
        ),
        buildCmd
    );

    let m = runOrExit(cli);
    if (getFlag(m, "verbose")) printLn("verbose mode enabled") else ();
    match subcommandName(m) {
        Some("build") -> match subcommandMatches(m) {
            Some(bm) -> {
                let target = match getString(bm, "target") { Some(s) -> s, None -> "" };
                let jobs = match getInt(bm, "jobs") { Some(n) -> intToStr(n), None -> "4" };
                printLn("building " + target + " with " + jobs + " jobs")
            },
            None -> (),
        },
        _ -> printLn("no subcommand selected"),
    }
}
```

## API Overview

- **Commands**: `app`, `command`, `withVersion`, `withAbout`, `withUsage`, `withSubcommandRequired`, `withFlag`, `withOpt`, `withArg`, `withSubcommand`
- **Flags**: `flag`, `flagShort`, `flagHelp`
- **Options**: `opt`, `stringOpt`, `intOpt`, `floatOpt`, `boolOpt`, `optKind`, `optShort`, `optValueName`, `optDefault`, `optRequired`, `optMultiple`, `optHelp`
- **Positionals**: `arg`, `argKind`, `argRequired`, `argDefault`, `argMultiple`, `argHelp`
- **Parsing & Rendering**: `parse`, `parseEnv`, `runOrExit`, `renderHelp`, `renderVersion`, `formatError`
- **Accessors**: `matchCommand`, `getFlag`, `getFlagCount`, `getRaw`, `getRawAll`, `getString`, `getInt`, `getFloat`, `getBool`, `getStrings`, `getInts`, `getFloats`, `getBools`, `getSubcommand`, `subcommandName`, `subcommandMatches`

Run `geisha doc cli` for complete signatures and doc comments.

## Testing

```sh
geisha check
geisha test
geisha test --doc
```
