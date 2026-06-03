# 👾 Unstructured Data Wiki

> *Welcome to the official wiki for **Unstructured Data**, building **Aperture**.*

---

## 🎵 Team Theme Music

[![Theme Song](https://img.shields.io/badge/%20Theme%20Song%20(I%20Ain't%20Worried%20by%20OneRepublic)-Listen%20on%20Spotify-1DB954?logo=spotify&logoColor=white)](https://open.spotify.com/track/4h9wh7iOZ0GGn8QVp4RAOB)

---

## 📖 Project Synopsis

**Aperture** is a synthetic data validation and generation platform for enterprise AI teams in healthcare, finance, and consulting. Users describe the dataset they need in natural language, ground it in their own real data, and get a synthetic dataset *plus* a validation report that explains whether the data is realistic, useful, and safe to use.

After customer discovery, we narrowed the wedge: most existing synthetic-data tools focus only on *generating* rows. The real bottleneck users described is trust — *"how do I know whether this data helped or hurt my model?"* — so Aperture leads with a **generation + validation + trust layer**, positioned as augmentation rather than replacement.

**Initial use cases:** fine-tuning datasets, evaluation/stress-test sets, edge-case augmentation, and prototype-to-first-real-data workflows.

---

## 🛠️ Current Build

Built so far, end-to-end:

**Generation**
- Natural-language prompt → schema inference → preview → full dataset (CSV / JSONL / Parquet)
- File-grounded synthesis via SDV `GaussianCopulaSynthesizer`; statistical sampler fallback when no grounding data
- MongoDB connector with an LLM tool-use sourcing agent (streamed via SSE)
- **Edge-case enforcement**: NL conditions like *"hba1c > 12 with 3+ comorbidities"* parsed into structured rules and guaranteed to hit user-requested coverage in the output

**Validation Pillar**
- Realism / diversity / safety scoring with column-level fidelity
- Tail-preservation checks at p90/p95/p99
- PII regex scan (email, phone, SSN)
- Duplicate-row + low-diversity column detection
- Domain rule packs (insurance, clinical) — detect violations, repair, re-check
- LLM semantic auditor (heuristic stub, with a swap hook for Claude Haiku)

**Downstream Utility**
- TRTR / TSTR / TR+STR evaluation against a real held-out test set with AUC, F1, recall, and augmentation lift

**Experiment Diagnostics**
- Confusion matrices for all three training regimes
- Per-feature ablation (permutation importance) on the augmented model
- Row-level misclassification overlap (where synthetic helps vs hurts)
- Observation-style findings and templated next-iteration recommendations

**Stakeholder Trust Report**
- Printable HTML report at `/api/report/{session_id}` — verdict, "suitable for / not suitable for," risks, recommended next steps, and full provenance
- Cmd+P → PDF for sharing with non-technical stakeholders
- JSON manifest at `/api/manifest/{session_id}` for programmatic provenance

---

## ⚙️ Tech Stack

| Layer | Tech |
|---|---|
| Frontend | React 18 · TypeScript · Vite |
| Backend | FastAPI · Python 3.11–3.13 · Poetry |
| Synthesis | SDV `GaussianCopulaSynthesizer` · NumPy statistical sampler |
| ML utility | XGBoost · scikit-learn |
| NL planning | Anthropic Claude (Sonnet 4.6) with deterministic keyword fallback |
| Data sources | File upload (CSV / XLSX / Parquet) · MongoDB |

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

Upcoming:

- [Promo Video](./Promo-Video) – June 9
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

## 📚 Wiki Pages

- [Home](./Home)
   - [Marc's Hello World](./Marc's-Hello-World)
   - [Shani's Hello World](./Shani's-Hello-World)
   - [Lea's Hello World](./Lea's-Hello-World)
   - [Mihajlo's Hello World](./Mihajlo's-Hello-World)
   - [Joel's Hello World](./Joel's-Hello-World)

---

*Last updated: May 2026*