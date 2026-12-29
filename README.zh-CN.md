# dotenv

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 语言的轻量、零外部依赖 `.env` 文件解析器与环境变量加载器。

## 环境要求

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## 安装

在 `lin.toml` 中添加 `lin-community/dotenv`：

```toml
[dependencies]
"lin-community/dotenv" = "0.1.5"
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
- `ParseStrict(src)` 执行严格解析，在循环变量引用或展开深度溢出时返回 `Err`。
- `Parse(src)` 为兼容旧代码的宽松 API，不严格且会吞掉错误：循环引用与深度溢出仅尽力解析为部分映射（或空映射）。新代码请优先使用 `ParseStrict` 或 `LoadFile`。
- `GetOr(env, key, fallback)` 依次查找已解析的映射、进程环境变量（在具备 `BuildTarget.HAS_PROCESS` 的目标上），最后回退到 `fallback`。
- **跨目标支持**：`LoadFile` 位于受 `@file:When(BuildTarget.HAS_FS)` 保护的 `dotenv_fs.lin` 中，进程环境变量回退（`os.Env`）受 `BuildTarget.HAS_PROCESS` 保护（在 `js-none` 等无进程环境目标上返回 `""`），因此 `Parse`、`ParseStrict` 与 `GetOr` 均可直接在 `js-none` 上编译。
- 支持带减法边界检查的内联 `export ` 前缀解析与赋值列表预分配。

## 许可证

Apache-2.0
