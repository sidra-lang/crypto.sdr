# crypto.sdr (`sidra-lang/crypto.sdr`)

Pure-Sidra cryptographic primitives and high-throughput SIMD-accelerated binary/text encodings, portable across `native` (Linux / macOS / Windows), `wasm-gc`, and `js` with zero C FFI dependencies.

## Features

- **SIMD Base64 / Base64URL on `std.bytes.{Bytes, ImmBytes}`** (RFC 4648 Sections 4 & 5, Muła-Lemire vectorized `std.simd` with Z3-verified length/bounds/canonical-bit kernels, zero `Cell`, zero `while`, zero `unsafe`):
  - `base64EncodeRaw`, `base64DecodeRaw`
  - `base64EncodeImm`, `base64DecodeImm`
  - `base64UrlEncodeRaw`, `base64UrlDecodeRaw`
- **Zero-copy binary SHA-256 on `std.bytes.{Bytes, ImmBytes}`** (FIPS 180-4): `sha256HexRaw`, `sha256HexImm`
- **Legacy String & `crypto.Bytes` APIs** (100% backward compatible):
  - **SHA-256**: `sha256Hex`, `sha256Bytes`, `sha256HexBytes`
  - **HMAC-SHA256** (RFC 2104): `hmacSha256Hex`, `hmacSha256Bytes`, `hmacSha256HexBytes`
  - **Constant-time equality**: `constantTimeEq`, `constantTimeEqBytes`
  - **Hex** (RFC 4648 Section 8): `hexEncode`, `hexEncodeUpper`, `hexEncodeBytes`, `hexEncodeBytesUpper`, `hexDecode`, `hexDecodeBytes`
  - **Base64 / Base64URL**: `base64Encode`, `base64Decode`, `base64EncodeBytes`, `base64DecodeBytes`, `base64UrlEncode`, `base64UrlEncodeNoPad`, `base64UrlDecode`, `base64UrlEncodeBytes`, `base64UrlEncodeBytesNoPad`, `base64UrlDecodeBytes`

## Usage

Add to your `sidra.toml`:

```toml
[deps]
crypto = { git = "github.com/sidra-lang/crypto.sdr", version = "0.3.0" }
```

```sidra
use crypto.{
    sha256Hex, sha256HexRaw, hmacSha256Hex,
    base64Encode, base64EncodeRaw, base64DecodeRaw,
    base64UrlEncodeNoPad, hexEncode,
}
use std.bytes.{bytesFromString, bytesToString}
use std.result.{Ok, Err}

def main(): Void = {
    printLn(sha256Hex("abc"));
    printLn(hmacSha256Hex("key", "The quick brown fox jumps over the lazy dog"));
    printLn(base64Encode("Hello, Sidra!"));
    let raw = bytesFromString("Hello, SIMD Base64!");
    let enc = base64EncodeRaw(raw);
    printLn(bytesToString(enc));
    printLn(sha256HexRaw(raw))
}
```

## Development

```sh
sidra check
sidra verify
sidra doc crypto
sidra test
sidra test --release
```
