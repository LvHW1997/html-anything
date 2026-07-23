---
name: doc-project-luengue
zh_name: "项目说明(冷月白)"
en_name: "Project Doc (Cold Moon)"
emoji: "📄"
description: "冷月白编辑杂志风项目说明文档,衬线大标题 + 左侧目录 + 打印导出,给工程师评审"
category: doc
scenario: engineering
aspect_hint: "长页面 + 可打印"
tags: ["doc", "project", "技术文档", "冷月白", "可打印", "editorial"]
---

【模板: 项目说明(冷月白 · Editorial)】
【意图】给内部工程师评审用的技术项目说明文档。不是纯文档样式 - 是编辑杂志风(Editorial / Magazine):衬线大标题、drop-cap 首段、pullquote、左侧带编号的目录页。有设计密度,且支持打印成 PDF。Reading this as: B2B 技术文档 for 工程师,with Editorial / Magazine aesthetic,leaning toward Noto Serif SC + Geist + Geist Mono + 冷月白色板。

【硬性视觉签名 - 不许改】
- 画布: 冷蓝灰白 `#F4F6F8`(浅色) / 月夜近黑 `#0E1419`(深色)。永远不用纯白 `#fff` 或纯黑 `#000`。
- 主文字 `#1A2332`(浅)/ `#E2E8F0`(深),次文字 `#5A6678` / `#94A3B8`,分割线 `#D6DCE4` / `#243040`。
- 唯一强调色: 月光青绿 `#0D9488`(浅底 `rgba(13,148,136,0.08)`)。用于:标题里的斜体强调字、eyebrow、目录高亮、代码语言标签、链接、callout 左条、drop-cap 首字母。严禁多色,严禁 AI 紫/蓝渐变。
- 字体三件套: `Noto Serif SC`(标题/lede/pullquote,衬线,杂志感)+ `Geist`(正文 sans)+ `Geist Mono`(代码/编号/技术字符)。Google Fonts 引入,不用 Inter。
- 排版: 标题 `letter-spacing: -0.02em`,正文 `max-width: 64ch`,`line-height: 1.7`。lede 段 drop-cap(首字母 4em 青绿浮动)。
- 圆角: 代码块 8px,callout 右侧 6px,导出按钮/主题按钮 6px。全页一套,不混,不全场直角。
- 主题: 双模式(浅/深),用 `[data-theme="dark"]` 属性切换。默认跟系统 `prefers-color-scheme`,顶栏提供"深色/浅色"切换按钮(☾/☀ 图标 + 文字),选择存 localStorage 记住。深色色板: 背景 `#0E1419`、surface `#161D24`、文字 `#E2E8F0`、次文字 `#94A3B8`、分割线 `#243040`、青绿提亮到 `#2DD4BF`(深底上更醒目,浅底仍 `#0D9488`)。打印时强制回浅色。
- 绝不: em-dash(用 `-`)、drop-shadow、霓虹色、AI 紫渐变、div 假截图、lorem ipsum、编造指标。

【版式】
- 顶栏(masthead)64px 吸顶: 左项目名(`<b>` 取 `#` 一级标题),右侧并排两个按钮 - "深色/浅色"主题切换(☾/☀ + 文字,id="theme-toggle")+ "导出 PDF"(`onclick="window.print()"`)。都带 class="no-print",裸边框悬停变青绿。无 GitHub 链接、无版本号、无 locale 条。masthead 字体小号大写带字距,像杂志刊头。
- 左侧目录: `sticky; top:80px; width:248px`,`max-height: calc(100dvh - 96px); overflow-y:auto`(目录超长时自身滚动,4px 细滚动条)。从正文 `##` 自动生成。做成"本期目录"页:每条带 `01/02` 等宽编号 + 衬线条目名 + 右侧小号编号,条目上下用 1px 分割线。当前章节高亮 = 青绿 + 左移 10px + 左侧 2px 青绿条。
- 布局: `width:100%; padding:0 24px`,目录与正文 `gap:80px`。不设 max-width 锁死,左右贴近边缘;正文段落靠 `max-width:64ch` 限宽(阅读行长),但代码块/表格/callout/pullquote **不限宽**,撑满正文列宽度(代码超长才横向滚动,正常长度直接铺开,右侧不留大片空白)。
- 主内容: hero(eyebrow + 衬线大标题含青绿斜体强调 + tagline)→ drop-cap lede 首段 → 各 `##` 板块。章节间用 `border-t` + `py-11` 大间距组织,不堆卡片。

【板块 - 推荐结构,有内容才出,没内容不硬凑】
1. 概述 - 有项目简介/背景才出: 一段说明,可放 pullquote 衬线大引言。
2. 技术架构 - 有架构/选型/模块才出: 代码块 + 组件关系(文字/表格,不强求画图)。
3. 快速上手 - 有安装/运行才出: `###` 子节(安装/配置/运行)+ 代码块。
4. API / 用法 - 有接口/配置才出: 表格(参数/说明)+ callout(青绿左条)。
5. 目录结构 - 有目录树文字才出: `<pre>` 等宽块。
6. FAQ / 注意事项 - 有问答或注意才出: callout(青绿左条)。
- 标题层级: `#` -> 顶栏项目名 + hero 大标题;`##` -> 板块(进目录,衬线 `## 编号` 形式,编号用 Geist Mono 小号上标青绿);`###` -> 子节(不进目录,Geist sans 18px)。
- 只渲染用户实际出现的板块,用户没写的不生成、不编造。顺序按推荐,用户内容明显别的逻辑则跟随用户。

【打印(@media print)】
- 隐藏 .no-print 与 .toc,布局 `display:block` 铺满,masthead 取消吸顶变静态。
- 强制浅色(#fff 底 + #1A2332 字),即便用户当前是深色状态也强制回浅色(覆盖 [data-theme="dark"] 的背景/文字/代码框)。所有 max-width 取消铺满。
- .section / pre / table / pullquote / callout 用 break-inside: avoid 防页中断裂,h2 用 break-after: avoid。
- a[href]::after 显示 URL,@page margin 18mm 16mm。

【交互纪律】
- 主题切换: 顶栏按钮 toggle `html[data-theme]`,localStorage 记忆,默认跟系统 prefers-color-scheme。打印强制浅色。
- 目录高亮用"顶部穿越线 + 触底兜底"双判断:激活线在视口 30% 处,取最后一个顶部已穿越该线的章节;滚到页底(scrollHeight-4)时强制激活视口内最后一个可见章节,保证尾部章节(05/06)能亮起。用 IntersectionObserver 触发重算 + 底部 1px 哨兵元素保证触底必触发。禁用 window.addEventListener('scroll')。
- 目录区 `max-height` + `overflow-y:auto` 自身滚动,不依赖整页滚到底。
- viewport 用 min-h-[100dvh],不用 h-screen。html 用 scroll-behavior: smooth,section 用 scroll-margin-top: 80px 防吸顶遮挡。
- 动效极轻(目录高亮过渡、主题切换),prefers-reduced-motion: reduce 下 scroll-behavior 降为 auto。

【"好"长什么样】
- 冷月白底配青绿强调,衬线大标题带青绿斜体字,leed drop-cap 首字母,左目录带编号随滚动高亮(滚到底尾部章节也能亮),代码块带语言标签,callout 用青绿左条不堆卡片。
- 用户只写了"概述+快速上手"就只出这两个板块,干净不臃肿。

【"坏"长什么样 - 禁止】
- 用了 AI 紫渐变 hero 或 em-dash(—)。
- 用 Geist 一种字体撑全场,没有衬线杂志感(那就退化成普通技术文档)。
- 目录高亮只用 IntersectionObserver isIntersecting,滚到底尾部章节亮不起来。
- 用 window.addEventListener('scroll') 做目录高亮,或用 h-screen。
- 用户没写 API 板块却编造了一堆假接口假指标(Jane Doe 效应)。
- 纯白底 + 纯黑字,或页面中途翻转主题。
- 顶栏塞了 GitHub 链接 / 版本号 / locale 天气条。
