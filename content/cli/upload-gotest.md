---
title: cairn upload gotest
description: Convert go test -json output and upload it to Cairn Report as one run.
weight: 20
nav: false
---

**First version: `cairn` 0.3.0.**

`cairn upload gotest` reads the event stream that `go test -json` writes and uploads it to a Cairn
Report server as one test run. It also reads the `--jsonfile` output of gotestsum. To write the
document without uploading it, use [`cairn convert gotest`](/cli/convert-gotest/).

```sh
cairn upload gotest --file <test.json> | -  [--framework <name>] [common flags]
```

```sh
go test -json ./... > test.json
cairn upload gotest --file test.json
```

## Inputs

Give exactly one input source: `--file <test.json>`, or `-` to read the stream from standard
input. Giving both, or neither, is a usage error (exit 2).

```sh
go test -json ./... | cairn upload gotest -
```

`--file` takes one path, not a glob. A relative path resolves against the working directory.

The stream becomes tests like this:

- every test and subtest is a result. The subtest names form the title path, so
  `TestPay/card/declined` has the title path `TestPay`, `card`, `declined`;
- the package import path is the suite;
- a test that runs more than once (`-count=2`, or a rerun) becomes attempts of one test;
- a package that fails without a failing test, such as a build failure, a `TestMain` panic or
  `os.Exit(1)` after the tests passed, becomes one failed test named `<import path> [setup]`;
- when a package times out or panics, its tests that were still running fail with the panic;
- Go tests have no file, so CODEOWNERS rules do not apply; `--owner` sets their owners.

Lines that are not `go test -json` events, such as `go: downloading …` when stderr is merged
with `2>&1`, are skipped with one warning that gives the count. If the stream ends while a test
is still running, `cairn` prints a warning, marks the running tests failed and keeps the rest.

The input file is **missing** when the file cannot be read, standard input is empty, or the input
holds no `go test -json` event (plain `go test` output, for example). `cairn` then prints a
warning, sends nothing and exits 0. With `--strict` it exits 1.

## Supported Go versions

**Go 1.23 to Go 1.27.** That covers both forms of build failure:

- Go 1.24 and later write `build-output` and `build-fail` events, and the `[setup]` test holds
  the compiler errors;
- Go 1.23, and Go 1.24 and later with `GODEBUG=gotestjsonbuildtext=1`, write the build failure
  as text on stderr, outside the stream. The `[setup]` test then holds the
  `FAIL <package> [build failed]` line only.

Streams from Go 1.20 to 1.22 use the same events and are expected to work, but are not tested.

## Flags

| Flag | Default | Description |
|---|---|---|
| `--file <test.json>` | | The `go test -json` output (also gotestsum `--jsonfile`). |
| `--framework <name>` | `gotest` | The framework name sent with the run. Also `CAIRN_FRAMEWORK` or `framework:` in `.cairn.yml`. |
| `--stage <stage>` | `unit` | One of `unit`, `integration`, `contract`, `e2e` or `smoke`. Any other stage is a usage error (exit 2). |
| `--strict` | off | Fail the job (exit 1) when the upload fails or the input file is missing. |

`gotest` has no `--attachments` flag; passing it is a usage error (exit 2).

The framework is always `gotest` unless you set it, and the language of `gotest` is `go`;
`--language` overrides it.

The common flags work as on every `upload` command. They include:

- the server and token: `--server`, `--token` (prefer the `CAIRN_TOKEN` variable), `--ca-file`
  and `--timeout` (30 minutes per attempt by default);
- the run's identity: `--repo`, `--service`, `--pipeline`, `--key`, `--key-suffix`, `--branch`,
  `--commit` and `--build-url`;
- the environment under test: `--env`, `--target-url`, `--app-version` and `--region`;
- the content: `--label`, `--capture-env`, `--language`, `--owners-file`, `--owner`,
  `--path-prefix`, `--no-probe`, `--meta` and `--config`;
- the global flags `--quiet` and `--verbose`.

Every setting can also be given as a `CAIRN_*` variable (`--key-suffix` is `CAIRN_KEY_SUFFIX`).
`cairn upload gotest --help` lists them all.

## Exit codes

| Code | When |
|---|---|
| 0 | The run was uploaded. Without `--strict`, also when the upload failed or the input file is missing: `cairn` prints a warning and sends nothing. A stream that ends early is still exit 0. |
| 1 | With `--strict`: the upload failed, or the input file is missing. |
| 2 | Usage error: both `--file` and `-`, or neither; an argument other than `-`; a stage that is not a test stage; an unknown flag such as `--attachments`; no repository detected and no `--repo`. With or without `--strict`. |
| 130 | Interrupted. |

`convert gotest` differs: a missing input file is exit 1 there.

## Examples

Keep the test exit code and upload the results in the same step:

```sh
go test -json ./... > test.json; status=$?
cairn upload gotest --file test.json
exit $status
```

With gotestsum:

```sh
gotestsum --jsonfile test.json -- ./...
cairn upload gotest --file test.json
```

Integration tests behind a build tag, uploaded as their own stage:

```sh
go test -json -tags integration ./... | cairn upload gotest - --stage integration
```
