# SOON — TypeScript Implementation

This is the **TypeScript/JavaScript implementation** of SOON, published as `@soon-format/soon` on npm.

## Multi-repo architecture

SOON uses a multi-repo structure. Know which repo to touch:

| Change type | Repo |
|---|---|
| TypeScript/JS library code, TS tests, npm package | **This repo** (`soon-format/soon-typescript`) |
| Spec changes, new conformance fixtures, benchmarks | `soon-format/soon` (sibling: `../soon-format/`) |
| Python library code, Python tests | `soon-format/soon-python` (sibling: `../soon-python/`) |

## Conformance fixtures

Conformance fixtures come from the spec repo via git submodule at `spec/`. The test suite reads them from `spec/conformance/`. To update fixtures:

```bash
cd spec && git pull origin main && cd ..
```

Do NOT modify files inside `spec/` — changes go to the main `soon-format/soon` repo.

## Project structure

```
src/
  index.ts          — public API (encode, decode, stats, errors)
  encode.ts         — SOON encoder (SPEC §4, §7, §8)
  decode.ts         — SOON decoder
  shape.ts          — shape inference and serialization
  scalars.ts        — scalar literal formatting
  errors.ts         — SoonError, SoonEncodeError, SoonDecodeError
  stats.ts          — JSON vs SOON size comparison
  tokencost.ts      — BPE token cost (Node, requires js-tiktoken)
  tokencost.browser.ts — browser stub (char-cost only)
  types.ts          — JsonValue, JsonObject types
  cli.ts            — CLI entry point (soon encode/decode/stats/check)
  jsonscan.ts       — fast JSON structure scanner
test/
  conformance.test.ts — shared fixture suite
  roundtrip.test.ts   — property-based roundtrip tests
  tokencost.test.ts   — tokenizer integration tests
spec/                 — git submodule → soon-format/soon (conformance fixtures)
```

## Commands

```bash
npm run build        # tsc compile
npm test             # vitest (all tests including conformance)
npm run typecheck    # type-check without emitting
```

## Authorship

- NEVER include `Co-Authored-By` or any Claude/AI attribution in commit messages
- NEVER mention Claude, AI, or any AI assistant in PR titles, PR descriptions, or PR comments
- All commits and PRs should read as if written entirely by the human developer

## Conventions

- Conventional Commits with scope `ts`: `fix(ts): ...`, `feat(ts): ...`
- Zero runtime dependencies — `js-tiktoken` is an optional peer dep
- Encoder output must be byte-identical to the Python implementation for all conformance fixtures
- The CLI (`src/cli.ts`) is bundled in the same package (`bin.soon` in package.json)
- Browser compatibility: `tokencost.browser.ts` is the browser entry (no Node APIs), set via `browser` field in package.json

## When a new spec feature lands

1. Update submodule: `cd spec && git pull origin main && cd ..`
2. Run `npm test` — new conformance fixtures will likely fail
3. Implement the feature in the relevant source files
4. Ensure all tests pass including new fixtures
5. Verify cross-language parity: `python3 ../soon-format/tests/cross-language-matrix.py`
