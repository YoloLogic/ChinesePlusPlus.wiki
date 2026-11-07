<p align="center">
  <img src="图标.svg" width="112" alt="中文大战代码">
</p>

<h1 align="center">Chinese++</h1>
<p align="center"><b>汉语 C/C++ 编译器</b><br>
<sub>不是创新的汉语编程，却是最强的汉语编程。</sub></p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-20-blue?style=flat-square" alt="C++20">
  <img src="https://img.shields.io/badge/Windows-x64-0078D6?style=flat-square" alt="Windows x64">
  <img src="https://img.shields.io/badge/keywords-99-critical?style=flat-square" alt="99 keywords">
  <img src="https://img.shields.io/badge/preprocessor-22-critical?style=flat-square" alt="22 directives">
  <img src="https://img.shields.io/badge/zh--headers-119-success?style=flat-square" alt="119 headers">
  <img src="https://img.shields.io/badge/self--test-29%2F29-brightgreen?style=flat-square" alt="29/29">
  <img src="https://img.shields.io/badge/ABI-MSVC%20compatible-purple?style=flat-square" alt="MSVC ABI">
</p>

---

## 这是什么

**Clang/LLVM 的 fork**，把中文关键字做成**第一公民**，同时**英文照旧可用** —— 两者完全等价，
共用同一套 C++ 生态（标准库、第三方库、调试器、clangd 全部照旧）。

```cpp
#包含 <C标准输入输出>
#包含 <向量>

整数 斐波那契(整数 n) {
    如果 (n <= 1) { 返回 n; }
    返回 斐波那契(n - 1) + 斐波那契(n - 2);
}

整数 主函数() {
    标准::向量<整数> 表;
    对于 (整数 i = 0; i < 10; i++) { 表.尾插(斐波那契(i)); }
    标准::格式化输出("前 10 项：%d %d %d ...\n", 表[0], 表[1], 表[2]);
    返回 0;
}
```

```text
前 10 项：0 1 1 ...
```

## 它长什么样

```text
┌──────────────────────────────────────────────────────────┐
│  你的源码   #包含 <向量>   整数 主函数()                  │
└───────────────────────────┬──────────────────────────────┘
                            │
                 ┌──────────▼──────────┐
                 │  chinese++.exe      │  ← Clang 驱动（g++ 模式）
                 │  ├─ 中文关键字词法   │
                 │  ├─ 中文诊断 7300+ 条│
                 │  └─ bin\<驱动>.cfg  │  ← 中文头搜索路径（绝对路径）
                 └──────────┬──────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
  ┌───────────┐      ┌────────────┐     ┌──────────────┐
  │ zhstdlib\ │      │ MSVC STL   │     │ Windows SDK  │
  │ 119 个中文头│     │ + UCRT     │     │ （本机提供）  │
  └───────────┘      └────────────┘     └──────────────┘
                            │
                 ┌──────────▼──────────┐
                 │  MSVC ABI 兼容的 exe │
                 └─────────────────────┘
```

## 三分钟上手

| 步骤 | 做什么 |
|---|---|
| 1️⃣ | [快速开始](快速开始) —— 装好、写第一个程序、按 <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> 跑起来 |
| 2️⃣ | [关键字与预处理指令](关键字与预处理指令) —— 99 个关键字、22 条预处理指令怎么用 |
| 3️⃣ | 卡住了 → [常见错误与排查](常见错误与排查) —— 9 条报错对照表 + 一条命令自检 |

## 三条最容易踩的线

> [!WARNING]
> **`main` 必须返回 `整数`**
> ```cpp
> 整数 主函数() { 返回 0; }   // ✅ C++
> 空型 主函数() { }           // ❌ 'main' 必须返回（关键字） 整数
> ```

> [!WARNING]
> **中文关键字不能当标识符** —— `大小` 是 `sizeof` 的关键字
> ```cpp
> 整数 大小() { 返回 1; }   // ❌ （关键字） 大小 不能用作标识符
> 整数 尺寸() { 返回 1; }   // ✅ 换个词
> ```

> [!IMPORTANT]
> **写 C 要显式切模式**（`chinese++` 默认是 C++ 模式）
> ```powershell
> chinese++ -x c -std=c17 你好.c -o 你好.exe
> ```

## 更多

<details>
<summary><b>🇨🇳 中文标准库 · 中文诊断 · 与 MSVC 的关系</b></summary>

| 能力 | 状态 |
|---|---|
| 中文关键字（词法/语法层） | ✅ 99 个 |
| 中文预处理指令 | ✅ 22 条，可与英文随意混用 |
| 中文诊断正文 | ✅ 7300+ 条（`error: 找不到文件（名字） '向量'`） |
| 中文标准库 | ✅ `zhstdlib\` 119 个头，`标准::` 命名空间 |
| clangd 同步 | ✅ 同一套关键字表，IDE 里不标红 |
| MSVC 二进制兼容 | ✅ 既有库照常链接 |
| 自检 | ✅ `verify.ps1` 29 项 |

</details>

<details>
<summary><b>⚖️ 许可与独立性</b></summary>

- 原创部分：**自定义条款**（源码公开 + 禁止重新发布），见仓库 `LICENSE-SCOPE.md`；
- 与 **Standard C++ Foundation / CppCon** 无隶属或背书关系；
- **不使用** C++ 官方徽标的修改版或衍生版；主图标自绘（红底「中」字）。

</details>

---

<p align="center">
  <a href="快速开始">快速开始</a> ·
  <a href="关键字与预处理指令">关键字</a> ·
  <a href="中文标准库">标准库</a> ·
  <a href="常见错误与排查">排查</a> ·
  <a href="设计边界与已知问题">边界</a>
</p>