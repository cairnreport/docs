---
title: cairn convert junit
description: Convert JUnit XML reports to a cairn-report/v1 document without uploading them.
weight: 30
nav: false
---

**First version: `cairn` 0.3.0.**

`cairn convert junit` reads JUnit XML reports and writes the `cairn-report/v1` document that
[`cairn upload junit`](/cli/upload-junit/) would send, without contacting a server. Use it to
check what a report becomes, or to upload later with `cairn upload raw`.

```sh
cairn convert junit (--files <glob>)... | -  [--attachments <dir>] [--framework <name>]
                    [--out <file>|-] [--attachments-out <file.tar.gz>] [common flags]
```

```sh
cairn convert junit --files 'target/surefire-reports/*.xml' --out cairn-report.json
```

## Inputs

The inputs are the same as for `upload junit`: one or more `--files` flags, each a file or a glob
(`**` matches directories), or `-` for one report on standard input. Giving both, or neither, is a
usage error (exit 2). See [Inputs](/cli/upload-junit/#inputs) for the glob rules and the file
order.

`convert` is strict about its input where `upload` is lenient:

- a `--files` pattern that matches no file is an error, even when other patterns match;
- it **stops at the first unreadable file** (in input order) with a `cairn: error: <path>: …`
  line. A file is unreadable when it cannot be opened, is not well-formed XML, uses an
  unsupported encoding, is not JUnit, or is empty;
- empty standard input is an error.

Each of these exits 1, and no output file is written.

## Flags

| Flag | Default | Description |
|---|---|---|
| `--files <glob>` | | JUnit XML file or glob. Repeatable. |
| `--out <file>` | `cairn-report.json` | Where to write the document. `-` writes it to standard output. |
| `--attachments <dir>` | none | The folder that attachment files are read from. Nothing outside it is read. |
| `--attachments-out <file.tar.gz>` | none | Also write the attachments archive that the upload would send. |
| `--framework <name>` | guessed | The test framework. Also `CAIRN_FRAMEWORK` or `framework:` in `.cairn.yml`. |
| `--stage <stage>` | `unit` | One of `unit`, `integration`, `contract`, `e2e` or `smoke`. Any other stage is a usage error (exit 2). |

The metadata flags work as on `upload junit` (`--repo`, `--service`, `--branch`, `--commit`,
`--label`, `--language`, `--meta` and the others). `convert` has no server, token, `--timeout` or
`--strict` flags; passing one is a usage error. `cairn convert junit --help` lists them all.

The output files are written only when the conversion succeeds, so a failed run never leaves a
partial file behind. To reproduce the upload from the two files:

```sh
cairn convert junit --files 'reports/*.xml' --attachments reports \
  --out cairn-report.json --attachments-out attachments.tar.gz
cairn upload raw cairn-report.json --attachments attachments.tar.gz
```

## Exit codes

| Code | When |
|---|---|
| 0 | The document was written. |
| 1 | A missing input file (a pattern that matches nothing, or empty standard input), an unreadable file, or the output cannot be written. |
| 2 | Usage error: both `--files` and `-`, or neither; an argument other than `-`; a stage that is not a test stage; an unknown flag; no repository detected and no `--repo`. |
| 130 | Interrupted. |

`upload junit` differs: there, a missing input file is exit 0 with a warning (1 with `--strict`),
and an unreadable file is skipped with a warning.

## Framework and language

Without `--framework`, the framework is guessed from the first file as `jest`, `vitest`, `mocha`
(also Cypress through mocha-junit-reporter), `pytest`, `gtest`, `ctest`, `catch2`, `dotnet`,
`junit` (Surefire, Failsafe, Gradle and Ant) or `other`. The language follows from it: `junit` is
`java`, `dotnet` is `csharp`, `gtest`, `ctest` and `catch2` are `cpp`, and `pytest` is `python`.
For the others, the files in the working directory decide. See
[Framework and language](/cli/upload-junit/#framework-and-language) for the markers.

## Attachments

The attachment rules are the same as for `upload junit`:

- `cairn` reads `[[ATTACHMENT|<path>]]` markers in a test case's `system-out` and `system-err`,
  and test case properties named `attachment`;
- only files inside the `--attachments` folder are read; a relative path resolves against the
  working directory;
- a file whose direct parent folder is `visual` is named `visual:<file name without extension>`.

See [Attachments](/cli/upload-junit/#attachments) for the details. `--attachments-out` writes the
files that were read into a `.tar.gz` archive, named by their path inside the `--attachments`
folder.
