> *The complete documentation record for the Spring 2026 quarter — Team 21, Unstructured Data, building **Aperture**.*

This page indexes learnings, research artifacts, and deliverables from the quarter, plus the latest PRD and a summary of how we used GitHub for engineering tracking.

---

## 📚 Wiki Organization

The wiki is structured around four content layers — project context, course deliverables, and engineering record.

### Project context

| Page | What it covers |
|---|---|
| [Home](./Home) | Project synopsis, current build (five evaluation pillars), tech stack, team roster, all entry points |
| [Customer Discovery Summary](./Customer-Discovery-Summary) | Customer interview synthesis that drove the April 28 PRD pivot from "generation-first" to "validation + trust layer" |

### Course deliverables

| Deliverable | Date | Link |
|---|---|---|
| Initial PRD | April 13 | [Google Doc](https://docs.google.com/document/d/10ksZSEova8iM9ryQZkgpTpV2mQsBvos4LGMggQyXDc8/edit?usp=sharing) |
| Customer Discovery Summary | April 23 | [Wiki page](./Customer-Discovery-Summary) |
| Demo Day 1 | April 29 | [Slides](https://docs.google.com/presentation/d/1PPty0zEGYuQ16TiTrPmScSC50OQsv2fbHwofQ1u5s5g/edit?usp=sharing) |
| Measuring for Success (OKRs + KPIs) | May 5 | [Wiki page](./Measuring-for-Success) |
| User Test Plan | May 13 | [Wiki page](./User-Test-Plan) |
| Demo Day 2 deck | May 13 | [PDF](https://raw.githubusercontent.com/StanfordCS194/spr26-Team-21/main/aperture_deck.pdf) |
| Demo Day 2 feedback synthesis | May 13 | [Google Doc](https://docs.google.com/document/d/1M8wlOnzrjla7Nfs76S1tDd1XXRAsX7r8pQn6ijn98XU/edit?usp=sharing) |
| Software Fair Program Blurb | June 5 | [Wiki page](./Software-Fair-Program-Blurb) |
| Promo Video | June 9 | [Wiki page](./Promo-Video) |
| Software Fair Updates | June 10 | [Wiki page](./Software-Fair) |
| Final Documentation *(this page)* | June 10 | [Wiki page](./Final-Documentation) |

### Engineering record

| Surface | What it covers |
|---|---|
| [GitHub repo](https://github.com/StanfordCS194/spr26-Team-21) | All code, README, deck PDF |
| [Closed pull requests](https://github.com/StanfordCS194/spr26-Team-21/pulls?q=is%3Apr+is%3Aclosed) | Every shipped feature reviewed and merged, in order |
| [Open pull requests](https://github.com/StanfordCS194/spr26-Team-21/pulls?q=is%3Apr+is%3Aopen) | Work-in-progress at any given moment |
| `agent_flow_simple.md` | LLM-agent flow diagrams (sourcing agent + tool-use loop) |
| `llm_components_writeup.md` | Writeup of LLM-guided components (sourcing agent, MongoDB, refactor) |
| `experimental/bench/` | Trust Benchmark harness — every pillar across multiple synthesizers + datasets |
| `experimental/tabddpm/` | TabDDPM application-gap integration + literature survey |

---

## 📄 Latest PRD

The current PRD is **v1.0**, dated **April 28, 2026** — updated after customer discovery interviews and ICP refinement.

🔗 **[Aperture PRD v1.0 — Google Doc](https://docs.google.com/document/d/10ksZSEova8iM9ryQZkgpTpV2mQsBvos4LGMggQyXDc8/edit?usp=sharing)**

### What changed between v0.1 and v1.0

The April 28 update reframed five things based on customer-discovery findings:

1. **Validation became a first-class product pillar.** Bad synthetic data is not neutral — it actively harms model performance. Aperture now leads with validation + trust, not generation.
2. **Augmentation, not replacement.** Users were skeptical of synthetic data as a full substitute. The product is now positioned as filling gaps, covering edge cases, and accelerating prototyping.
3. **Fine-tuning and evaluation lead the MVP.** Most compelling for post-training and stress-testing, not pre-training-scale generation.
4. **Diagnostics + experiment acceleration matter.** Users ask *"how do I know whether this data helped or hurt?"* — Aperture now isolates whether failures come from data quality, label noise, architecture, or evaluation mismatch.
5. **MVP narrowed to healthcare, finance, and consulting.** Insurance and computer vision as fast-follows.

### How v1.0 maps to the shipped product

| PRD requirement | Status |
|---|---|
| P0 #1 Prompt-to-Action Agent | ✅ |
| P0 #2 Synthetic Dataset Generation | ✅ |
| P0 #3 Validation Pillar (fidelity, diversity, safety) | ✅ — extended with five sub-pillars |
| P0 #4 Internal Data Connector | ✅ — file upload + MongoDB + S3 |
| P0 #5 Dataset Export | ✅ — CSV / JSONL / Parquet + Trust Report PDF + JSON manifest |
| P1 #6 Stakeholder Trust Report | ✅ |
| P1 #7 Edge-Case Discovery | ✅ — statistical detectors + Claude domain enrichment + chip-strip UI |
| P1 #8 Experiment Diagnostics | ✅ — confusion matrices, feature ablation, misclass overlap |
| P2 #9 Enterprise Connectors | Partial — Mongo + S3 shipped |
| P2 #10 Vertical Templates | Partial — `fraud_oracle.yaml` ships the Kaggle Oracle dataset |

Every P0 and every P1 line item is closed.

---

## 🛠️ GitHub Issue & PR Tracking

Engineering work was tracked through **pull requests as the primary unit of change**, with stacked-PR chains used for multi-phase features. This kept review focused and the merge order auditable.

### How tracking worked

- **One feature = one branch = one PR**, with descriptive titles like *"Add experiment diagnostics — confusion matrices + observations + recommendations"*.
- **Stacked PRs** for multi-phase work — for example, the four-phase Experiment Diagnostics arc and the four-phase Edge-Case Discovery arc, each landing on `main` in order via dependent branches.
- **PR descriptions** consistently included a Summary, What's Visible, Test Plan, and Stack Notes section.
- **Review assignments** rotated across team members so engineering judgment was distributed.
- **Squash-merge** was the default to keep `main`'s history readable.

### What the PR record shows

🔗 **[All closed PRs](https://github.com/StanfordCS194/spr26-Team-21/pulls?q=is%3Apr+is%3Aclosed)** · **[All open PRs](https://github.com/StanfordCS194/spr26-Team-21/pulls?q=is%3Apr+is%3Aopen)**

A non-exhaustive list of feature-arc PRs that landed on `main` this quarter:

| Arc | PRs | What landed |
|---|---|---|
| Backend refactor + sourcing agent | #13, #15 | Folder structure, Claude tool-use loop, Mongo integration |
| Tail preservation | #17 | p90/p95/p99 drift checks |
| Trust Report (base) | #21–#22 | Printable HTML report, manifest endpoint |
| Trust Report (utility / rule pack / audit sections) | #23 | Surfaced teammate-built signals |
| Diagnostics arc | #24, #25, #26, #27 | Backend + Trust Report + ablation + workspace panel |
| Edge-case discovery arc | #28, #29, #30, #31 | Statistical detectors + Claude enrichment + chip strip + Trust Report integration |
| Augmentation framing copy pass | (post-Demo-Day-2 fix) | First-impression surfaces aligned with PRD pivot |
| Privacy + Detection panels | (final week) | Workspace visibility for the two newest pillars |

Each PR's commit and review history is auditable via the linked PR pages.

---

## 📊 Summary Stats

| Metric | Value |
|---|---|
| Pillars shipped | Five (Fidelity · Utility · Privacy · Detection · Domain compliance) |
| Primary vertical | Auto insurance fraud detection |
| Data sources supported | File upload (CSV/XLSX/Parquet) · MongoDB · S3 |
| Synthesizers integrated | GaussianCopula · CTGAN · TVAE · TabDDPM |
| Frontend panels | ValidationReport · DiagnosticsPanel · PrivacyPanel · DetectionPanel · EdgeCaseSuggestions · Trust Report HTML |
| Course deliverables submitted | 10 (see table above) |