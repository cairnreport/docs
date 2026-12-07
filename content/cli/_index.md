---
title: The cairn command-line tool
linkTitle: cairn
description: The cairn command-line tool converts the result files your CI produces and uploads them to Cairn Report.
weight: 30
---

`cairn` is the command-line tool that converts the result files your CI produces and uploads them
to a Cairn Report server. Each format has two commands:

- `cairn upload <format>` converts the files and uploads the run in one step. A failed upload
  prints a warning and does not fail your job unless you pass `--strict`.
- `cairn convert <format>` only converts. It writes a `cairn-report/v1` document that you can
  inspect, or upload later with `cairn upload raw`.

## Platforms

Cairn reporters run on Linux and macOS. On Windows, run them in a Linux container: Docker
(`docker run --rm -v "${PWD}:/work" -w /work ghcr.io/cairnreport/cairn upload junit --files 'reports/*.xml'`)
or a Linux distribution under WSL 2. Native Windows support is planned.

## Test results

| Format | Upload | Convert | First version |
|---|---|---|---|
| JUnit XML (any language) | [`cairn upload junit`](/cli/upload-junit/) | [`cairn convert junit`](/cli/convert-junit/) | 0.3.0 |
| `go test -json` | [`cairn upload gotest`](/cli/upload-gotest/) | [`cairn convert gotest`](/cli/convert-gotest/) | 0.3.0 |

## Coverage

| Format | Upload | Convert | First version |
|---|---|---|---|
| LCOV, Cobertura XML, JaCoCo XML, Go coverprofile | [`cairn upload coverage`](/cli/upload-coverage/) | [`cairn convert coverage`](/cli/convert-coverage/) | 0.4.0 |

## Exit codes

The same rules apply to every command:

| Code | Meaning |
|---|---|
| 0 | Success. For `upload`, also a failed upload or a missing input file without `--strict`: `cairn` prints a warning and your job goes on. |
| 1 | `upload --strict` could not upload, or found no input file. `convert` could not read its input or write its output. |
| 2 | Usage error: an unknown flag, a wrong flag value, or a missing or extra input. `--strict` makes no difference. |
| 130 | Interrupted (Ctrl-C or SIGINT). |

On `upload`, the run URL is the only line on standard output. Messages, warnings and errors go
to standard error.
