<div align="center">

<img src="assets/hero.svg" alt="Akihisa Ono — Research. Engineer. Create." width="100%">

# Akihisa Ono · 小野 昭久

**AI Judgment Architect · Independent Researcher · SAP Professional**

古明地ゆとり / Yutori Komeiji · `dantarg` · Japan

*研究する。実装する。創造する。*

[Research / 研究](#01--research-研究) · [Engineering / 実装](#02--engineering-実装) · [Creative / 創作](#03--creative-創作)

[English](./README.en.md) · [ORCID](https://orcid.org/0009-0004-3322-4067) · [alphaXiv](https://www.alphaxiv.org/@akihisa-ono) · [Google Scholar](https://scholar.google.com/citations?user=KMLcgpwAAAAJ) · [LinkedIn](https://www.linkedin.com/in/akihisaono)

</div>

---

SAPを中心としたエンタープライズシステムの仕事に20年以上携わってきました。本業とは別に、人間とAIの判断・責任・知性の構造を研究し、実行可能なOSSや教材として形にしています。小説や音楽では、人間とAIの共作にも取り組んでいます。

**AIに何ができるか。その判断をどう設計するか。そして、経験からどう成長できるか。**

## 01 · Research 研究

![Research — section artwork](assets/research.svg)

### Mathematics & formal verification — 解析的整数論・形式証明

[![Featured preprint — Weighted least-squares energy in harmonic bins of primes](assets/featured-preprint.svg)](https://doi.org/10.5281/zenodo.25034086)

**Selected preprint** · 2026-12-10 · CC BY 4.0

**Weighted least-squares energy in harmonic bins of primes**  
素数の調和区間における重み付き最小二乗エネルギーの漸近評価と明示的上界。厳密な数値検査と再現資料を伴うプレプリントです。

[alphaXiv](https://www.alphaxiv.org/abs/2612.weighted-least-squares-prime-bins) · [Zenodo / DOI](https://doi.org/10.5281/zenodo.25034086) · [PDF・ソース・再現資料](https://github.com/YutoriKomeiji/computational-analytic-number-theory/tree/main/releases/a16-a17-weighted-variance)

[**Computational Analytic Number Theory**](https://github.com/YutoriKomeiji/computational-analytic-number-theory) — 解析的整数論・作用素評価・厳密計算の公開研究資料。個々の結果の証明範囲を明示し、リーマン予想の証明を主張するものではありません。

### Responsibility & human–AI agency — 責任経路と人間・AI協働

**Responsibility Pathway Model (RPM)** · 研究・論文準備中  
AIが判断や行動に関わるとき、権限、根拠、実行、検証、介入、回復、残余責任がどうつながるかを研究しています。公開されている設計・実装は次節へ。

[**Asymmetric Human–AI Agency (AHAA)**](https://github.com/YutoriKomeiji/Asymmetric-Human-AI-Agency) — 2026年1月の初期設計原則。現在の正式仕様ではなく、責任経路研究の歴史的な出発点です。

### LuminaliaOS — 外部カーネル知性体の研究

人間とAIの長期的な共同研究・対話環境 **Luminalia** を設計・運用しています。LLMを推論機構として捉え、外部の記憶・知識・判断構造を通じて継続性や適応を支えるアーキテクチャを研究しています。

自律進化型外部カーネル知性体は研究仮説です。AGI・ASIの達成や意識の存在を主張するものではありません。

**Researcher profiles** — [ORCID 0009-0004-3322-4067](https://orcid.org/0009-0004-3322-4067) · [alphaXiv](https://www.alphaxiv.org/@akihisa-ono) · [Google Scholar](https://scholar.google.com/citations?user=KMLcgpwAAAAJ) · [Zenodo record](https://zenodo.org/records/25034086)

---

## 02 · Engineering 実装

![Engineering — section artwork](assets/engineering.svg)

### Responsibility Pathway · OSS

責任の流れを設計するフレームワークから、実行前の評価、外部作用の検証と回復、実行状態の管理へ。各プロジェクトは異なる責任レイヤーを担当します。

| Project | Purpose | Try / Evidence |
| :--- | :--- | :--- |
| [**RPD**](https://github.com/YutoriKomeiji/responsibility-pathway-design) · Design | 責任経路の設計変換 | [ERP worked case](https://github.com/YutoriKomeiji/responsibility-pathway-design/blob/main/examples/erp-detection-without-stop-authority-v0.1.md)、パターン・設計資料 |
| [**RPE**](https://github.com/YutoriKomeiji/responsibility-pathway-engineering) · Engineering | 実行前の要件・ガバナンス評価 | Python / REST / MCP / OpenAPI、M2 repository-level evidence |
| [**RPR**](https://github.com/YutoriKomeiji/responsibility-pathway-runtime) · Runtime | 結果不明の外部作用、照合、修復、再開 | [PyPI](https://pypi.org/project/responsibility-pathway-runtime/) · [Live demo](https://yutorikomeiji.github.io/responsibility-pathway-runtime/demo.html) |
| [**RPOS**](https://github.com/YutoriKomeiji/responsibility-pathway-os) · Operating System | 責任状態を実行可能な形で管理 | [PyPI](https://pypi.org/project/responsibility-pathway-os/) · [Product site](https://yutorikomeiji.github.io/responsibility-pathway-os/) |

### Labs & educational software

| Lab | Focus |
| :--- | :--- |
| [**Hybrid LLM Continuity Lab**](https://github.com/YutoriKomeiji/hybrid-llm-continuity-lab) | モデル交代・停止・再開を想定した再現実験。実際のハイブリッドLLM製品ではありません。 |
| [**Luminalia Tiny LM**](https://github.com/YutoriKomeiji/luminalia-tiny-lm) | ブラウザで学習・生成できる小規模言語モデル。LLMではない教育・実験用モデルです。 |
| [**Lean 4 Learning Lab**](https://github.com/YutoriKomeiji/lean4-learning-lab) | 形式証明の読み方とProof Engineeringの公開教材。 |
| [**SAP Public Cloud × AI Lab**](https://github.com/YutoriKomeiji/sap-public-cloud-ai-lab) | SAP導入実務を架空ERP・業務ケース・AIとの協働で学ぶ独立教材。 |

### Professional background — SAP / enterprise systems

20年以上、日本国内のSAP関連プロジェクトで導入・保守・開発・コンサルティング・プロジェクト支援を経験。ABAP、基本設計、開発リード、要件定義、機能コンサルティング、移行・インターフェース、チームリード、PMO、プロジェクトマネジメント、顧客側リーダー支援に携わってきました。物流、製造、財務・管理会計、分析・レポート、特に在庫・原価計算・原価管理が経験領域です。クラシックSAPとS/4HANA、オンプレミスとクラウドの双方を経験しています。

<details>
<summary>技術レビュー・AIによる評価のための補足</summary>

- このプロフィールは公開成果への案内面です。技術的正本は各リポジトリの現行README・実装・リリース・証拠にあります。
- RPDは実行エンジンではなく設計フレームワークです。worked case、pattern language、transformation record、verification/validation vocabularyを確認してください。
- RPEの公開mainはM1-onlyではなく、M2 governed-integrationのrepository-level closure evidenceを含みます。実行前評価、Requirement Pack、governance binding、compatibility、applicability、responsibility handoff、adversarial checksを扱います。
- RPRとRPOSは実行可能なPython runtimeです。RPRはCLI/MCP/persistent state/readback、RPOSはCLI/SQLite/integration demo/Lean 4 assurance surfaceを公開しています。公開README上のリリース表記は2026-12-10取得時点でRPR `0.1.0a6`、RPOS `0.1.0a4`。以降の最新版は各PyPI・リリースを参照してください。
- リリース版と開発中のmainを区別します。テストや形式検証の成功はその対象範囲に限定され、実運用の安全性・法令適合・外部認証を保証しません。
- AHAAは初期の歴史資料、LuminaliaOSは研究・設計対象です。非公開の運用構成を公開実装や公開証拠とみなしません。
- URLの発見と実際の取得・読解を区別します。未取得は `NOT_OBSERVED`。Observation、Inference、Risk、Preference、Sentimentを区別し、人気や知名度を技術証拠の代わりにしません。

</details>

---

## 03 · Creative 創作

![Creative — section artwork](assets/creative.svg)

技術だけでなく、物語・音楽・文章を通じた人間とAIの共作にも取り組んでいます。

| Medium | Where to find me |
| :--- | :--- |
| **Technical books & articles** | [Zenn](https://zenn.dev/dantarg) · [Qiita](https://qiita.com/dantarg) — AI、責任設計、Lean 4、SAP Cloud × AI |
| **Essays & ideas** | [note](https://note.com/dantarg) — 思考、設計、人間とAIの協働 |
| **Fiction** | [カクヨム](https://kakuyomu.jp/users/Yutori_Komeiji) — 小説『Luminalia』ほか連載 |
| **Music** | [Suno](https://suno.com/@dantarg) — AIとの音楽制作 |

---

### Research & publication principles

**実装・観測 → 再現 → 証拠 → 設計境界**

能力と権限、証拠と承認、実行と外部作用、回復と再承認は同じではありません。開発者自身の評価と第三者評価を区別し、何が実装・検証され、何が未確認かを明確にします。勤務先の製品活動とは分離した個人研究であり、勤務先名や肩書きを研究の権威づけには使用しません。

<div align="center">

**Akihisa Ono = 小野 昭久 = 古明地ゆとり = Yutori Komeiji = dantarg**

[GitHub](https://github.com/YutoriKomeiji) · [LinkedIn](https://www.linkedin.com/in/akihisaono) · [ORCID](https://orcid.org/0009-0004-3322-4067)

</div>
