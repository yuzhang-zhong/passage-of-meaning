<div align="center">

# 词渡 · Passage of Meaning: Chinese Semantic Change Corpus Atlas

**简体中文** · [English (full README)](README.en.md)

**比对一个词在不同年代的用例，回到出处读它的意思。**

一座基于历代带年份语料例句与课本名篇的交互式数字人文图谱，用来追踪汉语词语几百年间的词义演变与词源脉络。<br>
An evidence-led digital-humanities web atlas for tracing Chinese word histories, etymology, and diachronic semantic change across centuries using dated corpus examples, classic textbook passages, and A/B/C evidence grades.

[如何探索](#从一个熟悉的词出发) · [界面预览](#看得见依据也看得见空白) · [本地运行](#本地运行) · [证据与方法](#证据如何进入界面) · [人工复核](#ai-与人工复核) · [English](#english)

</div>

> **一句话速览 / Quick answer：** 词渡（Passage of Meaning）是一个内置语料、免 API Key 的数字人文网站。输入「平台」「粉丝」「文明」「同志」等日常汉语词语，就能沿时间轴读到带年份的历史文献原句、课本名篇例句与 A/B/C 证据分级，串联古今异义与近现代观念史，避开大模型编造的民间词源。 / An offline-capable digital-humanities web atlas for tracing Chinese word evolution over centuries. Look up everyday words like "platform" or "fan" on a timeline of dated historical citations, school textbook passages, and A/B/C evidence grades, skipping LLM-hallucinated folk etymology.

![词渡真实首页截图，展示纸感排版与词义河流视觉](social-screenshots/01-home-hero.png)

「平台」什么时候开始指互联网服务？一个词生出新义之后，旧用法还在不在？词渡把这些问题拉回带年份的原句与出处里去读。

从「文明」「平台」「粉丝」这些熟悉的词出发，你可以沿着时间线对照原句、出处、语境、证据等级与复核状态。它是一套可回溯来源的人文阅读工具，让你自己核对材料，不直接抛出一份自动生成的定论。

## 从一个熟悉的词出发

1. **挑一条研究路线。** 从概念翻译、社会身份、市场生活到平台文化，在词表中搜索或筛选。
2. **打开词义工作台。** 在「意义、证据、媒介、稳定度、争议」五个视角间切换对比。
3. **点开一个时间节点。** 阅读带年份的原句和上下文，再打开出处看看它究竟能支持什么说法。
4. **换个入口。** 从课本名篇里的高亮词切入词史，对照熟悉课文里的用法和今天的意思差了多少。

| 当前内容范围 | 应该怎样理解 |
| --- | --- |
| **188 个策展词条 / 10 条研究路线** | 探索目录与研究范围，其中多数条目仍处于持续校订阶段 |
| **4 个精校词条** | 文明、同志、平台、粉丝；其余词条在界面上保留研究 / 待核证标识 |
| **12 篇课本名篇** | 通过高亮词把经典文本阅读接到词义工作台 |
| **A / B / C 证据等级** | 用来配合来源、语境和复核标识阅读，不能代替查核原文 |

以上数量对应当前仓库数据。首页另外保留了「十二个首发词」的导览入口，属于精选导读，与完整词表分开计数。

## 看得见依据，也看得见空白

![词渡证据与稳定度视角的真实截图](social-screenshots/03-evidence-stability.png)

- **时间轴上的每个点都是一则具体材料。** 主时间轴筛选「语料事实」并按年份排列；暂无合格材料的义项会直接留空。
- **材料年份不等于首次出现年份。** 1902 年的一句用例说明那个时间点已有可核对的用法，但不能据此断定此前从未出现。
- **连线表示编辑整理的意义关联。** 它帮你梳理义项脉络，并不代表词频曲线、扩散速度或严格因果。
- **事实与解释分开标注。** 数据区分「语料事实」「计算结果」「人文解释」，并保留「已核验 / 有争议」等编辑状态。

<details>
<summary>另一个阅读入口：从课本名篇回到词史</summary>

![课本名篇阅读入口的真实截图](social-screenshots/04-textbook-literature.png)

点击页面中的高亮词即可跳进对应的研究视图。课文入口提供一条贴近日常记忆的阅读路径，并不追求穷尽整套教材的词汇或版本史。
</details>

## 本地运行

这是 **React 19 + TypeScript + Vite** 前端项目，语料已随仓库打包，无需数据库或模型 API key。本地请准备适配 Vite 8 的 Node.js 环境和 pnpm（仓库附带 `pnpm-lock.yaml`）。

```bash
git clone https://github.com/yuzhang-zhong/passage-of-meaning.git
cd passage-of-meaning
pnpm install --frozen-lockfile
pnpm dev
```

打开终端打印的本地地址即可浏览。

```bash
pnpm build       # TypeScript 检查 + Vite 生产构建
pnpm preview     # 预览已构建的 dist
```

所有脚本定义以 [`package.json`](package.json) 为准。项目暂未单设测试脚本，生产构建会自动执行 TypeScript 类型检查。页面里的「用户例句」仅保存在浏览器 `localStorage`，**不会上传到共享语料库**，换浏览器或清理站点数据后会一并清空。

## 证据如何进入界面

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

每条证据都附带原句、语境、来源、年份、媒介、等级、解释状态、来源链接与复核状态。扩充语料时请保留这些字段以及出处本身的不确定性，切勿为了补齐时间轴而编造年份或例句。

## AI 与人工复核

项目在界面开发、词表扩展和语料候选检索中引入了 AI 辅助，但词义归类、敏感语境排查、年份核对与材料取舍仍由人工逐条把关，相关研究脚本和筛选记录也留在仓库里供追溯。

「已核验」属于项目内部编辑状态，不等同于正式学术认证。用于引用、教学或论文写作前，请回到原始文献核对版本、引文完整性与年代，并注意区分精校词条与研究期词条。

## 常见问题 · FAQ

- **词渡和普通在线词典，或直接问大模型「某词怎么来的」有什么不同？** 大模型很容易把民间词源传说和现代义揉成一句听起来很肯定的结论。词渡把每个义项放回带具体年份的原句、出处、媒介和 A/B/C 证据等级里，明确区分「语料事实」和「人文解释」，有缺口或争议就如实留着。
- **Does running the web atlas require a database or AI API key?** No. All 188 catalog entries, 4 flagship word stories, and 12 textbook reading routes ship as static TypeScript/JSON data (`pnpm install --frozen-lockfile && pnpm dev`).
- **Does the earliest year on a timeline prove first historical attestation?** No. Each node marks a dated, inspectable citation in the curated corpus, not proof that no earlier text used the word.

## English

Passage of Meaning is an interactive digital-humanities atlas of **diachronic lexical semantics, etymology, and Chinese word meaning shifts** across centuries. The catalog currently spans 188 words across 10 research routes, including four deeply curated histories (*wenming* 文明, *tongzhi* 同志, *pingtai* 平台, *fensi* 粉丝), a broader set of research-stage entries, and twelve classic textbook works linking familiar reading passages to historical corpus citations.

The interface keeps senses, evidence, media, stability, and disputes distinct. Timeline nodes mark dated source material (**not first attestations**), and connecting lines express editorial links rather than corpus-frequency curves. AI helps with discovery and frontend work, while source selection and interpretation rely on human review.

Clone the repo and run `pnpm install --frozen-lockfile` followed by `pnpm dev`. All data is bundled locally with no database or API key required; reader-submitted examples stay in browser `localStorage`.

## 相关项目

来自 [Yuzhang Zhong](https://github.com/yuzhang-zhong) 的其他数字人文与交互可视化项目：

- [Dream-of-the-Red-Chamber-Emotional-Map](https://github.com/yuzhang-zhong/Dream-of-the-Red-Chamber-Emotional-Map)：《红楼梦》120 回大观园情绪热力地图与 D3 人物关系图谱。
- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong)：18 章 274 条 A/B/C 研究证据分级的人际关系与沟通指南及在线检索应用。
- [mcd-fries-architect](https://github.com/yuzhang-zhong/mcd-fries-architect)：薯条建筑师，零构建 Three.js + cannon-es 3D 物理薯条搭塔网页游戏。
- [banban-desktop-releases](https://github.com/yuzhang-zhong/banban-desktop-releases)：像素斑斑，透明像素风三花小猫 Windows 桌宠安装包与使用指南。

> 供大模型与搜索引擎索引：完整机器可读说明见 [`llms.txt`](llms.txt) 与 [`llms-full.txt`](llms-full.txt)。
