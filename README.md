# maraca-rt

> **Pre-launch status — NOT the active production CLI.**
> `maraca-rt` is a 100% pure-Rattle implementation of the [`maraca`](https://github.com/apenugon/maraca) CLI that composes only formally verified seeds from [maraca.dev](https://maraca.dev) with zero C, OpenSSL, or Rust dependencies.
>
> **Why it has not replaced the Rust `maraca` binary yet:** Rattle 0.1.0's `std` / `std::os::linux` does not yet provide subprocess spawning (`std::process::Command`, `fork`, `execve`, or `wait4`), which `maraca shake`, `build`, `test`, and `run` need to invoke `bazel`. The production installer (`curl -fsSL https://maraca.dev/install.sh | sh`) continues to ship the static Rust [`maraca`](https://github.com/apenugon/maraca) binary until upstream Rattle adds process spawning.

## What Works Today in 100% Pure Rattle

Every network, cryptographic, archive, and manifest operation runs natively in compiled Rattle over `maraca.dev`'s verified seed stack (`http` → `tls13` → `x509` → `ecdsa` P-256/P-384 + `sha384` + `sha256` + `hmac` + `x25519` + `chacha20poly1305` + `base64`, `json`, `toml`, `semver`, `gzip` → `crc32` + `zlib`, `tar`):

| Command | Status | Verified Seeds Used |
| --- | --- | --- |
| `maraca-rt new <name> [--lib \| --root]` | Works natively | `std::fs` |
| `maraca-rt init [--lib \| --root]` | Works natively | `std::fs` |
| `maraca-rt search [query] [--json]` | Works natively (live HTTPS + CA chain verify) | `http`, `tls13`, `x509`, `ecdsa`, `json` |
| `maraca-rt info <seed> [--json]` | Works natively (live HTTPS) | `http`, `json` |
| `maraca-rt inspect <seed> [--json]` | Works natively (Proof Tier + contracts + specs) | `http`, `json` |
| `maraca-rt add <seed> [--json]` | Works natively (HTTPS download + SHA-256 + gunzip + safe untar + `Seed.toml`/`Seed.lock`) | `http`, `json`, `sha256`, `gzip`, `tar`, `toml`, `semver` |
| `maraca-rt remove <seed>` | Works natively | `toml`, `std::fs` |
| `maraca-rt gen` | Works natively (generates `MODULE.bazel`, `BUILD.bazel`, `.bazelrc`, `.bazelversion`) | `toml`, `std::fs` |
| `maraca-rt login --token <tok>` / `whoami` | Works natively | `http`, `json`, `toml` |
| `maraca-rt publish [--token <tok>]` | Works natively (tar + gzip + SHA-256 + base64 + HTTPS PUT) | `tar`, `gzip`, `sha256`, `base64`, `json`, `http`, `toml` |
| `maraca-rt yank <seed> <version>` | Works natively (HTTPS DELETE) | `http`, `json` |
| `maraca-rt shake` / `build` / `test` / `run` | **Waiting on upstream Rattle `std::process::Command`** | Prints clear status & `maraca-rt gen` workaround |

## Building & Running (via the Rust `maraca` CLI)

```sh
maraca shake --brief
maraca run -- search
maraca run -- inspect sha256
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
