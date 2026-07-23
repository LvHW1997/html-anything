# html-anything

本地 AI 代理驱动的 HTML 编辑器,Markdown 即草稿,HTML 即成品。

## 概述

html-anything 是一个把 Markdown 转成设计精良 HTML 的工具链。它把"选模板、读内容、生成 HTML"这件事交给本地 AI 编码代理,你只管写 Markdown,成品的视觉由 skill 模板保证。skill 是文件系统注册表,一个文件夹就是一个 skill,放进目录即被自动加载,无需改任何 TS 代码。

## 技术架构

Next.js 16 + Turbopack 前端,pnpm monorepo(cli / next / e2e)。skill 是文件系统注册表,新增即加文件夹。

```
html-anything/
├── cli/      # CLI 工作区
├── next/     # Next.js 应用
└── e2e/      # 端到端测试
```

## 快速上手

### 安装

```bash
git clone https://github.com/nexu-io/html-anything
cd html-anything
pnpm install
```

### 配置

设置默认模板与 agent:

```bash
html-anything config set-default-template doc-kami-parchment
```

## API / 用法

> 提示:auto 命令会自动匹配模板,convert 命令需手动指定。

| 命令 | 作用 |
|------|------|
| auto | 自动匹配模板并转换 |
| convert | 指定模板转换 |
| templates | 列出全部模板 |
