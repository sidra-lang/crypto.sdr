# crypto.sdr (`sidra-lang/crypto.sdr`)

Pure-Sidra cryptographic primitives and high-throughput SIMD-accelerated binary/text encodings, portable across `native` (Linux / macOS / Windows), `wasm-gc`, and `js` with zero C FFI dependencies.

## Features

- **Post-Quantum & Modern Asymmetric/AEAD Primitives** (zero C FFI, cross-verified against NIST FIPS 202/203, OpenSSL 3.5, RFC 7748, RFC 8439):
  - **FIPS 202 Keccak / SHA-3 / SHAKE** (`crypto.keccak`): `sha3_256`, `sha3_512`, `shake128`, `shake256`, incremental `KeccakSponge`
  - **FIPS 203 ML-KEM-768** (`crypto.mlkem768`): `mlkem768KeygenInternal`, `mlkem768EncapsInternal`, `mlkem768DecapsInternal`, `mlkem768ValidateEk`, with Z3-verified `modQ`/`compressCoeff`/`decompressCoeff`/`isValidEkCoeff`
  - **RFC 7748 X25519** (`crypto.x25519`): constant-time Montgomery ladder `x25519Base`, `x25519Dh`
  - **RFC 8439 ChaCha20-Poly1305** (`crypto.chacha20poly1305`): `chacha20Block`, `chacha20Xor`, `poly1305Mac`, `aeadSeal`, `aeadOpen`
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
crypto = { git = "github.com/sidra-lang/crypto.sdr", version = "0.4.0" }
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
