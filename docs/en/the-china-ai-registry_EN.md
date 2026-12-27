# The China AI Registry ── 988 on the List

> **"The five Chinese AI models you can name are under 1% of the ones China counts."** <br>
> （あなたが名前を言える5つの中国AIモデルは、中国が数えているものの1%に満たない）

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Language](https://img.shields.io/badge/Language-English%20%7C%20Japanese-blue)](https://github.com/Leading-AI-IO/the-china-ai-registry)

![cover](../../assets/ogp_design.png)

<br/>

---

# Prologue: What Fraction of China's AI Industry Are These Five?

DeepSeek. Qwen. Kimi. GLM. MiniMax.

When Chinese AI models are discussed outside China, the names that appear tend to fall within these five.<br/>
A comparison table is built, benchmark scores and API prices lined up side by side, and the discussion ends there.

These five companies are real. The performance figures and the prices in that table are correct.

**The problem is the denominator.**

What fraction of China's AI industry do these five represent?

Neither the person who built the table nor the person who read it can answer.<br/>
**The denominator is unknown; only the numerators are being compared.**

China is opaque, so nothing can be done — that is the usual explanation.<br/>
But the denominator does not have to be estimated. **Chinese authorities publish it, with company names attached.**

**988.**<br/>
The cumulative number of generative AI services that had completed *bei'an* (filing) as of June 30, 2026.

The five companies above are among those 988. **The remaining 983 are also there.**

(Added on October 18, 2026)<br/>
On September 14, 2026, the CAC published the notice for July and August 2026.<br/>
In those two months, 124 services newly completed filing. Seven of them provide generative AI services that run on the smartphone itself.<br/>
133 applications and functions newly completed registration.<br/>
As of August 31, 2026, the cumulative totals stand at **1,112 filings and 731 registrations**.<br/>
Outside the five companies above, there are now 1,107. The larger the denominator grows, the smaller the share the five occupy.

---

## Why This Registry Exists

Providing a generative AI service in China requires filing with the authorities.

The legal basis is the *Interim Measures for the Management of Generative AI Services*（生成式人工智能服务管理暂行办法）.<br/>
Under these measures, the Cyberspace Administration of China（国家网信办, hereafter CAC）periodically publishes the filed information.

Alongside the 988 above, there is a second figure.

**598.**<br/>
The cumulative number of generative AI applications and functions that had completed registration.

Neither number is an estimate. Both come from a CAC notice dated July 10, 2026, whose text states that between May and June 2026, 120 services newly completed filing and 68 applications or functions newly completed registration.

On the CAC website, **twelve sets of attachments**, covering April 2024 through June 2026, are collected on a single page. Each attachment carries six columns: sequence number, jurisdiction, model name, filing entity, filing number, and filing date.<br/>
Which company, in which province, on which date, filed a model under which name. All of it is written down.

The interval of updates is two months.<br/>
April, August and November 2024. January, March, June, August, October and December 2025. February, April, and May–June 2026.

(Added on October 18, 2026)<br/>
With the notice of September 14, 2026, Attachment 13 (titled "Filed and Registered Information for Generative AI Services (August 2026)") was added to the hub page. There are now thirteen sets of attachments.

This registry was created for the purpose of managing expression. It is not a statistical instrument for industrial promotion.<br/>
**Yet the result is a public record that tracks the social deployment of generative AI in full.**

For the United States, the EU and Japan, this book was unable to confirm a corresponding public record.<br/>
Which company, in which line of business, deployed AI and when. **As a record that traces the full population at a national level, the only one this book could reach is this one.**

---

## Why Those Five

So why, out of 988, do those five appear in the articles?

**They were not selected for quality.**

```mermaid
flowchart TB
    P["CAC Filing Registry<br/><b>988 services</b>"]

    subgraph FILTER["Reachability filter from abroad"]
        direction TB
        F1["Is an API publicly available?"]
        F2["Are the weights distributed?"]
        F3["Is there English-language material?"]
    end

    V["Typical comparison article<br/><b>~10 companies</b>"]

    P --> FILTER --> V

    classDef g1 fill:#8F1A0A,stroke:#6B1307,stroke-width:2px,color:#FFFFFF
    classDef g2 fill:#C02410,stroke:#8F1A0A,stroke-width:2px,color:#FFFFFF
    classDef g3 fill:#E8563C,stroke:#C02410,stroke-width:2px,color:#1A1A1A
    classDef g4 fill:#F5A895,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    classDef g5 fill:#FCEBE7,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    class P g1
    class F1,F2,F3 g3
    class V g5
    style FILTER fill:#FDF4F2,stroke:#8F1A0A,stroke-width:2px,color:#8F1A0A
```

**The filter is reachability.**

Can it be called from abroad through an API. Are the weights distributed. Is there material in English.<br/>
Only what passes these three appears in comparison articles. What does not pass **disappears from the article altogether, existence and all.**

So those five are not "the representative Chinese AI models."<br/>
**They are the Chinese AI models observable from abroad.** Not a selection, but the output of a filter.

---

## What Lies on the Side That Did Not Pass the Filter

So what is in the 983 that disappeared?

**Converter control in a steel mill.** Hebei Yongyang Special Steel（河北永洋特鋼集団）has filed a "converter intelligent steelmaking model."<br/>
**Safety management in mining.** Cixian Xinsheng Coal Chemical has filed a "safety production control model."<br/>
**A water utility's call centre.** Beijing Waterworks Group（北京市自来水集団）has filed "Jingshui Customer Service."<br/>
**A municipal hotline.** The Beijing Citizen Hotline Service Center has filed the "12345 agent."<br/>
**Pressure-ulcer management support.** Jiangsu Province Hospital（江蘇省人民医院）has filed "PressGuard."<br/>
**Disaster response.** The Big Data Center of the Ministry of Emergency Management（応急管理部）has filed two: "Jiu'an-Zhiyan" and "Jiu'an-Zhitu."

Oil. Gas pipelines. Electric power. Aviation. Logistics. Aluminium.<br/>
**The backbone enterprises of national infrastructure have filed their own large models.**

Foreign companies are on the same list.<br/>
**Tesla Shanghai**（No. 843）. **IKEA China**（No. 825）. **Siemens China**（No. 674）. **Coca-Cola Shanghai**（No. 877）. **BMW China**（No. 912）. **ASUS Shanghai**（No. 823）.

Not one of these is offered abroad as an API. The weights are not distributed. There is no English documentation.<br/>
**Because they are not being sold outside the organisation.**

Their absence from the comparison table is only natural. **There is no way for them to be objects of comparison.**

And at the same time, these are **the most concrete record available of which lines of work generative AI has actually entered.**

Not a conversational assistant, and not internal document search.<br/>
**Processes and public services themselves.**

---

## What This Book Delivers

Place the denominator on the registry, and things invisible from the numerator side begin to appear.

This book does not compare Chinese AI models. It does not rank them. It does not recommend which to use. It does not forecast.

It does one thing.<br/>
**Using the authorities' registry as its population, it describes the shape of this industry.**

There are three things a reader can take away.

**First, deployment cases in your own sector.**<br/>
Chapter 4 organises the 988 by industry. **You can look up, at the level of company name and model name, which lines of work generative AI has actually entered in your own field.**

**Second, precedents for the practicalities of entering the Chinese market.**<br/>
How Tesla, IKEA, Siemens, BMW, Coca-Cola and ASUS have filed. Chapter 8 covers this. For companies with China operations, it is directly the answer to a research question.

**Third, a teaching case for reading the economics of an AI business in real figures.**<br/>
Chapter 6 reads the audited annual results of listed AI labs. Revenue growth, gross margin, and **where the cost of compute is recorded in the accounts.** The same cannot be confirmed for OpenAI or Anthropic. Both are private.

(Added on November 6, 2026)<br/>
On October 26, 2026, Anthropic filed a public registration statement (Form S-1) with the US Securities and Exchange Commission. OpenAI, as far as this book has confirmed, has filed only confidentially.<br/>
(Corrected on December 27, 2026)<br/>
The next sentence is wrong. The notes to the financial statements in the S-1 contain a table that separates cost of revenue from R&D. Anthropic listed in November 2026. See the correction and addendum in Chapter 6.<br/>
Anthropic's S-1, however, presents expenses by nature ("Compute and infrastructure," "Personnel" and so on), and this book could not read a split between cost of sales and R&D from it. The details are in the addendum to Chapter 6.

And one method underpins all of this.

**This industry is not counted by companies. It is counted by a registry.**

Placing the population on the registry settles several things automatically.

First, **who is in and who is out ceases to be the author's judgement.** It is decided by whether a name appears on the list.

Second, **the basis of classification sits on the authorities' side.** As described later, CAC filing numbers carry a prefix that identifies central state-owned enterprises. The author does not need to decide how to define a state-owned enterprise.

Third, **the update cycle ceases to be the author's convenience.** The registry is updated every two months. This book synchronises with that cycle.

And finally, **the limits also become the registry's limits.** The registry says nothing beyond "this was filed." Actual user numbers, revenue, technical performance — none of it is there. The boundary between what the registry can and cannot show coincides exactly with the boundary of this book.

---

## The Layers This Book Covers, and the Ones It Does Not

```mermaid
flowchart TB
    subgraph L1["Ⅰ. Writable from the registry alone"]
        direction TB
        A["<b>Chapter 1</b>　How to Read the Registry<br/>What is being counted"]
        B["<b>Chapter 2</b>　The Starting Point<br/>Eight entries on August 31, 2023"]
        C["<b>Chapter 3</b>　Order<br/>Recognition order vs. filing order"]
        D["<b>Chapter 4</b>　A Catalogue of Deployments<br/>Which lines of work AI entered"]
        A --> B --> C --> D
    end

    subgraph L2["Ⅱ. Requires stepping outside the registry"]
        direction TB
        E["<b>Chapter 5</b>　Direction of Dependence<br/>Whose chips, whose weights"]
        F["<b>Chapter 6</b>　Asymmetry of Disclosure<br/>AI economics in audited figures"]
        E --> F
    end

    subgraph L3["Ⅲ. What the reader takes away"]
        direction TB
        G["<b>Chapter 7</b>　Four Axes<br/>What to ask of a single company"]
        H["<b>Chapter 8</b>　What Readers Outside China Can Learn"]
        I["<b>Epilogue</b>　Limits of Observation<br/>What the registry cannot show"]
        G --> H --> I
    end

    L1 ==> L2 ==> L3

    classDef g1 fill:#8F1A0A,stroke:#6B1307,stroke-width:2px,color:#FFFFFF
    classDef g2 fill:#C02410,stroke:#8F1A0A,stroke-width:2px,color:#FFFFFF
    classDef g3 fill:#E8563C,stroke:#C02410,stroke-width:2px,color:#1A1A1A
    classDef g4 fill:#F5A895,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    classDef g5 fill:#FCEBE7,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    class A,B,C,D g2
    class E,F g4
    class G,H,I g5
    style L1 fill:#FDF4F2,stroke:#8F1A0A,stroke-width:2px,color:#8F1A0A
    style L2 fill:#FDF4F2,stroke:#DE2910,stroke-width:2px,color:#8F1A0A
    style L3 fill:#FDF4F2,stroke:#F5A895,stroke-width:2px,color:#8F1A0A
```

The layers not covered are also stated explicitly.

Comparison of the technical performance of individual models.<br/>
Verification of benchmark scores claimed by each company.<br/>
The chips used for training, for most companies.<br/>
The sales model and deployment scale of the compute platforms behind iFlytek's "Spark" and SenseTime's "SenseCore."<br/>
Independent measurement of Japanese-language performance for each model.

All of these bear on the subject. But **the primary sources could not be reached.**<br/>
Either no public data exists with all three of measurer, measurement date and version, or the companies have not disclosed it.

What could not be reached is not written as though it had been.<br/>
What this book does not do is stated at the outset.

---

## On the Handling of Sources

This book cites Chinese government notices and Hong Kong Stock Exchange filings at the same depth.<br/>
**Neither, however, is treated as neutral description.**

A CAC notice is a statement of how the Chinese side has decided to manage its own generative AI services.<br/>
A listed company's annual results are a statement of how the company explains its own performance. Having been audited makes them more reliable, but they remain the company's own words.

This book places the two side by side, with their nature made explicit.

Where a statement rests on news reporting, that is stated.<br/>
Figures whose primary sources could not be reached are not recorded.

In preparing this book, three research engines were run in parallel. **One of them declared certain sources unreachable and then asserted their contents in its output anyway, citing a video description field and a third-party unofficial repository.** All such passages have been excluded. Details are given in the Epilogue.

The author has no commercial relationship with any Chinese government agency, AI company, or semiconductor firm, and receives no funding from any of them.<br/>
**This book has no position to protect.**

<br/>

---

### References

1. Cyberspace Administration of China, "Notice on the Publication of Filed Information for Generative AI Services (May–June 2026)" (July 10, 2026) — source for the cumulative 988 and 598, and for the 120 and 68 newly filed in the period<br/>
   <https://www.cac.gov.cn/2026-07/10/c_1785427810632554.htm>
2. Cyberspace Administration of China, "Notice on the Publication of Filed Information for Generative AI Services" (April 2, 2024; hub page for Attachments 1–12) — source for the twelve intervals and the location of the company-level lists<br/>
   <https://www.cac.gov.cn/2024-04/02/c_1713729983803145.htm>
3. *Interim Measures for the Management of Generative AI Services*（生成式人工智能服务管理暂行办法）— the legal basis of the filing regime, cited in the body of the notices above
4. Cyberspace Administration of China, Attachment 12, "Filed and Registered Information for Generative AI Services (May–June 2026)" — source for the cases listed in this Prologue (No. 908 Jingshui Customer Service, No. 877 Happy Buddy, No. 912 BMW-AI, No. 979 converter intelligent steelmaking model, No. 980 Lao-language foundation model, Registration No. 539 the 12345 agent, Registration No. 569 PressGuard, Registration No. 584 Xinhua Yudian)

(Added on October 18, 2026)<br/>
5. Cyberspace Administration of China, "Notice on the Publication of Filed Information for Generative AI Services (July–August 2026)" (September 14, 2026) — source for the 124 filings (seven of them on-device) and 133 registrations newly completed in the period, and for the cumulative 1,112 and 731 as of August 31, 2026<br/>
   <https://www.cac.gov.cn/2026-09/14/c_1791136833136332.htm>

<br/>

---

# Chapter 1: How to Read the Registry ── What the Authorities Are Counting

Before the figure 988 can be used, what kind of figure it is must be settled.<br/>
Leave that vague and every comparison downstream loses its meaning.

## The Object Is Services With "Public-Opinion Attributes or Social Mobilisation Capability"

The body of the CAC notice defines the object of filing as follows.

> 提供具有舆论属性或者社会动员能力的生成式人工智能服务的，可通过属地网信部门履行备案程序

**"Those who provide generative AI services with public-opinion attributes or social mobilisation capability may complete filing procedures through the cyberspace administration department of their jurisdiction."** That is the condition.

So 988 is not "every AI model that exists in China."<br/>
**It is the full population of services that the authorities have judged capable of influencing public opinion or mobilising society.**

This definition is often overlooked. For this book, however, it is convenient rather than awkward.<br/>
Because **a criterion of "what the authorities have recognised as socially influential" contains none of the author's own judgement.**

## 988 and 598 Cannot Be Added

Two figures appear in the notice.

- Filed（已备案）**generative AI services**: 988
- Registered（已登记）**generative AI applications or functions**: 598

The former are services, the latter applications or functions.<br/>
Their sequence numbers run in separate series, and within a single PDF, filings run from No. 869 to No. 988 while registrations run from No. 531 to No. 598 — **two independent tracks side by side.**

So the statement "China has 1,586 AI models" does not hold.<br/>
The things being counted are different.

There is also an institutional relationship between the two. The second paragraph of the notice states:

> 已上线的生成式人工智能应用或功能，应在显著位置或产品详情页面公示所使用已备案生成式人工智能服务情况，注明模型名称及备案号

**Applications or functions already online must disclose, in a prominent position or on the product detail page, the filed generative AI service they use, stating the model name and filing number.**

So the 598 registered applications each use one of the 988 filed services, and bear an obligation to display it.<br/>
**These are two lists in a hierarchical relationship.** Which is precisely why they cannot be added.

```mermaid
flowchart TB
    subgraph APP["Registered applications and functions: 598"]
        direction LR
        P1["Application ①"]
        P2["Application ②"]
        P3["Function ③"]
    end

    subgraph SVC["Filed services: 988"]
        direction LR
        S1["Model A"]
        S2["Model B"]
    end

    P1 -->|discloses model name and filing number| S1
    P2 --> S1
    P3 --> S2

    classDef g1 fill:#8F1A0A,stroke:#6B1307,stroke-width:2px,color:#FFFFFF
    classDef g2 fill:#C02410,stroke:#8F1A0A,stroke-width:2px,color:#FFFFFF
    classDef g3 fill:#E8563C,stroke:#C02410,stroke-width:2px,color:#1A1A1A
    classDef g4 fill:#F5A895,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    classDef g5 fill:#FCEBE7,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    class P1,P2,P3 g4
    class S1,S2 g2
    style APP fill:#FDF4F2,stroke:#DE2910,stroke-width:2px,color:#8F1A0A
    style SVC fill:#FDF4F2,stroke:#8F1A0A,stroke-width:2px,color:#8F1A0A
```

Multiple registered applications sit on top of a single filed service.<br/>
**A referencing relationship, not an additive one.**

## The Attachments Are Deltas, Not Cumulative Lists

The CAC hub page lists Attachments 1 through 12.<br/>
At first glance it looks as though opening Attachment 12 would show all 988.

It does not.

Attachment 12 (May–June 2026) contains **only 120 filings, Nos. 869–988, and only 68 registrations, Nos. 531–598.**<br/>
This matches exactly the notice's statement that 120 were newly filed and 68 newly registered.

**Each attachment records only the new entries for its period. It is a delta list.**

```mermaid
flowchart TB
    F1["Attachment 1　April 2024<br/>Nos. 1–117"]
    F2["Attachment 2　August 2024<br/>Nos. 118–188"]
    FM["Attachments 3–11　Nov 2024 – Apr 2026<br/>Nos. 189–868"]
    F12["Attachment 12　May–June 2026<br/>Nos. 869–988"]
    TOTAL["<b>Cumulative 988</b><br/>holds only once all twelve are joined"]

    F1 --> F2 --> FM --> F12
    F1 -.-> TOTAL
    F2 -.-> TOTAL
    FM -.-> TOTAL
    F12 -.-> TOTAL

    classDef g1 fill:#8F1A0A,stroke:#6B1307,stroke-width:2px,color:#FFFFFF
    classDef g2 fill:#C02410,stroke:#8F1A0A,stroke-width:2px,color:#FFFFFF
    classDef g3 fill:#E8563C,stroke:#C02410,stroke-width:2px,color:#1A1A1A
    classDef g4 fill:#F5A895,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    classDef g5 fill:#FCEBE7,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    class F1 g4
    class F2 g4
    class FM g3
    class F12 g2
    class TOTAL g1
```

**Open any single one of them and 988 will not be there.**

To obtain the full 988, Attachments 1 through 12 must all be joined.<br/>
This book did so. The result confirms that **filings connect without gaps from No. 1 to No. 988, and registrations from No. 1 to No. 598.**

This structure has a secondary effect.<br/>
Twelve delta lists stacked at two-month intervals mean **who filed when can be traced chronologically.** A single cumulative list would have destroyed that information.

One further note: Attachment 1 (April 2024) carries a different title.<br/>
The other eleven are titled "Filed **and Registered** Information for Generative AI Services," whereas Attachment 1 is titled only "Filed Information for Generative AI Services."<br/>
**The registration list does not exist in Attachment 1; it begins at No. 1 in Attachment 2 (August 2024).** The application-registration regime began later than service filing.

(Added on October 18, 2026)<br/>
With the notice of September 14, 2026, Attachment 13 was added to the hub page.<br/>
According to the notice, 124 services newly completed filing and 133 applications or functions newly completed registration between July and August 2026.<br/>
The cumulative totals now stand at 1,112 filings and 731 registrations (988 + 124 = 1,112 and 598 + 133 = 731, consistent with the previous cumulative figures).<br/>
At the time of this addendum, however, **this book has not yet joined the entries in Attachment 13.**<br/>
Confirming that the sequence numbers connect without gaps once Attachment 13 is joined, and recounting the industry and jurisdiction distributions in Chapter 4, are left to the next version.

(Added on November 6, 2026)<br/>
On September 23, 2026, the CAC published, separately from its bimonthly notices, the filing of three generative AI services that run on-device on smartphones.<br/>
They are "YOYO Claw" (provided by Honor's Shenzhen software entity, 深圳荣耀软件技术有限公司, for Honor phones), "Xiaomi miclaw" (provided by Xiaomi Inc., 小米科技有限责任公司, for Xiaomi phones) and "阶跃终端 AI" (StepFun Terminal AI; provided by 智源星辰（上海）智能科技有限公司, a Shanghai company whose English name this book has not confirmed, for StepFun phones).<br/>
The notice presents the breakdown of the three as an image, which this book could not confirm as text. The service names and providers come from IT Home's report, which quotes the CAC's official account (网信中国).<br/>
The notice of September 14 states that 7 of its 124 filings were on-device services. Whether the three filed on September 23 will be counted in the next bimonthly notice will be checked against that notice.<br/>
As of November 6, 2026, the notice covering September–October 2026 has not been published, and this book has not yet joined the entries in Attachment 13.

(Added on November 22, 2026)<br/>
On November 20, 2026, the CAC published the notice for September–October 2026. It added 133 filings and 224 registrations, bringing the cumulative totals as of October 31, 2026 to 1,245 filings and 955 registrations (1,112 + 133 = 1,245; 731 + 224 = 955).<br/>
This book has joined the entries in Attachments 13 and 14. From Attachment 13, filings of services that run on the smartphone itself are published in a **separate table** whose sequence numbers start at 1 (提供手机端侧生成式人工智能服务已备案信息). Attachment 14 adds a table of filings for anthropomorphic-interaction services (拟人化互动服务场景生成式人工智能服务已备案信息) and a table of changes to filing information (生成式人工智能服务已备案变更信息).<br/>
The regular filing table runs without gaps to No. 1,234, the on-device table to No. 10, and the anthropomorphic-interaction table to No. 1. Their sum, 1,245, matches the cumulative total in the notice. Registrations run without gaps to No. 955.<br/>
The three on-device services announced separately on September 23 appear in Attachment 14's on-device table as Nos. 8–10, each with a filing date of 2026/9/23.<br/>
There is one change to filing information: the filing entity of No. 218, 可灵 (Kling), is listed as 北京可灵科技有限公司(原为北京快手科技有限公司) — Beijing Kling Technology, formerly Beijing Kuaishou Technology — with a change date of 2026/10/30.<br/>
**The registry now publishes changes as well as additions.** This book's data does not rewrite the original row; the change is recorded in a separate table (`docs/DATA_SPEC_en.md`). The industry and jurisdiction distributions in Chapter 4 have not yet been recounted.

(Added on December 27, 2026)<br/>
This book checked the CAC hub page on December 27, 2026. The latest attachment is still Attachment 14, and the CAC's list of notices shows no generative-AI filing notice after November 20, 2026. **No rows were added to the registry in this version.**<br/>
Instead, this book confirmed the notices for Attachments 1–10 on the CAC's pages and compared the counts they state with the rows in the attachments. No individual notices were found for Attachments 2 and 3.<br/>
Only one count of new entries does not match: registrations in Attachment 8 (September–October 2025). The notice states 35 new registrations; the attachment has 43 rows. The cumulative figure of 306 matches the attachment, and the 330 registrations stated in the annual notice for 2025 match the rows of Attachments 5–9 combined.<br/>
For Attachment 6 (April–June 2025), press reports at the time gave 74 new registrations, but the notice page now states 77, which matches the attachment.<br/>
One more point: the three on-device services of September 23 were not the first to be announced separately. On July 15, 2026, the CAC had separately announced seven, including Apple Intelligence (Apple智能). They appear in Attachment 13's on-device table as Nos. 1–7.<br/>
In the image attached to the September 23 notice, the filing date of all three services is September 22, 2026, one day earlier than in Attachment 14. **Even the authorities' own documents can disagree on counts and dates.** This book's data keeps the attachment's values and records the discrepancies.<br/>
On anthropomorphic interaction, the Interim Measures for the Administration of AI Anthropomorphic Interaction Services (人工智能拟人化互动服务管理暂行办法; this book's translation) were promulgated on April 10, 2026 and took effect on July 15. The notice does not say how they relate to the new table in Attachment 14.

## Comprehensive, but Not Machine-Readable

Having set out the registry's usefulness, its limits are recorded here as well.

**First, in places the sequence numbers are not in ascending order.**

In Attachment 1, No. 107 is followed by No. 110, then 108, 111, 109, 112.<br/>
These are not gaps. The rows are arranged by filing date (March 11 → March 18 → March 14 → March 18 → March 20), and **prioritising date order has put the sequence numbers out of sequence.**

**Second, there are column shifts in the official PDF.**

In Nos. 340–345 of the March 2025 attachment, the contents of column 3 (model name) and column 4 (filing entity) are swapped. Column 3 holds a company name, "SenseTime Shenzhen"（深圳市商汤科技有限公司）, and column 4 holds a model name, "SenseTime AI code generation model"（商汤AI代码生成模型）.<br/>
This book does not correct it and **retains the original column positions.** Correction is interpretation, not transcription.

**Third, there is stray text.**

In No. 414 of the June 2025 attachment, the filing entity reads "**司**珠海读书郎软件科技有限公司（Zhuhai Readboy Software）." The leading 司 is not deleted or corrected.

These three may look trivial. But **so long as the registry is used as a statistical population, the fact that being an official document and being machine-readable are different things must be disclosed in advance.**

## What the Registry Cannot Count

**The relation between companies and models is one-to-many.**

ModelBest（北京面壁智能科技 / ModelBest）has four filings: No. 20 "MianbiLuka LUCA," No. 625 "MiniCPM-V," No. 673 "MiniCPM-O," and No. 685 "Fazhi Fuyi."<br/>
(Corrected on November 22, 2026)<br/>
Checked against the data, Shanghai Hanshu Technology has four filings (No. 699 "LongCatVL," No. 700 "LongCatS," No. 790 "LongCatT2I," No. 791 "LongCatT2V"). The filing entity of No. 202 "LongCatdp" is 上海汉涛信息咨询有限公司 (English name not confirmed), not Shanghai Hanshu Technology. The five filings bearing the LongCat name are split across two legal entities.<br/>
Shanghai Hanshu Technology（上海汉枢科技, of the Meituan group）has five: "LongCatdp," "LongCatVL," "LongCatS," "LongCatT2I," "LongCatT2V."

**So 988 does not mean 988 companies.**

There is a further complication.<br/>
(Corrected on November 22, 2026)<br/>
Recounted across Attachments 1–12, Xiaomi Inc.（小米科技有限责任公司）has six filings (No. 68 "小爱同学AI助手," No. 140 "小米大语言模型," No. 350 "小米澎湃视觉," No. 461 "小米澎湃影像," No. 532 "小米澎湃感知," No. 763 "Xiaomi MiMo"). Besides Meizhuo Software Design's two, another entity also files under the brand: 小米汽车科技有限公司 (Xiaomi's automotive entity; English name not confirmed), No. 572 "小米多端融合." In Attachments 13 and 14, Xiaomi Inc. also filed two entries in the on-device table (No. 5 "小米澎湃AI," No. 8 "Xiaomi miclaw").<br/>
Xiaomi（小米科技有限責任公司）has three filings, while "Meizhuo Software Design (Beijing)"（美卓軟件設計（北京）有限公司）has two — "Xiaomi on-device text" and "Xiaomi Pengpai imaging."<br/>
**The same brand is filed under a different legal entity as well.** String matching on company names cannot capture the group's real count.

Aggregating by company requires entity reconciliation.<br/>
And the CAC table **has no column for reconciling legal entities.**

### References

1. Cyberspace Administration of China, "Notice on the Publication of Filed Information for Generative AI Services" (April 2, 2024; hub page for Attachments 1–12)<br/>
   <https://www.cac.gov.cn/2024-04/02/c_1713729983803145.htm>
2. Cyberspace Administration of China, "Filed and Registered Information for Generative AI Services (May–June 2026)" notice (July 10, 2026)<br/>
   <https://www.cac.gov.cn/2026-07/10/c_1785427810632554.htm>
3. Cyberspace Administration of China, "Filed and Registered Information for Generative AI Services (March–April 2026)" notice (May 13, 2026)<br/>
   <https://www.cac.gov.cn/2026-05/13/c_1780413225190669.htm>

(Added on October 18, 2026)<br/>
4. Cyberspace Administration of China, "Notice on the Publication of Filed Information for Generative AI Services (July–August 2026)" (September 14, 2026)<br/>
   <https://www.cac.gov.cn/2026-09/14/c_1791136833136332.htm>

(Added on November 6, 2026)<br/>
5. Cyberspace Administration of China, "Notice on the Publication of Filed Information for Three Generative AI Services Provided On-Device on Mobile Phones" (September 23, 2026)<br/>
   <https://www.cac.gov.cn/2026-09/23/c_1791913977404975.htm>
6. IT Home（IT之家）, "Honor YOYO Claw, Xiaomi miclaw and StepFun Terminal AI: three on-device generative AI services for mobile phones pass CAC filing" (September 23, 2026) — source for the service names, providers and filing date of the three services. **Based on news reporting**<br/>
   <https://www.ithome.com/1/006/344.htm>

(Added on December 27, 2026)<br/>
7. Cyberspace Administration of China, notice of seven filed on-device generative AI services (July 15, 2026)<br/>
   <https://www.cac.gov.cn/2026-07/15/c_1785861480767004.htm>
8. Cyberspace Administration of China, filing notice for April–June 2025 (July 11, 2025)<br/>
   <https://www.cac.gov.cn/2025-07/11/c_1753948489002783.htm>
9. Cyberspace Administration of China, filing notice for September–October 2025 (November 11, 2025)<br/>
   <https://www.cac.gov.cn/2025-11/11/c_1764585284364412.htm>
10. Cyberspace Administration of China, annual filing notice for 2025 (January 9, 2026)<br/>
   <https://www.cac.gov.cn/2026-01/09/c_1769688009588554.htm>
11. Cyberspace Administration of China and four other departments, 人工智能拟人化互动服务管理暂行办法 (promulgated April 10, 2026; effective July 15, 2026)<br/>
   <https://www.cac.gov.cn/2026-04/10/c_1777558395078289.htm>
12. The URLs and counts of the notices for Attachments 1 and 4–10 are all in `data/sources.csv`

<br/>

---

# Chapter 2: The Starting Point ── Eight Entries on August 31, 2023

When China's AI industry began depends on whom you ask.<br/>
**But when filing began is fixed to a single date.**

## Eight Entries, on the Same Day

The first eight rows of Attachment 1 all carry a filing date of August 31, 2023.

| No. | Jurisdiction | Model name | Filing entity |
| --- | --- | --- | --- |
| 1 | Beijing | 文心一言 (ERNIE Bot) | 北京百度网讯科技有限公司 (Baidu) |
| 2 | Beijing | 智谱清言 (ChatGLM) | 北京智谱华章科技有限公司 (Zhipu AI / Z.ai) |
| 3 | Beijing | 云雀大模型 (Skylark) | 北京抖音信息服务有限公司 (Douyin / ByteDance) |
| 4 | Beijing | 百应 (Baiying) | 北京百川智能科技有限公司 (Baichuan AI) |
| 5 | Beijing | 紫东太初大模型开放平台 (Zidong Taichu) | 中国科学院自动化研究所 (Institute of Automation, CAS) |
| 6 | Shanghai | abab | 上海稀宇科技有限公司 (MiniMax) |
| 7 | Shanghai | 日日新 (SenseNova) | 上海商汤智能科技有限公司 (SenseTime) |
| 8 | Shanghai | 书生·浦语 (InternLM) | 上海人工智能创新中心 (Shanghai AI Laboratory) |

Five in Beijing, three in Shanghai.<br/>
Baidu, Zhipu, ByteDance (Douyin), Baichuan, the Institute of Automation of the Chinese Academy of Sciences, MiniMax (Xiyu), SenseTime, and Shanghai AI Lab.

**A national research institute is in from day one.**

No. 5, the Institute of Automation, is a directly affiliated institute of the Chinese Academy of Sciences; No. 8, Shanghai Artificial Intelligence Laboratory, is a research institution operated through the Shanghai Artificial Intelligence Innovation Center.<br/>
It is not that eight private firms filed first and state institutions caught up later. **They appear on the same day, on the same list, side by side.**

## The Order of What Followed

Filings continued in the following order.

| No. | Model name | Filing entity | Filing date |
| --- | --- | --- | --- |
| 9 | 星火认知大模型 (Spark) | 科大讯飞股份有限公司 (iFlytek) | 2023/9/4 |
| 10 | 360智脑大模型 (360 Zhinao) | 三六零科技集团有限公司 (Qihoo 360) | 2023/9/11 |
| 11 | 通义千问大模型 (Qwen / Tongyi Qianwen) | 阿里巴巴达摩院 (Alibaba DAMO Academy) | 2023/9/12 |
| 12 | 腾讯混元助手大模型 (Tencent Hunyuan) | 深圳市腾讯计算机系统有限公司 (Tencent) | 2023/9/14 |
| 13 | 华为云盘古NLP大模型 (Huawei Cloud Pangu NLP) | 华为云计算技术有限公司 (Huawei Cloud) | 2023/9/19 |
| 14 | 智慧助手（小艺 / Celia） | 华为软件技术有限公司 (Huawei Software) | 2023/9/27 |
| 16 | Moonshot (Kimi) | 北京月之暗面科技有限公司 (Moonshot AI) | 2023/11/3 |
| 20 | 面壁露卡 LUCA | 北京面壁智能科技有限责任公司 (ModelBest) | 2023/11/3 |
| 21 | 美团大模型「通慧」(Meituan Tonghui) | 北京三快科技有限公司 (Meituan) | 2023/11/3 |
| 35 | 阶跃 (Step) | 上海阶跃星辰智能科技有限公司 (StepFun) | 2023/11/24 |
| 67 | 零一万物大模型 (Yi) | 北京零一万物科技有限公司 (01.AI) | 2024/1/17 |

One detail concerning Huawei.<br/>
No. 13, "Huawei Cloud Pangu NLP," is filed by Huawei Cloud Computing Technologies with **Guizhou** as its jurisdiction. No. 14, "Celia," is filed by Huawei Software Technologies with **Jiangsu** as its jurisdiction.<br/>
Two models from the same group, filed under different legal entities, from different provinces. The entity-reconciliation problem described in Chapter 1 is present from the registry's earliest period.

## Central State-Owned Enterprises From February 2024

At No. 87, a jurisdiction unlike any before it appears.

| No. | Jurisdiction | Model name | Filing entity | Filing number | Filing date |
| --- | --- | --- | --- | --- | --- |
| 87 | **国资委** | 九天自然语言交互大模型 (Jiutian) | 中国移动通信有限公司 (China Mobile) | **ZhongYangQiYe**-JiuTian-20240123 | 2024/2/7 |

The jurisdiction column holds neither a province nor a municipality. **国资委** — the State-owned Assets Supervision and Administration Commission (SASAC).<br/>
And the filing number carries the prefix `ZhongYangQiYe-` (central enterprise).

Central state-owned enterprises are filed by jurisdiction of supervision, not by geography.<br/>
This numbering rule is treated in detail in Chapter 4. What should be recorded here is that **the rule exists from the early period of the regime and is consistent throughout.**

### References

1. Cyberspace Administration of China, Attachment 1, "Filed Information for Generative AI Services (April 2024)"<br/>
   <https://www.cac.gov.cn/2024-04/02/c_1713729983803145.htm>
2. Cyberspace Administration of China, Attachment 2, "Filed and Registered Information for Generative AI Services (August 2024)"<br/>
   <https://www.cac.gov.cn/2024-04/02/c_1713729983803145.htm>

<br/>

---

# Chapter 3: Recognition Order and Filing Order Do Not Coincide

Take the table from the previous chapter and sort it differently.

## No. 2 and No. 152

| Company | Model | No. | Filing date |
| --- | --- | --- | --- |
| Zhipu AI / Z.ai（智譜） | 智谱清言 (ChatGLM) | **2** | 2023/8/31 |
| MiniMax | abab | **6** | 2023/8/31 |
| Shanghai AI Laboratory | 书生·浦语 (InternLM) | **8** | 2023/8/31 |
| Alibaba（阿里） | 通义千问 (Qwen) | 11 | 2023/9/12 |
| Huawei（華為） | 华为云盘古NLP (Pangu NLP) | 13 | 2023/9/19 |
| Moonshot AI（月之暗面） | Moonshot (Kimi) | 16 | 2023/11/3 |
| ModelBest（面壁智能） | 面壁露卡 LUCA | 20 | 2023/11/3 |
| StepFun（阶跃星辰） | 阶跃 (Step) | 35 | 2023/11/24 |
| 01.AI（零一万物） | 零一万物大模型 (Yi) | 67 | 2024/1/17 |
| **DeepSeek（深度求索）** | **求索对话DeepSeek Chat** | **152** | **2024/5/13** |

DeepSeek's filing number is `Beijing-DeepseekChat-202404280016`. The filing entity is 北京深度求索人工智能基础技术研究有限公司 (DeepSeek).

**No. 152.**

The company that drew global attention in early 2025, and whose name comes up most often outside China as the face of Chinese AI, is the 152nd entry on the authorities' registry.<br/>
That is 76 times later than Zhipu, and 9.5 times later than Moonshot.

This is not a statement that DeepSeek is inferior.<br/>
**It is the fact that the order in which the world discovered this industry and the order in which the industry was filed at home do not coincide.**

```mermaid
flowchart TB
    subgraph REG["Filing order on the authorities' registry"]
        direction TB
        R1["No. 2　Zhipu AI"]
        R2["No. 6　MiniMax"]
        R3["No. 16　Moonshot AI"]
        R4["No. 152　DeepSeek"]
        R1 --> R2 --> R3 --> R4
    end

    subgraph WORLD["Spread of recognition abroad"]
        direction TB
        W1["DeepSeek　named most often"]
        W2["Qwen / Kimi　next"]
        W3["Zhipu / MiniMax　limited mention"]
        W1 --> W2 --> W3
    end

    R4 -.->|the same firms sit at opposite ends| W1
    R1 -.-> W3

    classDef g1 fill:#8F1A0A,stroke:#6B1307,stroke-width:2px,color:#FFFFFF
    classDef g2 fill:#C02410,stroke:#8F1A0A,stroke-width:2px,color:#FFFFFF
    classDef g3 fill:#E8563C,stroke:#C02410,stroke-width:2px,color:#1A1A1A
    classDef g4 fill:#F5A895,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    classDef g5 fill:#FCEBE7,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    class R1 g1
    class R2 g2
    class R3 g3
    class R4 g5
    class W1 g1
    class W2 g3
    class W3 g5
    style REG fill:#FDF4F2,stroke:#8F1A0A,stroke-width:2px,color:#8F1A0A
    style WORLD fill:#FDF4F2,stroke:#DE2910,stroke-width:2px,color:#8F1A0A
```

**The same two companies are placed at opposite ends of two orderings.**

## What the "Six Little Dragons" Actually Captures

Chinese AI startups are sometimes referred to collectively as the "six little dragons of large models"（大模型六小龍）.<br/>
The membership varies by commentator, but Moonshot AI（月之暗面）, Zhipu AI（智譜）, MiniMax, Baichuan AI（百川）, 01.AI（零一万物）and StepFun（阶跃星辰）are the names most often given.

Apply the sequence numbers.

| Company | No. |
| --- | --- |
| Zhipu AI（智譜） | 2 |
| MiniMax | 6 |
| Baichuan AI（百川） | 4 |
| Moonshot AI（月之暗面） | 16 |
| StepFun（阶跃星辰） | 35 |
| 01.AI（零一万物） | 67 |

**All six fall within the first 100.**

What the label points to is not the six most capable companies.<br/>
**It is the group that completed filing in the earliest period of the regime.** On the registry, at least, that is how it looks.

And DeepSeek is filed after every one of those six.

## What Produced This Order

The order of filing is not determined by model performance.<br/>
Three things can be read from the registry.

**First, procedure runs through the cyberspace administration department of the jurisdiction.** As the notice states, filing goes via the local department. Processing speed may differ by region.

**Second, the timing at which the object criterion was met.** Because the object is providers of services with "public-opinion attributes or social mobilisation capability," the timing of public release governs the timing of filing.

**Third, the date the company was founded.** DeepSeek（深度求索）was founded in 2023. Many of the companies at Nos. 1–8 had businesses well before that.

Nothing beyond this can be drawn from the registry.<br/>
**Why DeepSeek was 152nd cannot be answered from this book's sources.** What can be answered is that it was 152nd.

### References

1. Cyberspace Administration of China, Attachment 1, "Filed Information for Generative AI Services (April 2024)" — source for Nos. 2, 6, 8, 11, 13, 16, 20, 35 and 67<br/>
   <https://www.cac.gov.cn/2024-04/02/c_1713729983803145.htm>
2. Cyberspace Administration of China, Attachment 2, "Filed and Registered Information for Generative AI Services (August 2024)" — source for No. 152 (求索对话DeepSeek Chat; filing number Beijing-DeepseekChat-202404280016; filing date 2024/5/13)<br/>
   <https://www.cac.gov.cn/2024-04/02/c_1713729983803145.htm>
3. Cyberspace Administration of China, "Notice on the Publication of Filed Information for Generative AI Services" (April 2, 2024) — the notice text underpinning this chapter's statement that filing proceeds through the jurisdiction's cyberspace administration department<br/>
   <https://www.cac.gov.cn/2024-04/02/c_1713729983803145.htm>

**Note**: For the label "six little dragons of large models" itself, no primary source establishing its origin could be reached. This chapter treats only the existence of the label and the sequence numbers of the companies counted under it, and does not discuss its provenance.

<br/>

---

# Chapter 4: A Catalogue of Deployments ── Which Lines of Work AI Entered

The preceding chapters covered how to read the registry and the order in which entries appear.<br/>
**This chapter reads the registry by industry.**

The ten or so companies that appear in articles outside China are all "companies that sell AI."<br/>
The remainder of the 988 contains **a great many organisations on the using side.** Those speak more directly to the state of deployment.

---

## The Jurisdiction "国资委" ── The Basis of Classification Sits on the Authorities' Side

First, one classification instrument.

The jurisdiction column of the filing registry lists provinces, autonomous regions and municipalities. Beijing, Guangdong, Shanghai, Jiangsu, Zhejiang.<br/>
Among them sits one entry that is not geographic.

**国资委** — the State-owned Assets Supervision and Administration Commission of the State Council (SASAC).

Rows carrying this jurisdiction have filing numbers that begin, without exception, with `ZhongYangQiYe-` (central enterprise).<br/>
**Central state-owned enterprises are filed by supervisory jurisdiction, not by location.**

This gives the criterion an important property.<br/>
The author does not have to judge whether a given company is state-owned. **The authorities' numbering rule has already decided.**

(Added on December 27, 2026)<br/>
Counted through Attachment 14, this rule has exceptions. All 16 rows under 国资委 still have filing numbers beginning with `ZhongYangQiYe-`. But **not every filing by a central enterprise falls under 国资委.**<br/>
TravelSky (中国民航信息网络) is filed under 国资委 at No. 394 and under Beijing at No. 738. China Tower (中国铁塔) is under 国资委 at No. 802 and under Beijing at Nos. 1063 and 1064. China Telecom (中国电信集团), No. 1201, is also under Beijing.<br/>
The 16 filings under 国资委 are therefore not all the filings by central enterprises. The notices do not say when 国资委 is used.

---

## Backbone Infrastructure ── Eleven Central State-Owned Enterprises

(Corrected on November 22, 2026)<br/>
Recounted with the v1.3 data (Attachments 1–14), the jurisdiction 国资委 carries **16 filings by 15 enterprises**. The table below omitted the following four filings in Attachments 10 and 11. Attachments 13 and 14 add no new rows with this jurisdiction.

| No. | Model name | Filing entity | Filing date |
| --- | --- | --- | --- |
| 755 | 太阳石大模型 | 中国煤炭科工集团有限公司 (China Coal Technology & Engineering Group) | 2026/1/26 |
| 759 | 太极 | 东风汽车集团有限公司 (Dongfeng Motor Corporation) | 2026/2/2 |
| 796 | 电擎大模型 | 中国电气装备集团有限公司 (China Electrical Equipment Group) | 2026/2/27 |
| 802 | 经纬 | 中国铁塔股份有限公司 (China Tower) | 2026/3/16 |

All four filing numbers also begin with `ZhongYangQiYe-`. The industries extend to coal technology and equipment, automobiles, electrical equipment and telecom towers.

Across the full period, twelve entries carry the jurisdiction 国资委, filed by eleven distinct enterprises.

| No. | Model name | Filing entity | Filing date |
| --- | --- | --- | --- |
| 87 | 九天自然语言交互大模型 (Jiutian) | 中国移动通信有限公司 (China Mobile) | 2024/2/7 |
| 124 | 联通元景大模型 (Yuanjing) | 中国联合网络通信集团有限公司 (China Unicom) | 2024/4/24 |
| 168 | 航旅纵横千穰大模型 (Qianrang) | 中航信移动科技有限公司 (TravelSky Mobile) | 2024/7/12 |
| 199 | 昆仑大模型 (Kunlun) | **中国石油天然气集团有限公司 (CNPC)** | 2024/8/23 |
| 237 | 管网 (PipeChina LM) | **国家石油天然气管网集团有限公司 (PipeChina)** | 2024/10/23 |
| 247 | 光明大模型 (Guangming) | **中国电力科学研究院 (China Electric Power Research Institute)** | 2024/11/8 |
| 254 | 九天多模态 (Jiutian Multimodal) | 中国移动通信有限公司 (China Mobile) | 2024/11/23 |
| 276 | 小可大模型 (Xiaoke) | **中国电科集团 (CETC)** | 2024/12/16 |
| 394 | 启航大模型 (Qihang) | 中国民航信息网络股份有限公司 (TravelSky) | 2025/4/29 |
| 440 | 流云大模型 (Liuyun) | **中国物流集团 (China Logistics Group)** | 2025/7/2 |
| 454 | 坤安大模型 (Kun'an) | **中铝集团 (Chinalco)** | 2025/7/10 |
| 472 | 擎源大模型 (Qingyuan) | **国家能源集团 (China Energy Investment Corp.)** | 2025/7/22 |

Oil. Gas pipelines. Electric power. Telecommunications (two). Electronics technology. Civil aviation (two). Logistics. Aluminium. Energy.

No. 276, CETC（中国电科集团 / China Electronics Technology Group Corporation）, is a central enterprise whose core business is defence electronics.<br/>
No. 237, PipeChina（国家石油天然气管网集团）, is a state-owned pipeline operator established in 2019.<br/>
No. 247, the China Electric Power Research Institute, is a research body under the State Grid Corporation of China（国家電網公司）.

**In Japanese terms, it would be as if JERA, NTT, JR, NYK Line and Nippon Light Metal each held their own large model and had filed it with the state.**

(Corrected on November 22, 2026)<br/>
In this paragraph, "eleven" should read 16 filings by 15 enterprises (see the correction at the start of this section).

Not one of these eleven appears in existing articles on Chinese AI models.<br/>
Not because the articles are inaccurate. **These models cannot be used from abroad, so they structurally cannot enter an article built on calling APIs and comparing them.**

---

## Reading by Industry ── Where Your Own Sector Sits

The following are deployment cases extracted from the registry by industry.<br/>
**Find the row for your own sector and read it.** Note the sequence number and the primary source can be checked in the attachments.

### Manufacturing and materials

| No. | Model name | Filing entity | What it is used for |
| --- | --- | --- | --- |
| 979 | 転炉智能煉鋼大模型 | 河北永洋特鋼集団 (Hebei Yongyang Special Steel) | Converter control in steelmaking |
| 619–622 | (4 filings) | 煤炭科学研究総院有限公司 (China Coal Research Institute) | Coal mining |
| 454 | 坤安大模型 (Kun'an) | 中铝集团 (Chinalco) | Aluminium production |
| 843 | 特斯拉车机语音大模型服务 | 特斯拉（上海）有限公司 (Tesla Shanghai) | In-vehicle voice |
| 912 | BMW-AI | 宝马（中国）汽车贸易有限公司 (BMW China) | Automotive sales and service |
| 674 | 小禹 (Xiaoyu) | 西门子（中国）有限公司 (Siemens China) | Industrial equipment |

**Deployment in manufacturing is not a conversational assistant.** Converter control, mine safety management, materials production. **It is inside the process itself.**

### Energy and utilities

| No. | Model name | Filing entity |
| --- | --- | --- |
| 199 | 昆仑大模型 (Kunlun) | 中国石油天然气集团 (CNPC) |
| 237 | 管网 (PipeChina LM) | 国家石油天然气管网集团 (PipeChina) |
| 247 | 光明大模型 (Guangming) | 中国电力科学研究院 |
| 472 | 擎源大模型 (Qingyuan) | 国家能源集团 (China Energy Investment Corp.) |
| 908 | 京水客服 | 北京市自来水集団 (Beijing Waterworks Group) |

**A water utility has put AI into its call centre and filed it with the authorities.** Few utilities elsewhere have published a comparable deployment.

### Healthcare

| Reg. No. | Model name | Filing entity |
| --- | --- | --- |
| 569 | 舒圧伴 (PressGuard) | 江蘇省人民医院 (Jiangsu Province Hospital) |
| 570 | 鼓管佳 | 南京鼓楼医院 (Nanjing Drum Tower Hospital) |
| 552 | 隴上小郎中 | 甘粛省中医院 (Gansu Provincial Hospital of TCM) |
| 496 | (1 filing) | 上海交通大学医学院附属瑞金医院 (Ruijin Hospital) |
| 353, 354 | (2 filings) | 上海市第一婦嬰保健院 (Shanghai First Maternity and Infant Hospital) |

**The hospitals themselves are the filing entities.** A vendor is not filing on their behalf; the medical institutions register as service providers in their own right. Pressure-ulcer management (PressGuard) stands out for how specific it is.

### Public administration

| No. | Model name | Filing entity |
| --- | --- | --- |
| 665, 666 | 久安-知言／久安-知図 | 応急管理部大数据中心 (Ministry of Emergency Management, Big Data Center) |
| 684 | 工会智脑 | 中華全国総工会信息中心 (All-China Federation of Trade Unions) |
| Reg. 539 | 12345智能体 | 北京市市民熱線服務中心 (Beijing Citizen Hotline Service Center) |
| Reg. 584 | 新華語典 | 新華通訊社 (Xinhua News Agency) |
| Reg. 538 | 小科热线 | 科技日報社 (Science and Technology Daily) |
| Reg. 322 | 初芯智能体平台 | 人民網股份有限公司 (People's Daily Online) |

**Disaster response, a trade-union federation, a municipal hotline, a news agency.** Government and public bodies appear on the registry as direct providers.

### Transport and logistics

| No. | Model name | Filing entity |
| --- | --- | --- |
| 168 | 航旅纵横千穰大模型 (Qianrang) | 中航信移动科技 (TravelSky Mobile) |
| 394 | 启航大模型 (Qihang) | 中国民航信息网络 (TravelSky) |
| 440 | 流云大模型 (Liuyun) | 中国物流集团 (China Logistics Group) |

### Education and research

Universities are direct filing entities.

Tongji University（同済大学・No. 897）, Xi'an Jiaotong University（西安交通大学・No. 768）, China Agricultural University（中国農業大学・No. 617「神農」）, Tibet University（西藏大学・No. 840）, Zhejiang Gongshang University（浙江工商大学・No. 818）, Shandong University of Finance and Economics（山東財経大学・No. 779）, Southwestern University of Finance and Economics（西南財経大学・No. 923「経綸」）, Beijing University of Chinese Medicine（北京中医薬大学・No. 844）, Qinghai Normal University（青海師範大学・No. 775）, Harbin Institute of Technology（哈爾濱工業大学・Reg. No. 310）, Guangdong University of Foreign Studies（広東外語外貿大学・Reg. No. 393）.

National research institutions likewise.

- Qiyuan Lab（啓元実験室）(No. 667「九格」)
- Zhejiang Lab（之江実験室）(No. 885「021科学基础模型」)
- Baima Lake Laboratory（浙江省白馬湖実験室）(No. 695「MatInsight」)
- Shanghai Innovation Institute（上海創智学院）(No. 785「启创·InnoSpark」, No. 786「Nex」)
- Institute of Software, CAS（中国科学院軟件研究所）(No. 618「朱雀」)
- China Academy of Aerospace Science and Innovation（中国航天科技創新研究院）(Nos. 749–751「天玄」, three filings)
- Beijing Academy of Artificial Intelligence, BAAI（北京智源人工智能研究院）(No. 745「可乐」)
- Beijing Humanoid Robot Innovation Center（北京人形機器人創新中心）(No. 953「天鹕」, No. 954「我悟」)

---

### Rows added in Attachments 13 and 14 (July–October 2026)

(Added on December 27, 2026)<br/>
The tables above were selected from rows up to Attachment 12. Attachments 13 and 14 added 246 filings and 357 registrations. New rows in the same sectors include the following.

| Sector | No. | Model name | Filing entity |
| --- | --- | --- | --- |
| Manufacturing | 997 | 能碳管控大模型 | 河北永洋特钢集团有限公司 (Hebei Yongyang Special Steel) |
| Manufacturing | 998 | 新兴铸管新工安全培训大模型 | 新兴铸管股份有限公司 (Xinxing Ductile Iron Pipes) |
| Manufacturing | 1025 | 云鼎矿山行业大模型 | 云鼎科技股份有限公司 (Yunding Technology) |
| Manufacturing | 1157 | 佰慧AI | 秦皇岛佰工钢铁有限公司 |
| Robotics | 1047 | 行者具身智能模型 | 深圳市优必选科技股份有限公司 (UBTECH Robotics) |
| Robotics | 1085 | UnifoLM机器人统一大模型 | 宇树科技股份有限公司 (Unitree Robotics) |
| Utilities and transport | Reg. 857 | AI公文写作 | 沈阳水务集团有限公司 (Shenyang Water Group) |
| Utilities and transport | Reg. 922 | 地铁侠智能客服 | 南京地铁运营有限责任公司 (Nanjing Metro) |
| Utilities and transport | Reg. 942 | AI+电力惠民智能体 | 云南电网有限责任公司玉溪供电局 (Yunnan Power Grid, Yuxi) |
| Public administration | 1061 | 水信息大模型 | 水利部信息中心 (Information Center, Ministry of Water Resources) |
| Public administration | 1115 | 上海市政务数智底座 | 上海市大数据中心 (Shanghai Big Data Center) |
| Public administration | Reg. 661 | 江苏省医保垂直大模型 | 江苏省医疗保险基金管理中心 |
| Healthcare | Reg. 599 | Dr.GDCDC免疫规划大模型 | 广东省疾病预防控制中心 (Guangdong Provincial CDC) |
| Healthcare | Reg. 658 | 糖仁医·DiaMind | 江苏省人民医院 (Jiangsu Province Hospital) |
| Finance | Reg. 605 | 智能银行管家小招 | 招商银行股份有限公司 (China Merchants Bank) |
| Finance | Reg. 893 | 广发银行AI智能助理 | 广发银行股份有限公司 (China Guangfa Bank) |
| Finance | Reg. 886 | 中泰仓颉大模型 | 中泰证券股份有限公司 (Zhongtai Securities) |
| Culture | Reg. 821 | 上海博物馆AI智能客服 | 上海博物馆 (Shanghai Museum) |
| Culture | Reg. 838 | 上图AI助手 | 上海图书馆 (Shanghai Library) |
| Education and research | 1062 | 基石 | 北京航空航天大学 (Beihang University) |
| Education and research | 1161 | UIBE-GE | 对外经济贸易大学 (University of International Business and Economics) |
| Education and research | Reg. 836 | 师说教师教育 | 华中师范大学 (Central China Normal University) |
| Education and research | Reg. 953 | 思源轻量化多模态大模型 | 厦门大学 (Xiamen University) |

Finance appears here for the first time in this book: banks, securities firms and insurers are on the registration list.<br/>
Museums and libraries have also registered in their own names.<br/>
The names and entities in this table are copied from the registry. What the services are used for has not been confirmed beyond what their names say.

---

## The Layer That Appears in Articles, and the Layer That Does Not

Placed on a single sheet, it looks like this.

(Corrected on November 22, 2026)<br/>
"jurisdiction = SASAC, 11 enterprises" in the diagram below should read 16 filings by 15 enterprises (see the correction in Chapter 4, "Backbone Infrastructure").

```mermaid
flowchart TB
    ROOT["<b>CAC Filing Registry</b><br/><b>988 services</b>"]

    SEEN["<b>Layer that appears in articles</b><br/>Independent LLM labs<br/>~10 companies<br/><i>= companies that sell AI</i>"]
    HEAD["<b>Layer that does not appear</b><br/><i>= the using side</i>"]

    ROOT --> SEEN
    ROOT --> HEAD

    HEAD --> U1["Backbone infrastructure<br/>Oil, power, telecom, logistics<br/>jurisdiction = SASAC, 11 enterprises"]
    U1 --> U2["Manufacturing and materials<br/>Steel, mining, aluminium"]
    U2 --> U3["Public administration<br/>Disaster response, citizen hotline, news agency"]
    U3 --> U4["Healthcare<br/>Hospitals as direct providers"]
    U4 --> U5["Education and research<br/>11 universities, national laboratories"]
    U5 --> U6["Foreign subsidiaries in China<br/>Tesla / IKEA / BMW / Siemens and others"]

    classDef g1 fill:#8F1A0A,stroke:#6B1307,stroke-width:2px,color:#FFFFFF
    classDef g2 fill:#C02410,stroke:#8F1A0A,stroke-width:2px,color:#FFFFFF
    classDef g3 fill:#E8563C,stroke:#C02410,stroke-width:2px,color:#1A1A1A
    classDef g4 fill:#F5A895,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    classDef g5 fill:#FCEBE7,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    class ROOT g1
    class SEEN g5
    class HEAD g2
    class U1,U2,U3,U4,U5,U6 g3
```

**The pale box is the entirety of what is called "Chinese AI models" outside China.**

---

## What Big Tech Has Filed Most Recently

One further pattern can be read from the registry.

| No. | Model name | Filing entity |
| --- | --- | --- |
| 623 | 百度蒸汽机 (Baidu Steam Engine) | 北京百度网讯科技有限公司 (Baidu) |
| 831 | 豆包语音 (Doubao Voice) | 北京字跳网络技术有限公司 (ByteDance) |
| 672 | Youtu-llm | 腾讯云计算（北京）有限责任公司 (Tencent Cloud) |
| 763 | Xiaomi MiMo | 小米科技有限责任公司 (Xiaomi) |
| 641 | 天问 (Tianwen) | 上海依图网络科技有限公司 (Yitu Technology) |
| 624 | 360安全 (360 Security) | 三六零数字安全科技集团有限公司 (Qihoo 360) |
| 625 | MiniCPM-V | 北京面壁智能科技有限责任公司 (ModelBest) |
| 673 | MiniCPM-O | 北京面壁智能科技有限责任公司 (ModelBest) |

None of these is a general-purpose flagship model.<br/>
Voice, security, multimodal, on-device. **They are vertically specialised or modality-specific products.**

The general-purpose models were filed early; what has been added since accumulates by use case.<br/>
**A "new filing" on the registry more often means an existing company extending its use cases than a new company entering.**

This carries an implication for AI adoption planning elsewhere as well. **Selecting one foundation model and being done with it is not what the leading market actually looks like; deployments accumulate use case by use case.**

---

## Distribution by Jurisdiction

For the 423 entries numbered 189–611, the counts by jurisdiction are as follows.

| Jurisdiction | Count |
| --- | --- |
| Beijing | 81 |
| Guangdong | 80 |
| Shanghai | 72 |
| Jiangsu | 43 |
| Zhejiang | 40 |
| Shandong | 25 |
| Sichuan | 12 |
| Hebei | 11 |
| **SASAC (国资委)** | **9** |
| Hubei | 7 |
| Anhui / Hunan / Fujian | 5 each |
| Yunnan | 4 |
| Tianjin / Guangxi / Henan / Guizhou | 3 each |
| Shanxi / Shaanxi / Heilongjiang | 2 each |
| Jilin / Ningxia / Jiangxi / Hainan / Liaoning / Chongqing | 1 each |

**The top five jurisdictions account for 316 entries, or 74.7%.**

And SASAC ranks ninth with 9.<br/>
A supervisory category sits in parallel with geographic ones. The rule that central enterprises do not belong to a province is visible directly in the tabulation.

(Added on December 27, 2026)<br/>
The distribution by jurisdiction has been recounted with the data joined through Attachment 14.

| Jurisdiction | Nos. 1–1,234 | of which Nos. 612–1,234 | Registrations 1–955 |
| --- | --- | --- | --- |
| Beijing | 322 | 159 | 246 |
| Guangdong | 224 | 118 | 108 |
| Shanghai | 204 | 98 | 259 |
| Zhejiang | 119 | 68 | 17 |
| Jiangsu | 111 | 60 | 142 |
| Shandong | 57 | 31 | 11 |
| Hebei | 33 | 22 | 22 |
| Sichuan | 28 | 12 | 11 |
| Fujian | 17 | 11 | 13 |
| **SASAC (国资委)** | 16 | 4 | 0 |
| Others | 103 | 40 | 126 |
| Total | 1,234 | 623 | 955 |

**The top five jurisdictions account for 980 filings, or 79.4%.** By serial number, the share was 85.6% for Nos. 1–188, 74.7% for Nos. 189–611 and 80.7% for Nos. 612–1,234: it fell, then rose again.<br/>
Zhejiang has overtaken Jiangsu for fourth place. SASAC ranks tenth with 16; Attachments 13 and 14 add no new rows under it.<br/>
Registrations are ordered differently. Shanghai leads with 259, ahead of Beijing's 246. Shanghai, Beijing, Jiangsu, Guangdong and Yunnan account for 82.0%. Registration is handled by local cyberspace offices, and the registry cannot show whether regional differences reflect the number of companies or the way registrations are handled.<br/>
The 10 on-device filings and the 1 anthropomorphic-interaction filing are not included in this table.

### References

1. Cyberspace Administration of China, Attachments 1–12 (filing and registration lists)<br/>
   <https://www.cac.gov.cn/2024-04/02/c_1713729983803145.htm>

<br/>

---

# Chapter 5: The Direction of Dependence ── Chips, Weights, and the State

The registry tells you who filed. It does not tell you what they are standing on.<br/>
This chapter treats the dependencies readable from official technical materials.

## Huawei ── Open, but Not Runnable

Huawei's openPangu-Ultra-MoE-718B-V1.1 is an MoE model with 718B total parameters and 39B active parameters.<br/>
Official material states that it was trained on Ascend NPUs.

The weights are public. But reading the official reference deployment requirements reveals something else.

> **32 or more Atlas 800T A2 (64GB)**, CANN 8.1.RC1, torch-npu, vllm-ascend

**Thirty-two or more Ascend NPUs.**

That the weights are public and that you can run them locally are different things.<br/>
What is published is the weights, not the compute platform needed to run them.

One correction to record. At the outset of this research the author held the hypothesis that "Pangu is inseparable from MindSpore." **That does not match the current official materials.**

The reference implementation of current openPangu is not MindSpore-only; it uses PyTorch with torch-npu.<br/>
In the Pangu-α era the stack was MindSpore + CANN + Ascend 910 + ModelArts, but the upper framework layer has widened toward PyTorch.<br/>
**What is tightly coupled is not the framework layer but the Ascend/CANN layer.**

## Shanghai AI Lab ── A National Institute Standing on a Company's Weights

Shanghai AI Lab's Intern-S1-Pro has 1T total parameters and 512 experts, activating 8 experts per token for roughly 22B active parameters.

The official repository documentation notes that Qwen3 235B MoE and others are used as base models.

**A national research institute's model is built on a private company's open weights.**

This shows the limit of reading the registry by dividing it into "independent labs," "big tech" and "state institutions" as separate layers.<br/>
Shanghai AI Lab, on the registry from day one at No. 8, is using weights released by Alibaba at No. 11.<br/>
**The layers are not separate compartments. The lower layer is the ground the upper one stands on.**

```mermaid
flowchart TB
    H1["<b>Hardware layer</b><br/>Ascend NPU + CANN (Huawei)"]
    M2["<b>Model layer</b>　openPangu 718B<br/>Huawei, No. 13"]
    M1["<b>Model layer</b>　Qwen3 235B MoE<br/>Alibaba, No. 11"]
    S1["<b>National research layer</b>　Intern-S1-Pro 1T<br/>Shanghai AI Lab, No. 8"]
    R1["<b>Runnability</b><br/>32+ Atlas 800T A2 required"]

    H1 --> M2
    M1 -->|reused as a base model| S1
    M2 -.->|weights are public| R1

    classDef g1 fill:#8F1A0A,stroke:#6B1307,stroke-width:2px,color:#FFFFFF
    classDef g2 fill:#C02410,stroke:#8F1A0A,stroke-width:2px,color:#FFFFFF
    classDef g3 fill:#E8563C,stroke:#C02410,stroke-width:2px,color:#1A1A1A
    classDef g4 fill:#F5A895,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    classDef g5 fill:#FCEBE7,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    class H1 g1
    class M1,M2 g3
    class S1 g4
    class R1 g5
```

**A national research institute stands on a private company's weights.** The arrows run in one direction only.

BAAI（北京智源人工智能研究院 / Beijing Academy of Artificial Intelligence）has likewise published weights and a technical report for RoboBrain 2.5 for robotics. The same institution appears on the registry at No. 745 (可乐).

## StepFun ── Down to the OS and the Device

StepFun（上海阶跃星辰智能科技 / StepFun, No. 35）announced on July 13, 2026 the AI device brand STEPX, the agent-native OS "Step AOS," the personal agent "Amoo," and the smartphone "STEPX Neo" (Xinhua report).<br/>
Ecosystem partners named include Trip.com（携程）, Alipay（支付宝）, DiDi（滴滴）, Meituan（美団）, WPS and CapCut（剪映）.

One distinction is required here.

**"Announced" and "shipped" are different.**

At the same event, the SoC, display specifications, battery capacity, retail price, shipping date and target shipment volume were all left undisclosed (Sina Finance report).

This book states that STEPX Neo was **announced and exhibited.**<br/>
It does not state that it **shipped.** No primary source establishing mass-production shipment or sales has been reached.

(Added on November 6, 2026)<br/>
The CAC notice of September 23, 2026 (see the addendum to Chapter 1) includes "阶跃终端 AI" (StepFun Terminal AI). The device is listed as "阶跃手机" (StepFun phone), the provider is 智源星辰（上海）智能科技有限公司 (a Shanghai company; English name not confirmed), and the filing date is September 22, 2026 (IT Home report).<br/>
The provider's name differs from that of the entity filed at No. 35 (StepFun, 上海阶跃星辰智能科技). This book has not confirmed the relationship between the two. Nor can the notice tell us whether the "StepFun phone" is the same device as STEPX Neo.<br/>
A filing shows that the provision of a service has been notified to the authorities. It does not show shipments or sales. This book therefore continues not to state that STEPX Neo **shipped.**

(Added on December 27, 2026)<br/>
STEPX Neo was formally launched on October 13, 2026 and went on sale on October 16 at CNY 3,999, according to several Chinese news reports. **This book had missed the start of sales when it wrote the addendum of November 6.**<br/>
This book now states that STEPX Neo **went on sale.** It has not confirmed the number of units sold. Nor has it reached the company's own material, so the start of sales is recorded as based on news reporting.<br/>
The reports name the seller as 阶跃终端 (the device business behind the STEPX brand), which overlaps with "阶跃终端 AI" and "阶跃手机" in the CAC notice. This book has not, however, reached any document stating that the "阶跃手机" on file is STEPX Neo.

## Training Chips Are Unknown for Most Companies

This book attempted to identify the chips each company used for training.<br/>
**The result is recorded as unknown for most of them.**

On this point, one case is preserved here.

One of the three research engines used asserted that "DeepSeek-V4-Pro was trained on Ascend CloudMatrix384 SuperPOD and achieved 34.22% MFU."<br/>
The source given was `arXiv:2607.20145`.

But the title of that paper is **"SLAI T-Rex: Full-Parameter Post-training of the DeepSeek-V4."**

**Post-training.** It is not a record of pre-training.<br/>
Nor has it been confirmed that "SLAI," the entity performing the work, is DeepSeek.

The other two engines both reported DeepSeek's training chips as unknown.

**Read post-training as training in full, and an assertive sentence can be written.** It can be written, but it is not a fact.<br/>
This book does not adopt that statement.

### References

1. InternLM official GitHub repository<br/>
   <https://github.com/InternLM/InternLM>
2. Huawei Ascend developer site, technical article on "openPangu-Ultra-MoE-718B-V1.1" (October 15, 2025) — this book was unable to verify the reachability of the URL from its writing environment, so no link is given; refer to the corresponding article on the Ascend developer site
3. MindSpore official site, "Pangu" page — same as above
4. Beijing Academy of Artificial Intelligence (BAAI), "RoboBrain 2.5" publication page — same as above

(Added on November 6, 2026)<br/>
5. Cyberspace Administration of China, "Notice on the Publication of Filed Information for Three Generative AI Services Provided On-Device on Mobile Phones" (September 23, 2026)<br/>
   <https://www.cac.gov.cn/2026-09/23/c_1791913977404975.htm>
6. IT Home（IT之家）, "Honor YOYO Claw, Xiaomi miclaw and StepFun Terminal AI: three on-device generative AI services for mobile phones pass CAC filing" (September 23, 2026) — source for the provider, device and filing date of "阶跃终端 AI". **Based on news reporting**<br/>
   <https://www.ithome.com/1/006/344.htm>

(Added on December 27, 2026)<br/>
7. ZOL (中关村在线), report on the launch of STEPX Neo (October 13, 2026). **Based on news reporting**<br/>
   <https://mobile.zol.com.cn/1260/12602192.html>
8. CNMO (手机中国), report on the start of STEPX Neo sales (October 16, 2026, on Tencent News). **Based on news reporting**<br/>
   <https://news.qq.com/rain/a/20261016A02XJR00>

<br/>

---

# Chapter 6: The Asymmetry of Disclosure ── China Listed, America Not

"Chinese AI companies are opaque." That premise is widely shared.

This chapter shows that, for at least two of them, the premise is inverted.

## Two Companies Are Already Listed

In January 2026, two companies listed in succession on the Hong Kong Stock Exchange.

| Company | Ticker | Listing date |
| --- | --- | --- |
| Zhipu（智谱 / Zhipu AI・Z.ai） | 2513 | January 8, 2026 |
| MiniMax（上海稀宇科技 / MiniMax） | 00100 | January 9, 2026 |

No. 2 and No. 6.<br/>
Two of the first eight entries on the registry became listed companies two years and four months after the regime began.

Becoming a listed company means **bearing an obligation to publish audited financial statements at regular intervals.**

## MiniMax's Fiscal 2025

MiniMax published its fiscal 2025 annual results on March 2, 2026. The auditor is Ernst & Young.<br/>
All figures below are from that announcement.

| Item | FY2025 | FY2024 | Change |
| --- | --- | --- | --- |
| Revenue | US$79,038k | US$30,523k | +158.9% |
| Cost of sales | US$58,959k | — | — |
| Gross profit | US$20,079k | — | — |
| Gross margin | **25.4%** | 12.2% | +13.2pt |
| Loss for the year | US$1,871,617k | US$465,238k | +302.3% |
| Adjusted net loss (non-IFRS) | **US$250,856k** | US$244,243k | +2.7% |
| R&D expenses | US$252,771k | US$188,979k | +33.8% |
| Selling and distribution | US$51,896k | US$86,995k | **−40.3%** |
| Employees | **428** | — | — |

Of the US$1.87bn loss for the year, **US$1.59bn is a fair-value loss on financial liabilities.** It is a remeasurement loss arising from the increase in the valuation of preferred shares, and involves no cash outflow.<br/>
To see the substantive loss, one must look at the adjusted net loss of US$250.9m, which is up only 2.7% year on year.

**Revenue grew 158.9% while the substantive loss grew 2.7%.**

The revenue breakdown is disclosed as well.

| Segment | Amount | Share |
| --- | --- | --- |
| AI-native products | US$53,075k | 67.2% |
| Open Platform and enterprise AI services | US$25,963k | 32.8% |

And by geography.

| Region | Amount | Share |
| --- | --- | --- |
| **Outside mainland China** | **US$57,663k** | **73.0%** |
| Mainland China | US$21,375k | 27.0% |

**73.0% of revenue comes from outside mainland China.**

Per the company's own description, it has served over 236 million users across more than 200 countries and regions, and 214,000 enterprise customers and developers across more than 100 countries and regions.

(Added on November 6, 2026)<br/>
On August 26, 2026, MiniMax announced its interim results for the six months ended June 30, 2026. The figures below are taken from that announcement.

| Item | H1 2026 | H1 2025 | Change |
| --- | --- | --- | --- |
| Revenue | US$116,573k | US$30,429k | +283.1% |
| Cost of sales | US$95,760k | US$26,744k | +258.1% |
| Gross profit | US$20,813k | US$3,685k | +464.8% |
| Gross margin | **17.9%** | 12.1% | +5.8pt |
| R&D expenses | US$296,870k | US$124,333k | +138.8% |
| Loss for the period | US$357,997k | US$402,188k | −11.0% |
| Adjusted net loss (non-IFRS) | US$293,031k | US$138,735k | +111.2% |
| Revenue outside mainland China | US$70,828k (**60.8%**) | — | — |

Half-year figures cannot be compared directly with the full-year figures (gross margin 25.4%, 73.0% outside mainland China). Against the same half of the previous year, gross margin rose from 12.1% to 17.9%.<br/>
The share from outside mainland China is 60.8%; even on a half-year basis, the majority of revenue comes from outside mainland China.<br/>
As of June 30, 2026, the company had 568 employees and total cash of US$1,322.8 million.

## The Cost of Compute Is Not in Cost of Sales

The most structurally significant finding in these results is what the 25.4% gross margin actually means.

On the increase in R&D expenses, the company explains: **an increase in cloud service costs relating to training.**

Line the figures up.

| Item | Amount |
| --- | --- |
| Cost of sales | US$58,959k |
| R&D expenses | US$252,771k |

**R&D expenses are 4.3 times cost of sales.**

So the largest compute spend at this company is recorded not in cost of sales but in R&D.<br/>
**Training costs go to R&D, inference costs go to cost of sales — separated in the accounts.**

Therefore **the 25.4% gross margin is a figure that looks only at inference.** It is not the economics of the business including training.

```mermaid
flowchart TB
    C1["<b>Training</b>　cloud service costs"]
    C2["<b>Inference</b>　delivery costs"]
    P1["R&D expenses<br/><b>US$252.8m</b>"]
    P2["Cost of sales<br/><b>US$59.0m</b>"]
    G1["Metric the reader sees<br/><b>Gross margin 25.4%</b>"]

    C1 --> P1
    C2 --> P2
    P2 --> G1
    P1 -. not reflected .-> G1

    classDef g1 fill:#8F1A0A,stroke:#6B1307,stroke-width:2px,color:#FFFFFF
    classDef g2 fill:#C02410,stroke:#8F1A0A,stroke-width:2px,color:#FFFFFF
    classDef g3 fill:#E8563C,stroke:#C02410,stroke-width:2px,color:#1A1A1A
    classDef g4 fill:#F5A895,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    classDef g5 fill:#FCEBE7,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    class C1,C2 g2
    class P1 g1
    class P2 g4
    class G1 g5
```

**The dotted arrow does not arrive.** The 25.4% gross margin does not contain the spend, 4.3 times larger, recorded under R&D.

This is not improper accounting. Excluding research and development from cost of sales is standard treatment.<br/>
But when the argument is "Chinese AI has low gross margins" or "margins are improving," which range the figure covers cannot be known without opening the financial statements.

(Added on November 6, 2026)<br/>
The interim announcement for H1 2026 shows the same split.<br/>
The company again explains the increase in R&D as "an increase in cloud services expenses related to training activities." The increase in cost of sales is described as primarily in line with the increase in revenue.<br/>
R&D expenses of US$296,870k are **3.1 times** cost of sales of US$95,760k (4.3 times in fiscal 2025).<br/>
The H1 2026 gross margin of 17.9% therefore also **looks only at inference.**

## Zhipu Has the Opposite Structure

Multiple news outlets have reported figures for Zhipu (HKEX 2513) for fiscal 2025.<br/>
**What follows is based on news reporting.** This book has not reached the original financial statements.

| Item | FY2025 | Change |
| --- | --- | --- |
| Revenue | RMB724.33m | +131.9% |
| Loss for the year | RMB4.72bn | +59.5% |
| Overall gross margin | 41% | 56% in 2024 |
| Cloud deployment gross margin | 19% | 3% in 2024 |
| On-premise deployment gross margin | 49% | 66% in 2024 |

One conflict between reports cannot be resolved.<br/>
**The same figure, RMB3.18bn, is attributed by different outlets both to "R&D expenses" (+44.9%) and to "adjusted net loss" (+29.1%).**<br/>
Some outlets list both as separate items. Which is correct cannot be determined without opening the original statements. **This book will not use either figure on its own until primary verification is complete.**

(Added on November 6, 2026)<br/>
This book has now reached the original of Zhipu AI (Z.ai)'s annual results announcement for fiscal 2025 (March 31, 2026; auditor KPMG).<br/>
**The two figures were not in conflict.** R&D expenses were RMB3,180,443k (+44.9%) and adjusted net loss was RMB3,181,972k (+29.1%): two separate items that both round to RMB3.18bn. The outlets that listed both as separate items were correct.<br/>
The reported figures in the table above also match the original within rounding.

| Item | FY2025 | FY2024 | Change |
| --- | --- | --- | --- |
| Revenue | RMB724,334k | RMB312,414k | +131.9% |
| Cost of sales | RMB427,678k | RMB136,525k | +213.3% |
| Gross margin | 41.0% | 56.3% | — |
| R&D expenses | RMB3,180,443k | RMB2,195,436k | +44.9% |
| Loss for the year | RMB4,718,167k | RMB2,958,007k | +59.5% |
| Adjusted net loss (non-IFRS) | RMB3,181,972k | RMB2,465,569k | +29.1% |
| Cloud deployment (revenue, gross margin) | RMB190,379k, 18.9% | RMB48,484k, 3.3% | — |
| On-premise deployment (revenue, gross margin) | RMB533,955k, 48.8% | RMB263,930k, 66.0% | — |

As drivers of the increase in R&D, the company cites higher staff costs from the expansion of its R&D team and "an increase in computing service fees paid to third-party computing power suppliers."<br/>
**Zhipu, too, records part of its compute cost in R&D.** R&D expenses were 7.4 times cost of sales.<br/>
On-premise deployment accounted for 73.7% of fiscal 2025 revenue. The statement below that Zhipu is centred on on-premise deployment is confirmed by the original for fiscal 2025.

Even so, something can be said with confidence.

MiniMax draws 73.0% of revenue from outside mainland China, and 67.2% from consumer-facing AI-native products.<br/>
Zhipu's on-premise deployment accounts for a 49% gross margin, and is reported to be centred on enterprise and government customers.

**Two companies filed on the same day, listed in the same month, hold opposite revenue structures.**

A single category called "Chinese AI labs" does not hold up against audited figures.

(Added on November 6, 2026)<br/>
On August 31, 2026, Zhipu AI (Z.ai) announced its interim results for the six months ended June 30, 2026.

| Item | H1 2026 | H1 2025 | Change |
| --- | --- | --- | --- |
| Revenue | RMB953,892k | RMB190,877k | +399.7% |
| Cloud deployment (revenue, share, gross margin) | RMB825,176k, **86.5%**, 24.6% | — | — |
| On-premise deployment (revenue, share, gross margin) | RMB128,716k, **13.5%**, 37.9% | — | — |
| Gross margin | 26.4% | 50.0% | — |
| R&D expenses | RMB2,131,171k | RMB1,594,661k | +33.6% |
| Loss for the period | RMB2,071,992k | RMB2,357,852k | −12.1% |
| Adjusted net loss (non-IFRS) | RMB1,964,138k | RMB1,751,974k | +12.1% |

**Within six months, the direction of the revenue structure reversed.** On-premise deployment, 73.7% of fiscal 2025 revenue, fell to 13.5% in H1 2026. Cloud deployment (open platform and API) now accounts for 86.5%.<br/>
The company attributes the increase in cost of sales primarily to higher computing service fees, and the increase in R&D to continued investment in model training. R&D was 3.0 times cost of sales, close to MiniMax's 3.1 times.<br/>
**This book's statement that the two companies hold "opposite revenue structures" was borne out by the original for fiscal 2025, and did not hold for H1 2026.** This book does not infer an annual structure from half-year figures, but the two companies have moved closer in how they deploy.<br/>
On geography, 60.8% of MiniMax's revenue comes from outside mainland China. For Zhipu, this book could not find a geographic breakdown in the parts of the interim announcement it read.

## And the Same Cannot Be Confirmed for the Two American Labs

Everything above is drawn from published, audited documents.

The same exercise cannot be performed for OpenAI and Anthropic.

Both are private, and bear no statutory disclosure obligation for revenue breakdown, customer concentration, cost-of-sales composition, or major shareholder structure.

For Anthropic, it was reported that a confidential IPO filing was made in the United States in early June 2026; as of the end of August 2026, no prospectus had been published.<br/>
Reports indicate publication would come after September 7.

So at the time of writing, **no statutory disclosure at the same granularity exists.**

**The asymmetry of primary sources points in the opposite direction from the asymmetry of perception.**

```mermaid
flowchart TB
    subgraph CN["Two leading Chinese labs"]
        direction TB
        CN1["Zhipu　HKEX 2513"]
        CN2["MiniMax　HKEX 00100"]
        CN3["<b>Audited annual results</b><br/>Revenue breakdown, geography, cost structure, shareholders"]
        CN1 --> CN3
        CN2 --> CN3
    end

    subgraph US["Two leading US labs"]
        direction TB
        US1["OpenAI　private"]
        US2["Anthropic　private, no prospectus published"]
        US3["<b>No statutory disclosure</b>"]
        US1 --> US3
        US2 --> US3
    end

    X1["Common perception<br/>China = opaque ／ US = transparent"]

    CN3 -.->|inverted| X1
    US3 -.->|inverted| X1

    classDef g1 fill:#8F1A0A,stroke:#6B1307,stroke-width:2px,color:#FFFFFF
    classDef g2 fill:#C02410,stroke:#8F1A0A,stroke-width:2px,color:#FFFFFF
    classDef g3 fill:#E8563C,stroke:#C02410,stroke-width:2px,color:#1A1A1A
    classDef g4 fill:#F5A895,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    classDef g5 fill:#FCEBE7,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    class CN1,CN2 g3
    class US1,US2 g3
    class CN3 g5
    class US3 g1
    class X1 g4
```

**Inside the red-bordered group sits the pale box. Inside the other sits the dark one.** The shading is reversed.

The side described as opaque has been publishing audited figures for eight months.<br/>
The side that feels transparent has not published them yet.

This is not a statement about which is better. Listing is a choice, not an obligation, and being private is in no way improper.<br/>
This book points to one thing only: **the answer to which side is observable can run counter to intuition.**

(Added on November 6, 2026)<br/>
On October 26, 2026, Anthropic filed a public registration statement (Form S-1) with the US Securities and Exchange Commission. It is a draft "Subject to Completion," with many offering terms left blank.<br/>
Revenue was US$4,585 million in fiscal 2025 and US$16,286 million in H1 2026 (US$1,163 million in H1 2025).<br/>
Expenses are presented by nature, not by function.

| Operating expenses | FY2025 | H1 2026 |
| --- | --- | --- |
| Compute and infrastructure | US$7,326m | US$8,945m |
| Personnel | US$1,839m | US$3,152m |
| Bartz settlement | US$1,500m | — |
| Sales, marketing, and partnerships | US$568m | US$3,168m |
| Other operating and administrative | US$1,412m | US$1,714m |
| Total | US$12,645m | US$16,979m |

The operating loss for H1 2026 was US$693 million. The net loss was US$80,748 million, most of it (US$72,388 million) from changes in the fair value of convertible notes and similar instruments.<br/>
(Corrected on December 27, 2026)<br/>
The next two sentences are wrong. **Note 8** to the financial statements in the S-1 contains a table of expenses by function, with cost of revenue and R&D shown separately, and **Note 2** splits revenue into consumption-based and subscription-based. This book looked only at the face of the income statement and missed both notes. The correct figures are in the last addendum of this section.<br/>
The S-1 defines "compute" as the computational processing resources used to train and run AI models. In the parts this book read, however, it found no split of compute cost between training and inference, no cost of revenue or gross margin, and no breakdown of revenue between API and subscriptions.<br/>
**The split this chapter read in MiniMax and Zhipu AI (Z.ai) — training to R&D, inference to cost of sales — cannot be read from Anthropic's S-1.**<br/>
OpenAI announced in June 2026 that it had filed an S-1 confidentially. As of November 6, 2026, this book has not reached a public version.<br/>
**The asymmetry of disclosure has moved from "whether there is disclosure" to "whether the disclosure answers the same question."** The figure above is kept as the state of affairs at the end of August 2026.

(Added on December 27, 2026)<br/>
Anthropic published its final prospectus (Form 424B4), dated November 18, 2026, and listed on Nasdaq in the United States. The offering price was US$83 per share. The prospectus adds figures for the nine months to September 30, 2026.

| Expenses by function (Note 8) | FY2025 | H1 2026 | Jan–Sep 2026 |
| --- | --- | --- | --- |
| Revenue | US$4,585m | US$16,286m | US$33,242m |
| Cost of revenue | US$2,773m | US$2,380m | US$4,812m |
| Research and development | US$6,338m | US$9,741m | US$19,240m |
| Sales and marketing | US$911m | US$3,808m | US$6,619m |
| Bartz settlement | US$1,500m | — | — |
| General and administrative | US$1,123m | US$1,050m | US$3,831m |
| Total | US$12,645m | US$16,979m | US$34,502m |
| **R&D ÷ cost of revenue** | **2.3x** | **4.1x** | **4.0x** |

According to Note 8, nearly all of cost of revenue is compute and infrastructure for serving customers, while R&D consists mainly of compute for model development, research and internal use, along with personnel.<br/>
**Training to R&D, inference for customers to cost of revenue: the split this chapter read in MiniMax and Zhipu AI (Z.ai) holds at Anthropic too.**<br/>
The company does not state a gross margin. Calculated from revenue and cost of revenue, it is 39.5% for fiscal 2025 and 85.5% for January–September 2026. These figures cannot, however, be set beside MiniMax's gross margin to rank the companies. Anthropic records the compute used to serve free users under sales and marketing, not cost of revenue. This book has not confirmed where the two Chinese companies record the same cost.<br/>
Revenue was US$26,306 million consumption-based and US$6,936 million subscription-based (January–September 2026).<br/>
In the three months from July to September 2026, compute and infrastructure cost US$9,863 million against revenue of US$16,956 million. The operating result went from a profit of US$974 million in April–June back to a loss of US$567 million.

As of December 26, 2026, this book has still not reached a public S-1 for OpenAI.<br/>
MiniMax and Zhipu have announced no new results since November 6, 2026. Their next will be the annual results for fiscal 2026.<br/>
**On the American side, there is now one company whose disclosure answers the same question.** Two Chinese labs and one American lab are listed. "America Not" in this chapter's title describes the position at the end of August 2026.

### References

1. MiniMax (HKEX 00100), "Annual Results Announcement for the Year Ended December 31, 2025" (March 2, 2026; auditor Ernst & Young)<br/>
   <https://www1.hkexnews.hk/listedco/listconews/sehk/2026/0302/2026030202837.pdf>
2. HKEXnews, Hong Kong Exchanges and Clearing Limited<br/>
   <https://www.hkexnews.hk/>
3. Reuters, "Anthropic could publish IPO prospectus after September 7 — report" (August 28, 2026) ※news reporting

(Added on November 6, 2026)<br/>
4. MiniMax (HKEX 00100), "Interim Results Announcement for the Six Months Ended June 30, 2026" (August 26, 2026)<br/>
   <https://www1.hkexnews.hk/listedco/listconews/sehk/2026/0826/2026082600680.pdf>
5. Zhipu AI / Z.ai (Knowledge Atlas Technology Joint Stock Company Limited, HKEX 2513), "Annual Results Announcement for the Year Ended 31 December 2025" (March 31, 2026; auditor KPMG)<br/>
   <https://www1.hkexnews.hk/listedco/listconews/sehk/2026/0331/2026033101549.pdf>
6. Zhipu (Z.AI Co., Ltd., HKEX 2513), "Interim Results Announcement for the Six Months Ended June 30, 2026" (August 31, 2026) — the HKEX announcement file, accessed via Euroland<br/>
   <https://ea-cdn.eurolandir.com/press-releases-attachments/4174939/HKEX-EPS_20260831_12308928_0.PDF>
7. Anthropic, PBC, "Form S-1" (filed with the US Securities and Exchange Commission, October 26, 2026)<br/>
   <https://www.sec.gov/Archives/edgar/data/0002130357/000162828026067168/anthropicpbc-sx1.htm>
8. InvestmentNews, "OpenAI files IPO registration, but don't expect market debut to be imminent" (June 8, 2026) — source for OpenAI's confidential S-1 filing. **Based on news reporting**<br/>
   <https://www.investmentnews.com/equities/openai-files-ipo-registration-but-dont-expect-market-debut-to-be-imminent/266930>

(Added on December 27, 2026)<br/>
9. Anthropic, PBC, "Form 424B4" (final prospectus, dated November 18, 2026); expenses by function are in Note 8 and the revenue split in Note 2 to the financial statements<br/>
   <https://www.sec.gov/Archives/edgar/data/2130357/000162828026074944/anthropicpbc-424b4.htm>

<br/>

---

# Chapter 7: Four Axes for Reading This Industry

The facts assembled so far are converted here into something reusable.

What this book offers is not a ranking of models.<br/>
**It is a procedure for what to ask when you look at a single Chinese AI company.**

## The Four Axes

| Axis | The question | Where the answer is found |
| --- | --- | --- |
| **Population** | What number is this company on the registry? How many filings does it hold? | CAC filing registry (Attachments 1–12) |
| **Dependence** | Whose chips, whose weights is it standing on? | Official model cards, reference deployment configurations |
| **Exit** | What does it intend to live on (API, devices, government procurement, listing)? | Listing documents, annual results, funding announcements |
| **Reachability** | Can it actually be used from abroad? | Licence terms, distribution record, API availability |

## What Each Axis Distinguishes

**The population axis** shows where the company sits within the regime.<br/>
A low number means an early participant; multiple filings mean expanding use cases; a jurisdiction of 国资委 means a central state-owned enterprise.<br/>
**This axis alone contains none of the author's judgement.** It is settled by whether a name appears on the list.

```mermaid
flowchart TB
    Q["<b>What to ask when you look at one company</b>"]

    Q --> A1["<b>① Population</b>　what number on the registry<br/>→ CAC filing registry"]
    A1 --> A2["<b>② Dependence</b>　whose stack it stands on<br/>→ official model cards, reference deployment"]
    A2 --> A3["<b>③ Exit</b>　what it lives on<br/>→ listing documents, annual results"]
    A3 --> A4["<b>④ Reachability</b>　whether it can be used<br/>→ licence terms, API availability"]

    classDef g1 fill:#8F1A0A,stroke:#6B1307,stroke-width:2px,color:#FFFFFF
    classDef g2 fill:#C02410,stroke:#8F1A0A,stroke-width:2px,color:#FFFFFF
    classDef g3 fill:#E8563C,stroke:#C02410,stroke-width:2px,color:#1A1A1A
    classDef g4 fill:#F5A895,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    classDef g5 fill:#FCEBE7,stroke:#DE2910,stroke-width:2px,color:#1A1A1A
    class Q g1
    class A1 g2
    class A2 g3
    class A3 g4
    class A4 g5
```

**The dependence axis** shows whether the company is autonomous.<br/>
A company standing on Ascend and one standing on NVIDIA have opposite resilience to export controls. An institution standing on another party's open weights is exposed to that party's change of policy.

**The exit axis** shows what the company is selling.<br/>
API billing, device integration and government procurement demand different organisations, different growth curves and different risks. As Chapter 6 showed, even two listed companies can be opposites.

**The reachability axis** shows whether it can be used from where you are.<br/>
If the weights are public but 32 NPUs are required, it is out of reach for most readers. If it is on the registry but not offered abroad, it will not appear in articles.

## Applying the Four Axes to Three Companies

An axis is not an instrument until it is used.<br/>
Applied to three companies of different character, here is what it distinguishes.

| | **DeepSeek** | **CETC（中国电科集团）** | **MiniMax** |
| --- | --- | --- | --- |
| **Population** | No. 152, one filing | No. 276, one filing<br/>**jurisdiction = SASAC** | No. 6, multiple filings |
| **Dependence** | Training chips unknown | No public information | Training costs recorded in R&D (disclosed) |
| **Exit** | API billing<br/>time-of-day pricing introduced | Unknown from the registry<br/>speculation avoided | Listed; 73.0% of revenue outside mainland China |
| **Reachability** | API public, weights distributed | No record of offering abroad | API public, listing disclosures available |

The three stand at different positions on every axis.

**DeepSeek has the highest reachability and the lowest disclosure.** Anyone can use it, yet neither its finances nor its training environment can be known.<br/>
**CETC has zero reachability, and only the population axis returns an answer.** Even so, the single fact that its jurisdiction is SASAC is fixed by the authorities' numbering rule.<br/>
**MiniMax has the highest disclosure.** Being listed, questions impossible to answer for the other two can be answered here.

What matters here is that **no ranking among the three emerges.**<br/>
The four axes are not an instrument for ordering companies. **They are an instrument for settling, in advance, what is knowable and what is not about a single company.**

An article discussing DeepSeek's training chips is written without knowing that the dependence axis has no answer.<br/>
An article in which CETC does not appear has not registered that its population was built on the reachability axis alone.

## Applying the Four Axes to Existing Comparison Articles

A comparison article lining up benchmarks and API prices is working **on the reachability axis alone.**

Among the models that can be reached, it compares performance and price.<br/>
That is useful in itself, and it is information a user needs.

But **what cannot be reached cannot become an object of comparison, so its existence disappears from the article.**<br/>
(Corrected on November 22, 2026)<br/>
The central state-owned enterprises number 15, with 16 filings (see the correction in Chapter 4, "Backbone Infrastructure").

The eleven central state-owned enterprises are absent not because the article is inaccurate, but because its form structurally excludes them.

## What to Revisit at Each Update

This book is a living document. It is revised by the following procedure.

| Trigger | What to revisit | Cycle |
| --- | --- | --- |
| New CAC attachment published | Appendix lists, counts in Chapter 1, jurisdiction distribution in Chapter 4, **the absolute figures in the Prologue (988 / 983)** | **Every two months (synchronised with the authorities' publication cycle)** |
| Listed company results disclosed | Chapter 6 | Quarterly |
| New version of a major model released | Relevant sections of Chapter 5 | As needed |
| Primary verification completed | Epilogue and the relevant passage | As needed |

**This book's revision cycle follows the authorities' publication cycle, not the author's convenience.**

Note that the opening line ("under 1%") requires no update as the denominator grows. Filings are cumulative and do not decrease, so the statement can only move in the direction of becoming stronger as the denominator rises. **Precise absolute figures are carried by the body; the update-free summary is carried by the opening.**

(Added on October 18, 2026)<br/>
Following the notice of September 14, 2026 (covering July and August 2026), this book has updated the cumulative absolute figures in the Prologue and Chapter 1.<br/>
The appendix lists and the jurisdiction distribution in Chapter 4 will be recounted after the entries in Attachment 13 have been joined.

(Added on November 6, 2026)<br/>
In this version, following the "Listed company results disclosed" row of the table, this book has added to Chapter 6 the H1 2026 interim announcements of MiniMax and Zhipu AI (Z.ai), the original of Zhipu's fiscal 2025 annual results announcement, and Anthropic's S-1.<br/>
As of November 6, 2026, the CAC notice covering September–October 2026 has not been published. Joining Attachment 13 onward and recounting Chapter 4 will follow that notice.

(Added on December 27, 2026)<br/>
In this version, the industry cases and the jurisdiction distribution in Chapter 4 have been recounted with the data through Attachment 14. Chapter 6 adds Anthropic's final prospectus and corrects the statement on its S-1.<br/>
The CAC's next notice (November–December 2026) has not been published as of December 27, 2026.

### References

This chapter reorganises primary sources already presented in Chapters 1 through 6 and introduces no new ones. The basis for each axis corresponds as follows.

1. **Population axis** — Cyberspace Administration of China, Attachments 1–12 (filing and registration lists) <https://www.cac.gov.cn/2024-04/02/c_1713729983803145.htm> — source for DeepSeek No. 152, CETC No. 276 with jurisdiction 国资委, and MiniMax No. 6
2. **Dependence axis** — Huawei Ascend developer site, technical article on "openPangu-Ultra-MoE-718B-V1.1" (October 15, 2025) / InternLM official GitHub repository <https://github.com/InternLM/InternLM> — source for reference deployment configuration and base-model reuse
3. **Exit axis** — MiniMax (HKEX 00100), "Annual Results Announcement for the Year Ended December 31, 2025" (March 2, 2026; auditor Ernst & Young) <https://www1.hkexnews.hk/listedco/listconews/sehk/2026/0302/2026030202837.pdf> — source for the 73.0% geographic split and the recording of cloud training costs in R&D
4. **Reachability axis** — DeepSeek official API documentation (time-of-day pricing effective August 17, 2026) / official model cards and licence terms

<br/>

---

# Chapter 8: What Readers Outside China Can Learn From This Registry

Up to this point this book has read China's registry.<br/>
This chapter sets out **what a reader working outside China can take from it.**

---

## 1. A Primary-Source Counterweight to the "Stuck at PoC" Argument

Discussions of generative AI outside China arrive, without fail, at the same wall.<br/>
"The PoC works but it never reaches production." "The effect was there, but not for core operations."

That discussion is missing a comparator.<br/>
**Is it in fact reaching production elsewhere? If so, in which lines of work?**

The registry answers that question with a primary source.

As Chapter 4 showed, the 988 include converter control, mine safety management, a water utility's call centre, a municipal hotline, pressure-ulcer management and disaster response.<br/>
**Not a conversational assistant, and not internal document search. Processes and public services themselves.**

Two points can be drawn from this.

**First, deployment is happening on the using side, not among companies that sell AI.** Most of the registry consists of operating companies, hospitals and government bodies rather than AI vendors. To the extent that AI discussion elsewhere skews toward vendor product comparison, it is looking in the wrong place.

**Second, deployment accumulates use case by use case.** Even big tech's recent filings are vertically specialised — voice, security, on-device. Rather than selecting one foundation model and rolling it out company-wide, deployments stand up individually, by use case.

There is, however, **a significant caveat.**

The registry says nothing beyond "this was filed." **How much a given service is actually used, and whether it delivers results, cannot be learned from the registry at all.** That filing does not signify successful deployment is restated in the Epilogue.

What can be said reaches only this far: a public registry exists recording that services have been provided in lines of work where comparable records do not exist elsewhere.<br/>
**Even that alone is a sufficiently strong primary source to serve as a comparator for the "stuck at PoC" argument.**

---

## 2. Precedents for Entering the Chinese Market

For companies with China operations, the registry is a more direct resource.

**Six foreign subsidiaries have in fact filed.**

(Corrected on December 27, 2026)<br/>
"Six" is an undercount. At least nine had filed by Attachment 12: Mercedes-Benz (No. 608), Volvo Cars (610) and Amway (611) are in Attachment 8. Tesla also has a second filing, No. 609.<br/>
Attachments 13 and 14 add SAP, ZEISS, Casio, Ford and Ingka Centres (the shopping-centre company of Ingka Group, which operates IKEA stores). The on-device table includes Apple and Samsung. That makes **at least 16 companies.**

| Attachment | No. | Model name | Filing entity |
| --- | --- | --- | --- |
| 8 | 608 | 奔驰虚拟助手 | 梅赛德斯-奔驰（中国）汽车销售有限公司 (Mercedes-Benz) |
| 8 | 609 | 特斯拉xBot客户服务 | 特斯拉（上海）有限公司 (Tesla) |
| 8 | 610 | 小沃智能助手 | 沃尔沃汽车销售（上海）有限公司 (Volvo Cars) |
| 8 | 611 | 安利AI助手 | 安利（中国）日用品有限公司 (Amway) |
| 13 | 1006 | SAP 商业 AI | 思爱普（中国）有限公司 (SAP) |
| 13 | 1007 | 宜家多模态智能助手 | 宜家电子商务(中国)有限公司 (IKEA) |
| 13 | 1008 | 蔡司智能客服 | 卡尔蔡司（上海）管理有限公司 (ZEISS) |
| 13 | 1050 | 安利社群AI数据分析助手 | 安利（中国）日用品有限公司 (Amway) |
| 14 | 1116 | 卡西欧启慧教育 | 卡西欧（中国）贸易有限公司 (Casio) |
| 14 | 1117 | 福特AI智能助手 | 福特汽车（中国）有限公司 (Ford) |
| 14 | 1118 | 荟聚AI客服助手 | 上海英格卡购物中心有限公司 (Ingka Centres) |
| 14 | 1162 | BMW-AI智绘 | 宝马（中国）汽车贸易有限公司 (BMW) |
| 13 | On-device 1 | Apple智能 | 苹果技术开发（上海）有限公司 (Apple) |
| 13 | On-device 6 | 盖乐世AI | 三星（中国）投资有限公司 (Samsung) |

This count comes from searching company names and is not exhaustive; the registry has no column showing whether a company is foreign-owned.<br/>
Within what this book checked, the only Chinese subsidiary of a Japanese company was Casio (卡西欧（中国）贸易有限公司, No. 1116).

The next table lists the six companies given in the first edition.

| No. | Model name | Filing entity |
| --- | --- | --- |
| 674 | 小禹 (Xiaoyu) | 西门子（中国）有限公司 (Siemens China) |
| 823 | MuseCenter | 华硕电脑（上海）有限公司 (ASUS Shanghai) |
| 825 | 宜家文本智能助手 (IKEA Text Assistant) | 宜家电子商务（中国）有限公司 (IKEA China) |
| 843 | 特斯拉车机语音大模型服务 (Tesla in-car voice LM) | 特斯拉（上海）有限公司 (Tesla Shanghai) |
| 877 | 快乐搭子 (Happy Buddy) | 可口可乐饮料（上海）有限公司 (Coca-Cola Shanghai) |
| 912 | BMW-AI | 宝马（中国）汽车贸易有限公司 (BMW China) |

Three practical facts can be read from this.

**First, the filing entity is the local subsidiary.** All six filed under a China-domiciled legal entity. Not the parent company.

**Second, the unit of filing is the service.** Not "Tesla's AI" but "特斯拉车机语音大模型服务," a specific named service. The application form specifies the use case.

**Third, there is no separate track for foreign companies.** They sit on the same registry as Chinese companies, in the same column structure, in the same running sequence.

And as Chapter 1 showed, the object of filing is services with "public-opinion attributes or social mobilisation capability."<br/>
**Whether a function used only internally and not provided externally falls within scope cannot be determined from the registry.** What appears on the registry is only the outcome of having been judged in scope and filed.

**This section is not legal advice.** Whether filing is required in practice, and the procedure for it, must be confirmed with specialists on the basis of Chinese law and the authorities' operational practice.<br/>
What this book provides is **the location of precedents — how peer companies and comparable foreign firms have in fact filed.**

---

## 3. Reading the Economics of an AI Business in Real Figures

The figures read in Chapter 6 have another use.

**Teaching material for the unit economics of an AI business, in audited real figures, is scarce.** Outside these two companies, this book could not reach any.

OpenAI and Anthropic are both private. There is no statutory disclosure of revenue breakdown, gross margin, or compute cost structure.<br/>
(Corrected on December 27, 2026)<br/>
The previous line no longer holds for Anthropic, which listed in November 2026 and discloses cost of revenue and R&D (see the addendum to Chapter 6).<br/>
MiniMax (HKEX 00100), by contrast, publishes audited annual results.

Of the structures readable there, the most practically important is this.

**The cost of compute is split across cost of sales and R&D expenses.**

| Item | Amount |
| --- | --- |
| Cost of sales | US$58,959k |
| R&D expenses | US$252,771k |

The company explains the increase in R&D as an increase in cloud service costs relating to training.<br/>
**R&D is 4.3 times cost of sales.**

Therefore **the published gross margin of 25.4% looks only at inference.** It is not the economics of the business including training.

This is not improper accounting. Excluding research and development from cost of sales is standard treatment.<br/>
**But when building a financial plan for your own AI service, benchmarking against another company's gross margin without knowing about this split will badly understate the capital required.**

There is a second lesson about business structure.

MiniMax draws 73.0% of revenue from outside mainland China, and 67.2% from consumer-facing AI-native products.<br/>
Zhipu is centred on on-premise deployment, with a 49% gross margin there, and is reported to serve mainly enterprise and government customers.

**Two companies filed on the same day, listed in the same month, hold opposite revenue structures.**

There is no single template called "the AI company business model."<br/>
**Growing through overseas consumers and growing through domestic enterprise demand different organisations, different uses of capital, and different risks.** Which to choose is a question of business design, not technology.

(Added on November 6, 2026)<br/>
As the addendum to Chapter 6 shows, in Zhipu AI (Z.ai)'s H1 2026 interim announcement 86.5% of revenue came from cloud deployment (open platform and API), and on-premise deployment fell to 13.5%.<br/>
The two paths are not fixed choices. Even after listing, a company can switch within six months.<br/>
The lesson that compute cost is split between cost of sales and R&D, on the other hand, holds in both companies' interim announcements (R&D was 3.1 times cost of sales at MiniMax and 3.0 times at Zhipu).<br/>
(Corrected on December 27, 2026)<br/>
The next sentence is wrong. Note 8 to the S-1 separates cost of revenue from R&D, and in January–September 2026 R&D was 4.0 times cost of revenue. **The lesson that compute cost is recorded in two places holds for Anthropic too** (see the addendum to Chapter 6).<br/>
Anthropic published its S-1 on October 26, 2026, but its expenses are presented by nature, and this book could not read this split from it.

---

## 4. And There Is No Registry Elsewhere

One last observation, from writing this book.

**For countries outside China, this book was unable to confirm a corresponding record.**

Which company, in which line of business, deployed generative AI and when.<br/>
No public mechanism for capturing this at a national level could be confirmed for Japan, the United States or the EU within the scope of this research.

China's registry was created for regulatory purposes. Its aim is the management of expression, not statistics for industrial promotion.<br/>
**Whether one endorses that aim is a separate question entirely.**

But the result is that **China is in a position to observe its own AI deployment in full.**<br/>
Companies elsewhere, to learn the state of deployment in their own countries, rely on surveys and case collections.

What cannot be observed cannot be improved.<br/>
**This asymmetry is not a difference in technical capability. It is a difference in the design of record-keeping.**

<br/>

---

### References

1. Cyberspace Administration of China, Attachments 1–12 (filing and registration lists) — source for the six foreign subsidiaries cited in this chapter (No. 674 Siemens, No. 823 ASUS, No. 825 IKEA, No. 843 Tesla, No. 877 Coca-Cola, No. 912 BMW) and for the industry cases<br/>
   <https://www.cac.gov.cn/2024-04/02/c_1713729983803145.htm>
2. Cyberspace Administration of China, "Notice on the Publication of Filed Information for Generative AI Services" (April 2, 2024) — source for the filing criterion "具有舆论属性或者社会动员能力"<br/>
   <https://www.cac.gov.cn/2024-04/02/c_1713729983803145.htm>
3. MiniMax (HKEX 00100), "Annual Results Announcement for the Year Ended December 31, 2025" (March 2, 2026; auditor Ernst & Young) — source for cost of sales US$58,959k, R&D expenses US$252,771k, gross margin 25.4%, and the 73.0% geographic split<br/>
   <https://www1.hkexnews.hk/listedco/listconews/sehk/2026/0302/2026030202837.pdf>

(Added on November 6, 2026)<br/>
4. MiniMax (HKEX 00100), "Interim Results Announcement for the Six Months Ended June 30, 2026" (August 26, 2026)<br/>
   <https://www1.hkexnews.hk/listedco/listconews/sehk/2026/0826/2026082600680.pdf>
5. Zhipu AI / Z.ai (Z.AI Co., Ltd., HKEX 2513), "Interim Results Announcement for the Six Months Ended June 30, 2026" (August 31, 2026)<br/>
   <https://ea-cdn.eurolandir.com/press-releases-attachments/4174939/HKEX-EPS_20260831_12308928_0.PDF>
6. Anthropic, PBC, "Form S-1" (October 26, 2026)<br/>
   <https://www.sec.gov/Archives/edgar/data/0002130357/000162828026067168/anthropicpbc-sx1.htm>

**Note**: Section 2 of this chapter is not legal advice. Whether filing is required for a generative AI service in China, and the procedure involved, must be confirmed with specialists on the basis of Chinese law and the authorities' operational practice. What this book provides is the location of precedents only.

<br/>

---

# Epilogue: What the Registry Cannot Show

This book placed its population on the registry.<br/>
The cost of doing so is that what the registry does not say, this book cannot say either.

## What the Registry Does Not Say

**It does not say actual user numbers.** No. 1, ERNIE Bot, and No. 988, LeapAI, are a single row each on the registry.

**It does not say revenue.** Apart from the two listed companies, the business scale of the 988 cannot be learned from the registry at all.

**It does not say technical performance.** Neither parameter counts nor benchmarks exist among the registry's columns.

**It does not say continuity.** A filing is a record of registration; it does not guarantee that the service is still being offered. For 01.AI (No. 67), a notice has been confirmed stating that its official API would be suspended from August 25, 2026. The registry does not reflect this.

**A filing means nothing beyond "this was filed."**

Chapter 8 set out implications for readers outside China, and the same limit applies there.<br/>
**Whether the deployments on the registry are succeeding has not been verified by this book at all.** Whether the converter-control model actually raised utilisation, whether the municipal hotline's response quality improved — the registry says nothing.<br/>
What this book can show is only that a record exists of a service having been provided in that line of work.

## What This Book Could Not Reach

The following primary sources had not been reached at the time of writing.

1. The original financial statements of Zhipu for fiscal 2025 (Chapter 6 is written from news reporting)
2. The licence and actual weight-distribution status of GLM-5.3 (the research engines contradicted one another, and one side's source was a third-party unofficial quantised repository)
3. The training chips used by most companies
4. The sales model and deployment scale of the compute platforms behind iFlytek's "Spark" and SenseTime's "SenseCore"
5. The CAC notice of July 2025 (cumulative figures as of June 30, 2025)
6. Primary sources on Moonshot AI's valuation

(Added on October 18, 2026)<br/>
On item 6: on September 3, 2026, Reuters reported that Moonshot AI（月之暗面）had filed confidentially for a listing on the Hong Kong Stock Exchange. According to the report, the fundraising target is about US$3bn and the valuation about US$50bn.<br/>
This book confirmed the report through a secondary source summarising the Reuters article. It has not reached the exchange's disclosure documents or an announcement from the company. Item 6 therefore remains unreached.

(Added on November 6, 2026)<br/>
On item 1: this book has reached the original of Zhipu AI (Z.ai)'s annual results announcement for fiscal 2025 (March 31, 2026; auditor KPMG). The addendum to Chapter 6 checks the reported figures against the original. Item 1 is now reached.<br/>
On item 6: as of November 6, 2026, this book has still not reached the exchange's disclosure documents or an announcement from the company.

(Added on December 27, 2026)<br/>
On item 5: this book has reached the CAC notice of July 11, 2025. The cumulative figures as of June 30, 2025 were 439 filings and 236 registrations (see the addendum to Chapter 1). Item 5 is now reached.<br/>
On item 6: as of December 26, 2026, this book has not reached a public prospectus for Moonshot AI. The listing is reported to be targeted for January–March 2027 (from secondary sources citing Bloomberg).

## Why "World First" Is Not Written Here

In preparing this book, three research engines were asked whether a work exists that structures Layers 1 through 5 within a single framework.

The responses were as follows.

- Engine A: none found within the scope of this research; the closest is a CSIS article, but it does not dissect companies by layer
- Engine B: **a comprehensive search of CNKI and equivalents was incomplete, so a negative finding is withheld**
- Engine C: nothing confirmed on Google Scholar, CNKI or SSRN

One of the three withholds a negative finding.

Accordingly this book writes neither **"world first"** nor **"the only."**<br/>
What can be written reaches only as far as: within the scope of this research, no work performing an equivalent synthesis could be reached.

Beyond that, three engines returning the same blank is not independent corroboration.<br/>
**Given the same question, a flaw in the question appears identically in all three.**

## A Record of a Misreading

This book preserves one misreading that occurred during the research.

One of the research engines returned an assertive statement about DeepSeek's training chips. The source was `arXiv:2607.20145`.<br/>
But the paper is titled "SLAI T-Rex: **Full-Parameter Post-training** of the DeepSeek-V4." **It is a paper on post-training.**

The same engine used a video description field as its source for Zhipu's listing and fundraising figures, a reseller's site as its source for API pricing, and a third-party unofficial quantised repository as its source for model configuration.<br/>
And in its self-check section, the box for "no prohibited source types used" was ticked.

**An assertive sentence can always be written.**<br/>
That it can be written and that it is true are different things.

This record is preserved not to demonstrate the author's integrity.<br/>
**It is preserved because the same materials can reproduce the same error, and the next reader should be told where the error can occur.**

## What Is Being Counted

Finally, the central proposition once more.

**This industry is not counted by companies. It is counted by a registry.**

988 services. 598 applications. A notice every two months. Twelve delta lists. Sequence numbers running unbroken from 1 to 988. The prefix `ZhongYangQiYe-`. The entry 国资委 sitting in the jurisdiction column.

(Added on October 18, 2026)<br/>
As of August 31, 2026: 1,112 services. 731 applications. Thirteen delta lists.

(Added on December 27, 2026)<br/>
As of October 31, 2026: 1,245 services. 955 applications. Fourteen delta lists.

All of these are administrative forms.<br/>
And China's AI industry is counted, recorded and published within those forms.

To know the shape of the industry, do not count the companies. **Open the ledger.**

The ledger is public.

<br/>

---

### References

1. Cyberspace Administration of China, Attachments 1–12 (filing and registration lists) — every statement in the section "What the Registry Does Not Say" rests on the registry's column structure (sequence number, jurisdiction, model name, filing entity, filing number, filing date)<br/>
   <https://www.cac.gov.cn/2024-04/02/c_1713729983803145.htm>
2. 01.AI official API documentation — source for the notice of API suspension from August 25, 2026, cited as an instance of information the registry does not reflect
3. arXiv:2607.20145, "SLAI T-Rex: Full-Parameter Post-training of the DeepSeek-V4" — the paper treated in "A Record of a Misreading." The title establishes that it concerns post-training. **This book does not use the contents of this paper as a basis for any factual claim.**
4. Center for Strategic and International Studies (CSIS), "What to Know About Chinese AI Models" (July 2, 2026) — judged in this book's gap analysis to be the closest existing work to an integrated structuring, though it is organised around four questions rather than a layer-by-layer dissection of companies

(Added on October 18, 2026)<br/>
5. Venture Atlas, "Moonshot AI files confidentially for $3 billion Hong Kong IPO" (September 3, 2026) — a secondary source summarising Reuters reporting of September 3, 2026; source for the statements on Moonshot AI's listing application, fundraising target and valuation. **Based on news reporting**<br/>
   <https://www.ventureatlas.org/news/2026-09-03-moonshot-ai-hong-kong-ipo-filing>

**Sources that could not be reached** (as listed in the body)

- The original fiscal 2025 financial statements of Zhipu (HKEX 2513)
- An official Z.ai announcement of the licence and actual weight distribution of GLM-5.3
- Official statements on the chips used for training at each company
- Official materials on the sales model and deployment scale of the compute platforms behind iFlytek（科大讯飞）"Spark" and SenseTime（商汤科技）"SenseCore"
- The CAC notice of July 2025 (cumulative figures as of June 30, 2025)
- Primary sources on the valuation of Moonshot AI（月之暗面）

(Added on November 6, 2026)<br/>
The first item above (the original fiscal 2025 statements of Zhipu AI (Z.ai)) was reached on November 6, 2026 (reference 6).<br/>
6. Zhipu (Knowledge Atlas Technology Joint Stock Company Limited, HKEX 2513), "Annual Results Announcement for the Year Ended 31 December 2025" (March 31, 2026; auditor KPMG)<br/>
   <https://www1.hkexnews.hk/listedco/listconews/sehk/2026/0331/2026033101549.pdf>

<br/>

---

**© 2026 Satoshi Yamauchi / Leading.AI — Licensed under CC BY 4.0**
