# dotenv

English | [简体中文](README.zh-CN.md)

Lightweight, zero-dependency `.env` parser and loader for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Requirements

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## Installation

Add `lin-community/dotenv` to your `lin.toml`:

```toml
[dependencies]
"lin-community/dotenv" = "0.1.5"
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
- `ParseStrict(src)` parses strictly and returns `Err` on circular variable references or expansion depth overflow.
- `Parse(src)` is the legacy lenient API: it is non-strict and swallows errors — circular references and depth overflow are resolved best-effort into a partial map (or an empty map) instead of returning an error. Use `ParseStrict` or `LoadFile` for new code.
- `GetOr(env, key, fallback)` looks up the parsed map first, then the process environment (when `BuildTarget.HAS_PROCESS` is available), then `fallback`.
- **Cross-Target Support**: `LoadFile` lives in `dotenv_fs.lin` behind `@file:When(BuildTarget.HAS_FS)`, and process environment fallback (`os.Env`) is gated behind `BuildTarget.HAS_PROCESS` (returning `""` on targets without process env such as `js-none`), so `Parse`, `ParseStrict`, and `GetOr` compile cleanly on `js-none`.
- Uses inline `export ` prefix checking with overflow-safe subtraction bounds and pre-sized assignment lists.

## License

Apache-2.0
