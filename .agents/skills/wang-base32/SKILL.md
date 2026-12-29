---
name: wang-base32
description: "Convert hex byte windows to/from RFC 4648 Base32."
---

<!-- wang-library-agent-skill:v1 -->
# wang-base32

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-base32`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `10a096b79a0632a0e62b10da421b1066cb0fd304` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: bytes. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `base32 = { git = "https://github.com/neko233-com/wang-base32", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import base32;`. Do not silently update an existing lock.

## Choose the API

`Encode`, `Decode`

- Encode standard uppercase padded form and inspect Decode.Ok, Hex and Error.

## Boundaries

- Encoding is not cryptographic protection; verify malformed alphabet/padding with tiny vectors.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Base32.test.wang`.
- Example from repo root: `wang test tests/Base32.test.wang --strict -j 1` and `wang test tests/Base32.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
