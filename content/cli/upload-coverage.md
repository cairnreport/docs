---
title: cairn upload coverage
description: Convert LCOV, Cobertura, JaCoCo and Go coverage reports and upload them to Cairn Report as one coverage report.
weight: 50
nav: false
---

**First version: `cairn` 0.4.0.**

`cairn upload coverage` reads code coverage reports and uploads them to a Cairn Report server as
one coverage report. It reads four formats: LCOV, Cobertura XML, JaCoCo XML and the Go
coverprofile. To write the document without uploading it, use
[`cairn convert coverage`](/cli/convert-coverage/).

```sh
cairn upload coverage (--files <glob>)... | -  [--format lcov|cobertura|jacoco|go] [--path-prefix <p>] [common flags]
```

```sh
export CAIRN_SERVER=https://cairn.example.com
export CAIRN_TOKEN=…            # an upload token
go test -coverprofile=coverage.out ./...
cairn upload coverage --files coverage.out
```

On success, the report URL (ending in `/coverage/<id>`) is the only line on standard output.
Every Cairn Report server accepts and stores coverage uploads. The coverage page, and the
Coverage card on the page of the test run it belongs to, come with server v0.5.0; on an earlier
server the URL has no page yet.

## Inputs

The inputs work as for [`cairn upload junit`](/cli/upload-junit/#inputs): give one or more
`--files` flags, each a file or a quoted glob (`**` matches directories), or `-` to read one
report from standard input. Giving both, or neither, is a usage error (exit 2). A file matched
twice is read once, so its hits are not counted twice.

**All the files go into one report.** Hits are summed per file and line, branch and function, so
a line that any input covers counts as covered. This is how you combine the profiles of several
packages, or the reports of several test jobs, into one figure.

### Missing and unreadable files

- A pattern that matches no file prints a warning, and the other patterns are still read. That
  alone never fails the job, not even with `--strict`.
- An unreadable file (it cannot be opened, is empty, is malformed, or is not in a coverage format
  `cairn` knows) prints a `cairn: warning:` line and is skipped. The other files are still read.
- When no pattern matches a file, no matched file can be read, or standard input is empty, the
  input is **missing**: `cairn` prints a warning, sends nothing and exits 0. With `--strict` it
  exits 1.
- A valid report that holds no source file (a Go profile with only its `mode:` line, for
  example) is uploaded with 0 files and one warning.

## Formats and detection

| Format | `--format` | Written by |
|---|---|---|
| LCOV | `lcov` | Istanbul/nyc, c8, Vitest and Jest (`lcov` reporter), `lcov` and `geninfo`, coverage.py (`coverage lcov`), and others |
| Cobertura XML | `cobertura` | coverage.py (`coverage xml`), coverlet, Istanbul (`cobertura` reporter), and others |
| JaCoCo XML | `jacoco` | the JaCoCo Maven and Gradle plugins (`jacoco.xml`), also aggregate reports with module groups |
| Go coverprofile | `go` or `goprofile` | `go test -coverprofile`, in `set`, `count` or `atomic` mode |

**Without `--format`, `cairn` detects the format of each file from its content, never from its
name.** It reads the start of the file:

- a first line `mode: …` is a Go coverprofile;
- an XML document whose root element is `<coverage>` is Cobertura, and `<report>` is JaCoCo;
- a first line that is an LCOV record (`TN:`, `SF:`, `DA:`, `FN:`, `BRDA:` and the others) is LCOV.
  Comment lines that start with `#`, as `lcov --comment` writes, are skipped first.

Anything else is unreadable: `<file>: unknown coverage format (supported: lcov, cobertura, jacoco, go)`.

**`--format` sets the format for every input** and turns detection off. A file that is not in
that format is unreadable, with a message that says why, for example
`coverage.out: line 1: not a Go coverprofile (the first line must be "mode: set", "mode: count" or "mode: atomic")`.
`--format goprofile` is a synonym of `--format go`; the report's format is shown as `goprofile`
either way. Any other value is a usage error (exit 2).

**One report holds one format.** When the readable inputs are in different formats, `cairn`
stops before it contacts the server and exits 2, with or without `--strict`:

```text
cairn: error: mixed coverage formats in one upload: coverage.out (go), lcov.info (lcov); upload each format separately
```

## Figures

- **Lines** come from the per-line records of the report, not from its own totals, so LCOV
  `LF`/`LH` are ignored.
- **Branches and functions** are read from LCOV, Cobertura and JaCoCo where the report has them.
  A total the report doesn't have is left out and shows as `n/a`, not as 0 %.
- Cobertura and JaCoCo count a line's branches without naming them. When several inputs cover
  the same line, `cairn` takes the larger counts for that line instead of adding them up.
- LCOV functions are counted by name, as `lcov --summary` does, from the records of lcov 1.x,
  2.x and coverage.py. Branches that lcov 2.5 and later mark as unreachable are left out of the
  branch totals.
- Uncovered lines are stored as ranges. Lines that are not instrumented (blank lines, comments)
  never split a range.

### Go: line coverage, not statements

**`cairn` counts lines for Go, as for every other format, so its percentage differs from the one
`go tool cover` prints**, which counts statements. Every line that a profile block spans counts as
one line, and a line touched by any block with a count above 0 is covered. For example:

```text
mode: count
example.com/shop/pay.go:10.2,12.3 1 1
example.com/shop/pay.go:12.5,14.2 1 0
```

`go tool cover` reports 1 of 2 statements, 50 %. `cairn` reports lines 10 to 12 as covered and
13 to 14 as uncovered: 3 of 5 lines, 60 %.

Go profiles have no branches or functions, so those show as `n/a`. Profiles in different modes
merge. A block that ends before it starts, which `go test` writes for code with `//line`
directives (goyacc output, for example), is ignored with one warning per input file; the exit
code doesn't change.

## Paths

Cairn Report shows coverage per file of your repository, so `cairn` makes every path relative to
the **repo root**: the git top level; outside a git checkout, the CI workspace (such as
`GITHUB_WORKSPACE`) when the working directory is inside it; else the working directory.

- **LCOV and Cobertura:** a relative path is resolved against the **working directory**, where the
  tool usually ran, and an absolute path is made relative to the repo root. Cobertura filenames
  are resolved against the report's `<sources>`: the first source under which the file exists in
  your checkout wins, else the first source.
- **JaCoCo:** a report names files by package, such as `com/acme/Cart.java`. In a git checkout,
  `cairn` replaces that with the one tracked file whose path ends in it, such as
  `checkout/src/main/java/com/acme/Cart.java`. With no match, several matches, or no checkout, the
  package path is kept.
- **Go:** a profile names files by import path, such as
  `github.com/acme/checkout-api/internal/pay/pay.go`. `cairn` looks for the nearest `go.mod`,
  walking up from the working directory and stopping at the repo root (a `go.mod` above the repo
  root is never used). A path in that module loses the module path and gains the module's
  directory: with `module github.com/acme/checkout-api` in `services/api/go.mod`, the file becomes
  `services/api/internal/pay/pay.go`. **Run `cairn` from the module's directory** (or below it):
  the search only goes up, so from the repo root it doesn't find `services/api/go.mod`.
  - Files of another module keep their import path. `go.work` and `GOWORK` are not read. For a
    profile that spans several modules, set `--path-prefix`, or upload one module at a time.

**A path that cannot be made repo-relative is kept as it is.** Each kind gets one warning with the
count and the first 10 paths:

```text
cairn: warning: 2 path(s) could not be made repo-relative and are kept: github.com/acme/web/handler.go, github.com/acme/web/routes.go (set --path-prefix)
cairn: warning: 1 JaCoCo path(s) matched no or several tracked files and are kept: com/acme/Legacy.java
```

### `--path-prefix`

`--path-prefix <p>` strips `<p>` from the start of every path, with or without a trailing `/`. It
is also `CAIRN_PATH_PREFIX`, or `coverage: { path_prefix: … }` in `.cairn.yml`; the flag wins over
the variable, and the variable over the file. Use it when the report holds paths from another
machine or container:

```sh
# LCOV written in a container where the project was at /build
cairn upload coverage --files coverage/lcov.info --path-prefix /build
```

For Go, `--path-prefix` replaces the `go.mod` rule: no `go.mod` is read, and the prefix is
stripped from the import paths. For a profile of the modules `github.com/acme/api` and
`github.com/acme/web` in the folders `api/` and `web/`:

```sh
cairn upload coverage --files coverage.out --path-prefix github.com/acme/
# github.com/acme/api/internal/x.go -> api/internal/x.go
# github.com/acme/web/handler.go    -> web/handler.go
```

For JaCoCo, the prefix is stripped before the lookup among tracked files.

## Flags

| Flag | Default | Description |
|---|---|---|
| `--files <glob>` | | Coverage report file or glob. Repeatable. |
| `--format <format>` | detected | `lcov`, `cobertura`, `jacoco` or `go` (`goprofile` is a synonym). Applies to every input. |
| `--path-prefix <p>` | none | Prefix stripped from the reported paths. Also `CAIRN_PATH_PREFIX` or `coverage.path_prefix` in `.cairn.yml`. See [`--path-prefix`](#--path-prefix). |
| `--stage <stage>` | `coverage` | Always `coverage`. Any other value is a usage error (exit 2). |
| `--strict` | off | Fail the job (exit 1) when the upload fails or the input is missing. |

**The stage is always `coverage`.** `--stage` or `--meta stage=…` with another value is a usage
error. A stage set in `CAIRN_STAGE`, `CAIRN_META_STAGE`, or in `stage:` or `meta: stage` of
`.cairn.yml` is ignored, so one job-wide setting can serve both your test upload and your
coverage upload. An unknown stage in `CAIRN_META_STAGE` or `meta: stage` is still a usage error.

There is no `--framework`, `--attachments` or `--html-report`. The language is `go` for a Go
profile and `java` for JaCoCo; for LCOV and Cobertura the files in the working directory decide,
as for the [test commands](/cli/upload-junit/#framework-and-language). `--language` overrides it.

The common flags work as on every `upload` command: the server and token (`--server`, `--token`,
`--ca-file`, `--timeout`), the report's identity (`--repo`, `--service`, `--pipeline`, `--key`,
`--key-suffix`, `--branch`, `--commit`, `--build-url`), the environment under test, labels, owners
and `--meta`. Every setting can also be given as a `CAIRN_*` variable.
`cairn upload coverage --help` lists them all.

## Exit codes

| Code | When |
|---|---|
| 0 | The report was uploaded. Without `--strict`, also when the upload failed or the input is missing: `cairn` prints a warning and sends nothing. |
| 1 | With `--strict`: the upload failed, or the input is missing. |
| 2 | Usage error: both `--files` and `-`, or neither; an unknown `--format`; mixed formats; a stage other than `coverage`; an unknown flag; no repository detected and no `--repo`. With or without `--strict`. |
| 130 | Interrupted. |

`convert coverage` differs: a missing input, a pattern that matches nothing, and any unreadable
file are exit 1 there.

## Linking coverage to a test run

From server v0.5.0, Cairn Report links a coverage report to the test runs of the same CI job: the
run page shows a Coverage card for it, and the coverage page names the linked runs. A report and
a run are matched by their **idempotency key**, together with the repository and the service.
`cairn` resolves the key from the CI job, as for every upload, so the rule is:

**Upload the coverage in the same CI job as the tests, without `--key`.** Upload it even when the
tests fail, and keep `--key-suffix` the same on both uploads (matrix legs and shards).

| CI | The key comes from | Put the coverage upload in |
|---|---|---|
| GitHub Actions | the run, its attempt and the job | the same job, in a step with `if: ${{ !cancelled() }}` |
| GitLab CI | the pipeline and the job id | the test job's `after_script:`; a separate job has another job id |
| Jenkins | the build tag | the same build, for example `post { always { … } }` of the test stage |
| Azure DevOps | the build and the job | the same job, in a step with `condition: succeededOrFailed()` |
| Bitbucket Pipelines | the build and the step | the test step's `after-script:` |

Outside a CI that `cairn` detects, give both uploads the same `--key`:

```sh
go test -json -coverprofile=coverage.out ./... | cairn upload gotest - --key "$MY_BUILD_ID-unit"
cairn upload coverage --files coverage.out --key "$MY_BUILD_ID-unit"
```

GitHub Actions example:

```yaml
- run: |
    set -o pipefail
    go test -json -coverprofile=coverage.out ./... | cairn upload gotest -
- if: ${{ !cancelled() }}
  run: cairn upload coverage --files coverage.out
```

## Examples

JavaScript or TypeScript with Istanbul, Jest, Vitest or c8:

```sh
cairn upload coverage --files coverage/lcov.info
```

Python with coverage.py:

```sh
coverage xml          # writes coverage.xml (Cobertura)
cairn upload coverage --files coverage.xml
```

Maven with JaCoCo, all modules:

```sh
cairn upload coverage --files '**/target/site/jacoco/jacoco.xml'
```

Go, from the module's directory, one profile per package merged into one report:

```sh
cd services/api
cairn upload coverage --files 'cover/*.out'
```

From standard input, with the format set:

```sh
cat coverage.out | cairn upload coverage - --format go
```
