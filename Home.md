# 🌎 Unstructured Data – Wiki

> *Welcome to the official wiki for **Unstructured Data**, building **Aperture**.*

---

## 🎵 Team Theme Music

[![Theme Song](https://img.shields.io/badge/%20Theme%20Song%20(I%20Ain't%20Worried%20by%20OneRepublic)-Listen%20on%20Spotify-1DB954?logo=spotify&logoColor=white)](https://open.spotify.com/track/4h9wh7iOZ0GGn8QVp4RAOB)

---

## 📖 Project Synopsis

**Aperture** is a synthetic data validation and generation platform for enterprise AI teams in healthcare, finance, and consulting — first wedge: **auto insurance fraud detection**. Users describe the dataset they need in natural language, ground it in their own real data, and receive both a synthetic dataset *and* a stakeholder-ready Trust Report covering five evaluation pillars.

After customer discovery, we narrowed the wedge: most existing synthetic-data tools focus only on *generating* rows. The real bottleneck users described is trust — *"how do I know whether this data helped or hurt my model?"* — so Aperture leads with a **generation + validation + trust layer**, positioned as augmentation rather than replacement.

**Five-pillar evaluation:** Fidelity · Utility · Privacy · Detection · Domain compliance.

**Initial use cases:** fine-tuning datasets, evaluation/stress-test sets, edge-case augmentation, and prototype-to-first-real-data workflows.

> **We are not replacing real data — we are filling the gaps.**

---

## 🛠️ Current Build

Built, end-to-end:

**Generation**
- Natural-language prompt → schema inference → preview → full dataset (CSV / JSONL / Parquet)
- File-grounded synthesis via SDV `GaussianCopulaSynthesizer`; statistical sampler fallback when no grounding data
- MongoDB connector with an LLM tool-use sourcing agent (streamed via SSE)
- Amazon S3 source adapter (CSV / Parquet / JSON / JSONL / Excel, capped at 250 MB per object)
- TabDDPM (tabular diffusion) integration via a HuggingFace-hosted checkpoint
- **Edge-case enforcement**: NL conditions like *"hba1c > 12 with 3+ comorbidities"* parsed into structured rules and guaranteed to hit user-requested coverage in the output

**Edge-Case Discovery**
- Statistical sparsity detectors over `source_stats` — sparse categorical, tail outliers, class imbalance, rare two-column conjunctions
- Claude domain-enrichment layer that proposes additional patterns statistical detectors can't see (regulatory edge cases, business-critical rare scenarios)
- Workspace chip-strip UI — ranked suggestions with severity badges, "Why?" rationales, and one-click approval that flows into the existing enforcer
- Trust Report section showing accepted vs. suggested-but-not-enforced patterns

**Fidelity Pillar**
- Realism / diversity / safety scoring with column-level fidelity
- Tail-preservation checks at p90/p95/p99
- Kolmogorov-Smirnov per-column drift, Jensen-Shannon divergence, correlation drift, mutual-information relationships
- Duplicate-row + low-diversity column detection
- PII regex scan (email, phone, SSN)
- Domain rule packs (insurance, clinical, fraud_oracle) — detect violations, repair, re-check
- LLM semantic auditor (heuristic stub, with a swap hook for Claude Haiku)

**Utility Pillar**
- TRTR / TSTR / TR+STR evaluation against a real held-out test set with AUC, F1, recall, and augmentation lift

**Privacy Pillar** *(new)*
- DCR (Distance to Closest Record) with exact-match and near-duplicate counts
- NNDR (Nearest Neighbor Distance Ratio)
- Baseline-DCR protection score — calibrated against a random-data baseline (SDMetrics-style)
- **MIA (Membership Inference Attack)** — the gold-standard privacy test. ROC-AUC + TPR @ 1% FPR
- k-anonymity scoring with quasi-identifier detection

**Detection Pillar** *(new)*
- Indistinguishability evaluation via XGBoost (non-linear) + Logistic Regression (linear) discriminators
- Expected Calibration Error per discriminator
- Cross-model agreement narrative — flags non-linear leakage when XGBoost separates but LR can't

**Experiment Diagnostics**
- Confusion matrices for all three training regimes
- Per-feature ablation (permutation importance) on the augmented model
- Row-level misclassification overlap (where synthetic helps vs hurts)
- Observation-style findings and templated next-iteration recommendations
- Live workspace panel + Trust Report section

**Stakeholder Trust Report**
- Printable HTML report at `/api/report/{session_id}` — verdict, "suitable for / not suitable for," risks, recommended next steps, and full provenance
- Sections for all five pillars + edge-case discovery + edge-case enforcement
- Cmd+P → PDF for sharing with non-technical stakeholders
- JSON manifest at `/api/manifest/{session_id}` for programmatic provenance

**Workspace UI**
- Live panels for ValidationReport, DiagnosticsPanel, PrivacyPanel, DetectionPanel, EdgeCaseSuggestions
- Trust Report button next to Download
- Schema inference progress, agent trace, grounding strategy, preview table

---

## 🔬 Research Infrastructure

- **Trust Benchmark harness** (`experimental/bench/`) — runs every pillar across GaussianCopula / CTGAN / TVAE on `pima_diabetes` + `fraud_oracle`. Produces CSV results + figures for the deck.
- **TabDDPM application gap** (`experimental/tabddpm/`) — first known application of TabDDPM to insurance fraud, per the literature survey at `notes/insurance_genmodels_lit_review.md`.
- **Constraint-extraction prototype** (`experimental/constraint_extraction.py`) — Claude-driven domain rule discovery from column lists, with real-data compliance and synthetic-violation measurement.

---

## ⚙️ Tech Stack

| Layer | Tech |
|---|---|
| Frontend | React 18 · TypeScript · Vite |
| Backend | FastAPI · Python 3.11–3.13 · Poetry · Docker |
| Synthesis | SDV `GaussianCopulaSynthesizer` · CTGAN · TVAE · TabDDPM · NumPy statistical sampler |
| ML utility & detection | XGBoost · scikit-learn (LogisticRegression, train_test_split) |
| Privacy | NumPy distance computation · scikit-learn (membership-inference attack) |
| NL planning | Anthropic Claude (Sonnet 4.6) with deterministic keyword fallback |
| Data sources | File upload (CSV / XLSX / Parquet) · MongoDB · Amazon S3 |
| Model registry | HuggingFace Hub (TabDDPM weights) |

---

## 💻 Course Deliverables

Hello TTeam! Listed below are our updates and submissions:

- [Initial PRD Document](https://docs.google.com/document/d/10ksZSEova8iM9ryQZkgpTpV2mQsBvos4LGMggQyXDc8/edit?usp=sharing) – April 13
- [Customer Discovery Summary](./Customer-Discovery-Summary) – April 23
- [Demo Day 1](https://docs.google.com/presentation/d/1PPty0zEGYuQ16TiTrPmScSC50OQsv2fbHwofQ1u5s5g/edit?usp=sharing) – April 29
- [Measuring for Success](./Measuring-for-Success) – May 5
- [User Test Plan](./User-Test-Plan) – May 13
- [Demo Day 2](https://raw.githubusercontent.com/StanfordCS194/spr26-Team-21/main/aperture_deck.pdf) – May 13
- [Demo Day 2 Feedback](https://docs.google.com/document/d/1M8wlOnzrjla7Nfs76S1tDd1XXRAsX7r8pQn6ijn98XU/edit?usp=sharing) – May 13
- [Software Fair Program Blurb](./Software-Fair-Program-Blurb) – June 5
- [Promo Video](./Promo-Video) – June 9

Upcoming:

- [Software Fair Updates](./Software-Fair) – June 10
- [Final Documentation](./Final-Documentation) – June 10

---

## 🖼️ Team Logo

![logo](https://i.ibb.co/Y4t2khgB/unstructured-data-team-logo-1.png)

---

## 👥 Team Members

| | Marc Bernardino | Shani Su | Lea M. Hadzic | Joel Sinchi | Mihajlo Stojkovic |
|---|---|---|---|---|---|
| **Photo** | ![Marc](https://pbs.twimg.com/profile_images/1951055061431492612/MsQ-FLwl_200x200.jpg) | ![Shani](https://media.licdn.com/dms/image/v2/D5603AQFP-Xkh9Jt7cA/profile-displayphoto-shrink_800_800/B56ZReu4cGHoAc-/0/1736756136020?e=1777507200&v=beta&t=wKaBPiiIKxq1ehFO2FIP9LapcxcAdeWtiShNe3inN3U) | ![Lea](https://github.com/user-attachments/assets/dd4f84b4-9fdb-4816-81e7-8ddd1d8584f9) | ![WIP](https://via.placeholder.com/80) | ![Mihajlo](https://github.com/user-attachments/assets/82083bf3-476d-488f-99f0-789435c8c359) |
| **Skills** | Infrastructure, Applied AI, Full-stack | Full-stack, AI | AI Research, Product Design, Operations | ML, Analytics, User Research, PM | ML research |
| **Personal Traits** | Open to working on all frontiers | Always learning, love to work with other! | Collaborative, open-minded, and passionate | Empathetic, energetic, proactive | Passionate, collaborative|
| **Desired Growth** | unsure... | Hope to learn how to build a product from 0 to 1 | Developing end-to-end | unsure | end-to-end project |
| **Weaknesses** | Product Development/Lifecycle | Research | Infra/ systems | Sleep deprived | Software |

---

## 💬 Team Communication

| Channel | Link |
|---------|------|
| 💬 Slack | [Team Channel](https://stanford.enterprise.slack.com/archives/C0AR1MRA5LP) |
| 🐙 GitHub | [Repository](https://github.com/StanfordCS194/spr26-Team-21) |

---
*Last updated: June 2026*