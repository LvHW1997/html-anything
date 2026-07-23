# html-anything

本地 AI 代理驱动的 HTML 编辑器,Markdown 即草稿,HTML 即成品。

## 执行摘要

html-anything 把"选模板、读内容、生成 HTML"交给本地 AI 编码代理。复用本地代理和已有 CLI 登录会话,无需额外 API key。skill 是文件系统注册表,新增即加文件夹。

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

典型工作流:

1. 写 Markdown 草稿(内容)。
2. auto 命令自动匹配模板,或 convert 手动指定模板。
3. 本地 AI 代理读 skill 的 prompt body + example,生成 HTML。
4. 成品 HTML 严格遵循该 skill 的视觉契约。
5. 导出 PDF 用浏览器打印,无需后端渲染。

## API / 用法

| 命令 | 作用 | 示例 |
|------|------|------|
| auto | 自动匹配模板并转换 | `html-anything auto 文章.md` |
| convert | 指定模板转换 | `html-anything convert 文章.md --template doc-brutal` |
| templates | 列出全部模板 | `html-anything templates` |
| config | 设置默认模板/agent | `html-anything config set-default-template doc-project-luengue` |
