---
title: cairn convert coverage
description: Convert LCOV, Cobertura, JaCoCo and Go coverage reports to a cairn-report/v1 document without uploading them.
weight: 60
nav: false
---

**First version: `cairn` 0.4.0.**

`cairn convert coverage` reads code coverage reports and writes the `cairn-report/v1` document
that [`cairn upload coverage`](/cli/upload-coverage/) would send, without contacting a server. Use
it to check the figures and the paths a report becomes, or to upload later with `cairn upload raw`.

```sh
cairn convert coverage (--files <glob>)... | -  [--format lcov|cobertura|jacoco|go] [--path-prefix <p>]
                       [--out <file>|-] [common flags]
```

```sh
cairn convert coverage --files coverage.out --out cairn-report.json
```

## Inputs

The inputs are the same as for `upload coverage`: one or more `--files` flags, each a file or a
glob (`**` matches directories), or `-` for one report on standard input. Giving both, or
neither, is a usage error (exit 2). All the files go into one report, with their hits summed. See
[Inputs](/cli/upload-coverage/#inputs).

`convert` is strict about its input where `upload` is lenient:

- a `--files` pattern that matches no file is an error, even when other patterns match;
- it **stops at the first unreadable file** (in input order) with a `cairn: error: <path>: …`
  line. A file is unreadable when it cannot be opened, is empty, is malformed, or is not in a
  coverage format `cairn` knows (or not in the `--format` you set);
- empty standard input is an error.

Each of these exits 1, and no output file is written.

## Formats, figures and paths

These work as for `upload coverage`:

- the format is detected from each file's content (`mode:` for Go, the `<coverage>` and
  `<report>` XML roots for Cobertura and JaCoCo, LCOV records), or set for every input with
  `--format lcov|cobertura|jacoco|go`; `goprofile` is a synonym of `go`. Mixed formats are a usage
  error (exit 2). See [Formats and detection](/cli/upload-coverage/#formats-and-detection);
- **Go percentages are line-based**, so they differ from `go tool cover`, which counts
  statements. See [Go: line coverage, not statements](/cli/upload-coverage/#go-line-coverage-not-statements);
- paths are made relative to the repo root: LCOV and Cobertura paths against the working
  directory and Cobertura `<sources>`, JaCoCo package paths by a lookup among the tracked files,
  Go import paths by the nearest `go.mod` up from the working directory. `--path-prefix` strips a
  prefix, and for Go replaces the `go.mod` rule. See [Paths](/cli/upload-coverage/#paths).

The warnings are the same too, such as the one for paths that are kept as they are. Run
`convert coverage` with `--out -` and read the `path` of each file to check your path settings
before you upload.

## Flags

| Flag | Default | Description |
|---|---|---|
| `--files <glob>` | | Coverage report file or glob. Repeatable. |
| `--out <file>` | `cairn-report.json` | Where to write the document. `-` writes it to standard output. |
| `--format <format>` | detected | `lcov`, `cobertura`, `jacoco` or `go` (`goprofile` is a synonym). Applies to every input. |
| `--path-prefix <p>` | none | Prefix stripped from the reported paths. Also `CAIRN_PATH_PREFIX` or `coverage.path_prefix` in `.cairn.yml`. |
| `--stage <stage>` | `coverage` | Always `coverage`. Any other value is a usage error (exit 2). |

The metadata flags work as on `upload coverage` (`--repo`, `--service`, `--key`, `--branch`,
`--commit`, `--label`, `--language`, `--meta` and the others). `convert` has no server, token,
`--timeout` or `--strict` flags; passing one is a usage error. `cairn convert coverage --help`
lists them all.

The output file is written only when the conversion succeeds, so a failed run never leaves a
partial file behind. To reproduce the upload:

```sh
cairn convert coverage --files coverage.out --out cairn-report.json
cairn upload raw cairn-report.json
```

## Exit codes

| Code | When |
|---|---|
| 0 | The document was written. |
| 1 | A missing input (a pattern that matches nothing, or empty standard input), an unreadable file, or the output cannot be written. |
| 2 | Usage error: both `--files` and `-`, or neither; an unknown `--format`; mixed formats; a stage other than `coverage`; an unknown flag; no repository detected and no `--repo`. |
| 130 | Interrupted. |

`upload coverage` differs: there, a missing input is exit 0 with a warning (1 with `--strict`),
and an unreadable file is skipped with a warning.
