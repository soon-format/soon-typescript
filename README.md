# @soon-format/soon

**SOON (Shape-Oriented Object Notation)** — lossless, token-efficient encoding
of nested JSON for LLM prompts. TypeScript/JavaScript implementation.

## Install

```bash
npm install @soon-format/soon
# Optional: real-token cost decisions
npm install js-tiktoken
```

## Usage

```ts
import { encode, decode, stats } from "@soon-format/soon";

const doc = encode(data);           // auto mode, never-worse guarantee
const original = decode(doc);       // lossless roundtrip

// With tokenizer:
encode(data, { tokenizer: "o200k_base" });
stats(data, { tokenizer: "o200k_base" });
```

## CLI

```bash
npx @soon-format/soon encode data.json --stats
npx @soon-format/soon decode doc.soon --pretty
npx @soon-format/soon check data.json
```

## Spec & conformance

This implementation passes the shared [conformance suite](https://github.com/soon-format/soon/tree/main/conformance)
byte-for-byte. See the [SOON spec](https://github.com/soon-format/soon/blob/main/SPEC.md) for the normative format definition.

## License

[MIT](LICENSE)
