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

[**Computational Analytic Number Theory**](https://github.com/YutoriKomeiji/computational-analytic-number-theory) — Public research packages on analytic number theory, operator estimates and rigorous computation. Motivated by the Riemann hypothesis, this work develops independent mathematical results with proofs, computations and reproducibility materials.

### Responsibility & human–AI agency

**Responsibility Pathway Model (RPM)** · Research and manuscript preparation  
I study how authority, evidence, execution, verification, intervention, recovery and residual responsibility remain connected when AI participates in judgment and action. See the next section for the public design and implementation artifacts.

[**Asymmetric Human–AI Agency (AHAA)**](https://github.com/YutoriKomeiji/Asymmetric-Human-AI-Agency) — Foundational design principles from January 2026; the intellectual starting point of the later Responsibility Pathway research.

### LuminaliaOS — external-kernel intelligence

I design and operate **Luminalia**, a long-term human–AI research and dialogue environment. My architecture research treats LLMs as reasoning mechanisms and explores how external memory, knowledge and judgment structures could support continuity and adaptation.

The vision is an **autonomously evolving external-kernel intelligence** that accumulates experience and adapts its activities to new objectives. This research explores the conditions for general intelligence beyond the model itself.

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
| [**Hybrid LLM Continuity Lab**](https://github.com/YutoriKomeiji/hybrid-llm-continuity-lab) | Reproducible test samples for model switching, interruption and restart. |
| [**Luminalia Tiny LM**](https://github.com/YutoriKomeiji/luminalia-tiny-lm) | An educational and experimental lab for training and generating text with a small language model in the browser. |
| [**Lean 4 Learning Lab**](https://github.com/YutoriKomeiji/lean4-learning-lab) | Public educational materials for proof literacy and proof engineering. |
| [**SAP Public Cloud × AI Lab**](https://github.com/YutoriKomeiji/sap-public-cloud-ai-lab) | Independent SAP implementation learning materials, using a fictional ERP, business cases and AI-assisted practice. |

### Professional background — SAP / enterprise systems

More than two decades of SAP-related project work in Japan, spanning implementation, maintenance, development, consulting and project support. My experience includes ABAP, basic design, development leadership, requirements definition, functional consulting, migration and interface coordination, team leadership, PMO, project management and client-side leadership support. Domains include logistics, manufacturing, finance and controlling, analytics and reporting, with stronger experience in inventory operations, cost accounting and cost management. I have worked with classic SAP and S/4HANA landscapes, both on-premise and cloud-oriented.

<details>
<summary>Technical notes — artifacts, reproducibility and releases</summary>

- Explore each repository for design documents, implementation, releases and verification records.
- RPD provides a design framework with worked cases, pattern language, transformation records and verification/validation vocabulary.
- RPE public main includes repository-level M2 governed-integration closure evidence, pre-execution evaluation, Requirement Packs, governance binding, compatibility, applicability, responsibility handoff and adversarial checks.
- RPR and RPOS contain executable Python runtimes. RPR exposes CLI/MCP/persistent state/readback; RPOS exposes CLI/SQLite/integration demos/Lean 4 assurance surfaces. As stated by their public READMEs retrieved on 2026-12-10, their published alpha versions are RPR `0.1.0a6` and RPOS `0.1.0a4`. Consult the packages and release pages for later versions.
- Release artifacts, development main, tests and formal verification identify their respective scope and evidence to support informed evaluation.
- AHAA traces the research lineage; LuminaliaOS explores the architecture and continuity of intelligence. Follow the linked resources for public artifacts.
- Technical evaluation starts with implementation, reproducibility, verification records and design decisions, keeping observed evidence distinct from interpretation.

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

### The way I work

**Ground judgment in evidence. Build for reproducibility. Evolve through experience.**

I design authority around capability, verify the effects of execution, and preserve responsibility through recovery. From research to implementation, from implementation to reproduction and verification, I make the process open to independent evaluation and new discoveries. I publish my independent research under my own name, with care for both the results and the evidence behind them.

<div align="center">

**Akihisa Ono = 小野 昭久 = 古明地ゆとり = Yutori Komeiji = dantarg**

[GitHub](https://github.com/YutoriKomeiji) · [LinkedIn](https://www.linkedin.com/in/akihisaono) · [ORCID](https://orcid.org/0009-0004-3322-4067)

</div>
