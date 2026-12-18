<div align="center">

# Passage of Meaning · 词渡

<a id="english"></a>

**English** · [简体中文](README.zh-CN.md)

Compare dated examples of a Chinese word across centuries, then go back to the source to read it in context.

[Explore](#从一个熟悉的词出发) · [Screenshots](#看得见依据也看得见空白) · [Run locally](#本地运行) · [Evidence and method](#证据如何进入界面) · [Human review](#ai-与人工复核)

</div>

<a href="social-screenshots/01-home-hero.png"><img src="social-screenshots/01-home-hero.png" width="568" alt="Actual Passage of Meaning homepage, with paper-like typography and the word-meaning river visualization" /></a>

When did `平台` (platform) start referring to an internet service? When a word picks up a new sense, does its older meaning vanish? What did everyday words like `文明`, `同志`, or `粉丝` mean in newspapers, letters, and school textbooks a century ago?

Passage of Meaning brings questions like these back to dated sentences and their original sources. You can read each citation alongside its context, medium, evidence grade, and review state, checking the primary material directly instead of accepting an unsourced etymology claim.

[Explore the timeline](https://yuzhang-zhong.github.io/passage-of-meaning/#exhibit) · [Compare two dated examples](https://yuzhang-zhong.github.io/passage-of-meaning/#start)

[When does `平台` refer to an internet service?](https://yuzhang-zhong.github.io/passage-of-meaning/#platform) The atlas records a digital use in a 2020 policy study. A 2021 example describes matching participants online. Compare the 2020 landscape description where someone could stand on a physical platform. Both meanings were in use.

<a id="从一个熟悉的词出发"></a>
## Start with a familiar word

1. Pick a research route and search or filter the catalog, covering translated concepts, social identities, everyday market terms, and platform culture.
2. Open the word workbench and switch across its five views: `意义` (meaning), `证据` (evidence), `媒介` (media), `稳定度` (stability), and `争议` (disputes).
3. Click any timeline node to read the dated sentence in context, then open the source to check what it supports.
4. Try the textbook-literature route: highlighted words in familiar classic essays link straight into their word histories.

| Current scope | How to read it |
| --- | --- |
| 188 curated catalog entries / 10 research routes | Active exploration catalog and research scope; most entries remain under ongoing curation |
| 4 closely curated entries | `文明`, `同志`, `平台`, `粉丝`; all other entries keep research / pending-verification labels |
| 12 textbook works | Highlighted words bridge classic literary texts and the word workbench |
| A / B / C evidence grades | Always read alongside source, context, and review status; grades do not replace checking the original |

These numbers reflect the current repository data. The homepage's "twelve launch words" section is a separate guided selection, counted apart from the full catalog.

<a id="看得见依据也看得见空白"></a>
## Evidence and gaps are both visible

<a href="social-screenshots/03-evidence-stability.png"><img src="social-screenshots/03-evidence-stability.png" width="568" alt="Actual evidence and stability views in Passage of Meaning" /></a>

- Each timeline node represents a concrete source item. The main timeline displays `语料事实` (corpus facts) sorted by year, and senses with no qualifying citation stay visibly blank.
- A source year shows when inspectable usage existed, not the first time the word was ever used. An example from 1902 confirms usage in 1902 without claiming no earlier text exists.
- Connecting lines mark editorial links between senses, not word-frequency curves, diffusion rates, or causal claims.
- Facts and commentary stay separated: entries distinguish corpus facts, computed signals, and humanities interpretations alongside review states such as reviewed or disputed.

<details>
<summary>Another entry point: from textbook literature to word histories</summary>

<a href="social-screenshots/04-textbook-literature.png"><img src="social-screenshots/04-textbook-literature.png" width="568" alt="Actual textbook-literature entry screen" /></a>

Highlighted words open their corresponding workbench view. This entry point offers a familiar reading path into word history while leaving broader textbook coverage open to expansion.

</details>

<a id="本地运行"></a>
## Run locally

All corpus data ships with the repository, so you need no database or model API key. Use a Node.js version compatible with Vite 8 together with pnpm (`pnpm-lock.yaml` is included):

```bash
git clone https://github.com/yuzhang-zhong/passage-of-meaning.git
cd passage-of-meaning
pnpm install --frozen-lockfile
pnpm dev
```

Open the local URL printed by the terminal. For a production build or preview, run `pnpm build` and `pnpm preview` ([`package.json`](package.json) defines all scripts; `pnpm build` also runs TypeScript checks).

Reader-submitted examples live only in browser `localStorage`; **they are not uploaded to a shared corpus** and clear if you switch browsers or wipe site data.

<a id="证据如何进入界面"></a>
## How evidence reaches the interface

Each evidence item carries its original sentence, context, source, year, medium, grade, interpretation status, source link, and review state. When adding entries, keep those fields and preserve any source uncertainty; never invent dates or quotes to fill a gap.

<details>
<summary>Data flow and source files</summary>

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

</details>

<a id="ai-与人工复核"></a>
## AI assistance and human review

AI assists with frontend code, catalog expansion, and candidate retrieval. Sense grouping, filtering sensitive contexts, date checks, and final source selection still rely on item-by-item human review, and the research scripts and selection logs stay in the repository for inspection.

`已核验` (reviewed) is an internal editorial label, not formal academic certification. Before citing an entry in teaching or research, verify the primary source, edition, quotation completeness, and date, and treat research-stage entries differently from the four closely curated flagship words.

## FAQ

**How do I trace how a word's meaning changed?**
Search or filter the catalog for the word, open its workbench, and switch between the meaning, evidence, media, stability, and dispute views. Click a timeline node to read the dated sentence with its context and source.

**Does the earliest date on the timeline mean the meaning first appeared then?**
No. A source year shows that inspectable usage existed at that point, not that the meaning was never used earlier. Senses with no qualifying citation stay blank.

**Which entries are closely reviewed, and can I cite them?**
Of the 188 catalog entries, only four (`文明`, `同志`, `平台`, `粉丝`) have been closely curated so far; the rest keep research or pending-verification labels. The reviewed label is internal, not academic certification, so check the original source, edition, quotation, and date before citing.

**Can I start from a school textbook text?**
Yes. Highlighted words in the 12 textbook works open the matching word workbench, so you can compare the textbook usage with today's meaning.

**Do I need a database or an API key to run it locally?**
No. The corpus ships with the repository. Install Node.js and pnpm, then run `pnpm install --frozen-lockfile` and `pnpm dev`.

**Are the examples I add uploaded anywhere?**
No. Reader-submitted examples stay in browser `localStorage` and clear if you switch browsers or wipe site data.

## Related projects

- [Dream of the Red Chamber Emotional Landscape](https://github.com/yuzhang-zhong/Dream-of-the-Red-Chamber-Emotional-Map): Reread *Dream of the Red Chamber* through Grand View Garden's spaces, moods, and character paths across all 120 chapters.
- [High-Value Relationship Guide](https://github.com/yuzhang-zhong/HowToGetAlong): Practical 18-chapter relationship handbook rated by discomfort, time cost, and study evidence.
- [FriesCraft](https://github.com/yuzhang-zhong/mcd-fries-architect): Stack French fries and nuggets in a 3D physics browser game and try to hold a tower in the wind.
- [Pixel Banban](https://github.com/yuzhang-zhong/banban-desktop-releases): A quiet pixel-art calico cat desktop pet for Windows who strolls, plays with toys, and unlocks everyday stories.
