# CLI Cheat Sheets

Two references in one file: **CLI as an interface** (universal concepts) and **urfave/cli v3** (Go framework).

---

## Table of Contents

- [Part 1 — CLI as an Interface](#part-1--cli-as-an-interface)
  - [What the Shell Gives You](#what-the-shell-gives-you)
  - [The Grammar](#the-grammar)
  - [Flags (Options)](#flags-options)
  - [Standard Streams](#standard-streams)
  - [Exit Codes](#exit-codes)
  - [Environment Variables](#environment-variables)
  - [Configuration Priority](#configuration-priority)
  - [Help Text Anatomy](#help-text-anatomy)
  - [Patterns in the Wild](#patterns-in-the-wild)
- [Part 2 — urfave/cli v3](#part-2--urfavecli-v3)
  - [Minimal App](#minimal-app)
  - [Command Struct (Key Fields)](#command-struct-key-fields)
  - [Subcommands](#subcommands)
  - [Flags](#flags)
  - [Flag Types](#flag-types)
  - [Typed Arguments](#typed-arguments)
  - [Value Sources (Priority Cascade)](#value-sources-priority-cascade)
  - [Command Lifecycle](#command-lifecycle)
  - [Advanced Features](#advanced-features)
  - [Full Pattern — Real App Skeleton](#full-pattern--real-app-skeleton)

---

# Part 1 — CLI as an Interface

Universal concepts. Language-agnostic. The rules every command-line program follows.

---

## What the Shell Gives You

The shell splits your input string into an array of strings (`os.Args` in Go). That is **all** a program receives. Everything else — commands, flags, arguments — is convention, not something the OS enforces.

```
$ git push --force origin main
```

```
os.Args = ["git", "push", "--force", "origin", "main"]
             ↑       ↑        ↑         ↑        ↑
           prog   subcmd     flag       arg      arg
```

A CLI framework's entire job: parse this `[]string` into structured data your code can act on.

---

## The Grammar

```
program [command [subcommand]] [flags] [arguments]
```

| Part          | What it is                                     | Example             |
| :------------ | :--------------------------------------------- | :------------------ |
| **Program**   | The binary name. `os.Args[0]`                  | `git`               |
| **Command**   | A verb/action. Can nest (subcommands).         | `push`, `remote add`|
| **Flags**     | Named options. `--name value` or `-n value`    | `--force`, `-m "msg"` |
| **Arguments** | Positional values. Order matters.              | `origin`, `main`    |

> [!NOTE]
> This is the POSIX/GNU convention. Not enforced by the OS — enforced by your parser.

---

## Flags (Options)

| Syntax             | Meaning                              |
| :----------------- | :----------------------------------- |
| `--name value`     | Long form                            |
| `--name=value`     | Long with `=`                        |
| `-n value`         | Short form (single char)             |
| `-abc`             | Compound booleans: `-a -b -c`        |
| `--verbose`        | Boolean flag (presence = true)       |
| `-vvv`             | Count flag (verbosity level 3)       |
| `--`               | Stop parsing — rest are arguments    |

---

## Standard Streams

| Stream   | fd | Purpose                              | Piping rule                          |
| :------- | :- | :----------------------------------- | :----------------------------------- |
| `stdin`  | 0  | Piped input                          | `cat file \| myapp`                  |
| `stdout` | 1  | Program output                       | Data goes here. Pipeable.            |
| `stderr` | 2  | Errors, logs, diagnostics            | Human messages go here.              |

> [!IMPORTANT]
> Data goes to stdout, human messages go to stderr. This lets piping work:
> `myapp list | grep foo` — grep only sees data, not your log noise.

---

## Exit Codes

| Code    | Meaning                |
| :------ | :--------------------- |
| `0`     | Success                |
| `1`     | General error          |
| `2`     | Misuse of command      |
| `126+`  | Reserved by shell      |

Check with `echo $?` after any command.

---

## Environment Variables

```sh
$ APP_PORT=9090 myapp serve
```

Convention: `APPNAME_FLAGNAME`, uppercase, underscores. Good for secrets and 12-factor apps.

> [!WARNING]
> Never put secrets in flags — they are visible in `ps aux`. Use env vars or files for passwords, tokens, keys.

---

## Configuration Priority

```mermaid
flowchart LR
    A["Flags\n(highest)"] --> B["Env Vars\n$APP_PORT"]
    B --> C["Config File\n.toml .yaml .json"]
    C --> D["Default\n(hardcoded)"]
```

Flags override env vars, env vars override config files, config files override defaults. This is the standard layering almost every serious CLI tool follows.

---

## Help Text Anatomy

```
NAME:
   greet - fight the loneliness!

USAGE:
   greet [global options] command [args...]

COMMANDS:
   hello      Say hello
   help, h    Shows help

GLOBAL OPTIONS:
   --lang, -l    language (default: "english")
   --help, -h    show help
```

Every well-built CLI generates this automatically. You declare, the framework renders.

---

## Patterns in the Wild

```sh
$ git commit -m "msg" --amend
$ docker run -it --rm -p 8080:80 nginx
$ go build -o myapp ./cmd/server
$ kubectl get pods -n prod -o json
```

Same grammar everywhere: `program command [flags] [arguments]`.

---

# Part 2 — urfave/cli v3

Declarative CLI framework for Go. `github.com/urfave/cli/v3`

---

## Minimal App

```go
package main

import (
	"context"
	"fmt"
	"log"
	"os"

	"github.com/urfave/cli/v3"
)

func main() {
	cmd := &cli.Command{
		Name:  "greet",
		Usage: "fight the loneliness!",
		Action: func(ctx context.Context, cmd *cli.Command) error {
			fmt.Println("Hello friend!")
			return nil
		},
	}

	if err := cmd.Run(context.Background(), os.Args); err != nil {
		log.Fatal(err)
	}
}
```

> [!TIP]
> Everything is a `*cli.Command`. The root command IS the app. No separate `App` type in v3.

---

## Command Struct (Key Fields)

| Field               | Type / Signature                         | Purpose                             |
| :------------------ | :--------------------------------------- | :---------------------------------- |
| `Name`              | `string`                                 | Command name                        |
| `Aliases`           | `[]string`                               | Short names (`"a"` for `"add"`)     |
| `Usage`             | `string`                                 | One-line description                |
| `Description`       | `string`                                 | Long help text                      |
| `Flags`             | `[]cli.Flag`                             | Named options                       |
| `Arguments`         | `[]cli.Argument`                         | Positional typed args               |
| `Commands`          | `[]*cli.Command`                         | Subcommands (nest to any depth)     |
| `Action`            | `func(ctx, cmd) error`                   | What to run                         |
| `Before`            | `func(ctx, cmd) (ctx, error)`            | Pre-action hook                     |
| `After`             | `func(ctx, cmd) error`                   | Post-action hook                    |
| `Category`          | `string`                                 | Groups commands in help output      |
| `Version`           | `string`                                 | Enables `--version`                 |
| `MutuallyExclusiveFlags` | `[]cli.MutuallyExclusiveFlags`      | Flag groups where only one applies  |

---

## Subcommands

```go
cmd := &cli.Command{
	Commands: []*cli.Command{
		{
			Name:    "add",
			Aliases: []string{"a"},
			Usage:   "add a task to the list",
			Action:  addAction,
		},
		{
			Name:  "template",
			Usage: "options for task templates",
			// Nested subcommands:
			Commands: []*cli.Command{
				{Name: "add", Usage: "add a new template", Action: templateAddAction},
				{Name: "remove", Usage: "remove a template", Action: templateRemoveAction},
			},
		},
	},
}
```

Nest `Commands` inside `Commands`. Unlimited depth. Use `Category` to group them in help output.

---

## Flags

```go
Flags: []cli.Flag{
	&cli.StringFlag{
		Name:        "lang",
		Aliases:     []string{"l"},
		Value:       "english",           // default
		Usage:       "language for the greeting",
		Required:    true,
		Sources:     cli.EnvVars("APP_LANG"),
		Destination: &langVar,            // auto-store into variable
		Validator: func(s string) error { // validate before action runs
			if s != "english" && s != "spanish" {
				return fmt.Errorf("unsupported language: %s", s)
			}
			return nil
		},
		Action: func(ctx context.Context, cmd *cli.Command, v string) error {
			// post-parse hook per flag
			return nil
		},
	},
},
```

**Reading flag values:**

```go
cmd.String("lang")        // StringFlag
cmd.Int("port")           // IntFlag
cmd.Bool("verbose")       // BoolFlag
cmd.Float("rate")         // FloatFlag
cmd.Duration("timeout")   // DurationFlag
cmd.Timestamp("meeting")  // TimestampFlag
cmd.StringSlice("tags")   // StringSliceFlag
```

---

## Flag Types

<details>
<summary>Single-value flags</summary>

| Flag                | Read with             |
| :------------------ | :-------------------- |
| `StringFlag`        | `cmd.String(name)`    |
| `IntFlag`           | `cmd.Int(name)`       |
| `Int8Flag`          | `cmd.Int(name)`       |
| `Int16Flag`         | `cmd.Int(name)`       |
| `Int32Flag`         | `cmd.Int(name)`       |
| `Int64Flag`         | `cmd.Int(name)`       |
| `UintFlag`          | `cmd.Uint(name)`      |
| `Uint8Flag`         | `cmd.Uint(name)`      |
| `Uint16Flag`        | `cmd.Uint(name)`      |
| `Uint32Flag`        | `cmd.Uint(name)`      |
| `Uint64Flag`        | `cmd.Uint(name)`      |
| `FloatFlag`         | `cmd.Float(name)`     |
| `Float32Flag`       | `cmd.Float(name)`     |
| `Float64Flag`       | `cmd.Float(name)`     |
| `BoolFlag`          | `cmd.Bool(name)`      |
| `DurationFlag`      | `cmd.Duration(name)`  |
| `TimestampFlag`     | `cmd.Timestamp(name)` |

</details>

<details>
<summary>Slice flags (multi-value)</summary>

Invoked multiple times: `--tag a --tag b`

| Flag                | Read with                  |
| :------------------ | :------------------------- |
| `StringSliceFlag`   | `cmd.StringSlice(name)`    |
| `IntSliceFlag`      | `cmd.IntSlice(name)`       |
| `Int64SliceFlag`    | `cmd.IntSlice(name)`       |
| `UintSliceFlag`     | `cmd.UintSlice(name)`      |
| `Uint64SliceFlag`   | `cmd.UintSlice(name)`      |
| `FloatSliceFlag`    | `cmd.FloatSlice(name)`     |

</details>

<details>
<summary>BoolFlag count mode</summary>

Supports `-vvv` style counting (requires `UseShortOptionHandling: true`):

```go
var count int
&cli.BoolFlag{
	Name:    "verbose",
	Aliases: []string{"v"},
	Config: cli.BoolConfig{
		Count: &count,
	},
},
// After: -vvv → count == 3
```

</details>

---

## Typed Arguments

```go
Arguments: []cli.Argument{
	&cli.StringArg{Name: "file"},
	&cli.IntArg{
		Name:        "count",
		Destination: &myInt,
	},
	&cli.StringArgs{   // variadic — put last
		Name: "rest",
		Min:  0,
		Max:  -1,       // glob: accept any number
	},
},
```

**Reading argument values:**

```go
cmd.StringArg("file")    // single value
cmd.IntArg("count")      // single value
cmd.StringArgs("rest")   // []string
```

**Raw access (untyped):**

```go
cmd.Args().Get(0)   // first positional arg as string
cmd.Args().Len()    // count
cmd.Args().Tail()   // everything after first
cmd.Args().First()  // same as Get(0)
```

<details>
<summary>All typed argument types</summary>

Single: `StringArg`, `IntArg`, `Int8Arg`, `Int16Arg`, `Int32Arg`, `Int64Arg`, `UintArg`, `Uint8Arg`, `Uint16Arg`, `Uint32Arg`, `Uint64Arg`, `FloatArg`, `TimestampArg`

Variadic: `StringArgs`, `IntArgs`, `Int8Args`, `Int16Args`, `Int32Args`, `Int64Args`, `UintArgs`, `Uint8Args`, `Uint16Args`, `Uint32Args`, `Uint64Args`, `FloatArgs`, `TimestampArgs`

> [!NOTE]
> Variadic args (`{Type}Args`) require `Max` to be non-zero. Set `Max: -1` to accept unlimited. Always place the variadic argument last in the slice.

</details>

---

## Value Sources (Priority Cascade)

```go
&cli.StringFlag{
	Name:  "password",
	Sources: cli.NewValueSourceChain(
		cli.EnvVars("APP_PASS", "LEGACY_PASS"),  // first env var that resolves wins
		cli.Files("/run/secrets/db_pw"),           // fallback: read from file
	),
},
```

| Source                    | What it does                                        |
| :------------------------ | :-------------------------------------------------- |
| `cli.EnvVars(...)`        | Read from environment. First match wins.            |
| `cli.Files(...)`          | Read default value from a file on disk.             |
| `altsrc` (separate repo)  | YAML, JSON, TOML via `urfave/cli-altsrc/v3`        |

---

## Command Lifecycle

```mermaid
flowchart TD
    A["cmd.Run(ctx, os.Args)"] --> B["Parse flags, args, subcommands"]
    B --> C["Before(ctx, cmd) → (ctx, error)"]
    C --> D["Action(ctx, cmd) → error"]
    D --> E["After(ctx, cmd) → error"]
```

`Before` and `After` run for the matched command and all its ancestors. `Before` can return a new context that flows into `Action`.

---

## Advanced Features

| Feature                    | How to enable                                            |
| :------------------------- | :------------------------------------------------------- |
| Short option handling      | `UseShortOptionHandling: true` → allows `-abc`           |
| Mutual exclusion           | `MutuallyExclusiveFlags` on Command                      |
| Required flags             | `Required: true` on any flag                             |
| Shell completion           | `EnableShellCompletion: true` on root Command            |
| Suggestions                | `Suggest: true` on Command                               |
| Custom exit codes          | `return cli.Exit("message", 86)` from Action             |
| Placeholder in help        | Backtick in Usage: `` Load config from `FILE` ``         |
| Custom default display     | `DefaultText: "random"` on flag                          |
| Flag validation            | `Validator: func(v T) error` on flag                     |
| Flag post-parse action     | `Action: func(ctx, cmd, v) error` on flag                |
| Custom help template       | Reassign `cli.RootCommandHelpTemplate`                   |
| Custom version flag        | Reassign `cli.VersionFlag`                               |
| Command not found handler  | `CommandNotFound: func(ctx, cmd, name)` on root          |

---

## Full Pattern — Real App Skeleton

```go
package main

import (
	"context"
	"fmt"
	"log"
	"os"

	"github.com/urfave/cli/v3"
)

func main() {
	cmd := &cli.Command{
		Name:    "graphy",
		Version: "0.1.0",
		Usage:   "graph visualizer and algorithm runner",
		Flags: []cli.Flag{
			&cli.BoolFlag{Name: "verbose", Aliases: []string{"v"}},
		},
		Commands: []*cli.Command{
			{
				Name:  "build",
				Usage: "open the graph builder",
				Action: func(ctx context.Context, cmd *cli.Command) error {
					// launch build screen...
					return nil
				},
			},
			{
				Name:  "sim",
				Usage: "open visualizer with a saved graph",
				Arguments: []cli.Argument{
					&cli.StringArg{Name: "file"},
				},
				Action: func(ctx context.Context, cmd *cli.Command) error {
					path := cmd.StringArg("file")
					fmt.Println("Loading graph from:", path)
					// load .gob, launch sim screen...
					return nil
				},
			},
		},
	}

	if err := cmd.Run(context.Background(), os.Args); err != nil {
		log.Fatal(err)
	}
}
```

```sh
$ graphy build                    # opens builder
$ graphy sim graph_abc.gob        # opens sim with file
$ graphy --version                # prints "graphy version 0.1.0"
$ graphy --help                   # auto-generated help
$ graphy sim --help               # help for sim subcommand
```