# minis-hyphen-scan

Use minis-hyphen-scan when you want hyphen scan on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Hyphen scan checks for UUIDs and IDs (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about hyphen scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/minis-hyphen-scan/releases) and [wiki](https://github.com/tahuq/minis-hyphen-scan/wiki)

## The problem

What goes wrong in practice: byte order of UUIDs differs in some Microsoft formats; and separately, UUID version 7 is time-ordered, version 4 is random.

## Setup

```sh
npm install github:tahuq/minis-hyphen-scan
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx minis-hyphen-scan sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Checks

- ULIDs use Crockford base32 and sort lexically by time.
- The nil UUID (all zeros) often slips through validation.
- Uppercase and lowercase hex forms denote the same UUID.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Not supported

No automatic repair of broken identifiers; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Byte order of UUIDs differs in some Microsoft formats. UUID version 7 is time-ordered, version 4 is random. ULIDs use Crockford base32 and sort lexically by time. The nil UUID (all zeros) often slips through validation. Uppercase and lowercase hex forms denote the same UUID. Some systems store UUIDs with braces or without hyphens.

## Example run

```
[FIXABLE] minis-hyphen-scan identifier=1 byte order of UUIDs differs in some Microsoft formats
[OK] minis-hyphen-scan identifier=2 UUID version 7 is time-ordered, version 4 is random
[WARN] minis-hyphen-scan identifier=3 ULIDs use Crockford base32 and sort lexically by time
[WARN] minis-hyphen-scan identifier=4 the nil UUID (all zeros) often slips through validation
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
