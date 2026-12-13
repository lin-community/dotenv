# dotenv

Lightweight, zero-dependency `.env` parser and loader for the [Lin](https://github.com/mogud/lin) programming language.

## Installation

Add `mogud/dotenv` to your `lin.toml`:

```toml
[dependencies]
"mogud/dotenv" = "0.1.0"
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

## License

Apache-2.0
