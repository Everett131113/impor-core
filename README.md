# Impor Core — Impor (I++) 的原生 C 核心

这是 **Impor 语言原生解释器**的源代码：手写词法、语法、AST、字节码 VM、垃圾回收、Unicode 表、FFI、JSON AST 入口和 CLI，全部在 `core/src/` 里，纯 C99，无第三方依赖。

配套的东西不在这里，各有各的家：

| 你要什么 | 去哪儿 |
|---|---|
| 完整语言实现（Python 版，功能最全） | https://github.com/Everett131113/impor-lang |
| 官网、在线编辑器、下载 | https://everett131113.github.io/Impor/ |
| 全量开发树（实验场、Igame、内核实验、conformance） | https://github.com/Everett131113/impor-source |
| Windows 免安装包 | https://github.com/Everett131113/Impor/releases |
| VS Code 扩展 | https://github.com/Everett131113/impor-lang |

## 10 行内说清边界

- 这里是**核心**：能跑 `.impor` 脚本、能读 JSON AST 做受约束执行、能出结构化诊断。
- 这里**没有**：图形编辑器、wasm 后端、包管理器、LSP/DAP。那些在 Python 版实现里。
- 这个核心是 5.17 原生线；Python 版的版本号与它不同步，别拿两边数字直接比。

## 构建

需要 **tcc**（推荐，7 秒出结果）或 **zig cc**，加上 PowerShell 7。Windows 上：

```powershell
cd core

# tcc：路径给到你的 tcc.exe（仓库里没有随包二进制）
.\build.ps1 -Tcc "C:\path\to\tcc.exe" -NoTest

# 或者 zig
.\build.ps1 -Compiler zig -NoTest
```

产物：`core/build/imp.exe`。

作者本机实测（2026-12-19，Ryzen 5 7520U，tcc x64）：

```
[2/4] 编译器：tcc x64（tcc.exe）  →  产物目录 build\（x64）
[3/4] 编译核心目标文件 ...
  build/imp.exe  10,576,384 字节  PE machine=0x8664（x64）
耗时 7.5 s
```

跑一段：

```powershell
.\build\imp.exe ..\examples\hello.impor
# 你好，Impor！
```

CLI 形状就是 `imp [选项] <脚本文件>`，选项：`-c` `-s` `--ast` `--diag=json|text` `--max-steps N` `--max-ms N` `--max-mem MB` `--max-out BYTES`。

### 关于 `src/ucd/ucd_tables.c`

Unicode 表是**生成物**，但它太大（16 MB / 近百万行），而且本机生成器现在产出的表与仓库里这份不是同一版（重新生成得到 71 MB 的另一个版本）。所以仓库里放的是**当前这份能构建的表**，保证 clone 下来直接能编。要换 Unicode 版本再自己跑：

```powershell
python -X utf8 core\tools\gen_ucd.py   # 11.8 s，会覆盖 ucd_tables.c
```

## 许可与商标（重要）

- **代码**：Apache License 2.0，见 [LICENSE](LICENSE)。可以商用、可以改、可以再分发、可以闭源集成，专利用得也放心。
- **名字和图标不是代码**：「Impor」「I++」这两个名字和它的图标是保留商标，**不在** Apache-2.0 的授权范围内。你 fork 之后改代码完全自由，但**不能继续叫 Impor**，也不能用它的图标。细则见 [TRADEMARK.md](TRADEMARK.md)。

一句话：**源码全开，牌子保留。**

## 为什么是 Apache-2.0 而不是 MIT

MIT 只说了「随便用」，对商标一个字都没提，于是「我用 MIT 开源了，别人能不能拿我的名字去发自己的版本」这件事只能靠商标法兜底，讲不清楚。Apache-2.0 在正文第 6 条里明确写了：本许可不授予使用许可方商号、商标、服务标记或产品名称的权限。这正好是你要的那条线——代码给出去了，名字留在自己手里。
