# dotenv

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 语言的轻量、零外部依赖 `.env` 文件解析器与环境变量加载器。

## 环境要求

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## 安装

在 `lin.toml` 中添加 `lin-community/dotenv`：

```toml
[dependencies]
"lin-community/dotenv" = "0.1.7"
```

拉取依赖并构建：

```bash
lin fetch
lin build
```

## 用法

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

## 行为说明

- `LoadFile(path)` 读取文件并调用 `ParseStrict` 解析，遇到缺失/不可读文件、循环变量引用或展开深度溢出（`> 16`）时返回错误。
- `ParseStrict(src)` / `ParseStrictInto(src, dst)` 执行严格解析，在语法错误、循环变量引用或展开深度/体积溢出时返回 `Err`（`ParseStrictInto` 出错时保持 `dst` 不变）。
- `ParseSlice(bytes)` / `ParseSliceStrict(bytes)` / `ParseSliceStrictInto(bytes, dst)` 直接接受 UTF-8 字节切片输入。
- `Parse(src)` 为兼容旧代码的宽松 API，不严格且会吞掉错误：循环引用与深度溢出仅尽力解析为部分映射（或空映射）。新代码请优先使用 `ParseStrict` 或 `LoadFile`。
- `GetOr(env, key, fallback)` 依次查找已解析的映射、进程环境变量（在具备 `BuildTarget.HAS_PROCESS` 的目标上），最后回退到 `fallback`。
- **跨目标支持**：`LoadFile` 位于受 `@file:When(BuildTarget.HAS_FS)` 保护的 `dotenv_fs.lin` 中，进程环境变量回退（`os.Env`）受 `BuildTarget.HAS_PROCESS` 保护（在 `js-none` 等无进程环境目标上返回 `""`），因此 `Parse`、`ParseStrict`、`ParseStrictInto`、`ParseSlice*` 与 `GetOr` 均可直接在 `js-none` 与 `wasm32-wasi` 上编译。
- **单遍零拷贝快速路径**：对无前向引用的 `.env` 文件单遍直接解析，结合零拷贝键/字面量切片、预分配 `Map` 容量与复用的 `StringBuilder`；遇到前向引用、默认值展开或循环时无缝回退至两遍图解析器。

## 性能基准

测于官方 `Lin 0.22.0-rc.1`（`aarch64-macos`，`lin bench --opt speed --samples 5 --time 200ms`）：

| 基准项 | `0.1.6` 中位数 | `0.1.7` 中位数 | 加速比 | 吞吐 | `0.1.7` B/op | `0.1.7` allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchDotenvParse`（34 键，64 次 `${VAR}` 展开） | 49.2 us (18.7 KB / 126a) | 20.7 us | **2.38×** | 118.6 MB/s | 8.3 KB | 37 |
| `BenchDotenvParseStrictInto`（复用 `Map`） | — | 23.3 us | **2.11×** | 105.5 MB/s | 4.1 KB | 33 |
| `BenchDotenvParsePlain`（64 普通键值） | — | 12.8 us | — | 180.3 MB/s | 4.4 KB | 6 |

## 许可证

Apache-2.0
