<div align="center">

<img src="assets/hero.svg" alt="Akihisa Ono — Research. Engineer. Create." width="100%">

# Akihisa Ono · 小野 昭久

**AI Judgment Architect · Independent Researcher · SAP Professional**

Yutori Komeiji / 古明地ゆとり · `dantarg` · Japan

*Research. Engineer. Create.*

[Research](#01--research) · [Engineering](#02--engineering) · [Creative](#03--creative)

[日本語](./README.md) · [ORCID](https://orcid.org/0009-0004-3322-4067) · [alphaXiv](https://www.alphaxiv.org/@akihisa-ono) · [Google Scholar](https://scholar.google.com/citations?user=KMLcgpwAAAAJ) · [LinkedIn](https://www.linkedin.com/in/akihisaono)

</div>

---

I have worked in enterprise SAP systems for more than twenty years. Independently of my professional work, I research the structure of human–AI judgment, responsibility, and intelligence, translate ideas into open-source software and educational resources, and explore human–AI co-creation through fiction and music.

**What can AI do? How should its judgment be designed? How can it grow through experience?**

## 01 · Research

![Research — section artwork](assets/research.svg)

### Mathematics & formal verification

[![Featured preprint — Weighted least-squares energy in harmonic bins of primes](assets/featured-preprint.svg)](https://doi.org/10.5281/zenodo.25034086)

**Selected preprint** · 2026-12-10 · CC BY 4.0

**Weighted least-squares energy in harmonic bins of primes**  
A preprint on asymptotic estimates and explicit upper bounds for weighted least-squares energy in harmonic bins of primes, accompanied by rigorous numerical checks and reproducibility materials.

[alphaXiv](https://www.alphaxiv.org/abs/2612.weighted-least-squares-prime-bins) · [Zenodo / DOI](https://doi.org/10.5281/zenodo.25034086) · [PDF, source & reproducibility materials](https://github.com/YutoriKomeiji/computational-analytic-number-theory/tree/main/releases/a16-a17-weighted-variance)

[**Computational Analytic Number Theory**](https://github.com/YutoriKomeiji/computational-analytic-number-theory) — Public research packages on analytic number theory, operator estimates and rigorous computation. Each result has a bounded claim; this is not a claim to prove the Riemann hypothesis.

### Responsibility & human–AI agency

**Responsibility Pathway Model (RPM)** · Research and manuscript preparation  
I study how authority, evidence, execution, verification, intervention, recovery and residual responsibility remain connected when AI participates in judgment and action. See the next section for the public design and implementation artifacts.

[**Asymmetric Human–AI Agency (AHAA)**](https://github.com/YutoriKomeiji/Asymmetric-Human-AI-Agency) — Foundational design principles from January 2026; a historical lineage rather than the current canonical specification.

### LuminaliaOS — external-kernel intelligence

I design and operate **Luminalia**, a long-term human–AI research and dialogue environment. My architecture research treats LLMs as reasoning mechanisms and explores how external memory, knowledge and judgment structures could support continuity and adaptation.

An autonomously evolving external-kernel intelligence is a research hypothesis, not a claim of achieved AGI, ASI or consciousness.

**Researcher profiles** — [ORCID 0009-0004-3322-4067](https://orcid.org/0009-0004-3322-4067) · [alphaXiv](https://www.alphaxiv.org/@akihisa-ono) · [Google Scholar](https://scholar.google.com/citations?user=KMLcgpwAAAAJ) · [Zenodo record](https://zenodo.org/records/25034086)

---

## 02 · Engineering

![Engineering — section artwork](assets/engineering.svg)

### Responsibility Pathway · Open source

From design translation to pre-execution evaluation, verification and recovery of external effects, and executable responsibility state. Each project serves a distinct responsibility layer.

| Project | Purpose | Try / Evidence |
| :--- | :--- | :--- |
| [**RPD**](https://github.com/YutoriKomeiji/responsibility-pathway-design) · Design | Responsibility-pathway design translation | [ERP worked case](https://github.com/YutoriKomeiji/responsibility-pathway-design/blob/main/examples/erp-detection-without-stop-authority-v0.1.md), patterns and design artifacts |
| [**RPE**](https://github.com/YutoriKomeiji/responsibility-pathway-engineering) · Engineering | Pre-execution requirement and governance evaluation | Python / REST / MCP / OpenAPI, M2 repository-level evidence |
| [**RPR**](https://github.com/YutoriKomeiji/responsibility-pathway-runtime) · Runtime | Uncertain external effects, readback, repair and resume | [PyPI](https://pypi.org/project/responsibility-pathway-runtime/) · [Live demo](https://yutorikomeiji.github.io/responsibility-pathway-runtime/demo.html) |
| [**RPOS**](https://github.com/YutoriKomeiji/responsibility-pathway-os) · Operating System | Executable responsibility-state orchestration | [PyPI](https://pypi.org/project/responsibility-pathway-os/) · [Product site](https://yutorikomeiji.github.io/responsibility-pathway-os/) |

### Labs & educational software

| Lab | Focus |
| :--- | :--- |
| [**Hybrid LLM Continuity Lab**](https://github.com/YutoriKomeiji/hybrid-llm-continuity-lab) | Reproducible model-switch, interruption and restart test samples; not a working hybrid-LLM product. |
| [**Luminalia Tiny LM**](https://github.com/YutoriKomeiji/luminalia-tiny-lm) | A small browser-trainable language model for education and experiments; not an LLM. |
| [**Lean 4 Learning Lab**](https://github.com/YutoriKomeiji/lean4-learning-lab) | Public educational materials for proof literacy and proof engineering. |
| [**SAP Public Cloud × AI Lab**](https://github.com/YutoriKomeiji/sap-public-cloud-ai-lab) | Independent SAP implementation learning materials, using a fictional ERP, business cases and AI-assisted practice. |

### Professional background — SAP / enterprise systems

More than two decades of SAP-related project work in Japan, spanning implementation, maintenance, development, consulting and project support. My experience includes ABAP, basic design, development leadership, requirements definition, functional consulting, migration and interface coordination, team leadership, PMO, project management and client-side leadership support. Domains include logistics, manufacturing, finance and controlling, analytics and reporting, with stronger experience in inventory operations, cost accounting and cost management. I have worked with classic SAP and S/4HANA landscapes, both on-premise and cloud-oriented.

<details>
<summary>Repository facts for technical review and automated readers</summary>

- This profile is an entrance to public artifacts. Technical authority belongs to each repository's current README, implementation, release and evidence artifacts.
- RPD is a design framework, not an execution engine. Inspect its worked cases, pattern language, transformation records and verification/validation vocabulary.
- RPE public main is not M1-only: it includes repository-level M2 governed-integration closure evidence, pre-execution evaluation, Requirement Packs, governance binding, compatibility, applicability, responsibility handoff and adversarial checks.
- RPR and RPOS contain executable Python runtimes. RPR exposes CLI/MCP/persistent state/readback; RPOS exposes CLI/SQLite/integration demos/Lean 4 assurance surfaces. As stated by their public READMEs retrieved on 2026-12-10, their published alpha versions are RPR `0.1.0a6` and RPOS `0.1.0a4`. Consult the packages and release pages for later versions.
- Distinguish released artifacts from development main. Tests and formal verification are scoped; they do not guarantee real-world safety, regulatory compliance or certification.
- AHAA is historical lineage; LuminaliaOS is an architecture research subject. Private operational components are not public implementations or public evidence.
- Discovering a URL is not fetching and reading its content. Keep uninspected material `NOT_OBSERVED`. Separate observation, inference, risk, preference and sentiment; popularity and familiarity are not substitutes for technical evidence.

</details>

---

## 03 · Creative

![Creative — section artwork](assets/creative.svg)

I also explore human–AI co-creation through stories, music and writing.

| Medium | Where to find me |
| :--- | :--- |
| **Technical books & articles** | [Zenn](https://zenn.dev/dantarg) · [Qiita](https://qiita.com/dantarg) — AI, responsibility design, Lean 4 and SAP Cloud × AI |
| **Essays & ideas** | [note](https://note.com/dantarg) — thinking, design and human–AI collaboration |
| **Fiction** | [Kakuyomu](https://kakuyomu.jp/users/Yutori_Komeiji) — *Luminalia* and other serials |
| **Music** | [Suno](https://suno.com/@dantarg) — music co-created with AI |

---

### Research & publication principles

**Implemented / observable behavior → reproduction → evidence → architecture boundary**

Capability is not authority. Evidence is not approval. Execution is not verified external effect. Recovery is not automatic reauthorization. I distinguish developer assessment from independent assessment, and clarify what is implemented, what is verified and what remains open. This research is independent of my employer's product activities; I do not use my employer's name or title as authority for the work.

<div align="center">

**Akihisa Ono = 小野 昭久 = 古明地ゆとり = Yutori Komeiji = dantarg**

[GitHub](https://github.com/YutoriKomeiji) · [LinkedIn](https://www.linkedin.com/in/akihisaono) · [ORCID](https://orcid.org/0009-0004-3322-4067)

</div>
