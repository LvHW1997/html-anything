---
name: doc-aurora
zh_name: "项目说明(极光暖光)"
en_name: "Project Doc (Aurora)"
emoji: "🌌"
description: "极光暖光项目说明文档,双层 mesh 缓动 + 衬线大标题 + 左侧目录 + 打印导出,给工程师评审"
category: doc
scenario: engineering
aspect_hint: "长页面 + 可打印"
tags: ["doc", "project", "技术文档", "极光", "aurora", "可打印", "editorial"]
---

【模板: 项目说明(极光暖光 · Aurora / Mesh)】
【意图】给内部工程师评审用的技术项目说明文档。极光暖光美学:暖羊皮底 + 双层 mesh 极光缓动飘移 + 衬线(Fraunces)大标题 + 右侧磨砂玻璃引语卡 + 三旋钮用编辑分割线 + 巨字收尾。光先于形,暖而不躁,且支持打印成 PDF。Reading this as: B2B 技术文档 for 工程师,with Aurora / Mesh aesthetic,leaning toward Fraunces 可变衬线 + Geist + Geist Mono + 暖羊皮 + teal/珊瑚/蜂蜜极光色板。

【硬性视觉签名 - 不许改】
- 画布: 暖羊皮 `#FBFAF6` 浅底,永远是暖调浅色,不用纯白 `#fff`,不提供深色翻转(暖光就是浅色调子,翻转会毁掉 mesh 通透感)。
- 主文字 `#1B242E`,次文字 `#5C6B78`,分割线 `#E4E0D6`。
- 强调色: 青绿 `#0D7C7C`(主,soft 底 `rgba(13,124,124,.08)`)。mesh 用四色 radial blob:teal `rgba(45,212,191,.22)` + 珊瑚 `rgba(244,162,140,.20)` + 深青 `rgba(13,124,124,.16)` + 蜂蜜 `rgba(233,196,106,.16)`。四色同属暖光系,严禁 AI 紫/蓝渐变。
- 字体: `Fraunces` 可变衬线(标题/lede/旋钮大数字/收尾巨字,opsz 光学尺寸大字 120-144)+ `Geist`(正文 sans)+ `Geist Mono`(技术字符/标签)。Google Fonts 引入,不用 Inter。
- 极光 mesh: `position:fixed; inset:0; z-index:0; pointer-events:none`,双层 `::before`/`::after` radial gradient blob,各反向缓动飘移(26s / 32s alternate),`filter: blur(6px)`。reduced-motion 停止飘移,reduced-transparency 直接隐藏 mesh 回纯暖底。正文 `.wrap` `z-index:1` 浮在 mesh 上。
- 玻璃卡(可选,用于 hero 引语/侧栏卡片):`backdrop-filter: blur(18px) saturate(140%)` + 半透白 `rgba(255,255,255,.55)` + inner highlight `inset 0 1px 0 rgba(255,255,255,.8)` + 软投影 `0 20px 50px -28px`。圆角 20px。reduced-transparency 回纯白底。
- 排版: 衬线标题 `letter-spacing: -0.025em`,正文 `max-width: 64ch`,`line-height: 1.65`。
- 圆角: 玻璃卡 20px,芯片标签 999px(药丸),其余直角或无。一套圆角体系,不混。
- 主题: 单一浅色(color-scheme: light),不提供深色翻转。打印时 mesh 隐藏。
- 绝不: em-dash(用 `-`)、深色翻转、AI 紫渐变、div 假截图、lorem ipsum、编造指标。

【版式】
- 顶栏(masthead)吸顶: 暖底带 1px 下分割线,左项目名(`<b>` 取 `#` 一级标题),右侧并排"导出 PDF"按钮(`onclick="window.print()"`,class="no-print")。可选"目录"移动端按钮。无 GitHub 链接、无版本号。
- 左侧目录: `sticky; top:80px; width:248px`,`max-height: calc(100dvh - 96px); overflow-y:auto`。做成编辑目录:每条衬线条目名 + 右侧小号编号,条目上下 1px 分割线。当前章节高亮 = 青绿 + 左移 + 左侧 2px 青绿条。
- 布局: `width:100%; padding:0 24px`,目录与正文 `gap:80px`。正文段落 `max-width:64ch`,代码块/表格/callout/pullquote 不限宽撑满正文列。
- 主内容: hero(eyebrow + 衬线大标题含青绿强调字 + lede,右侧可选磨砂玻璃引语卡)→ 各 `##` 板块。章节间用 `border-t` + 大间距组织。三旋钮区(若内容有指标/参数)用三列编辑分割线 + 56px 衬线大数字 + 进度条,不是卡片。收尾用衬线巨字 pullquote(30px+)。

【板块 - 推荐结构,有内容才出,没内容不硬凑】
1. 概述 - 有项目简介/背景才出: 一段说明,可放磨砂玻璃引语卡或 pullquote。
2. 技术架构 - 有架构/选型/模块才出: 代码块 + 组件关系(文字/表格)。
3. 快速上手 - 有安装/运行才出: `###` 子节 + 代码块 + details/sequence 折叠。
4. API / 用法 - 有接口/配置才出: 表格 + callout(青绿左条)。
5. 目录结构 - 有目录树文字才出: `<pre>` 等宽块。
6. FAQ / 注意事项 - 有问答或注意才出: callout 或 details。
- 标题层级: `#` -> 顶栏项目名 + hero 大标题;`##` -> 板块(进目录,衬线,编号用 Mono 小号青绿);`###` -> 子节。
- 只渲染用户实际出现的板块,用户没写的不生成、不编造。顺序按推荐,用户内容明显别的逻辑则跟随用户。

【组件库】
- glass 卡: 磨砂玻璃引语/侧栏,见硬签名。
- pullquote: 衬线大引言,青绿强调字,顶部 1px 分割线。
- callout: 左 2px 青绿条 + soft 底。
- sequence: 编号有序列表,Mono 序号。
- details/summary: 折叠,衬线 summary。
- table: 1px 分割线,th Mono 大写小号。
- code: pre 浅 surface 底 + 1px 边框 + 语言标签。

【打印(@media print)】
- 隐藏 .no-print 与 .toc 与 .mesh(mesh 是 fixed 装饰,打印必须隐藏否则糊底)。布局 `display:block` 铺满,masthead 取消吸顶变静态。
- 强制暖浅色(#fff 底 + #1B242E 字),所有 max-width 取消。玻璃卡打印回纯白底(去 backdrop-filter)。
- .section / pre / table / pullquote / callout 用 break-inside: avoid,h2 break-after: avoid。
- a[href]::after 显示 URL,@page margin 18mm 16mm。

【交互纪律】
- 目录高亮用"顶部穿越线 + 触底兜底"双判断:激活线视口 30% 处,取最后一个顶部已穿越的章节;滚到页底(scrollHeight-4)强制激活视口内最后一个可见章节。IntersectionObserver 触发重算 + 底部 1px 哨兵。禁用 window.addEventListener('scroll')。
- 目录区 `max-height` + `overflow-y:auto` 自身滚动。
- 目录搜索(可选):input 实时过滤 section,`.search-hidden` 隐藏不匹配项。
- 移动端抽屉:<980px 目录变 fixed 抽屉,右下角"目录"按钮 toggle `body.menu-open`,Esc 关,点链接自动关。
- viewport 用 min-h-[100dvh],不用 h-screen。html scroll-behavior: smooth,section scroll-margin-top: 80px。
- mesh 飘移动效极轻,prefers-reduced-motion: reduce 下停止飘移,prefers-reduced-transparency 下隐藏 mesh 回纯暖底。

【"好"长什么样】
- 暖羊皮底 + 缓动极光 mesh 透出 teal/珊瑚/蜂蜜,衬线大标题带青绿强调字,hero 右侧磨砂玻璃引语卡,三旋钮用编辑分割线 + 衬线大数字,收尾衬线巨字 pullquote,左目录随滚动高亮(滚到底尾部章节也能亮)。
- 用户只写了"概述+快速上手"就只出这两个板块,干净不臃肿。

【"坏"长什么样 - 禁止】
- 用了 AI 紫渐变 mesh 或 em-dash(—)。
- 正文用 sans-serif 无衬线(失去暖光衬线的编辑感),或用 Inter。
- 用深色翻转(暖光禁深色)。
- mesh 静止不动却没在 reduced-motion 处理(半残动效),或 mesh 太抢眼盖过正文。
- 目录高亮只用 IntersectionObserver isIntersecting,滚到底尾部章节亮不起来。
- 用 window.addEventListener('scroll') 做目录高亮,或用 h-screen。
- 用户没写架构却编造一堆假分层假指标(Jane Doe 效应)。
- 打印没隐藏 mesh,糊底不可读。
