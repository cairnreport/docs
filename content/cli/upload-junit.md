---
title: cairn upload junit
description: Convert JUnit XML reports from any language and upload them to Cairn Report as one run.
weight: 10
nav: false
---

**First version: `cairn` 0.3.0.**

`cairn upload junit` reads JUnit XML reports and uploads them to a Cairn Report server as one test
run. Almost every test tool can write JUnit XML: Maven Surefire and Failsafe, Gradle, Ant, Jest,
Vitest, Mocha, Cypress, pytest, .NET, GoogleTest, CTest, Catch2 and many more. To write the
document without uploading it, use [`cairn convert junit`](/cli/convert-junit/).

```sh
cairn upload junit (--files <glob>)... | -  [--attachments <dir>] [--framework <name>] [common flags]
```

```sh
export CAIRN_SERVER=https://cairn.example.com
export CAIRN_TOKEN=…            # an upload token
cairn upload junit --files 'target/surefire-reports/*.xml' --attachments target
```

## Inputs

Give exactly one input source: one or more `--files` flags, or `-` to read one report from
standard input. Giving both, or neither, is a usage error (exit 2).

- **`--files <glob>`** takes a file path or a glob. Repeat the flag for more patterns; all the
  files go into **one run**. Quote the pattern so that `cairn` expands it, not your shell:
  - `*`, `?` and `[…]` match within one path segment;
  - `**` as a whole segment matches zero or more directories: `--files 'build/**/TEST-*.xml'`;
  - a pattern without a wildcard is a plain path;
  - relative patterns resolve against the working directory;
  - commas are not separators, so `--files 'a.xml,b.xml'` is one path; use two flags;
  - directory symlinks are not followed, and only regular files match.
- **Order:** the files are read in the order of the `--files` flags, and the matches of one
  pattern sorted by path. A file matched twice is read once, at its first position.
- **`-`** reads exactly one XML document from standard input. Messages name it `<stdin>`.

`cairn` reads `testsuites` and single `testsuite` roots, nested suites, `failure`, `error` and
`skipped`, `system-out` and `system-err`, properties, and `file` and `line`. A test case that
appears more than once, and Surefire's `flakyFailure`, `flakyError`, `rerunFailure` and
`rerunError`, become attempts of one test.

### Missing and unreadable files

- A pattern that matches no file prints a warning, and the other patterns are still read.
- An unreadable file (it cannot be opened, is not well-formed XML, uses an unsupported encoding,
  is not JUnit, or is empty) prints a `cairn: warning: <path>: …; the file is skipped` line, and
  the other files are still read. Nothing from a skipped file is kept.
- When no pattern matches a file, no matched file can be read, or standard input is empty or
  cannot be read as JUnit XML, the input file is **missing**: `cairn` prints a warning, sends nothing and exits 0. With
  `--strict` it exits 1.

## Flags

| Flag | Default | Description |
|---|---|---|
| `--files <glob>` | | JUnit XML file or glob. Repeatable. |
| `--attachments <dir>` | none | The folder that attachment files are read from. Nothing outside it is read. See [Attachments](#attachments). |
| `--framework <name>` | guessed | The test framework, for example `junit` or `pytest`. Also `CAIRN_FRAMEWORK` or `framework:` in `.cairn.yml`. See [Framework and language](#framework-and-language). |
| `--stage <stage>` | `unit` | One of `unit`, `integration`, `contract`, `e2e` or `smoke`. Any other stage is a usage error (exit 2). |
| `--strict` | off | Fail the job (exit 1) when the upload fails or the input file is missing. |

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
`cairn upload junit --help` lists them all.

## Exit codes

| Code | When |
|---|---|
| 0 | The run was uploaded. Without `--strict`, also when the upload failed or the input file is missing: `cairn` prints a warning and sends nothing. |
| 1 | With `--strict`: the upload failed, or the input file is missing. |
| 2 | Usage error: both `--files` and `-`, or neither; an argument other than `-`; a stage that is not a test stage; an unknown flag; no repository detected and no `--repo`. With or without `--strict`. |
| 130 | Interrupted. |

`convert junit` differs: a missing input file, and any unreadable file, is exit 1 there.

## Framework and language

`--framework`, `CAIRN_FRAMEWORK` or `framework:` in `.cairn.yml` sets the framework. The value is
free text and is sent as you give it. Without it, `cairn` guesses the framework from the **first
readable file** and takes the first match:

| Framework | Recognised by |
|---|---|
| `jest` | `<testsuites name="jest tests">` (jest-junit) |
| `vitest` | `<testsuites name="vitest tests">` |
| `mocha` | `<testsuites name="Mocha Tests">` (mocha-junit-reporter, also for Cypress) |
| `pytest` | `<testsuites name="pytest tests">` or `<testsuite name="pytest">` |
| `gtest` | `<testsuites name="AllTests">`, or a test case `result` of `completed`, `skipped` or `suppressed` (GoogleTest) |
| `ctest` | a single `testsuite` root with a `disabled` attribute and test case `status` values such as `run` or `notrun` |
| `catch2` | `hostname="tbd"`, a `random-seed` suite property, or a `classname` ending in `.global` |
| `dotnet` | a suite name or package ending in `.dll` (JunitXml.TestLogger) |
| `junit` | Surefire and Failsafe (their schema location, or rerun elements), and Gradle and Ant (`hostname` and `timestamp` on the suite, dotted class names) |
| `other` | anything else |

A mocha-junit-reporter file whose `testsuitesTitle` you changed is `other`; set `--framework mocha`.

The language follows from the framework:

| Framework | Language |
|---|---|
| `junit` | `java` |
| `dotnet` | `csharp` |
| `gtest`, `ctest`, `catch2` | `cpp` |
| `pytest` | `python` |

For `jest`, `vitest`, `mocha`, `other` and a framework that is not in this table, the files in the
working directory decide: `tsconfig.json` and `package.json` give `typescript`, `package.json`
alone `javascript`, `pom.xml` or `build.gradle` `java`, and so on. `--language` overrides both.

## Attachments

`cairn` uploads the files that a test case references, in two forms:

- an `[[ATTACHMENT|<path>]]` marker in the test case's `system-out` or `system-err` (the Jenkins
  JUnit-attachments convention, which mocha-junit-reporter writes);
- a test case property named `attachment`, with the path as its `value` or its text.

```xml
<testcase classname="checkout" name="pays by card">
  <properties>
    <property name="attachment" value="test-results/visual/checkout.png"/>
  </properties>
  <system-out>[[ATTACHMENT|test-results/logs/checkout.log]]</system-out>
</testcase>
```

The rules:

- **Only the `--attachments` folder is read.** A relative path resolves against the working
  directory, not the report's folder. A path outside the folder (`../secret.txt`, `/etc/passwd`,
  or a symlink that points outside) is never read; the attachment is kept with its name only,
  and one warning gives the count.
- **Without `--attachments`,** no file is read or uploaded. One warning gives the number of
  references found; the server records those attachments as missing.
- **A file that does not exist** inside the folder is recorded as missing; `--verbose` prints the
  count.
- **Name:** the file name, such as `checkout.log`. A file whose direct parent folder is named
  `visual` is named `visual:<file name without extension>`, so `test-results/visual/checkout.png`
  becomes `visual:checkout`. Cairn Report tracks a `visual:` PNG across runs, like a Playwright
  screenshot; `visual/sub/menu.png` and `visualx/logo.png` keep their plain names.
- **Content type** comes from the extension (`.png`, `.jpg`, `.webm`, `.zip`, `.txt`, `.log`,
  `.json`, `.html` and others), else `application/octet-stream`. A `trace.zip` opens in the
  Trace Viewer.
- The same file referenced twice by one attempt is one attachment, and a file is uploaded once
  however many tests reference it.

`file://` paths and `\` separators are accepted.

## Examples

Maven, with attachments under `target/`:

```sh
cairn upload junit --files 'target/surefire-reports/*.xml' --attachments target
```

Gradle, all modules:

```sh
cairn upload junit --files '**/build/test-results/test/*.xml'
```

pytest, as an integration stage:

```sh
pytest --junitxml=report.xml
cairn upload junit --files report.xml --stage integration
```

From standard input, with the framework set:

```sh
cat results.xml | cairn upload junit - --framework spock
```
