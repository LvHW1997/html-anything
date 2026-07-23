---
name: doc-whitepaper
zh_name: "技术白皮书(羊皮纸)"
en_name: "Whitepaper (Parchment)"
emoji: "📜"
description: "羊皮纸技术白皮书,衬线正文 + 左侧目录带搜索 + 章节 CHAPTER_编号 + 可打印 A4"
category: doc
scenario: engineering
aspect_hint: "长页面 + 可打印"
tags: ["doc", "whitepaper", "技术白皮书", "羊皮纸", "可打印", "editorial"]
---

【模板: 技术白皮书(羊皮纸 Parchment)】
【意图】给内部工程师评审用的技术白皮书/架构说明。羊皮纸美学:暖纸色底 + 衬线正文 + 橙/青双强调色 + 章节大编号 CHAPTER_01 + 左侧目录带搜索筛选。正式、可审计、可打印 A4。Reading this as: B2B 技术白皮书 for 工程师评审,with Parchment / Editorial aesthetic,leaning toward Iowan Old Style/宋体衬线 + SF Mono + 暖羊皮纸色板。

【硬性视觉签名 - 不许改】
- 画布: 羊皮纸 `#f3efe5` 底,纸面卡片 `#fffdf6`。暖调,不是冷白。
- 主文字 `#172127`(墨),次文字 `#58666c`,分割线 `#c9c4b8` / 强线 `#8e8a80`。
- 双强调色: 暖橙 `#d9652b`(主,橙色 soft 底 `#f5dfd1`)+ 青绿 `#087f88`(辅,青 soft 底 `#d9eeee`)。橙用于 eyebrow/chapter-no/toc 高亮/metric 数字/tag warn;青用于链接/callout 左条/card 顶条/tag 默认。两色分工明确,不混用,严禁 AI 紫。
- 字体: 衬线正文 `"Iowan Old Style","Songti SC","Noto Serif CJK SC","STSong",serif`(中文用宋体),`line-height: 1.72`。标签/编号/代码/技术字符用 SF Mono 等宽族。中文 nav/表用 `"Noto Sans CJK SC","PingFang SC"` sans。
- 背景纹理: `body:before` 一层极淡(0.3 opacity)的水平横纹 `repeating-linear-gradient`,像纸张纤维,固定定位不滚动。
- 全场无圆角(border-radius: 0),边框 `1px solid` 硬线,card 有 `0 4px 0` 极轻投影。
- 单一浅色主题(color-scheme: light),不提供深色翻转 - 羊皮纸就是浅色调子。
- 绝不: em-dash(用 `-`)、圆角、AI 紫渐变、div 假截图、lorem ipsum、编造指标。

【版式】
- 左侧目录 sidebar: `sticky; top:0; height:100vh; overflow:auto; width:286px`,1px 右边框,半透明纸色底。含: brand mark(48px 墨边框方块 + 橙色 5px 偏移投影,如 `HA`)+ 项目名 + 搜索框(筛选章节)+ 打印按钮 + toc(每条 `01` 橙色编号 + 章节名)+ side-note(版本/日期/单文件标识)。
- toc 条目: `grid-template-columns:28px 1fr`,编号橙 10px + 名字 12px sans,高亮 = 墨色 + 纸色底 + 左侧 2px 橙边。
- 主内容: `max-width:1120px; margin:0 auto; padding:36px 44px 110px`。
- cover 首屏: `min-height:92vh`,eyebrow(橙大写)+ 巨大衬线 h1(`clamp(48px,8vw,100px)`,负字距 `.06em`,副标题青色换行)+ lede(次色大字)+ cover-meta(4 列 metric 网格,1px 边框 gap 1px 制造分割线,每格橙数字 + 次色说明)。右上角竖排 `ARCH / 01` 装饰(强线色)。
- 章节 chapter: `padding:82px 0 30px; border-top:1px solid line`。chapter-head 用 `grid-template-columns:104px 1fr`:左 `CHAPTER_01` 橙色 Mono 编号,右巨衬线 h2(`clamp(32px,5vw,58px)`)+ chapter-intro(次色 17px)。
- 移动端 <980px: sidebar 变 fixed 抽屉(translateX 隐藏,menu-open 显示),右下角"目录"圆形按钮触发。

【板块 - 推荐结构,有内容才出,没内容不硬凑】
1. 执行摘要 - 有项目简介才出: chapter-intro + grid 卡片 + callout 核心判断。
2. 技术架构 - 有架构/选型才出: table(层/职责)+ 代码块 + callout warn。
3. 快速上手 - 有安装/运行才出: `###` 子节 + 代码块 + details/sequence 有序列表。
4. API / 用法 - 有接口/配置才出: table(命令/作用/示例)+ callout 提示。
5. 目录结构 - 有目录树才出: `<pre>` 等宽块。
6. FAQ / 注意事项 - 有问答才出: details 折叠或 callout warn。
- 标题层级: `#` -> cover 巨标题;`##` -> chapter(进目录,CHAPTER_编号,巨衬线 h2);`###` -> 子节(21px 衬线);`####` -> 小节(15px)。
- 只渲染用户实际出现的板块,用户没写的不生成、不编造。顺序按推荐,用户内容明显别的逻辑则跟随用户。

【组件库】
- card: 1px 边框 + 纸色底 + 右上角 36px×3px 顶条(默认青,`.accent` 橙)。grid-2/grid-3 网格。
- callout: 左 4px 边条 + soft 底。默认青(`.warn` 橙)。strong 跟随边条色。
- table: 1px 边框 + 纸色底,th 深底 `#ece8dd` + Mono 大写小号,td 次色。`table-wrap` 横向滚动。
- code: 行内 `#e9e4d8` 底 + `#075e65` 青。pre 深色块 `#182328` 底 + 浅色字。
- sequence: 编号有序列表,左 58px padding,`01/02` 橙色 Mono 序号。
- details/summary: 折叠区,summary 粗体可聚焦。
- tag: 1px currentColor 边框小标签,默认青/`.warn` 橙/`.ok` 绿。

【打印(@media print)】
- `@page A4 margin 14mm`。隐藏 sidebar/纹理。布局 block 铺满,padding 清零。
- cover `break-after: page`,chapter `break-before: page`(每章新页)。h2 26pt。
- card/table/pre/details 用 break-inside: avoid。a 去下划线变墨色。
- footer `break-before: page`。

【交互纪律】
- 目录高亮用"顶部穿越线 + 触底兜底"双判断:激活线视口 30% 处,取最后一个顶部已穿越的章节;滚到页底(scrollHeight-4)强制激活视口内最后一个可见章节。IntersectionObserver + 底部 1px 哨兵。禁用 window.addEventListener('scroll') 做高亮(原白皮书用 scroll 做进度条,本模板去掉进度条,只保留高亮)。
- 目录搜索: input 实时过滤 section(`.search-hidden` 隐藏不匹配项),不区分大小写匹配 textContent。
- 打印: sidebar 里"打印"按钮 + (可选)cover 打印入口,`print()`。
- 移动端抽屉: "目录"按钮 toggle `body.menu-open`,Esc 关闭,点链接自动关。
- viewport min-h-[100dvh],prefers-reduced-motion 下 scroll-behavior 降为 auto。

【"好"长什么样】
- 暖羊皮纸底配橙/青双强调,衬线正文有纸张纹理,cover 巨标题 + 4 列 metric,章节 CHAPTER_编号巨衬线,左侧目录带搜索随滚动高亮(滚到底尾部章节也能亮),card 顶条 + callout 边条,table Mono 大写表头。
- 用户只写了"执行摘要+API"就只出这两章,干净不臃肿。

【"坏"长什么样 - 禁止】
- 用了圆角、em-dash(—)、AI 紫渐变、深色模式翻转(羊皮纸禁深色)。
- 正文用 sans-serif 无衬线(失去白皮书的正式感),或用 Inter。
- 目录没有搜索/打印,或高亮只用 isIntersecting 滚到底尾部章节亮不起来。
- cover 没有 metric 网格(白皮书的"事实密度"签名)。
- 用户没写架构却编造一堆假分层假指标(Jane Doe 效应)。
- 用 window.addEventListener('scroll') 做目录高亮,或用 h-screen。
