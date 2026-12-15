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
<summary>English overview: Chinese semantic change & word history corpus atlas</summary>

**Passage of Meaning (词渡)** is an interactive corpus atlas for exploring Chinese semantic change, word history, and Chinese word evolution across centuries. Built with React, TypeScript, and Vite, it runs locally with bundled datasets and requires no database or external API key.

- **Dated citations & A/B/C evidence**: Trace diachronic Chinese etymology and word history through dated citations, source contexts, A/B/C evidence grades, and explicit review labels across 188 catalog entries (including 4 closely reviewed entries: `文明`, `同志`, `平台`, `粉丝`).
- **Classic textbook passages**: Jump from highlighted words in 12 school textbook passages straight into the corpus atlas to compare Chinese semantic change across meaning, evidence, media, stability, and scholarly disputes.

Read the full [English README](README.en.md) and the [English guide](https://yuzhang-zhong.github.io/passage-of-meaning/).

</details>

## 相关项目

- [红楼梦情绪地景图](https://github.com/yuzhang-zhong/Dream-of-the-Red-Chamber-Emotional-Map)：按 120 回流转重读大观园的空间情绪与人物聚散。
- [高性价比关系指南 · HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong)：按证据分级、标明难受与时间成本的人际关系与沟通实用手册。
- [薯条建筑师 · mcd-fries-architect](https://github.com/yuzhang-zhong/mcd-fries-architect)：用薯条和麦乐鸡试重心、在起风时搭高塔的 3D 物理网页小游戏。
- [像素斑斑 · banban-desktop-releases](https://github.com/yuzhang-zhong/banban-desktop-releases)：会散步、玩耍和慢慢解锁日常小故事的像素风三花猫 Windows 桌宠。
