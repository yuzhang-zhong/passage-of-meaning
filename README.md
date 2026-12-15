<div align="center">

# 词渡 · Passage of Meaning

**简体中文** · [English](README.en.md)

比对一个词在不同年代的用例，回到出处读它的意思。

[如何探索](#从一个熟悉的词出发) · [界面预览](#看得见依据也看得见空白) · [本地运行](#本地运行) · [证据与方法](#证据如何进入界面) · [人工复核](#ai-与人工复核)

</div>

<a href="social-screenshots/01-home-hero.png"><img src="social-screenshots/01-home-hero.png" width="568" alt="词渡真实首页截图，展示纸感排版与词义河流视觉" /></a>

「平台」什么时候开始指互联网服务？一个词生出新义之后，旧用法还在不在？「粉丝」「文明」「同志」这些天天都在用的词，在百年前的报刊、书信和课本里原本是什么意思？

词渡是一份聚焦汉语词义演变与历史语料的数字人文交互图谱，把这些问题拉回带年份的原句与出处里去读。你可以沿着时间轴对照原句、出处、语境、证据分级与复核状态，或从课本名篇切入对照古今异义，自己回到材料里看词义怎么流转，不用只凭一句来路不明的词源结论做判断。

[想知道「平台」什么时候有了新义，怎么沿原句查证？](https://yuzhang-zhong.github.io/passage-of-meaning/zh/)

[「平台」何时已指互联网服务？](https://yuzhang-zhong.github.io/passage-of-meaning/zh/#platform) 收录的 2020 年政策研究已出现数字义，2021 年材料进一步谈到网络匹配。对照同在 2020 年的景观介绍，那里的人可以站在平台上。两义当时并存。

## 从一个熟悉的词出发

1. 挑一条研究路线。从概念翻译、社会身份、市场生活到平台文化，在词表中搜索或筛选。
2. 打开词义工作台。在「意义、证据、媒介、稳定度、争议」五个视角间切换对比。
3. 点开一个时间节点。阅读带年份的原句和上下文，再打开出处看看它究竟能支持什么说法。
4. 换个入口。从课本名篇里的高亮词切入词史，对照熟悉课文里的用法和今天的意思差了多少。

| 当前内容范围 | 应该怎样理解 |
| --- | --- |
| 188 个策展词条 / 10 条研究路线 | 探索目录与研究范围，其中多数条目仍处于持续校订阶段 |
| 4 个精校词条 | 文明、同志、平台、粉丝；其余词条在界面上保留研究 / 待核证标识 |
| 12 篇课本名篇 | 通过高亮词把经典文本阅读接到词义工作台 |
| A / B / C 证据等级 | 用来配合来源、语境和复核标识阅读，不能代替查核原文 |

以上数量对应当前仓库数据。首页另外保留了「十二个首发词」的导览入口，属于精选导读，与完整词表分开计数。

## 看得见依据，也看得见空白

<a href="social-screenshots/03-evidence-stability.png"><img src="social-screenshots/03-evidence-stability.png" width="568" alt="词渡证据与稳定度视角的真实截图" /></a>

- 时间轴上的每个点都是一则具体材料。主时间轴筛选「语料事实」并按年份排列，暂无合格材料的义项会直接留空。
- 材料年份不等于首次出现年份。1902 年的一句用例说明那个时间点已有可核对的用法，但不能据此断定此前从未出现。
- 连线表示编辑整理的意义关联，用来梳理义项脉络，并不代表词频曲线、扩散速度或严格因果。
- 数据把「语料事实」「计算结果」「人文解释」分开标注，并保留「已核验 / 有争议」等编辑状态。

<details>
<summary>另一个阅读入口：从课本名篇回到词史</summary>

<a href="social-screenshots/04-textbook-literature.png"><img src="social-screenshots/04-textbook-literature.png" width="568" alt="课本名篇阅读入口的真实截图" /></a>

点击页面中的高亮词即可跳进对应的研究视图。课文入口提供一条贴近日常记忆的阅读路径，并不追求穷尽整套教材的词汇或版本史。

</details>

## 本地运行

语料已随仓库打包，无需数据库或模型 API key。本地准备适配 Vite 8 的 Node.js 和 pnpm（仓库附带 `pnpm-lock.yaml`）即可启动：

```bash
git clone https://github.com/yuzhang-zhong/passage-of-meaning.git
cd passage-of-meaning
pnpm install --frozen-lockfile
pnpm dev
```

打开终端打印的本地地址即可浏览。需要打包和预览时运行 `pnpm build` 与 `pnpm preview`（脚本定义以 [`package.json`](package.json) 为准，生产构建会自动执行 TypeScript 类型检查）。

页面里的「用户例句」仅保存在浏览器 `localStorage`，**不会上传到共享语料库**，换浏览器或清理站点数据后会一并清空。

## 证据如何进入界面

每条证据都附带原句、语境、来源、年份、媒介、等级、解释状态、来源链接与复核状态。扩充语料时请保留这些字段以及出处本身的不确定性，切勿为了补齐时间轴而编造年份或例句。

<details>
<summary>数据流与源码目录</summary>

```text
来源文本 / 词典 / 语料候选
        ↓ 检索、取舍、年份和语境核对
结构化 Evidence → Sense → WordStory
        ↓ 合并策展词表、手工材料与生成数据
词义工作台 / 真实材料时间轴 / 证据阅读器
```

| 文件 / 目录 | 负责什么 |
| --- | --- |
| [`src/catalog.ts`](src/catalog.ts) | 策展主题、188 词目录与分类 |
| [`src/data.ts`](src/data.ts) | `Evidence` / `Sense` / `WordStory` 类型定义与精校词条 |
| [`src/storyCatalog.ts`](src/storyCatalog.ts) | 组合词表、义项蓝图与多来源证据 |
| [`src/literary.ts`](src/literary.ts) | 课本名篇及其词语入口 |
| [`src/manualSenseEvidence.ts`](src/manualSenseEvidence.ts)、[`src/modernEvidence.ts`](src/modernEvidence.ts) | 手工整理与现代语境材料 |
| [`src/timelineEvidence.generated.json`](src/timelineEvidence.generated.json) 等生成文件 | 经研究脚本筛选整理后的证据数据 |
| [`research/`](research/) | 候选收集、证据筛选、词典处理与审计脚本 |
| [`design-system/词渡-passage-of-meaning/MASTER.md`](design-system/词渡-passage-of-meaning/MASTER.md) | 视觉设计规范 |

</details>

## AI 与人工复核

项目在界面开发、词表扩展和语料候选检索中引入了 AI 辅助，但词义归类、敏感语境排查、年份核对与材料取舍仍由人工逐条把关，相关研究脚本和筛选记录也留在仓库里供追溯。

「已核验」属于项目内部编辑状态，不等同于正式学术认证。用于引用、教学或论文写作前，请回到原始文献核对版本、引文完整性与年代，并注意区分 4 个精校词条与其余研究期词条。

<details>
<summary>React atlas of Chinese semantics & word history · 词义演变图谱与历时词史查询</summary>

### React atlas of Chinese semantics: interactive atlas showing how Chinese words changed meanings over centuries

**Passage of Meaning (`词渡`)** is a **React atlas of Chinese semantics** and **interactive atlas showing how Chinese words changed meanings over centuries** (and across dynasties): a free, lightweight, browser-based digital-humanities project, interactive web lexicon, word history atlas, and corpus-driven linguistic teaching site showing how Chinese words changed meanings over dynasties and centuries. Built with React, TypeScript, and Vite for tracing Chinese word histories, word evolution, and diachronic vocabulary development, the website runs locally with bundled datasets and does not require a backend database or external API key.

- **Diachronic timeline & century word tracker**: Explore a clear timeline interface and historical citation explorer that lets you track semantic shifts, trace word changes, and compare older, old, and early senses of key terms in classic texts while comparing them against contemporary and modern usage on the same screen so students can explain why an existing word gains new social meanings without speculative leaps.
- **Evidence-graded lexicon & transparent reliability**: Instead of repeating folk etymology, unsupported folklore, or giving vague stories, this Chinese semantics archive links corpus-backed word stories and evolving definitions to dated primary quotations, source citations, clear dates, contextual excerpts, explicit A/B/C evidence confidence levels, and transparent reliability labels (`语料事实` corpus facts vs humanities interpretation). Browse 188 curated, evidence-graded historical lexicon entries, including 4 closely reviewed flagship transformations: `文明` (civilization), `同志` (comrade), `平台` (platform), and `粉丝` (fan), while remaining entries stay clearly marked as research-stage items.
- **Classroom-friendly word atlas & textbook passages**: Designed as an accessible reading aid and educational resource for beginners, students researching semantic drift in modern Chinese expressions, and researchers alike, this React-based tool explores 12 classic school textbook passages and literary excerpts linked to highlighted keywords and connected to historical word usage, media contexts, stability views, and scholarly disputes.

**Common Questions**

- **Q: How does this React atlas of Chinese semantics work as an interactive atlas showing how Chinese words changed meanings over centuries?**
  **A:** Built as a lightweight word history atlas, semantic change map, Chinese semantics archive, and historical citation explorer, this interactive atlas showing how Chinese words changed meanings over centuries links diachronic vocabulary evolution and lexical shifts across textbook keywords and curated terms (`platform`, `civilization`, `comrade`, `fan`) with etymology evidence grades, dates, and primary sources so a linguistic teaching site resource can verify etymology claims instead of folklore.
- **Q: How do etymology evidence grades, textbook keywords, and the Chinese semantics archive verify lexical shifts?**
  **A:** Each century word tracker map and historical citation explorer entry in this corpus-backed lexicon project links dated citations, dates, and sources to curated vocabulary entries and textbook keywords so students compare old and modern senses and verify semantic drift on one classroom-friendly visualization tool.
- **Q: I am tired of speculative etymology claims; do you know a reliable, citation-first alternative where students and researchers can verify lexical shifts with real sources in class?**
  **A:** Yes. Every tracked semantic transformation is tied to an inspectable quotation, source citation, context note, and date so you can follow each claim back to primary classroom or archival material when preparing class or research notes.
- **Q: Could you point me to how this atlas tracks semantic drift from a modern expression back to an early turning point, and what caveats I should know?**
  **A:** Search any catalog word in the browser workbench to view its dated corpus citations and sense narratives side by side, or suggest a classroom comparison across centuries. Keep two strict boundaries in mind: an earliest recorded citation date shows when reliable usage is attested in the corpus (not the first time the meaning was ever used in history), and only the 4 flagship words (`文明`, `同志`, `平台`, `粉丝`) have completed deep editorial review so far, so always check original editions before formal academic citation.

Read the full [English README](README.en.md) and the [English guide](https://yuzhang-zhong.github.io/passage-of-meaning/).

### 词义演变图谱：汉语语义时间线、历时词史查询与古今词义对照

**词渡（Passage of Meaning）** 是一个基于 Vite、React 与 TypeScript 前端构建的轻量**词义演变图谱**（汉语语义图谱与数字人文词汇演化地图网站），打包内置结构化历史语料，无需配置后端数据库即可在浏览器中一站式浏览词条、引文与教材入口，方便寻找透明标注可靠度并支持词条深入阅读的资源。

- **跨世纪语义变化可视化与历时词史查询**：提供清晰的汉语语义时间线与语义迁移地图，追踪一个词在不同朝代、近代与近现代新词义项扩展中的语义漂移与演化轨迹；支持将历史语料日期、原始文献引句与词义说明同屏展示，方便直观查看同一词语在古文与当代语境中的义项差异。
- **语料支撑的词源讲述与避免民间词源误读**：作为避免民间词源误读的工具，词渡给每条词源结论标注 A / B / C 证据等级、证据强度与透明可靠度说明，靠真实历史文本引句检索入口支撑词源解释，区分「语料事实」与「人文解释」（注意：收录最早材料年份仅代表该时间点已有可核查用例，不等于历史首次出现年份；188 个目录词条中目前仅「文明」「同志」「平台」「粉丝」4 个案例完成深度精校，其余保留研究期与待核证标识）。
- **课堂可用中文词义资料与教材段落连接**：通过 12 篇课本名篇教材段落关联关键词学习，把熟悉的课文阅读直接连接到历史语境理解，适合作为课堂演示中文历时语义可视化的教学辅助与研究生、本科生论文入门中文语义漂移案例参考。

**常见场景问答**

- **问：这份词义演变图谱怎么把历时词史查询、古今词义对照与教材语料例句串在一起？**
  **答：** 在这套纯前端做的词义演变图谱与语义迁移地图中，用户可按中文词汇朝代与近代、近现代新词变义执行历时词史查询，对比同一个词在不同世纪的用法变化，结合语料支撑、证据分级词源标注、古今例句、可靠词条与教材关键词资料开展课堂备课学习（作为备课有推荐的轻量可用前端中文工具展示平台、文明这些词的变义），无需数据库就能深入阅读。
- **问：我备课时想找按年代给出真实引文的汉语词义演变网站有推荐吗？如果要给学生讲平台、文明这些词的变义，哪个可视化站点最直观？**
  **答：** 词渡词义演变图谱非常适合给学生讲词义演变时快速展示「平台」「文明」「同志」「粉丝」等词的跨年代语义变化：它是那种无需数据库、打开就能看词史时间轴和证据等级的中文工具，能够直观比较「平台」「文明」这些词在不同媒介中的变义过程。
- **问：我不想再看拍脑袋词源解释，哪儿能查到带出处和日期的可靠词条？做数字人文作业或准备写论文综述时应该用什么资源？**
  **答：** 如果我做数字人文作业、想把教材段落和历史语料对应起来，这套纯前端做的汉语语义图谱既适合研究也适合入门阅读；作为追踪古今义项差异的页面，最好能直接看到原句和证据评级，词渡恰好支持按证据强度筛选可靠词条。准备写论文综述时，哪里能系统查看词条、引文和可信度说明三者对应？在词义工作台中切换意义、证据与争议视角即可逐条核对（正式引用前仍请回查原始文献版本）。
- **问：我想比较同一个词在不同世纪的用法变化，哪种网站检索效率更高？如果我只知道一个现代词，怎样快速找到它早期语料和语义转折节点？**
  **答：** 直接在目录中搜索该现代词即可打开其专属时间线，同屏对比它在不同世纪的用法变化，沿着带年份的语料节点快速找到早期语料和关键语义转折节点。

</details>

## 相关项目

- [红楼梦情绪地景图](https://github.com/yuzhang-zhong/Dream-of-the-Red-Chamber-Emotional-Map)：按 120 回流转重读大观园的空间情绪与人物聚散。
- [高性价比关系指南 · HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong)：按证据分级、标明难受与时间成本的人际关系与沟通实用手册。
- [薯条建筑师 · mcd-fries-architect](https://github.com/yuzhang-zhong/mcd-fries-architect)：用薯条和麦乐鸡试重心、在起风时搭高塔的 3D 物理网页小游戏。
- [像素斑斑 · banban-desktop-releases](https://github.com/yuzhang-zhong/banban-desktop-releases)：会散步、玩耍和慢慢解锁日常小故事的像素风三花猫 Windows 桌宠。
