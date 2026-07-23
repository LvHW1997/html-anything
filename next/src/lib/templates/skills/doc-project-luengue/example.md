# html-anything

本地 AI 代理驱动的 HTML 编辑器,Markdown 即草稿,HTML 即成品。

## 概述

html-anything 把你的 Markdown 笔记交给本地 AI 编码代理,生成可直接发布的高保真 HTML。无需额外 API key,复用你已有的 CLI 登录会话。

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
