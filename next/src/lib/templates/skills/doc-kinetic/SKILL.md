---
name: doc-kinetic
zh_name: "项目说明(动态排版)"
en_name: "Project Doc (Kinetic)"
emoji: "🗯️"
description: "动态排版项目说明文档,超大显示字 + 巨型禁令清单 + 左侧目录 + 打印导出,给工程师评审"
category: doc
scenario: engineering
aspect_hint: "长页面 + 可打印"
tags: ["doc", "project", "技术文档", "动态排版", "kinetic", "可打印", "editorial"]
---

【模板: 项目说明(动态排版 · Kinetic Typography)】
【意图】给内部工程师评审用的技术项目说明文档。动态排版美学:排版即视觉主角 - 超大显示字(Bricolage Grotesque 可变)、巨型禁令清单、超大旋钮数字、衬线收尾巨字。暖纸底配单红强调,克制不躁。降配版:保留巨字 + 禁令清单的张力,去掉跑马灯和 scramble 解码这类干扰阅读的动效(文档要读,不是 landing 要炫)。且支持打印成 PDF。Reading this as: B2B 技术文档 for 工程师,with Kinetic Typography aesthetic(降配),leaning toward Bricolage Grotesque 可变 + Geist Mono + 暖纸 + 单一红强调。

【硬性视觉签名 - 不许改】
- 画布: 暖纸 `#F4F1EA` 浅底,暖调不用纯白。不提供深色翻转(暖纸 + 巨字是浅色调子,翻转毁掉墨色张力)。
- 主文字 `#16120E`,次文字 `#6E665B`,分割线 `#DDD6C8`。
- 唯一强调色: 砖红 `#C0392B`。用于:hero tag、标题强调字、禁令 ✕、旋钮 `/10` 上标、收尾数字、链接。严禁多色,严禁 AI 紫渐变。
- 字体: `Bricolage Grotesque` 可变(标题/旋钮大数字/收尾巨字,opsz 96,字重跨度 400/600/800)+ `Geist Mono`(tag/标签/技术字符)。Google Fonts 引入,不用 Inter。
- 字号反差: hero h1 `clamp(56px, 13vw, 168px)` 字重 800 + 正文 16px 字重 400,极端对比。旋钮数字 `clamp(72px, 11vw, 132px)`。收尾 `clamp(48px, 8vw, 104px)`。这是动态排版的命,字号不拉开就退化成普通大标题。
- 标题全大写 + 负字距: hero h1 `letter-spacing: -0.04em`。小标签用 Mono。
- 圆角: 全直角(border-radius: 0),1px/2px 硬线分割,不圆角。一套形状锁。
- 主题: 单一浅色(color-scheme: light),不提供深色翻转。
- 绝不: em-dash(用 `-`)、深色翻转、AI 紫渐变、跑马灯、scramble 解码(降配移除)、div 假截图、lorem ipsum、编造指标。

【版式】
- 顶栏(masthead)吸顶: 暖纸底带 1px 下分割线,左项目名 Mono(`<b>` 取 `#` 一级标题),右侧"导出 PDF"按钮(`onclick="window.print()"`,class="no-print")。无 GitHub 链接、无版本号。
- 左侧目录: `sticky; top:80px; width:248px`,`max-height + overflow-y:auto`。条目用 Mono 小号 + 衬线/大字名,1px 分割线,高亮 = 砖红 + 左移 + 左侧 2px 砖红条。
- 布局: `width:100%; padding:0 24px`,目录与正文 `gap:64px`。正文段落 `max-width:64ch`,代码块/表格/禁令清单不限宽撑满。
- 主内容: hero(Mono tag `$ ...` + 超大标题 + lede)→ 各 `##` 板块。三旋钮区(若内容有指标/参数)用三列分割线 + 132px 巨型数字 + `/10` 砖红上标。禁令清单(若内容有注意事项/规范)用 2 列大字带 ✕ 清单,字号 `clamp(22px, 3vw, 32px)`。收尾用 `exit 0` 衬线巨字。

【板块 - 推荐结构,有内容才出,没内容不硬凑】
1. 概述 - 有项目简介/背景才出: 一段说明,可放巨型禁令清单(注意事项/红线)。
2. 技术架构 - 有架构/选型/模块才出: 代码块 + 组件关系(文字/表格)。
3. 快速上手 - 有安装/运行才出: `###` 子节 + 代码块 + details/sequence。
4. API / 用法 - 有接口/配置才出: 表格 + callout。
5. 目录结构 - 有目录树文字才出: `<pre>` 等宽块。
6. FAQ / 注意事项 - 有问答或注意才出: 巨型禁令清单或 callout。
- 标题层级: `#` -> 顶栏项目名 + hero 大标题;`##` -> 板块(进目录,大字,编号 Mono 小号砖红);`###` -> 子节。
- 只渲染用户实际出现的板块,用户没写的不生成、不编造。顺序按推荐,用户内容明显别的逻辑则跟随用户。

【组件库】
- ban-list(禁令清单): 2 列大字带 ✕,字号 22-32px,1px 分割线。动态排版的"事实密度"签名,用于注意事项/红线/禁令。有内容才出。
- dials(指标/旋钮): 三列分割线 + 132px 巨型数字 + `/10` 上标 + 说明。用于项目指标/参数,有才出。
- callout: 左 2px 砖红条 + soft 底。
- sequence: 编号有序列表,Mono 序号。
- details/summary: 折叠。
- table: 1px 分割线,th Mono 大写小号。
- code: pre 浅 surface 底 + 1px 边框 + 语言标签。

【打印(@media print)】
- 隐藏 .no-print 与 .toc。布局 `display:block` 铺满,masthead 取消吸顶变静态。
- 强制暖浅色(#fff 底 + #16120E 字),所有 max-width 取消。巨型字号打印时适度收小(h1 收到 ~56pt,旋钮/收尾收到 ~48pt 防溢出 A4)。
- .section / pre / table / ban-list 用 break-inside: avoid,h2 break-after: avoid。
- a[href]::after 显示 URL,@page margin 18mm 16mm。

【交互纪律】
- 目录高亮用"顶部穿越线 + 触底兜底"双判断:激活线视口 30% 处,取最后一个顶部已穿越的章节;滚到页底(scrollHeight-4)强制激活视口内最后一个可见章节。IntersectionObserver 触发重算 + 底部 1px 哨兵。禁用 window.addEventListener('scroll')。
- 目录区 `max-height` + `overflow-y:auto` 自身滚动。
- 目录搜索(可选):input 实时过滤 section,`.search-hidden` 隐藏不匹配项。
- 移动端抽屉:<980px 目录变 fixed 抽屉,右下角"目录"按钮 toggle `body.menu-open`,Esc 关,点链接自动关。
- viewport 用 min-h-[100dvh],不用 h-screen。html scroll-behavior: smooth,section scroll-margin-top: 80px。
- 降配:无跑马灯、无 scramble 解码。动效仅目录高亮过渡。prefers-reduced-motion: reduce 下 scroll-behavior 降为 auto。

【"好"长什么样】
- 暖纸底配砖红强调,hero 超大显示字有张力,三旋钮用 132px 巨型数字 + `/10` 上标,注意事项用 2 列大字禁令清单(✕ 砖红),收尾 `exit 0` 衬线巨字,左目录随滚动高亮(滚到底尾部章节也能亮)。
- 用户只写了"概述+快速上手"就只出这两个板块,干净不臃肿。

【"坏"长什么样 - 禁止】
- 用了跑马灯 / scramble 解码(降配已移除,文档要读不是 landing 要炫)、AI 紫渐变、em-dash(—)。
- 字号没拉开(旋钮/标题不够大,退化成普通文档)。
- 正文用衬线或 Inter(失去 Bricolage 可变字的动态感)。
- 用深色翻转(暖纸禁深色)。
- 目录高亮只用 IntersectionObserver isIntersecting,滚到底尾部章节亮不起来。
- 用 window.addEventListener('scroll') 做目录高亮,或用 h-screen。
- 用户没写注意事项却硬塞禁令清单,或没写架构却编造一堆假分层假指标(Jane Doe 效应)。
- 巨型字号打印溢出 A4(打印时没收小)。
