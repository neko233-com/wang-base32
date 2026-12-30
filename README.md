# wang-base32

English | [简体中文](README-CN.md)

RFC 4648 Base32 encode/decode over hex byte windows, built on `wang-bytes`.

## API

- `TryEncode(hex) -> Base32EncodeResult` (`Ok`, `Error`, `Text`) validates complete even-length hexadecimal input (either case).
- `Encode(hex) -> string` returns canonical uppercase padded output; on invalid input returns empty (also valid for empty input), therefore use `TryEncode` for untrusted input.
- `Decode(text) -> Base32Result` (`Ok`, `Error`, `Hex`) accepts only RFC 4648 uppercase alphabet and required canonical terminal padding, zero unused pad bits, and length divisible by eight. Empty is valid. Reject lowercase, whitespace, padding in the middle or wrong counts, incomplete groups and nonzero pad bits; failure yields no partial hex.

## Dependency example

```toml
[dependencies]
ByteCodec = { git = "https://github.com/neko233-com/wang-bytes", branch = "main" }
Base32 = { git = "https://github.com/neko233-com/wang-base32", branch = "main" }
```

## Test

```bash
CWANG=0 wang test tests/Base32.test.wang
CWANG=0 wang test --native tests/Base32.test.wang
```

Canonical dependency imports are exact `Base32` and `ByteCodec`; retain a reviewed lock pinned to ByteCodec `e5fda831df8bcdfb8f518cdf58fb2223ad042fce`. Package distribution identity unchanged, version 0.2.0 on main; older tags unchanged. Actual Mac primary CWANG=0 b7c9c8a64b3e59d69c2d40139d49d520bb4056db38e4ac94c7d5b29cd414964b: strict package and test source, 3/3 VM tests. No new native/platform proof.
