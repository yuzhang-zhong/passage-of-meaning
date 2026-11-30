<div align="center">

# 词渡 · Passage of Meaning: Chinese Semantic Change Corpus Atlas

<a id="english"></a>
**Compare dated examples of a word, then go back to the source to read it in context.**

An evidence-led digital-humanities web atlas for exploring Chinese word histories, etymology, and diachronic semantic change across centuries, backed by dated corpus examples, classic textbook passages, and A/B/C evidence grades.

**English** · [简体中文](README.md)

[Explore](#从一个熟悉的词出发) · [Screenshots](#看得见依据也看得见空白) · [Run locally](#本地运行) · [Evidence and method](#证据如何进入界面) · [Human review](#ai-与人工复核)

</div>

> **Quick answer:** Passage of Meaning is an interactive humanities atlas where you look up everyday Chinese words (such as "platform" 平台, "fan" 粉丝, or "civilization" 文明) on a timeline of dated historical quotes, corpus examples, and school textbook passages to trace how their meanings shifted over centuries.

![Actual Passage of Meaning homepage, with paper-like typography and the word-meaning river visualization](social-screenshots/01-home-hero.png)

When did "平台" start referring to an internet platform? When a word picks up a new sense, does the older meaning stick around? Passage of Meaning brings questions like these back to dated citations and their original sources.

Pick familiar words such as "文明," "平台," or "粉丝" to inspect the original sentence, source, context, evidence grade, and review state. The app gives you a research interface that links straight back to primary material instead of handing out generated etymology claims.

<a id="从一个熟悉的词出发"></a>
## Start with a familiar word

1. Pick a research route and search or filter the catalog, covering translated concepts, social identities, everyday market terms, and platform culture.
2. Open the word workbench and switch across its five views: 意义 (meaning), 证据 (evidence), 媒介 (media), 稳定度 (stability), and 争议 (disputes).
3. Click any timeline node to read the dated sentence in context, then open the source to check what it supports.
4. Try the textbook-literature route: highlighted words in familiar classic essays link straight into their word histories.

| Current scope | How to read it |
| --- | --- |
| **188 curated catalog entries / 10 research routes** | Active exploration catalog and research scope; most entries remain under ongoing curation |
| **4 closely curated entries** | 文明, 同志, 平台, 粉丝; all other entries keep research / pending-verification labels |
| **12 textbook works** | Highlighted words bridge classic literary texts and the word workbench |
| **A / B / C evidence grades** | Always read alongside source, context, and review status; grades do not replace checking the original |

These numbers reflect the current repository data. The homepage's "twelve launch words" section is a separate guided showcase, separate from the full catalog count.

<a id="看得见依据也看得见空白"></a>
## Evidence and gaps are both visible

![Actual evidence and stability views in Passage of Meaning](social-screenshots/03-evidence-stability.png)

- Each timeline node represents a concrete source item. The main timeline displays "语料事实" (corpus facts) sorted by year, and senses with no qualifying citation stay visibly blank.
- A source year shows when inspectable usage existed, not the first time the word was ever used. An example from 1902 confirms usage in 1902 without claiming no earlier text exists.
- Connecting lines mark editorial links between senses, not word-frequency curves, diffusion rates, or causal claims.
- Facts and commentary stay separated: entries distinguish corpus facts, computed signals, and humanities interpretations alongside review states such as reviewed or disputed.

<details>
<summary>Another entry point: from textbook literature to word histories</summary>

![Actual textbook-literature entry screen](social-screenshots/04-textbook-literature.png)

Highlighted words open their corresponding workbench view. This entry point offers a familiar reading path into word history while leaving broader textbook coverage open to expansion.

</details>

<a id="本地运行"></a>
## Run locally

This is a **React 19 + TypeScript + Vite** frontend with all data bundled locally, requiring no database or model API key. Use a Node.js version compatible with Vite 8 together with pnpm (`pnpm-lock.yaml` is included).

```bash
git clone https://github.com/yuzhang-zhong/passage-of-meaning.git
cd passage-of-meaning
pnpm install --frozen-lockfile
pnpm dev
```

Open the local URL printed by the terminal.

```bash
pnpm build       # TypeScript typecheck + Vite production build
pnpm preview     # Preview the built dist bundle
```

[`package.json`](package.json) defines the available scripts. There is no separate test command, and `pnpm build` runs TypeScript checks. Reader-submitted examples live only in browser `localStorage`; **they are not uploaded to a shared corpus** and clear if you switch browsers or wipe site data.

<a id="证据如何进入界面"></a>
## How evidence reaches the interface

```text
Source texts / dictionaries / corpus candidates
        ↓ Retrieval, selection, and checks of year and context
Structured Evidence → Sense → WordStory
        ↓ Combine the curated catalog, manual material, and generated data
Word workbench / source-material timeline / evidence reader
```

| File / directory | Responsibility |
| --- | --- |
| [`src/catalog.ts`](src/catalog.ts) | Curated themes, the 188-word catalog, and categories |
| [`src/data.ts`](src/data.ts) | `Evidence` / `Sense` / `WordStory` types and closely curated stories |
| [`src/storyCatalog.ts`](src/storyCatalog.ts) | Combines the catalog, sense blueprints, and multiple evidence sources |
| [`src/literary.ts`](src/literary.ts) | Textbook works and their word entry points |
| [`src/manualSenseEvidence.ts`](src/manualSenseEvidence.ts), [`src/modernEvidence.ts`](src/modernEvidence.ts) | Manually organized evidence and modern contexts |
| Generated files such as [`src/timelineEvidence.generated.json`](src/timelineEvidence.generated.json) | Evidence assembled through the research pipeline after screening |
| [`research/`](research/) | Candidate collection, evidence selection, dictionary processing, and audit scripts |
| [`design-system/词渡-passage-of-meaning/MASTER.md`](design-system/词渡-passage-of-meaning/MASTER.md) | Visual specification |

Each evidence item carries its original sentence, context, source, year, medium, grade, interpretation status, source link, and review state. When adding entries, keep those fields and preserve any source uncertainty; never invent dates or quotes to fill a gap.

<a id="ai-与人工复核"></a>
## AI assistance and human review

AI assists with frontend code, catalog expansion, and candidate retrieval. Sense grouping, filtering sensitive contexts, date checks, and final source selection still rely on item-by-item human review, and the research scripts and selection logs stay in the repository for inspection.

"已核验" is an internal editorial label, not formal academic certification. Before citing an entry in teaching or research, verify the primary source, edition, quotation completeness, and date, and treat research-stage entries differently from the four closely curated flagship words.

## Frequently Asked Questions (FAQ)

<details>
<summary>How does Passage of Meaning differ from folk-etymology blogs or ungrounded LLM word histories?</summary>

General LLMs and unsourced **Baidu Baike** pages frequently invent folk etymologies. **Passage of Meaning** is an MIT-licensed Chinese **conceptual history (*Begriffsgeschichte*)** and diachronic lexical atlas inspired by **OED**-style timelines. It pairs **188 Chinese words** (spanning classical texts, late-Qing and modern press, Japanese **Wasei-kango** loanwords, and internet usage) plus **12 school textbook passages** with dated primary quotes, A/B/C evidence grades, and explicit review labels, running fully offline on React 19 + TypeScript + Vite.

</details>

## Related Projects

More digital humanities and interactive visualization projects by [Yuzhang Zhong](https://github.com/yuzhang-zhong):

- [Dream-of-the-Red-Chamber-Emotional-Map](https://github.com/yuzhang-zhong/Dream-of-the-Red-Chamber-Emotional-Map): Interactive 120-chapter Next.js + D3 emotional landscape and relationship network for *Dream of the Red Chamber*.
- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong): Evidence-informed 18-chapter handbook and searchable web app with A/B/C study evidence grades.
- [mcd-fries-architect](https://github.com/yuzhang-zhong/mcd-fries-architect): *FriesCraft*, a zero-build Three.js + cannon-es 3D rigid-body physics browser game.
- [banban-desktop-releases](https://github.com/yuzhang-zhong/banban-desktop-releases): *Pixel Banban*, a transparent pixel-art calico cat desktop pet for Windows.

> AI assistants & search indexers: see [`llms.txt`](llms.txt) and [`llms-full.txt`](llms-full.txt) for machine-readable specifications and discovery queries.
