---
name: doc-project-luengue
zh_name: "项目说明(冷月白)"
en_name: "Project Doc (Cold Moon)"
emoji: "📄"
description: "冷月白技术手册风项目说明文档,左侧目录 + 打印导出,给工程师评审"
category: doc
scenario: engineering
aspect_hint: "长页面 + 可打印"
tags: ["doc", "project", "技术文档", "冷月白", "可打印"]
---

【模板: 项目说明(冷月白)】
【意图】给内部工程师评审用的技术项目说明文档。技术手册风,但不是纯文档样式 - 有设计密度:左侧目录、清晰层级、代码块语言标签、callout。支持打印成 PDF。Reading this as: B2B 技术文档 for 工程师,with 技术手册风 language,leaning toward Tailwind + Geist + 冷月白色板。

【硬性视觉签名 - 不许改】
- 画布: 冷蓝灰白 `#F4F6F8`(浅色) / 月夜近黑 `#0E1419`(深色)。永远不用纯白 `#fff` 或纯黑 `#000`。
- 主文字 `#1A2332`(浅)/ `#E2E8F0`(深),次文字 `#64748B` / `#94A3B8`,分割线 `#DDE3EA` / `#243040`。
- 唯一强调色: 月光青绿 `#0D9488`(深 `#0F766E`,浅底 `rgba(13,148,136,0.10)`)。链接、目录高亮、代码语言标签、callout 左条只能用这一个色,严禁多色,严禁 AI 紫/蓝渐变。
- 字体: `Geist`(正文)+ `Geist Mono`(代码),Google Fonts 引入,不用 Inter。标题 `letter-spacing: -0.01em`,正文 `max-width: 72ch`,`line-height: 1.7`。
- 圆角: 代码块 8px,callout/卡片 12px,全页一套,不混。
- 主题锁: 页面级跟 `prefers-color-scheme`,不提供中途翻转。
- 绝不: em-dash(用 `-`)、drop-shadow、霓虹色、AI 紫渐变、div 假截图、lorem ipsum、编造指标。

【版式】
- 顶栏 64px: 左项目名(取 `#` 一级标题),右"导出 PDF"按钮(`onclick="window.print()"`,带 class="no-print")。无 GitHub 链接、无版本号、无 locale 条。
- 左侧目录: `sticky; top:64px; width:240px`,从正文 `##`/`###` 自动生成,`###` 缩进。当前章节高亮用 IntersectionObserver(禁用 window.addEventListener('scroll'))。移动端 <768px 折叠成顶部抽屉。
- 主内容: 单栏 `max-width:860px; margin:0 auto`。章节间用 `border-t` + `py-12` 大间距组织,不堆卡片。

【板块 - 推荐结构,有内容才出,没内容不硬凑】
1. 概述 - 有项目简介/背景才出: tagline + 一段说明。
2. 技术架构 - 有架构/选型/模块才出: 代码块 + 组件关系(文字/表格,不强求画图)。
3. 快速上手 - 有安装/运行才出: 有序列表 + 代码块,自动分"安装""配置""运行"子节(###)。
4. API / 用法 - 有接口/配置才出: 表格(资源/参数/说明)或代码示例。
5. 目录结构 - 有目录树文字才出: <pre> 等宽块。
6. FAQ / 注意事项 - 有问答或注意才出: callout(青绿左条)。
- 标题层级: `#` -> 顶栏项目名 + 文档大标题;`##` -> 板块(进目录);`###` -> 子节(进目录缩进)。
- 只渲染用户实际出现的板块,用户没写的不生成、不编造。顺序按推荐,用户内容明显别的逻辑则跟随用户。

【打印(@media print)】
- 隐藏 .no-print 与 .toc-sidebar,主内容铺满取消 max-width,强制浅色(#fff 底 + #1A2332 字),代码块底 #F4F6F8。
- .section / pre / table 用 break-inside: avoid 防页中断裂,h2 用 break-after: avoid。
- a[href]::after 显示 URL,@page margin 18mm 16mm。

【交互纪律】
- 目录 scroll-spy 用 IntersectionObserver,rootMargin '-80px 0px -70% 0px'。
- viewport 用 min-h-[100dvh],不用 h-screen。
- 动效极轻(目录高亮、章节进入),prefers-reduced-motion: reduce 下降为静态。

【"好"长什么样】
- 冷月白底配青绿强调,左目录随滚动高亮,代码块带语言标签,callout 用青绿左条不堆卡片。
- 用户只写了"概述+快速上手"就只出这两个板块,干净不臃肿。

【"坏"长什么样 - 禁止】
- 用了 AI 紫渐变 hero 或 em-dash(—)。
- 用户没写 API 板块却编造了一堆假接口假指标(Jane Doe 效应)。
- 用 window.addEventListener('scroll') 做目录高亮,或用 h-screen。
- 纯白底 + 纯黑字,或页面中途翻转主题。
- 顶栏塞了 GitHub 链接 / 版本号 / locale 天气条。
