---
title: cairn convert gotest
description: Convert go test -json output to a cairn-report/v1 document without uploading it.
weight: 40
nav: false
---

**First version: `cairn` 0.3.0.**

`cairn convert gotest` reads a `go test -json` stream and writes the `cairn-report/v1` document
that [`cairn upload gotest`](/cli/upload-gotest/) would send, without contacting a server. Use it
to check what a stream becomes, or to upload later with `cairn upload raw`.

```sh
cairn convert gotest --file <test.json> | -  [--framework <name>] [--out <file>|-] [common flags]
```

```sh
go test -json ./... | cairn convert gotest - --out -
```

## Inputs

Give exactly one input source: `--file <test.json>` (also gotestsum `--jsonfile` output), or `-`
to read the stream from standard input. Giving both, or neither, is a usage error (exit 2).

The input file is **missing** when the file cannot be read, standard input is empty, or the input
holds no `go test -json` event. `convert` then exits 1 and writes nothing.

The stream becomes tests as on `upload gotest`: subtests form the title path, the import path is
the suite, repeated runs are attempts, and a package that fails without a failing test becomes
`<import path> [setup]`. Non-event lines are skipped with a warning, and a stream that ends early
gives a warning and exit 0. See [Inputs](/cli/upload-gotest/#inputs) for the details.

## Supported Go versions

**Go 1.23 to Go 1.27**, both build-failure forms: the `build-output` and `build-fail` events of
Go 1.24 and later, and the text form of Go 1.23 (or `GODEBUG=gotestjsonbuildtext=1`). Streams from
Go 1.20 to 1.22 are expected to work but are not tested. See
[Supported Go versions](/cli/upload-gotest/#supported-go-versions).

## Flags

| Flag | Default | Description |
|---|---|---|
| `--file <test.json>` | | The `go test -json` output (also gotestsum `--jsonfile`). |
| `--out <file>` | `cairn-report.json` | Where to write the document. `-` writes it to standard output. |
| `--framework <name>` | `gotest` | The framework name in the document. Also `CAIRN_FRAMEWORK` or `framework:` in `.cairn.yml`. |
| `--stage <stage>` | `unit` | One of `unit`, `integration`, `contract`, `e2e` or `smoke`. Any other stage is a usage error (exit 2). |

The framework is `gotest` and the language `go`, unless you set `--framework` or `--language`.
`gotest` has no attachments, so there is no `--attachments` or `--attachments-out` flag.

The metadata flags work as on `upload gotest` (`--repo`, `--service`, `--branch`, `--commit`,
`--label`, `--owner`, `--meta` and the others). `convert` has no server, token, `--timeout` or
`--strict` flags; passing one is a usage error. `cairn convert gotest --help` lists them all.

The output file is written only when the conversion succeeds, so a failed run never leaves a
partial file behind.

## Exit codes

| Code | When |
|---|---|
| 0 | The document was written, also when the stream ended early. |
| 1 | A missing input file (unreadable file, empty standard input, no `go test -json` event), or the output cannot be written. |
| 2 | Usage error: both `--file` and `-`, or neither; an argument other than `-`; a stage that is not a test stage; an unknown flag such as `--attachments`; no repository detected and no `--repo`. |
| 130 | Interrupted. |

`upload gotest` differs: there, a missing input file is exit 0 with a warning (1 with
`--strict`).
