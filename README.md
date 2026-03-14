# V 语言 Hello World

## 简介

展示 V (vlang) 语言的最简单 Hello World。V 是一门简单、快速、安全的编程语言，由 Alexander M. Tikhonov 创建。

## 基本原理

V 语言使用 `println` 函数输出内容，语法简洁，类似 Go 和 Rust。

## 启动和使用

### 环境要求

- macOS、Linux 或 Windows
- 安装 V 编译器：

```bash
# macOS / Linux
git clone https://github.com/vlang/v
cd v
make

# Windows (使用 PowerShell)
git clone https://github.com/vlang/v
cd v
make.bat
```

### 运行

```bash
v run hello_world.v
```

## 教程

### 第一个 V 程序

```v
fn main() {
    println('Hello, V!')
}
```

- `fn main()` 是入口函数
- `println` 输出字符串
- 使用单引号 `'`

### 为什么选择 V？

- 编译速度极快 (类似秒级编译)
- 内存安全
- 简化的语法
- 内置 ORM
- 热重载
