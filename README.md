# xurid

I wrote xurid after the third time anchor expand in YAML documents broke a release; it is one TypeScript file.

xurid - anchor expand for YAML documents, in TypeScript

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Motivation

Background. Anchors and aliases can expand exponentially (the billion laughs pattern). On top of that, tabs are not allowed for indentation, only spaces.

## Running it

```sh
npx xurid sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Getting it

```sh
npm install github:gomyx/xurid
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---.

## Sample output

```
xurid [note] document #1: anchors and aliases can expand exponentially (the billion la
xurid [pass] document #2: tabs are not allowed for indentation, only spaces
xurid [repair] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
xurid [pass] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
xurid [repair] document #5: the Norway problem: unquoted NO, off and y become booleans u
xurid [note] document #6: a document can hold several streams separated by ---
xurid [note] document #7: anchors and aliases can expand exponentially (the billion la
xurid [repair] document #8: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- main: work in progress.
