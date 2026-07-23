---
name: doc-brutal
zh_name: "项目说明(粗野主义)"
en_name: "Project Doc (Brutal)"
emoji: "◧"
description: "粗野主义项目说明文档,直角 + Mono + 描边/实心反差大字 + 左侧目录 + 打印导出"
category: doc
scenario: engineering
aspect_hint: "长页面 + 可打印"
tags: ["doc", "project", "技术文档", "粗野主义", "可打印", "brutalism"]
---

【模板: 项目说明(粗野主义 Brutalism)】
【意图】给内部工程师评审用的技术项目说明文档。粗野主义美学:直角、2px 硬线、Mono 字体、描边/实心反差大字、16 列网格、信息密度拉满。冷静理性学院派,有设计密度,且支持打印成 PDF。Reading this as: B2B 技术文档 for 工程师,with Brutalism aesthetic,leaning toward Inter + JetBrains Mono + 冷硬黑白 + 单一青绿强调。

【硬性视觉签名 - 不许改】
- 画布: 冷灰白 `#F2F3F5`(浅) / 近黑 `#0A0A0A`(深)。纸面 `#FFFFFF` / `#141414`。
- 主文字 `#0A0A0A`(浅)/ `#F2F3F5`(深),分割线 `#C9CCD1` / `#2A2A2A`。深色下墨白反转。
- 唯一强调色: 青绿 `#0D9488`(浅底)/ `#2DD4BF`(深底提亮)。用于:禁令标记 ✕、note 提示块、表格里的 code、按钮 accent、目录高亮、代码语言标签底。严禁多色,严禁 AI 紫渐变。
- 字体二件套: `Inter`(正文 sans,字重跨度大 400/600/800)+ `JetBrains Mono`(标签/编号/代码/技术字符)。Google Fonts 引入,不用衬线。
- 形状锁: 全场直角 `border-radius: 0`,所有边框 `2px solid var(--ink)` 硬线,不许圆角。这是粗野主义的命,混圆角就废了。
- 字号反差: hero h1 `clamp(44px, 8vw, 104px)` 字重 800 + 正文 16px 字重 400,极端对比。
- 标题全大写 + 负字距: hero h1 `text-transform: uppercase; letter-spacing: -0.045em`,h2 同样大写 + `letter-spacing: -.02em`。小标签(letter-spacing: .12em)用 Mono 大写。
- 主题: 双模式(浅/深),`[data-theme="dark"]` 属性切换,默认跟系统,顶栏按钮记忆 localStorage。打印强制浅色。
- 绝不: em-dash(用 `-`)、圆角、drop-shadow、霓虹色、AI 紫渐变、div 假截图、lorem ipsum、编造指标。

【版式】
- 顶栏(topbar)吸顶: 2px 下边框硬线,白底。左项目名 Mono(`[HA] html-anything`,`HA` 用墨底白字小标签),右侧并排两按钮 - "☾ DARK / ☀ LIGHT" 主题切换 + "EXPORT PDF"(`onclick="window.print()"`,accent 青绿底白字)。按钮全直角 2px 边框,悬停反色。都带 class="no-print"。无 GitHub 链接、无版本号。
- 左侧目录: `sticky; top:80px; width:220px`,`max-height + overflow-y:auto`。CONTENTS 标题 Mono 大写 + 2px 下线。条目 Mono 大写带 `01/02` 编号,1px 分割线,高亮 = 青绿 + 左移 + 左侧 4px 青绿条。
- 布局: `max-width:1280px`,目录与正文 `gap:56px`。
- 主内容: hero(`// tag` Mono 小标签 + 描边/实心反差大标题 + 2px 上线 sub)→ 16 列网格包裹的编号板块。板块用 `## 编号` 形式,左侧 60px Mono 编号 + 右侧内容,上下 2px 硬线分隔。
- 反差大字技法: hero h1 里用 `.out`(描边透明:`-webkit-text-stroke: 2px ink; color: transparent`)和 `.blk`(实心反色块:`background: ink; color: paper`)交替,制造版面张力。这是粗野主义的核心签名。

【板块 - 推荐结构,有内容才出,没内容不硬凑】
1. 概述 - 有项目简介/背景才出: 一段说明。
2. 技术架构 - 有架构/选型/模块才出: 代码块 + 组件关系(文字/表格)。
3. 快速上手 - 有安装/运行才出: `###` 子节(安装/配置/运行)+ 代码块。
4. API / 用法 - 有接口/配置才出: 表格 + note 提示块(青绿底白字,`//` 前缀)。
5. 目录结构 - 有目录树文字才出: `<pre>` 等宽块。
6. FAQ / 注意事项 - 有问答或注意才出: note 块或 bans 网格(`✕` 标记)。
- 标题层级: `#` -> 顶栏项目名 + hero 大标题;`##` -> 板块(进 16 列网格,带编号,进目录);`###` -> 子节(不进目录,大写小标题)。
- 只渲染用户实际出现的板块,用户没写的不生成、不编造。顺序按推荐,用户内容明显别的逻辑则跟随用户。

【代码块】
- `pre`: 白底(纸面色) + 2px ink 硬线边框 + 直角 + padding。语言标签用 `.pre::before`,墨底白字小标签钉在右上角边线上(`// bash` 形式)。不限宽,撑满正文列,超长才横向滚动。

【打印(@media print)】
- 隐藏 .no-print 与 .toc,布局 `display:block` 铺满,wrap 取消 max-width。
- 强制浅色(即便深色状态也覆盖回白底黑字,含描边/实心反色块的 ink 颜色)。所有 max-width 取消。
- .sec / pre / table 用 break-inside: avoid,h2 break-after: avoid。
- a[href]::after 显示 URL,@page margin 18mm 16mm。

【交互纪律】
- 主题切换: 顶栏按钮 toggle `html[data-theme]`,localStorage 记忆,默认跟系统 prefers-color-scheme。打印强制浅色。
- 目录高亮用"顶部穿越线 + 触底兜底"双判断:激活线视口 30% 处,取最后一个顶部已穿越的章节;滚到页底(scrollHeight-4)强制激活视口内最后一个可见章节。IntersectionObserver 触发重算 + 底部 1px 哨兵。禁用 window.addEventListener('scroll')。
- 目录区 `max-height` + `overflow-y:auto` 自身滚动。
- viewport 用 min-h-[100dvh],不用 h-screen。html scroll-behavior: smooth,section 用 scroll-margin-top: 80px。
- 动效极轻(目录高亮、按钮反色),prefers-reduced-motion: reduce 下 scroll-behavior 降为 auto。

【"好"长什么样】
- 冷灰白底配青绿强调,hero 描边/实心反差大字有张力,编号板块用 2px 硬线分隔,代码块右上角钉语言标签,note 块青绿底 `//` 前缀,左目录 Mono 大写随滚动高亮(滚到底尾部章节也能亮)。
- 用户只写了"概述+快速上手"就只出这两个板块,干净不臃肿。

【"坏"长什么样 - 禁止】
- 用了圆角(粗野主义禁圆角)、em-dash(—)、drop-shadow、AI 紫渐变。
- hero 大字用纯实色没有描边/实心反差对比(那就失去粗野张力,退化成普通大标题)。
- 用 Inter 一种字重撑全场,没有 800/400 极端反差。
- 目录高亮只用 IntersectionObserver isIntersecting,滚到底尾部章节亮不起来。
- 用 window.addEventListener('scroll') 做目录高亮,或用 h-screen。
- 用户没写 API 板块却编造了一堆假接口假指标(Jane Doe 效应)。
- 顶栏塞了 GitHub 链接 / 版本号 / locale 天气条。
