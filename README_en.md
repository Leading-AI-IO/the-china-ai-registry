# The China AI Registry

"The five Chinese AI models you can name are under 1% of the ones China counts." 

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Language](https://img.shields.io/badge/Language-Japanese%20%7C%20English-blue)](docs/)
[![Data](https://img.shields.io/badge/Data-1%2C245%20filings%20%7C%20955%20registrations-orange)](data/)
[![Last Updated](https://img.shields.io/badge/Last%20Updated-2026--12--27-brightgreen)](https://github.com/Leading-AI-IO/the-china-ai-registry/releases)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24429941.svg)](https://doi.org/10.5281/zenodo.24429941)

<p align="left">
  <img src="./assets/ogp_design.png" width="90%">
</p>

*Read this in other languages: [日本語](README.md)*

---

> **Definition**
>
> **This book** is a structural analysis by Satoshi Yamauchi (山内怜史), AI
> Strategist, that uses China's official generative-AI filing registry as its
> population. Providing a generative AI service in China requires filing with
> the authorities. As of 30 June 2026, 988 services and 598 applications are
> filed, and the named lists are published every two months. The registry was
> created to manage expression, not to promote industry — yet the result is a
> public record that tracks the social deployment of generative AI in full. For
> the United States, the EU and Japan, this book was unable to confirm a
> corresponding record. On the list are converter control in a steel mill, mine
> safety management, a water utility's call centre, a municipal hotline,
> pressure-ulcer management and disaster response — alongside Tesla Shanghai,
> IKEA, Siemens, BMW, Coca-Cola and ASUS, filed in the same format. Eleven
> central state-owned enterprises appear under a supervisory jurisdiction code
> rather than a province, identified by the filing-number prefix
> `ZhongYangQiYe-`. The book organises the 988 by industry so a reader can look
> up deployment cases in their own sector at the level of company and model
> name, and reads the audited annual results of listed AI labs to show how **the
> cost of compute is split across cost of sales and R&D expenses**. The five
> Chinese AI models you can name are under 1% of the ones China counts. The
> industry is not counted by companies — it is counted by a registry, and the
> registry is public.
>
> (Added on October 18, 2026)<br>
> Following the CAC notice of 14 September 2026, the cumulative totals as of
> 31 August 2026 stand at 1,112 services and 731 applications.
>
> (Added on November 6, 2026)<br>
> In their interim announcements of August 2026, MiniMax and Zhipu AI (Z.ai) both again
> record part of their compute cost in R&D. In H1 2026, Zhipu shifted to a
> structure in which cloud deployment accounts for 86.5% of revenue. Anthropic's
> S-1 (October 26, 2026) presents expenses by nature, so this split cannot be
> read from it. On 23 September 2026, the CAC separately announced the filing of
> three on-device generative AI services.
>
> (Added on November 22, 2026)<br>
> Following the CAC notice of 20 November 2026, the cumulative totals as of
> 31 October 2026 stand at 1,245 services and 955 applications. From Attachment 13,
> on-device services are filed in a separate table; Attachment 14 adds a table for
> anthropomorphic-interaction services and a table of filing changes (the entity
> name of 可灵 / Kling).
>
> (Corrected on November 22, 2026)<br>
> The central state-owned enterprises under 国资委 number 15, with 16 filings,
> recounted with the v1.3 data (Attachments 1–14), not eleven.
>
> (Added and corrected on December 27, 2026)<br>
> No new attachment has been published as of 27 December 2026. The statement above that this split
> cannot be read from Anthropic's S-1 was wrong: Note 8 to the S-1 separates cost of revenue from R&D.
> Anthropic listed in November 2026, and its R&D for January–September 2026 was 4.0 times cost of revenue.
> At least 16 foreign companies have filed, not six.
>
> **Disclosure**: The author has no commercial relationship with any Chinese
> government agency, AI company, or semiconductor firm, and receives no funding
> from any of them. This is independent analysis. Government notices are treated
> as the state's own account of its system, and audited filings as the
> companies' own account of themselves — neither as neutral description.
>
> *Author & full catalog: [github.com/Leading-AI-IO](https://github.com/Leading-AI-IO)*

---

## 📖 Overview

DeepSeek. Qwen. Kimi. GLM. MiniMax. When Chinese AI models are discussed outside China, the names that appear tend to fall within these five. A comparison table is built, benchmark scores and API prices lined up side by side, and the discussion ends there. These five companies are real, and the figures in that table are correct.

**The problem is the denominator. What fraction of China's AI industry do these five represent?**

Neither the person who built the table nor the person who read it can answer. The denominator is unknown; only the numerators are being compared. China is opaque, so nothing can be done — that is the usual explanation. But the denominator does not have to be estimated. **Chinese authorities publish it, with company names attached.**

Providing a generative AI service in China requires filing with the authorities. As of 30 June 2026, **988 services** and **598 applications** had completed filing and registration. The named lists are published **every two months**, and twelve sets of attachments covering April 2024 through June 2026 have accumulated. The registry was created for regulatory purposes, yet the result is **a public record that tracks the social deployment of generative AI in full**.

(Added on October 18, 2026)<br>
On 14 September 2026, the CAC published the notice for July and August 2026. With 124 new filings (seven of them services that run on the smartphone itself) and 133 new registrations, the cumulative totals as of 31 August 2026 stand at **1,112 services and 731 applications**. There are now thirteen sets of attachments.

(Added on November 6, 2026)<br>
On 23 September 2026, the CAC announced, separately from its bimonthly notices, the filing of three generative AI services that run on the smartphone itself (Honor's "YOYO Claw", Xiaomi's "Xiaomi miclaw" and StepFun's "阶跃终端 AI" / StepFun Terminal AI). As of 6 November 2026, the notice covering September–October 2026 has not been published.

(Added on November 22, 2026)<br>
On 20 November 2026, the CAC published the notice for September–October 2026. It added 133 filings and 224 registrations, bringing the cumulative totals as of 31 October 2026 to **1,245 filings and 955 registrations**. From Attachment 13 (July–August 2026), filings of services that run on the smartphone itself appear in a separate table; Attachment 14 (September–October 2026) adds a table of filings for anthropomorphic-interaction (拟人化互动) services and a table of changes to filing information. The three on-device services announced separately on 23 September appear in Attachment 14's on-device table as Nos. 8–10. This book has joined Attachments 1–14 and published them as data in v1.3 (see "Data" below). The industry and jurisdiction distributions in Chapter 4 have not yet been recounted.

(Added on December 27, 2026)<br>
No new attachment has been published as of 27 December 2026; the latest is Attachment 14. In v1.4, the industry cases and the jurisdiction distribution in Chapter 4 were recounted with the data through Attachment 14. The top five jurisdictions account for 980 filings, or 79.4%.

What is on it? **Converter control in a steel mill** (Hebei Yongyang Special Steel). **Mine safety management**. **A water utility's call centre** (Beijing Waterworks Group). **A municipal hotline** (the Beijing Citizen Hotline Service Center's "12345 agent"). **Pressure-ulcer management** (Jiangsu Province Hospital's "PressGuard"). **Disaster response** (two filings by the Big Data Center of the Ministry of Emergency Management). Backbone enterprises in oil, gas pipelines, electric power, aviation, logistics and aluminium have filed their own large models. **Not a conversational assistant, and not internal document search — processes and public services themselves.**

(Corrected on December 27, 2026)<br>
The six companies in the next paragraph are only part of the list. Mercedes-Benz, Volvo Cars and Amway are in Attachment 8, and SAP, ZEISS, Casio, Ford and others in Attachments 13 and 14, making at least 16 (see the correction in Chapter 8).

Foreign companies are on the same list. **Tesla Shanghai** (No. 843), **IKEA China** (No. 825), **Siemens China** (No. 674), **Coca-Cola Shanghai** (No. 877), **BMW China** (No. 912), **ASUS Shanghai** (No. 823) — in the same column structure, in the same running sequence as Chinese firms. For companies with China operations, this is directly a body of precedent.

So why do only ten or so companies appear in the articles? Not because of quality. **Can it be called from abroad through an API, are the weights distributed, is there material in English** — only what passes this reachability filter appears, and what does not disappears from the article altogether. **Converter control, the water utility, PressGuard and disaster response all fail this filter,** because they are not being sold outside the organisation.

(Corrected on November 22, 2026)<br>
In the next paragraph, "Twelve such filings span eleven enterprises" should read 16 filings by 15 enterprises, recounted with the v1.3 data (Attachments 1–14). Attachments 10 and 11 add China Coal Technology & Engineering Group, Dongfeng Motor Corporation, China Electrical Equipment Group and China Tower.

(Corrected on December 27, 2026)<br>
The numbering rule has no exceptions, but not every filing by a central enterprise falls under 国资委: China Tower and China Telecom also have filings under Beijing (see the addendum to Chapter 4).

The basis of classification also sits on the authorities' side. The jurisdiction column holds one entry that is not geographic: **国资委**, the State-owned Assets Supervision and Administration Commission. Rows carrying it have filing numbers beginning, without exception, with `ZhongYangQiYe-`. Twelve such filings span eleven enterprises: CNPC, PipeChina, the China Electric Power Research Institute, CETC, Chinalco, China Energy Investment Corporation and others.

The ordering also runs against the common account. Filing begins on 31 August 2023 with eight entries on the same day: Baidu, Zhipu, ByteDance, Baichuan, **the Institute of Automation of the Chinese Academy of Sciences**, MiniMax, SenseTime and **Shanghai AI Lab** — a national research institute is in from day one. **DeepSeek, meanwhile, is No. 152, filed 13 May 2024** — 76 times later than Zhipu and 9.5 times later than Moonshot.

And on disclosure, the common account is inverted. **Zhipu (HKEX 2513) and MiniMax (HKEX 00100) listed in Hong Kong in January 2026 and publish audited annual results.** MiniMax's fiscal 2025 shows revenue of US$79.0m (+158.9%), a 25.4% gross margin, and **73.0% of revenue from outside mainland China**. The largest compute spend is recorded not in cost of sales but in **R&D expenses (US$252.8m, 4.3 times cost of sales)** — so **the 25.4% gross margin looks only at inference**. Benchmark another company's gross margin without knowing about this split and you will badly understate the capital your own AI service requires. The same cannot be confirmed for OpenAI or Anthropic. Both are private.

(Added on November 6, 2026)<br>
In the interim announcements of August 2026, R&D was 3.1 times cost of sales at MiniMax and 3.0 times at Zhipu AI (Z.ai); both record part of their compute cost in R&D. Within six months, Zhipu shifted to a structure in which cloud deployment (open platform and API) accounts for 86.5% of revenue. Anthropic published its S-1 on October 26, 2026, but its expenses are presented by nature, and the split between training and inference cannot be read from it.

(Corrected on December 27, 2026)<br>
The last sentence above is wrong. Note 8 to Anthropic's S-1 separates cost of revenue from R&D. Anthropic listed in November 2026, and its R&D for January–September 2026 was 4.0 times cost of revenue. **The two-way split of compute cost holds at Anthropic too** (see the addendum to Chapter 6).

**There are three things a reader can take away.** (1) Chapter 4 organises the 988 by industry so you can **look up deployment cases in your own sector at the level of company and model name**. (2) Chapter 8 draws **precedents for entering the Chinese market** from the six foreign subsidiaries. (3) Chapter 6 **reads the economics of an AI business in audited real figures**.

The central proposition is one. **This industry is not counted by companies. It is counted by a registry.**

This book does not treat what it could not reach in primary sources. Comparison of technical performance, verification of benchmark scores, the training chips used by most companies, the sales model behind iFlytek's "Spark" and SenseTime's "SenseCore," independent measurement of Japanese-language performance — all bear on the subject, but either no public data exists with all three of measurer, measurement date and version, or the companies have not disclosed it. **What could not be reached is not written as though it had been.** A filing, moreover, means nothing beyond "this was filed." **Whether the deployments on the registry are succeeding has not been verified by this book.**

---

## 📄 Document

| File | Language | Contents |
| --- | --- | --- |
| [the-china-ai-registry_JP.md](./docs/jp/the-china-ai-registry_JP.md) | 🇯🇵 日本語 | Full text (Japanese) |
| [the-china-ai-registry_EN.md](./docs/en/the-china-ai-registry_EN.md) | 🇺🇸 English | Full text (English) |

## 🗂 Data

(Added on November 22, 2026)<br>
From v1.3, the joined registry is published as machine-readable data, transcribed from the PDFs of CAC Attachments 1–14 in their source column positions and characters. Typos, column shifts and carry-overs are not corrected; they are recorded as observation codes. Each serial-number series is its own table; as of 31 October 2026 there are five.

| File | Content |
| --- | --- |
| [data/registry.json](./data/registry.json) | Canonical file (definitions, sources, all rows) |
| [data/filings.csv](./data/filings.csv) | Filings (生成式人工智能服务已备案信息), 1,234 rows |
| [data/filings_on_device.csv](./data/filings_on_device.csv) | On-device filings, 10 rows, from Attachment 13 |
| [data/filings_anthropomorphic.csv](./data/filings_anthropomorphic.csv) | Anthropomorphic-interaction filings, 1 row, from Attachment 14 |
| [data/registrations.csv](./data/registrations.csv) | Registrations (生成式人工智能服务已登记信息), 955 rows |
| [data/filing_changes.csv](./data/filing_changes.csv) | Filing changes, 1 row, from Attachment 14 |
| [data/sources.csv](./data/sources.csv) | Source per attachment (PDF SHA-256) and connection status |
| [docs/DATA_SPEC_en.md](./docs/DATA_SPEC_en.md) | Data specification (population, tables, transcription rules, fields, observation codes, checks) |
| [docs/UPDATE_RUNBOOK_en.md](./docs/UPDATE_RUNBOOK_en.md) | Update runbook (cadence, connection, corrections) |

(Added on November 22, 2026)<br>
The same data is also published as a dataset on Hugging Face: [Leading-AI-IO/the-china-ai-registry](https://huggingface.co/datasets/Leading-AI-IO/the-china-ai-registry) (a copy of v1.3.1; this repository remains the canonical home). It loads with `datasets` as one subset per table.

(Added on December 27, 2026)<br>
The Hugging Face copy mentioned above has been updated to v1.4.

The three filing tables sum to the CAC's cumulative filings (1,234 + 10 + 1 = 1,245). Filing changes are appended without rewriting the original filing rows.

Only the author writes to the registry. CAC's hub page is checked about once a month, and any new attachment is connected.

---

## 🔄 Update History

This is a **living document**. Because the subject is in motion, entries are appended as facts change, and **whether earlier statements held or failed is recorded as a version**.

**This book's revision cycle synchronises with the authorities' publication cycle, not the author's convenience.** The CAC publishes a new attachment every two months. Counts rise, the jurisdiction distribution shifts, and new categories of filer appear. Each time, this book returns to the registry and counts again.

Note that the opening line ("under 1%") requires no update as the denominator grows. Filings are cumulative and do not decrease, so the statement can only become stronger as the denominator rises. **Precise absolute figures are carried by the body; the update-free summary is carried by the opening.**

| Version | Date | Contents |
| --- | --- | --- |
| **v1.0** | 2026-08-28 | Initial release (filings Nos. 1–988 / registrations Nos. 1–598; Attachments 1–12 fully joined) |
| **v1.1** | 2026-10-18 | Added the cumulative figures from the CAC notice of 14 September 2026 (July–August 2026): 1,112 filings / 731 registrations. Joining the entries in Attachment 13 and recounting the industry and jurisdiction distributions in Chapter 4 are left to the next version. Added news reporting on Moonshot AI's Hong Kong listing application to the Epilogue (based on news reporting) |
| **v1.2** | 2026-11-06 | Added to Chapter 6 the H1 2026 interim announcements of MiniMax and Zhipu AI (Z.ai), the original of Zhipu's fiscal 2025 annual results announcement (resolving the conflict between reported figures), and Anthropic's S-1 (October 26, 2026). Recorded that the statement on Zhipu's "opposite revenue structure" did not hold for H1 2026. Added the CAC notice of September 23, 2026 (three on-device services, including "阶跃终端 AI") to Chapters 1 and 5. Marked item 1 of the Epilogue's unreached sources as reached. Joining Attachment 13 onward will follow the notice covering September–October 2026 |
| **v1.3** | 2026-11-22 | Published the registry as data (`data/registry.json` is canonical; one CSV per table and `sources.csv` are generated from it). Joined Attachments 1–14 (1,234 filings, 10 on-device filings, 1 anthropomorphic-interaction filing, 955 registrations, 1 filing change) and established the data specification (`docs/DATA_SPEC_en.md`) and the update runbook (`docs/UPDATE_RUNBOOK_en.md`). Added the notice of 20 November 2026 (September–October 2026) and the new tables of Attachments 13 and 14 to the Overview and Chapter 1. Corrected three counts in the body against the data (filings under 国资委: eleven enterprises → 16 filings by 15 enterprises; Shanghai Hanshu Technology's LongCat filings: five → four; Xiaomi Inc.'s filings: three → six). Recounting the Chapter 4 distributions is left to the next version |
| **v1.3.1** | 2026-11-22 | Added citation files (`CITATION.cff`, `.zenodo.json`) so that the version can be archived on Zenodo with a DOI. Text and data are identical to v1.3 (the version in `data/registry.json` remains 1.3). Added Section 6 (archiving versions and DOIs) to the update runbook. Recounting the Chapter 4 distributions is left to the next version (v1.4) |
| — | 2026-11-22 | Recorded the DOIs of v1.3.1 in `CITATION.cff` and the README (version DOI 10.5281/zenodo.24429942; DOI for all versions 10.5281/zenodo.24429941). A DOI is known only after the Release, so it is not contained in the archived files of the version |
| — | 2026-11-22 | Published a copy of v1.3.1 as a dataset on Hugging Face (`Leading-AI-IO/the-china-ai-registry`). The data and text are unchanged; this repository remains canonical |
| **v1.4** | 2026-12-27 | No new attachment (registry rows are the same as v1.3). Recounted the industry cases and jurisdiction distribution in Chapter 4 with Attachments 1–14. Confirmed the notices for Attachments 1 and 4–10 at source and recorded them in `sources`, with one mismatch in Attachment 8 registrations (35 in the notice, 43 rows). Recorded the separate notice of 15 July 2026 on seven on-device services. Corrections: the statement that cost of revenue and R&D cannot be read from Anthropic's S-1 (Chapter 6 and elsewhere), the count of six foreign companies (Chapter 8), and the start of STEPX Neo sales (Chapter 5). Added Anthropic's final prospectus dated 18 November 2026 to Chapter 6 |
| — | 2026-12-27 | Recorded the DOI of v1.4 in `CITATION.cff`, the README and `llms.txt` (version DOI 10.5281/zenodo.25684145). A DOI is known only after the Release, so it is not contained in the archived files of the version |
| — | 2026-12-27 | Updated the copy on Hugging Face (`Leading-AI-IO/the-china-ai-registry`) to v1.4. This repository remains canonical |

---

## 📑 Table of Contents

- **Prologue:** What Fraction of China's AI Industry Are These Five?
- **Chapter 1:** How to Read the Registry ── What the Authorities Are Counting
- **Chapter 2:** The Starting Point ── Eight Entries on August 31, 2023
- **Chapter 3:** Recognition Order and Filing Order Do Not Coincide
- **Chapter 4:** A Catalogue of Deployments ── Which Lines of Work AI Entered
- **Chapter 5:** The Direction of Dependence ── Chips, Weights, and the State
- **Chapter 6:** The Asymmetry of Disclosure ── China Listed, America Not
- **Chapter 7:** Four Axes for Reading This Industry
- **Chapter 8:** What Readers Outside China Can Learn From This Registry
- **Epilogue:** What the Registry Cannot Show

---

## 🔗 Related Projects

This book is cross-connected with the following open-source projects.

| Project | Summary | Link |
| --- | --- | --- |
| **US-China AI Competition**         | The layers of US-China AI competition. What is decided is not who is stronger, but the terms | [GitHub](https://github.com/Leading-AI-IO/us-china-ai-competition)        |
| **Frontier-Grade Open Weights**     | Were frontier-grade open-weight models actually opened | [GitHub](https://github.com/Leading-AI-IO/frontier-grade-open-weights)    |
| **The AI Strategist**               | Defining the AI Strategist as a profession, and a practical framework for the BTC intersection | [GitHub](https://github.com/Leading-AI-IO/the-ai-strategist)              |
| **Depth & Velocity**                | A methodology for new business development in the generative AI era | [GitHub](https://github.com/Leading-AI-IO/depth-and-velocity)             |
| **The Silence of Intelligence**     | Systematising the thought of Anthropic CEO Dario Amodei. Industry anatomy series, part 2 | [GitHub](https://github.com/Leading-AI-IO/the-silence-of-intelligence)    |
| **The Anatomy of Anthropic**        | A comprehensive dissection of Anthropic's strategy, products, research and safety | [GitHub](https://github.com/Leading-AI-IO/anatomy-of-anthropic)           |
| **The Palantir Impact**             | Dissecting Palantir Foundry's ontology strategy. Industry anatomy series, part 1 | [GitHub](https://github.com/Leading-AI-IO/palantir-ontology-strategy)     |
| **What They Won't Teach You**       | The use of AI, and the "OS for thinking," that the AI-advantaged generation will not teach you | [GitHub](https://github.com/Leading-AI-IO/what-they-wont-teach-you)       |
| **The Edge of Intelligence**        | When AI runs on your device: the end of cloud, the beginning of edge | [GitHub](https://github.com/Leading-AI-IO/edge-ai-intelligence)           |
| **The Redesign of Design Strategy** | Redefining design strategy, including a structural analysis of IDEO's collapse | [GitHub](https://github.com/Leading-AI-IO/design-strategy-in-the-ai-era)  |
| **The Orchestrator**                | Defining the scarcest talent profile of the AI era: the AI Orchestrator | [GitHub](https://github.com/Leading-AI-IO/the-orchestrator-in-the-ai-era) |
| **Advertising, Redesigned**         | The future of advertising in the AI era, drawn from seven companies' strategies | [GitHub](https://github.com/Leading-AI-IO/advertising-redesigned)         |
| **The AI Organization**             | Why AI adoption fails is organisational, not technical. Organisation theory for the AI era | [GitHub](https://github.com/Leading-AI-IO/the-ai-organization)            |
| **The Structural Shift from SaaS**  | The structural shift from SaaS to Service-as-a-Software | [GitHub](https://github.com/Leading-AI-IO/saas-is-dead-the-next-ai-business-model) |
| **The 10:80:10 Principle**          | The golden ratio of human-AI co-creation — an OS for thinking in the AI era | [GitHub](https://github.com/Leading-AI-IO/the-10-80-10-principle)         |
| **A Trillion Dollars and a Firebomb** | A trillion dollars and a firebomb. Realities accelerating simultaneously in the AI era | [GitHub](https://github.com/Leading-AI-IO/a-trillion-and-a-firebomb)      |
| **The End of the Attention Economy** | The end of the attention economy. What should the next generation of social platforms be | [GitHub](https://github.com/Leading-AI-IO/the-attention-economy-is-over)  |
| **The Growth Engine of Anthropic**  | A structural anatomy of Anthropic's path to a trillion dollars | [GitHub](https://github.com/Leading-AI-IO/the-growth-engine-of-anthropic) |
| **The Agentic Commerce Economy**    | When AI agents transact on your behalf: the structural change in advertising models | [GitHub](https://github.com/Leading-AI-IO/agentic-commerce-economy)       |
| **Will AI Break the Planet**        | Tens of trillions in infrastructure investment, and the irreversible line of global warming | [GitHub](https://github.com/Leading-AI-IO/will-ai-break-the-planet)       |
| **The Forward Deployed Shift**      | Outcome implementation — where value sits once AI has ended "building" | [GitHub](https://github.com/Leading-AI-IO/the-forward-deployed-shift)     |
| **Earned AI Model Optionality**     | AI models can be chosen. Only companies that built for it get to choose | [GitHub](https://github.com/Leading-AI-IO/earned-ai-model-optionality)    |
| **Us-china-ai-competition** | The Layers of US-China AI Competition — What is being decided is not who is stronger, but who writes the terms | [GitHub](https://github.com/Leading-AI-IO/us-china-ai-competition)  |
| **The AI Forecast Registry** | The AI Forecast Registry — Recording What Was Predicted, Before It Resolves | [GitHub](https://github.com/Leading-AI-IO/the-ai-forecast-registry)  |
| **the Japan Breach Registry 2026** | The Japan Breach Registry 2026 | [GitHub](https://github.com/Leading-AI-IO/the-japan-breach-registry-2026)  |
| **Enterprise Security in The AI Era** | Where the Patch Ends — Reading Enterprise Security in the AI Era from the World’s Proposals | [GitHub](https://github.com/Leading-AI-IO/enterprise-security-in-the-ai-era)  |
| **User Interface in the AI Era** | User Interface in the AI Era: Redefining the Relationship Between Humans and AI | [GitHub](https://github.com/Leading-AI-IO/user-interface-in-the-ai-era)  |

---

## 👤 Author

**Satoshi Yamauchi** (山内 怜史)

* **AI Strategist & Business Designer at Sun Asterisk Inc.**

* **Founder / AI Strategist at [Leading.AI](https://www.leading-ai.io/)**

* For over fifteen years, working across the three domains of Business, Technology and Creative. After leading forty engagements as PL/PM as an IT consultant at Future Architect, he moved to Recruit to work on business strategy and new business development. At Sun Asterisk, as Business Designer and AI Strategist, he systematised "Depth & Velocity," a methodology for new business development with generative AI.

* This project is part of the research by Leading.AI.

* [📒 Read my insights on Note](https://note.com/satoshi_yamauchi)

* [🌐 Visit Leading.AI Official Website](https://www.leading-ai.io/)

---

## 🤝 Contributing

Issues and Pull Requests are welcome. Feedback on the structural analysis, newly published CAC filing notices, disclosure from listed companies, additional primary sources, corrections to typographical errors, and contributions to translation are all appreciated.

In particular, information is welcome from anyone who knows a route to the primary sources this book excluded from the body as unreached.

- The original fiscal 2025 financial statements of Zhipu (HKEX 2513)
- The licence and actual weight-distribution status of GLM-5.3
- The chips used for training at each company
- The sales model and deployment scale of the compute platforms behind iFlytek's "Spark" and SenseTime's "SenseCore"

(Added on November 6, 2026)<br>
The first item, the original fiscal 2025 financial statements of Zhipu AI / Z.ai (HKEX 2513), was reached in v1.2.

---

## 📝 License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).<br>
© 2026 Satoshi Yamauchi / [Leading AI](https://www.leading-ai.io/) — Licensed under CC BY 4.0
