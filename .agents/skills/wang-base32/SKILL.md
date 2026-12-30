---
name: wang-base32
description: "Convert hex byte windows to/from RFC 4648 Base32."
---

<!-- wang-library-agent-skill:v1 -->
# wang-base32

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-base32`, manifest version `0.2.0`, entry `src/Base32.wang`.
- Source revision: `10a096b79a0632a0e62b10da421b1066cb0fd304` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency alias: ByteCodec (exact reviewed lock e5fda831df8bcdfb8f518cdf58fb2223ad042fce). Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Base32.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Base32 = { git = "https://github.com/neko233-com/wang-base32", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Base32;`. Do not silently update an existing lock.

## Choose the API

- `TryEncode(hex) -> Base32EncodeResult` (`Ok`, `Error`, `Text`) validates complete even-length hexadecimal input (either case).
- `Encode(hex) -> string` returns canonical uppercase padded output; on invalid input returns empty (also valid for empty input), therefore use `TryEncode` for untrusted input.
- `Decode(text) -> Base32Result` (`Ok`, `Error`, `Hex`) accepts only RFC 4648 uppercase alphabet and required canonical terminal padding, zero unused pad bits, and length divisible by eight. Empty is valid. Reject lowercase, whitespace, padding in the middle or wrong counts, incomplete groups and nonzero pad bits; failure yields no partial hex.

## Boundaries

- No cryptographic guarantees or legacy lowercase import fallback.

## Local validation

- Start with `CWANG=0 wang check .`; run only the affected existing test group(s): `tests/Base32.test.wang`.
- Example from repo root: `CWANG=0 wang test tests/Base32.test.wang --strict -j 1` and `CWANG=0 wang test tests/Base32.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

Actual version 0.2 source SHA256 `b15de2b92e0fa81e2d5956f0e7b3c4b8ff77498cdf65856d82c38db6bcd4e020`, exact compiler b7c9c8a64b3e59d69c2d40139d49d520bb4056db38e4ac94c7d5b29cd414964b; strict root+test and primary VM3/3 (old vectors and new boundaries). Earlier source revision above is historical catalog provenance; do not treat it as this result.
