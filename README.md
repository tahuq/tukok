# tukok

tukok is a TypeScript tool that checks JSON payloads for malformed UUIDs and prints a short report you can diff in CI.

Finds UUID-like strings in JSON or text and reports bad version or variant digits, uppercase hex and near misses.

## Install

```sh
git clone https://github.com/tahuq/tukok
cd tukok
```

It needs Node.js 22.18 or newer, which runs TypeScript directly; the whole tool is `index.ts`.

## Usage

```sh
node index.ts sample.json
```

Pass several files at once, or `-` to read standard input. From your own code:

```ts
import { readFileSync } from "node:fs";
import { check } from "./index.ts";

for (const f of check(readFileSync("sample.json", "utf8"))) console.log(f.line, f.message);
```

## What it checks

- A UUID whose version digit is not 1-8 or whose variant digit is not 8, 9, a or b.
- A UUID written in uppercase hex, or the all-zero nil UUID used where an ID is expected.
- A near miss: hex groups with the wrong lengths, such as a dropped digit.

## Options

| Option | Effect |
|---|---|
| `--json` | print one JSON object per finding |
| `--quiet` | print nothing; only set the exit status |
| `--max N` | stop after N findings |

## Example

Running it on the `sample.json` file in this repository prints:

```text
sample.json:3: 3F2504E0-4F89-11D3-9A0C-0305E82C3301 uses uppercase hex
sample.json:4: 6ba7b810-9dad-01d1-80b4-00c04fd430c8 has version digit 0
sample.json:5: 6ba7b810-9dad-11d1-80b4-00c04fd430c is not a well-formed UUID
sample.json:6: nil UUID
```

## Exit status

`0` when nothing is found, `1` when there are findings, `2` when a file cannot be read.

## Use in CI

Run `node index.ts <files>` as a build step. The job fails when tukok finds malformed UUIDs in your JSON payloads, and the log shows each file and line. Add `--json` if another tool reads the output.

## Design

- Findings are sorted by line, so two runs over the same input print the same report.
- Findings go to standard output and errors to standard error.
- No network access, no configuration file and no dependencies; flags only.

## FAQ

**Does it change my files?**
No. tukok only reads its input and never writes to it.

**Can it check many files at once?**
Yes. Pass them all on the command line; the exit status covers the whole run.

## Background

RFC 9562 defines UUID versions 1 to 8, and version 7 is time-ordered. The variant bits sit in the first digit of the fourth group. RFC 9562 says UUIDs are output in lowercase, though input is case-insensitive. A dropped digit still looks like a UUID to the eye but fails strict parsers.

## Limitations

It does not check that version 1 or 7 timestamps are plausible.

## License

MIT. See [LICENSE](LICENSE).
