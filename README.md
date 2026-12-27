# The China AI Registry

"The five Chinese AI models you can name are under 1% of the ones China counts." <br>
（あなたが名前を言える5つの中国AIモデルは、中国が数えているものの1%に満たない）

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Language](https://img.shields.io/badge/Language-Japanese%20%7C%20English-blue)](docs/)
[![Data](https://img.shields.io/badge/Data-1%2C245%20filings%20%7C%20955%20registrations-orange)](data/)
[![Last Updated](https://img.shields.io/badge/Last%20Updated-2026--12--27-brightgreen)](https://github.com/Leading-AI-IO/the-china-ai-registry/releases)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24429941.svg)](https://doi.org/10.5281/zenodo.24429941)

<p align="left">
  <img src="./assets/ogp_design.png" width="90%">
</p>

*Read this in other languages: [English](README_en.md)*

---

> **定義｜What is The China AI Registry**
>
> **本書とは**、山内怜史（Satoshi Yamauchi）による、中国のAI産業を当局の登録
> 名簿を母集団として構造化した分析である。中国では生成AIサービスの提供に
> 当局への備案（登録）が要る。2026年6月30日時点で備案済みサービスは988件、
> 登記済みアプリケーションは598件であり、個社名入りの名簿が2ヶ月ごとに
> 公表されている。規制のために作られた記録だが、結果として**生成AIの社会実装を
> 全数で追跡できる公的記録**になっている。米国・EU・日本には、本調査の範囲で
> これに対応するものを確認できなかった。名簿には製鉄所の転炉制御、
> 鉱山の安全生産管理、水道局のコールセンター、市民ホットライン、褥瘡管理、
> 災害対応が並び、テスラ上海・IKEA・シーメンス・BMW・コカ・コーラ・ASUSの
> 外資6社も同じ形式で登録されている。本書は988件を業種別に整理し、読者が
> 自業界の実装事例を社名とモデル名のレベルで引ける形にする。あわせて、
> 上場したAIラボの監査済み決算から、**計算資源のコストが売上原価とR&D費用に
> 分かれて計上される構造**を読む。中心命題：**この産業は、企業では数えられて
> いない。名簿で数えられている。**
>
> （2026年10月18日追記）<br>
> 2026年9月14日の公告で、2026年8月31日時点の累計は備案1,112件、登記731件になった。
>
> （2026年11月6日追記）<br>
> 2026年8月の中間公告でも、MiniMaxと智譜（Zhipu AI / Z.ai）はともに計算資源のコストの一部を
> 研究開発費に計上していた。智譜は2026年上半期に、売上の86.5%をクラウド配置が
> 占める構造へ変わった。AnthropicのS-1（2026年10月26日）は費用を性質別に示しており、
> この分離は読み取れない。2026年9月23日には、端末側の生成AIサービス3件の備案が
> 個別に公告された。
>
> （2026年11月22日追記）<br>
> 2026年11月20日の公告で、2026年10月31日時点の累計は備案1,245件、登記955件になった。
> 附件13からは端末側のサービス、附件14からは擬人化された対話のサービスの備案が別の表で
> 公告され、附件14では備案情報の変更（可灵の備案単位の名称）も公告された。
>
> （2026年12月27日追記・訂正）<br>
> 2026年12月27日時点で、新しい附件は出ていない。上の「AnthropicのS-1からは、この分離は読み取れない」
> は誤りで、S-1の注記8に売上原価と研究開発費の区分があった。Anthropicは2026年11月に上場し、
> 2026年1〜9月の研究開発費は売上原価の4.0倍である。外資は6社ではなく、少なくとも16社が登録している。
>
> **This book** is a structural analysis by Satoshi Yamauchi that uses China's
> official generative-AI filing registry as its population. As of 30 June 2026,
> 988 services and 598 applications are registered, and the named lists are
> published every two months. The ten or so companies discussed abroad are a
> fraction of that. The rest includes steel-converter control, a water utility's
> call centre, a municipal hotline, and a Lao-language foundation model —
> alongside Tesla Shanghai, IKEA, Siemens, BMW and Coca-Cola. Eleven central
> state-owned enterprises appear under a jurisdiction code rather than a
> province. The five Chinese AI models you can name are under 1% of the ones
> China counts. The industry is not counted by companies — it is counted by a
> registry, and the registry is public.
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
> (Added and corrected on December 27, 2026)<br>
> No new attachment has been published as of 27 December 2026. The statement above that this split
> cannot be read from Anthropic's S-1 was wrong: Note 8 to the S-1 separates cost of revenue from R&D.
> Anthropic listed in November 2026, and its R&D for January–September 2026 was 4.0 times cost of revenue.
> At least 16 foreign companies have filed, not six.
>
> **利害関係の開示 / Disclosure**：著者は中国の政府機関、AI企業、半導体企業の
> いずれとも取引関係を持たず、いずれからも資金提供を受けていない。本書は
> 独立分析である。中国政府の公告は中国側が自国の制度をどう設計したかの表明
> として扱い、上場企業の決算は企業側の説明として扱う。どちらも中立の記述と
> しては扱わない。The author has no commercial relationship with any Chinese
> government agency, AI company, or semiconductor firm, and receives no funding
> from any of them. Government notices are treated as the state's own account of
> its system, and audited filings as the companies' own account of themselves —
> neither as neutral description.
>
> *著者・全書籍一覧 / Author & full catalog: [github.com/Leading-AI-IO](https://github.com/Leading-AI-IO)*

---

## 📖 概要

DeepSeek。Qwen。Kimi。GLM。MiniMax。日本語圏で「中国のAIモデル」が語られるとき、現れる名前はおおむねこの5つに収まる。ベンチマークのスコアとAPI価格を横に並べた比較表が作られ、そこで議論が終わる。この5社は実在するし、表の数字も正しい。

**問題は分母である。この5社は、中国のAI産業の何割を占めるのか。**

表を作った側も、読んだ側も、この問いに答えられない。分母を知らないまま、分子だけを比べている。中国は不透明だから仕方ない——そう説明されることが多い。だが分母は推計する必要がない。**中国当局が、個社名入りで公開している。**

中国では生成AIサービスの提供に当局への備案（登録）が要る。2026年6月30日時点で備案済みサービス**988件**、登記済みアプリケーション**598件**。個社名入りの名簿が**2ヶ月ごと**に公告され、2024年4月から2026年6月まで12回分が積み上がっている。規制のために作られた記録だが、結果として**生成AIの社会実装を全数で追跡できる公的記録**になっている。

（2026年10月18日追記）<br>
2026年9月14日、CACは2026年7月から8月の分を公告した。新たに備案124件（うちスマートフォンの端末側で動くサービス7件）、登記133件が加わり、2026年8月31日時点の累計は**備案1,112件、登記731件**になった。附件は13回分になった。

（2026年11月6日追記）<br>
2026年9月23日、CACは、スマートフォンの端末側で動く生成AIサービス3件（荣耀（Honor）「YOYO Claw」、小米（Xiaomi）「Xiaomi miclaw」、阶跃（StepFun）「阶跃终端 AI」）の備案を、2ヶ月ごとの公告とは別に公告した。2026年11月6日時点で、2026年9月から10月の分の公告は出ていない。

（2026年11月22日追記）<br>
2026年11月20日、CACは2026年9月から10月の分を公告した。新たに備案133件、登記224件が加わり、2026年10月31日時点の累計は**備案1,245件、登記955件**になった。附件13（2026年7〜8月）からは、スマートフォンの端末側で動くサービスの備案が別の表になり、附件14（2026年9〜10月）からは、擬人化された対話（拟人化互动）のサービスの備案と、備案情報の変更の表が加わった。9月23日に個別に公告された端末側の3件は、附件14の端末側の表に序号8〜10として載った。本書は附件1〜14を連結し、v1.3でデータとして公開した（下の「データ」）。第4章の業種別・属地別の分布の数え直しは、まだ行っていない。

（2026年12月27日追記）<br>
2026年12月27日時点で、新しい附件は出ていない。最新は附件14である。v1.4では、第4章の業種別の事例と属地の分布を、附件14までのデータで数え直した。備案の上位5地域は980件で、79.4%を占める。

そこに何があるか。**製鉄所の転炉制御**（河北永洋特鋼「転炉智能煉鋼大模型」）。**鉱山の安全生産管理**。**水道局のコールセンター**（北京市自来水集団「京水客服」）。**市民ホットライン**（北京市市民熱線服務中心「12345智能体」）。**褥瘡の管理支援**（江蘇省人民医院「舒圧伴・PressGuard」）。**災害対応**（応急管理部大数据中心「久安-知言」「久安-知図」）。石油・天然ガス管網・電力・航空・物流・アルミの基幹企業が、自前の大規模モデルを登録している。**対話アシスタントでも社内文書検索でもない。プロセスと公共サービスそのものである。**

（2026年12月27日訂正）<br>
次の段落の6社は、一部である。附件8にメルセデス・ベンツ、ボルボ・カーズ、アムウェイが、附件13・14にSAP、カール・ツァイス、カシオ、フォードなどが載っており、少なくとも16社になる（第8章の訂正）。

外資も同じ名簿にいる。**テスラ上海**（序号843）、**IKEA中国**（序号825）、**シーメンス中国**（序号674）、**コカ・コーラ上海**（序号877）、**BMW中国**（序号912）、**ASUS上海**（序号823）。中国企業と同じ列構成で、通し番号で並んでいる。中国事業を持つ企業にとっては、そのまま先例の所在になる。

一方、日本語圏で語られる中国AIモデルは10社前後である。なぜその10社なのか。品質で選ばれたのではない。**海外からAPIで叩けるか、重みが配布されているか、英語の情報があるか**——この到達フィルタを通過したものだけが記事に現れ、通過しなかったものは存在ごと消える。**転炉も、水道も、褥瘡も、災害対応も、このフィルタを通過しない。** 社外に売っていないからである。

（2026年11月22日訂正）<br>
次の段落の「該当は全期間で11件」は、v1.3のデータ（附件1〜14）で数え直すと16件・15法人である。附件10・11に、中国煤炭科工集团（China Coal Technology & Engineering Group）、东风汽车集团（Dongfeng Motor Corporation）、中国电气装备集团（China Electrical Equipment Group）、中国铁塔（China Tower）の4件が加わっていた。

（2026年12月27日訂正）<br>
備案番号の規則に例外はないが、中央企業の備案がすべて「国资委」に入るわけではない。中国铁塔（China Tower）や中国电信（China Telecom）には、属地が「北京市」の備案もある（第4章の追記）。

分類の基準も当局側にある。属地欄には省でも直轄市でもない **「国资委」** という区分があり、この行は備案番号が例外なく `ZhongYangQiYe-` で始まる。該当は全期間で11件。中国石油天然気集団（CNPC）、国家石油天然気管網集団（PipeChina）、中国電力科学研究院、中国電科集団（CETC）、中鋁集団（Chinalco）、国家能源集団。**日本で言えば、JERA・NTT・JR・日本郵船・日本軽金属が、それぞれ自社の大規模モデルを持ち、国に登録している状態である。**

順序にも通説とのずれがある。備案の起点は2023年8月31日で、同日に8件が並ぶ。百度、智譜、ByteDance、百川、**中国科学院自動化研究所**、MiniMax、SenseTime、**上海AI Lab**——国家研究機関が初日から入っている。一方、**DeepSeekは序号152、2024年5月13日である。** 智譜の76倍、Moonshotの9.5倍遅い。

そして開示では、通説が逆転している。**智譜（HKEX 2513）とMiniMax（HKEX 00100）は2026年1月に香港上場を果たし、監査済みの年度決算を公表している。** MiniMaxの2025年度は売上US$79.0百万（+158.9%）、粗利率25.4%、うち**73.0%が中国本土外**。最大の計算資源支出は売上原価ではなく**R&D費用（US$252.8百万・売上原価の4.3倍）**に計上されており、**粗利率25.4%は推論だけを見た数字である。** 自社でAIサービスの収支計画を立てるとき、この分離を知らずに他社の粗利率をベンチマークすると、必要な資金を大きく見誤る。同じことをOpenAI・Anthropicについて確認することはできない。両社とも非上場である。

（2026年11月6日追記）<br>
2026年8月の中間公告では、R&D費用は売上原価の、MiniMaxで3.1倍、智譜（Zhipu AI / Z.ai）で3.0倍だった。両社とも、計算資源のコストの一部を研究開発費に計上している。智譜は半年で、売上の86.5%をクラウド配置（オープンプラットフォームとAPI）が占める構造に変わった。Anthropicは2026年10月26日にS-1を公開したが、費用は性質別に表示されており、学習と推論の分離は読み取れない。

（2026年12月27日訂正）<br>
上の段落の最後の一文は誤りである。AnthropicのS-1の注記8には、売上原価と研究開発費の区分がある。Anthropicは2026年11月に上場し、2026年1〜9月の研究開発費は売上原価の4.0倍だった。**計算資源のコストが二つに分かれる構造は、Anthropicでも同じである**（第6章の追記）。

**読者が持ち帰れるものは三つある。**（1）第4章で988件を業種別に整理し、**自業界の実装事例を社名とモデル名のレベルで引ける**形にする。（2）第8章で外資6社の備案から、**中国市場に出すときの実務の先例**を示す。（3）第6章で**AI事業の経済性を監査済みの実数で読む**。

中心命題は一つである。**この産業は、企業では数えられていない。名簿で数えられている。**

なお本書は、一次資料に到達できなかったものを扱わない。各モデルの技術的性能の比較、ベンチマークスコアの検証、多くの企業の学習チップ、iFlytek「星火」およびSenseTime「大装置」の計算基盤の販売形態、各モデルの日本語性能の独立測定——いずれも主題に関わるが、測定者・測定日・バージョンの三点が揃った公開データが存在しないか、企業側が公表していない。**到達できなかったものを、到達したかのように書かない。** また備案は「登録した」以上の意味を持たない。**名簿に載っている実装が成功しているかどうかを、本書は検証していない。**

---

## 📄 ドキュメント

| ファイル | 言語 | 内容 |
| --- | --- | --- |
| [the-china-ai-registry_JP.md](./docs/jp/the-china-ai-registry_JP.md) | 🇯🇵 日本語 | 本文（日本語版） |
| [the-china-ai-registry_EN.md](./docs/en/the-china-ai-registry_EN.md) | 🇺🇸 English | 本文（英語版） |

## 🗂 データ

（2026年11月22日追記）<br>
v1.3から、本書が連結した名簿を、機械で読めるデータとして公開する。CACの附件1〜14のPDFから、原表の列位置と文字のまま転記した。誤字・列のずれ・混入は直さず、観察コードとして記録している。1つの序号の系列を1つの表にしており、2026年10月31日時点で次の5つの表がある。

| ファイル | 内容 |
| --- | --- |
| [data/registry.json](./data/registry.json) | 正本（定義・出典・全行） |
| [data/filings.csv](./data/filings.csv) | 備案（生成式人工智能服务已备案信息）1,234行 |
| [data/filings_on_device.csv](./data/filings_on_device.csv) | 端末側の備案（提供手机端侧…已备案信息）10行・附件13から |
| [data/filings_anthropomorphic.csv](./data/filings_anthropomorphic.csv) | 擬人化された対話の備案（拟人化互动服务场景…已备案信息）1行・附件14から |
| [data/registrations.csv](./data/registrations.csv) | 登記（生成式人工智能服务已登记信息）955行 |
| [data/filing_changes.csv](./data/filing_changes.csv) | 備案の変更（生成式人工智能服务已备案变更信息）1行・附件14から |
| [data/sources.csv](./data/sources.csv) | 附件ごとの出典（PDFのSHA-256）と連結の状態 |
| [docs/DATA_SPEC.md](./docs/DATA_SPEC.md) | データ定義（母集団・表・転記の規律・欄・観察コード・検査） |
| [docs/UPDATE_RUNBOOK.md](./docs/UPDATE_RUNBOOK.md) | 更新手順書（周期・連結・訂正） |

（2026年11月22日追記）<br>
同じデータを、Hugging Faceのデータセットとしても公開した：[Leading-AI-IO/the-china-ai-registry](https://huggingface.co/datasets/Leading-AI-IO/the-china-ai-registry)（v1.3.1の写し。正本は引き続きこのリポジトリ）。`datasets` で、表ごとのサブセットとして読み込める。

（2026年12月27日追記）<br>
上記のHugging Faceの写しは、v1.4に更新した。

備案の3つの表の合計（1,234＋10＋1＝1,245）が、CACの公告の累計の備案と一致する。備案の変更は、元の備案の行を書き換えずに追記している。

台帳に書くのは著者一人である。CACのハブページは月1回程度を目安に確認し、新しい附件があれば連結する。

---

## 🔄 更新履歴

本書は**定点観測型**のOSS書籍である。対象が現在進行で動いているため、事実が動くたびに追記し、**以前の記述が当たったか外れたかを版として記録する。**

**本書の改訂周期は、著者の都合ではなく当局の公表周期に同期する。** CACは2ヶ月ごとに新しい附件を公告する。件数は増え、属地の分布は動き、新しい類型の登録者が現れる。本書はその都度、名簿に戻って数え直す。

| 版 | 日付 | 内容 |
| --- | --- | --- |
| **v1.0** | 2026-08-28 | 初版公開（備案 序号1〜988／登記 序号1〜598・附件1〜12 全数連結） |
| **v1.1** | 2026-10-18 | CACの2026年9月14日公告（2026年7〜8月分）の累計値を追記（備案1,112件／登記731件）。附件13の個票の連結と、第4章の業種別・属地別の数え直しは次版で行う。終章に、Moonshot AIの香港上場申請の報道を追記（報道ベース） |
| **v1.2** | 2026-11-06 | 第6章に、MiniMax・智譜（Zhipu AI / Z.ai）の2026年上半期の中間公告、智譜の2025年度年度業績公告の原本（報道間の数値の衝突を解消）、AnthropicのS-1（2026年10月26日）を追記。智譜の「正反対の収益構造」の記述が、2026年上半期については外れたことを記録。第1章・第5章に、CACの2026年9月23日公告（端末側3件、「阶跃终端 AI」を含む）を追記。終章の未到達資料1を到達済みにした。附件13以降の連結は、2026年9〜10月分の公告の後に行う |
| **v1.3** | 2026-11-22 | 名簿のデータを公開（`data/registry.json` を正本とし、表ごとのCSVと `sources.csv` を生成）。附件1〜14を連結し（備案1,234行・端末側の備案10行・擬人化された対話の備案1行・登記955行・備案の変更1行）、データ定義（`docs/DATA_SPEC.md`）と更新手順書（`docs/UPDATE_RUNBOOK.md`）を定めた。序章（概要）・第1章に、2026年11月20日の公告（2026年9〜10月分）と附件13・14の新しい表を追記した。本文の3か所の件数を、データに基づいて訂正した（属地「国资委」の備案を11件→16件・15法人、上海汉枢科技のLongCatを5件→4件、小米科技有限责任公司の備案を3件→6件）。第4章の分布の数え直しは次版で行う |
| **v1.3.1** | 2026-11-22 | Zenodoで版を保存してDOIを付けるため、引用情報（`CITATION.cff`・`.zenodo.json`）を加えた。本文とデータはv1.3と同じ（`data/registry.json` の版は1.3のまま）。更新手順書に第6節（版の保存とDOI）を加えた。第4章の分布の数え直しは次版（v1.4）で行う |
| — | 2026-11-22 | v1.3.1のDOIを `CITATION.cff` とREADMEに記載（版のDOI 10.5281/zenodo.24429942、全版のDOI 10.5281/zenodo.24429941）。DOIはReleaseの後でしか分からないため、Zenodoに保存された版のファイルには含まれない |
| — | 2026-11-22 | v1.3.1の写しを、Hugging Faceのデータセット（`Leading-AI-IO/the-china-ai-registry`）として公開。データと本文は変更なし。正本はこのリポジトリのまま |
| **v1.4** | 2026-12-27 | 新しい附件はない（名簿の行はv1.3と同じ）。第4章の業種別の事例と属地の分布を、附件1〜14のデータで数え直した。附件1・4〜10の公告を原本で確認して `sources` に記録し、附件8の登記の件数の食い違い（公告35件・附件43行）を記録した。2026年7月15日の端末側7件の個別の公告を記録した。訂正：AnthropicのS-1から売上原価と研究開発費の区分を読み取れないという記述（第6章ほか）、外資の備案を6社とした記述（第8章）、STEPX Neoの発売（第5章）。第6章に、Anthropicの最終目論見書（2026年11月18日付）を追記した |
| — | 2026-12-27 | v1.4のDOIを `CITATION.cff`・README・`llms.txt` に記載（版のDOI 10.5281/zenodo.25684145）。DOIはReleaseの後でしか分からないため、Zenodoに保存された版のファイルには含まれない |
| — | 2026-12-27 | Hugging Faceのデータセット（`Leading-AI-IO/the-china-ai-registry`）の写しを、v1.4に更新。正本はこのリポジトリのまま |

---

## 📑 目次

- **序章:** この5社は、中国のAI産業の何割か
- **第1章:** 名簿の読み方 ── 当局が数えているもの
- **第2章:** 起点 ── 2023年8月31日の8件
- **第3章:** 認知の順と、登録の順は違う
- **第4章:** 実装のカタログ ── どの業務に、AIが入ったか
- **第5章:** 依存の方向 ── チップ・重み・国家
- **第6章:** 開示の非対称 ── 上場した中国、していない米国
- **第7章:** この産業を読むための四つの軸
- **第8章:** 日本の読者は、この名簿から何を学べるか
- **終章:** 名簿では分からないこと

---

## 🔗 Related Projects

本書は、以下のOSSプロジェクトと相互に接続されている。

| プロジェクト | 概要 | リンク |
| --- | --- | --- |
| **US-China AI Competition**         | 米中AI競争の多層構造。決めているのは強さではなく条件である | [GitHub](https://github.com/Leading-AI-IO/us-china-ai-competition)        |
| **Frontier-Grade Open Weights**     | フロンティア級のオープンウェイトモデルは、開かれたのか | [GitHub](https://github.com/Leading-AI-IO/frontier-grade-open-weights)    |
| **The AI Strategist**               | AIストラテジストという職業を定義し、BTC交差点で戦うための実践的フレームワーク | [GitHub](https://github.com/Leading-AI-IO/the-ai-strategist)              |
| **Depth & Velocity**                | 生成AI時代の新規事業開発方法論 | [GitHub](https://github.com/Leading-AI-IO/depth-and-velocity)             |
| **The Silence of Intelligence**     | Anthropic CEO ダリオ・アモディの思想を体系化。産業構造の解剖シリーズ第2弾 | [GitHub](https://github.com/Leading-AI-IO/the-silence-of-intelligence)    |
| **The Anatomy of Anthropic**        | Anthropicの戦略・製品・研究・安全性を包括的に解剖 | [GitHub](https://github.com/Leading-AI-IO/anatomy-of-anthropic)           |
| **The Palantir Impact**             | Palantir Foundryのオントロジー戦略を解剖。産業構造の解剖シリーズ第1弾 | [GitHub](https://github.com/Leading-AI-IO/palantir-ontology-strategy)     |
| **What They Won't Teach You**       | AIに有利な世代が教えない、AIの使い方と"思考のOS" | [GitHub](https://github.com/Leading-AI-IO/what-they-wont-teach-you)       |
| **The Edge of Intelligence**        | AIがあなたのデバイスで動く時代：クラウドの終わりと、エッジの始まり | [GitHub](https://github.com/Leading-AI-IO/edge-ai-intelligence)           |
| **The Redesign of Design Strategy** | デザイン戦略の再定義。IDEO崩壊の構造分析を含む | [GitHub](https://github.com/Leading-AI-IO/design-strategy-in-the-ai-era)  |
| **The Orchestrator**                | AI時代に最も希少な人材像「AIオーケストレーター」を定義 | [GitHub](https://github.com/Leading-AI-IO/the-orchestrator-in-the-ai-era) |
| **Advertising, Redesigned**         | AI時代の広告の未来を、7社の戦略と構造分析から描くOSS書籍 | [GitHub](https://github.com/Leading-AI-IO/advertising-redesigned)         |
| **The AI Organization**             | AI導入が失敗する本質は技術ではなく組織にある。AI時代の組織論 | [GitHub](https://github.com/Leading-AI-IO/the-ai-organization)            |
| **The Structural Shift from SaaS**  | SaaSからService-as-a-Softwareへの構造的転換。Next SaaS ビジネスモデル | [GitHub](https://github.com/Leading-AI-IO/saas-is-dead-the-next-ai-business-model) |
| **The 10:80:10 Principle**          | 人とAIの共創黄金比「10:80:10」の法則——AI時代の思考のOS | [GitHub](https://github.com/Leading-AI-IO/the-10-80-10-principle)         |
| **A Trillion Dollars and a Firebomb** | 1兆ドルと火炎瓶。AI時代の同時加速する現実 | [GitHub](https://github.com/Leading-AI-IO/a-trillion-and-a-firebomb)      |
| **The End of the Attention Economy** | アテンション・エコノミーの終わり。次世代SNSの在り方とは？ | [GitHub](https://github.com/Leading-AI-IO/the-attention-economy-is-over)  |
| **The Growth Engine of Anthropic**  | Anthropicの1兆ドル到達の構造解剖 | [GitHub](https://github.com/Leading-AI-IO/the-growth-engine-of-anthropic) |
| **The Agentic Commerce Economy**    | AIエージェントが購買を代行する時代、広告モデルの構造的変化 | [GitHub](https://github.com/Leading-AI-IO/agentic-commerce-economy)       |
| **Will AI Break the Planet**        | 数十兆円のインフラ投資と、地球温暖化の「不可逆ライン」 | [GitHub](https://github.com/Leading-AI-IO/will-ai-break-the-planet)       |
| **The Forward Deployed Shift**      | 成果実装 ── FDEが示す、AIで「作る」が終わった世界の価値のありか | [GitHub](https://github.com/Leading-AI-IO/the-forward-deployed-shift)     |
| **Earned AI Model Optionality**     | AIモデルは選べる。選べるのは、選べるようにした企業だけだ | [GitHub](https://github.com/Leading-AI-IO/earned-ai-model-optionality)    |
| **Us-china-ai-competition** | 米中AI競争の多層構造 ── 決めているのは、強さではなく条件である。 | [GitHub](https://github.com/Leading-AI-IO/us-china-ai-competition)  |
| **The AI Forecast Registry** | AI未来予測の名簿 —— AIの未来をめぐる予測を、決着の前に刻む。 | [GitHub](https://github.com/Leading-AI-IO/the-ai-forecast-registry)  |
| **the Japan Breach Registry 2026** | 2026年秋、日本の企業・組織を襲った個人情報漏えいの波 ── 事実台帳から分かる客観的分析結果。 | [GitHub](https://github.com/Leading-AI-IO/the-japan-breach-registry-2026)  |
| **Enterprise Security in The AI Era** | パッチの向こう側 ── AI時代のエンタープライズ・セキュリティを、世界の提言から読む。 | [GitHub](https://github.com/Leading-AI-IO/enterprise-security-in-the-ai-era)  |
| **User Interface in the AI Era** | AI時代のユーザーインターフェース ── 人とAIの関係性を再定義する | [GitHub](https://github.com/Leading-AI-IO/user-interface-in-the-ai-era)  |

---

## 👤 著者

**Satoshi Yamauchi** (山内 怜史)

* **AI Strategist & Business Designer at Sun Asterisk Inc.**

* **Founder / AI Strategist at [Leading.AI](https://www.leading-ai.io/)**

* 15年以上にわたりBusiness・Technology・Creativeの3領域を越境。フューチャーアーキテクトでITコンサルタントとして40案件のPL/PMを推進後、リクルートで事業戦略・新規事業開発に従事。Sun Asteriskでビジネスデザイナー兼AIストラテジストとして、新規事業×生成AIの方法論「Depth & Velocity」を体系化。

* This project is part of the research by Leading.AI.

* [📒 Read my insights on Note](https://note.com/satoshi_yamauchi)

* [🌐 Visit Leading.AI Official Website](https://www.leading-ai.io/)

---

## 🤝 Contributing

Issues and Pull Requests are welcome. 本書の構造分析に対するフィードバック、CAC備案名簿の新規公告、上場企業の開示情報、一次資料の追加、誤字脱字の修正、翻訳へのContributeを歓迎します。

とくに、本書が「原典未到達」として本文から除外した以下の項目について、一次資料への到達経路をご存知の方からの情報提供を歓迎します。

- 智譜（HKEX 2513）2025年度決算の原本
- GLM-5.3のライセンスおよび重みの実配布状況
- 各社の学習に用いられたチップ
- iFlytek「星火」・SenseTime「大装置」の計算基盤の販売形態と導入規模

（2026年11月6日追記）<br>
一つ目の「智譜（HKEX 2513）2025年度決算の原本」には、v1.2で到達した。

---

## 📝 License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).<br>
© 2026 Satoshi Yamauchi / [Leading AI](https://www.leading-ai.io/) — Licensed under CC BY 4.0
