# dotenv

English | [简体中文](README.zh-CN.md)

Lightweight, zero-dependency `.env` parser and loader for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Requirements

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## Installation

Add `lin-community/dotenv` to your `lin.toml`:

```toml
[dependencies]
"lin-community/dotenv" = "0.1.9"
```

Then fetch and build:

```bash
lin fetch
lin build
```

## Usage

```lin
import dotenv

pub fun Main() -> I64 {
	let env: Map[String, String] = match dotenv.LoadFile(".env") {
		.Ok(m) => m
		.Err(_) => [:]
	}
	let port = dotenv.GetOr(env, "PORT", "8080")
	Println("Listening on :${port}")
	0
}
```

## Behavior

- `LoadFile(path)` reads the file and parses it with `ParseStrict`, propagating errors for missing/unreadable files, circular variable references, and expansion depth overflow (`> 16`).
- `ParseStrict(src)` / `ParseStrictInto(src, dst)` parse strictly and return `Err` on malformed syntax, circular variable references, or expansion depth/size overflow (`ParseStrictInto` leaves `dst` unchanged on error).
- `ParseSlice(bytes)` / `ParseSliceStrict(bytes)` / `ParseSliceStrictInto(bytes, dst)` accept UTF-8 byte slices directly.
- `Parse(src)` is the legacy lenient API: it is non-strict and swallows errors — circular references and depth overflow are resolved best-effort into a partial map (or an empty map) instead of returning an error. Use `ParseStrict` or `LoadFile` for new code.
- `GetOr(env, key, fallback)` looks up the parsed map first, then the process environment (when `BuildTarget.HAS_PROCESS` is available), then `fallback`.
- **Cross-Target Support**: `LoadFile` lives in `dotenv_fs.lin` behind `@file:When(BuildTarget.HAS_FS)`, and process environment fallback (`os.Env`) is gated behind `BuildTarget.HAS_PROCESS` (returning `""` on targets without process env such as `js-none`), so `Parse`, `ParseStrict`, `ParseStrictInto`, `ParseSlice*`, and `GetOr` compile cleanly on `js-none` and `wasm32-wasi`.
- **Single-pass zero-copy fast path**: resolves backward-only `.env` files in one pass with zero-copy key/literal slices, pre-sized `Map` capacity, and a single reusable `StringBuilder`, seamlessly falling back to the full 2-pass graph resolver on forward references, defaults, or cycles.

## Performance Baselines

Measured with the official `Lin 0.22.0` toolchain (`lin bench --opt speed --time 100ms --samples 3 .`) on `aarch64-macos` (`v0.1.9`):

| Benchmark | Median | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: |
| `BenchDotenvParse` (34 keys, 64 `${VAR}` expansions) | `24.7 us` | `99.5 MB/s` | `8.2 KB` | `37` |
| `BenchDotenvParseStrictInto` (reusable `Map`) | `31.5 us` | `78.0 MB/s` | `4.0 KB` | `33` |
| `BenchDotenvParsePlain` (64 plain keys) | `17.8 us` | `129.3 MB/s` | `4.5 KB` | `6` |

## License

Apache-2.0
