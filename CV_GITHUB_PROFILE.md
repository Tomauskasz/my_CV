# Profile — Tomas Bitvinskas (CV + GitHub)

Sources: Authoritative December 2026 bilingual PDF CVs, [TOMAS_KNOWLEDGE_BASE.md](TOMAS_KNOWLEDGE_BASE.md), public GitHub account `github.com/Tomauskasz`, and verified career audit records as of `2026-12-20`.

## Identity

- **Role:** AI Engineer — AI automation, LLM agents, and computer vision
- **Current:** Junior AI Automations Specialist, Copla (`May 2026–present`, full-time, hybrid, Vilnius)
- **Previous:** AI Engineer, NNCODE (`Apr–Sep 2025`, full-time, hybrid)
- **Location:** Vilnius, Lithuania
- **Contacts:** `tomas.bitvinskas@gmail.com` · [LinkedIn](https://www.linkedin.com/in/tomas-bitvinskas-ab4689253/) · [GitHub](https://github.com/Tomauskasz) · [Portfolio](https://tomauskasz.github.io/my_CV/)
- **Languages:** Lithuanian (native) · English (fluent)
- **GitHub account:** `Tomauskasz` (created `2024-09-04`). As of `2026-12-20`, the account holds `38` owned repositories (`29` public across `11` originals and `18` forks, plus `9` private across `8` originals and `1` fork) and `2` private collaborator repositories (`40` accessible total, `0` archived). GitHub public search returned `154` authored pull requests and `197` authored issues. Professional work at Copla uses a separate work GitHub account.

## Education

- **Bachelor's in Artificial Intelligence Systems** — VILNIUS TECH (`2022–2026`, Faculty of Electronics, Department of Information Technologies, Informatics Engineering field). The December 2026 PDF CVs list a GPA of `9.2/10`. The web CV and live LinkedIn profile list `9/10` alongside a self-reported `10/10` thesis score. Exact degree wording and grades await official diploma and transcript inspection. Thesis covered autonomous driving in `BeamNG.tech`, with a poster and extended abstract presented at `eStream 2026` (`23–24 April 2026`).
- **Master's in Artificial Intelligence Engineering** — VILNIUS TECH (`started September 2026`, ongoing). Current thesis planning (`Nov 2026–Jun 2027`) covers vehicle dynamics forecasting for uncertainty-based control takeover. Official enrollment records await inspection.

## About (CV Summary Alignment)

- Both authoritative December 2026 EN and LT two-page PDF CVs open with a two-sentence summary covering AI automation, agent systems, computer vision, and practical engineering delivery.
- Both PDF CVs carry five general links and keep `https://github.com/Tomauskasz` as the single GitHub link, leaving individual project repository links out of the CVs.
- The web CV still contains earlier workflow, speed, and scale claims. The December 2026 evidence review did not verify those claims.

## Skills (CV Inventory & Evidence Alignment)

The authoritative December 2026 PDF CVs maintain `34` skills with full EN and LT parity across four categories:

- **AI & Machine Learning (12):** AI assistants and workflow automation, document processing and search, applied computer vision, natural language processing (NLP), reinforcement learning, classification, clustering, model fine-tuning, PyTorch, TensorFlow, OpenCV, Ultralytics.
- **Programming (5):** Python, TypeScript, C++, JavaScript, HTML/CSS.
- **Backend, Web & Databases (6):** FastAPI, Node.js, React, Tailwind CSS, MongoDB, Oracle SQL.
- **Tools, Robotics & Platforms (11):** Docker, Git, GitHub Actions, ROS, Gazebo, n8n, Slack, Jira, Flue, Kubernetes, Argo CD.

**Evidence alignment:** `Python`, `TypeScript`, `JavaScript`, `HTML/CSS`, `FastAPI`, `React`, `MongoDB`, `Docker`, `Git`, `GitHub Actions`, `PyTorch`, `OpenCV`, `Ultralytics`, `n8n`, `Slack`, `Jira`, `Flue`, `Kubernetes`, `Argo CD`, `PostgreSQL`, `pgvector`, and `Go` are backed by Copla, NNCODE, or personal repository records. `C++`, `TensorFlow`, `ROS`, `Gazebo`, and `Oracle SQL` appear on the CV skills list and lack public GitHub repository artifacts.

## Experience

### Copla — Junior AI Automations Specialist (`May 2026–present`)

Copla builds compliance software for frameworks such as ISO 27001, DORA, NIS2, and SOC 2. The audit distinguishes shipped features, test rollouts, and design work as of `2026-12-20`.

- **Compliance automation:** Migrated maintained workflows from n8n to TypeScript services and supported rollout across test, staging, and production. Work covered structured imports, compliance document generation, risk and control workflows, and vendor document review.
- **Document extraction:** Built a service that reads information from documents, spreadsheets, and images. Version 1 shipped to production. Version 2 added more file formats and improved scanning in the test environment.
- **Vendor screening:** Built automated vendor due-diligence checks. The feature reached staging and was disabled in production at the audit cutoff.
- **Evidence assessment:** Built a system to find relevant evidence and assist compliance reviewers. Testing took place in the test environment. The evaluation did not establish reliable automatic approval.
- **Universal importer:** Designed a reusable approach for adapting imports to different documents. The audit verified design and setup work. Existing imports use defined processing steps and focused AI tasks.
- **Team automation:** Built internal tools for bug intake, ticket updates, usage reporting, and release alerts. Also configured assistants for error triage, code review, document support, and documentation upkeep. The evidence supports configuration of the four assistants.
- **Engineering delivery:** Built reusable workflows for AI-assisted development, independent reviews, and automated checks. Managed deployments with Kubernetes, Helm, and Argo CD.

### NNCODE — AI Engineer (`Apr–Sep 2025`)

Six-month full-time applied computer vision and robotics role delivering client pilots handed over for downstream integration:

- **Railway Crossing Safety:** Computer-vision monitoring of barrier state, warning lights, vehicles, and persons across interactive polygon zones with retroactive violation logging. Prototype records support the computer vision implementation. Runtime performance figures remain unverified.
- **Industrial 3D Printing Quality Monitoring:** Visual inspection for print defects (scratches, bead width, air holes) and depth-based obstacle detection along the nozzle path. Earlier throughput-multiplier claims lack verified benchmarks.
- **Warehouse Forklift Simulation:** Autonomous pallet detection, alignment, pickup, and tight-clearance placement in simulation.
- **Retail Safety & Engineering Drawing Analysis:** CCTV alerting pilot, full-document translation, and engineering-drawing extraction. Prototype records support image preprocessing and text recognition.
- **Training Workflow:** Data collection, annotation in Roboflow, GPU model training via Lightning AI (`Ultralytics`, `RT-DETR`), and qualitative testing on unseen video. Public repository [`chopup`](https://github.com/Tomauskasz/chopup) corroborates `OpenCV` preprocessing and Roboflow upload scripting.

## Research

**Autonomous Driving Agent** — Bachelor's Thesis, VILNIUS TECH (`2026`)

- **Public Thesis Codebase:** [`beamng_beat_me`](https://github.com/Tomauskasz/beamng_beat_me) (`2026-01-28` to `2026-07-22`, `177` commits) implements a `30 Hz` Frenet-frame `BeamNG.tech` pipeline (`28`-dimensional state with `5–280 m` curvature lookahead), ~150 min of human driving demonstrations, ~70 min of `HG-DAgger` intervention corrections, `MLP + MDN` policies with action chunking, and 3-stage `YAML` A/B sweeps.
- **Verified Results (`eStream 2026`, `23–24 April 2026`):** Primary defense slides and the `eStream 2026` poster verify that a 7-model `BC + HG-DAgger` ensemble achieved `98%` completion (`98/100` laps) with a `139.40 s` median lap time (`139.42 s` mean, `138.40–141.23 s` range, `0.53 s` SD, and `20/20` on the validation set), outperforming recurrent and plain-BC baselines. Tested RL variants did not surpass that ensemble under defense criteria, and the `~139 s` human personal-best comparison remains self-reported.
- **Post-Defense Continuation:** Continued development privately after the defense, improving simulation tooling and exploring reinforcement learning. Post-defense `residual-IQL` experiments have no published benchmark gains.

## Personal Projects (CV & Public Portfolio)

The December 2026 EN and LT PDF CVs retain six projects:

1. **Autonomous Driving in BeamNG.tech** — Bachelor's thesis and `eStream 2026` research (`beamng_beat_me` public repo plus private continuation).
2. **CareerCopilot — AI CV Assistant** — Multi-stage job-search assistant backed by the sanitized public release [`CareerCopilot-portfolio`](https://github.com/Tomauskasz/CareerCopilot-portfolio).
3. **Visual Search — Image Similarity Search** — Full-stack `CLIP` + `FAISS` image search ([`Find_similiar`](https://github.com/Tomauskasz/Find_similiar)).
4. **Student Face Check-in System** — Face-verification attendance prototype ([`student-face-check-in`](https://github.com/Tomauskasz/student-face-check-in)).
5. **Etsy Pricing Assistant — AI Automation System** — Pricing-review templates joining `Google Sheets`, `Telegram`, and `OpenAI` ([`etsy-pricing-assistant`](https://github.com/Tomauskasz/etsy-pricing-assistant)).
6. **Railroad Safety System — Computer Vision Monitoring** — Real-time level-crossing monitoring built as part of NNCODE pilot work.

Additional public repositories cover the MovieLens 1M recommender ([`lab4_rekomendacine_sistema`](https://github.com/Tomauskasz/lab4_rekomendacine_sistema)), full-stack CRUD directory ([`Simple-Full-Stack-User-Management-System`](https://github.com/Tomauskasz/Simple-Full-Stack-User-Management-System)), bilingual web CV ([`my_CV`](https://github.com/Tomauskasz/my_CV)), Windows agent notification bridge ([`claude-codex-windows-notify`](https://github.com/Tomauskasz/claude-codex-windows-notify)), animated WezTerm theme plugin ([`electric-control-room.wez`](https://github.com/Tomauskasz/electric-control-room.wez)), and dataset utilities ([`chopup`](https://github.com/Tomauskasz/chopup)). Individual repository links remain out of the PDF CVs.

## Per-repo technical inventory

### `Find_similiar` — Visual Similarity Search
- **Repository:** [`Tomauskasz/Find_similiar`](https://github.com/Tomauskasz/Find_similiar) (`26` commits, `2025-11-14` to `2025-11-24`).
- **Pipeline:** Uploaded image passes through `CLIP ViT-B/32` (`PyTorch + OpenCLIP`) to produce a normalized embedding searched with `FAISS` cosine similarity against a persisted catalog index.
- **Stack:** `FastAPI` backend (`feature_extractor.py`, `similarity_search.py`, `main.py`) and `React 18` frontend (`ImageUpload`, `SearchResults`).
- **Environment & Data Tooling:** `install_pytorch.py` checks `nvidia-smi` and installs compatible `CUDA` wheels (`12.4` down to `11.8`) with CPU fallback. `download_pass_catalog.py` pulls randomized `PASS` dataset images in parallel with retries and `--dry-run`.
- **Metric Note:** No throughput benchmark appears in the public README.

### `CareerCopilot-portfolio` — AI CV Assistant (Public Snapshot)
- **Repository:** [`Tomauskasz/CareerCopilot-portfolio`](https://github.com/Tomauskasz/CareerCopilot-portfolio) (sanitized public snapshot published `2026-12-20`, `240` blobs, single squashed commit). The public snapshot uses fictional sample documents.
- **Runtime Stack:** `Docling`, `sentence-transformers`, OpenAI Responses API, `Pydantic >= 2.10`, `pydantic-settings`, `Streamlit`, `ReportLab`, `python-docx`, `lingua-language-detector`, `httpx`, `tenacity`, `numpy`, and `pandas`.
- **Quality Tooling & CI:** `ruff`, `pyright`, `pytest` (with `live_eval` marker), `deepeval` automated LLM output grading, `radon`, `refurb`, `skylos`, `pydoclint`, and `prek`, backed by GitHub Actions CI and `14` fictional fixtures under `tests/fixtures/`.
- **Architecture:** Modular package layout separating `adapters/`, `orchestrators/`, `prompts/`, `schemas/`, `services/`, `storage/`, and `ui/`.

### `etsy-pricing-assistant` — AI Pricing Automation Templates (Public Snapshot)
- **Repository:** [`Tomauskasz/etsy-pricing-assistant`](https://github.com/Tomauskasz/etsy-pricing-assistant) (published `2026-12-20`, `5` sanitized files using placeholder tokens).
- **Contents:** Two inactive `n8n` JSON workflow templates (`23` and `43` nodes) and setup documentation connecting `Google Sheets`, `Telegram`, and `OpenAI` for daily pricing review, safety checks, and human approval logging. Live execution from this repository is unverified.

### `beamng_beat_me` — Autonomous Driving in BeamNG.tech
- **Repository:** [`Tomauskasz/beamng_beat_me`](https://github.com/Tomauskasz/beamng_beat_me) (`177` commits, `2026-01-28` to `2026-07-22`, `4` branches, PR `#1` merged).
- **Scope:** Public bachelor's thesis codebase covering track extraction, `30 Hz` simulation telemetry, human and `HG-DAgger` data pipelines, `PyTorch` `MLP + MDN` models, and structured evaluation sweeps. Superseded privately through `2026-11-17`.

### `my_CV` — Bilingual Portfolio Site
- **Repository:** [`Tomauskasz/my_CV`](https://github.com/Tomauskasz/my_CV) (`35` commits, `2025-03-25` to `2026-12-20`).
- **Stack:** Zero-build static frontend (`index.html`, `lang.js`, `motion.js`, `numbers.js`, `output.css`) built with raw `WebGL2` (`WebGL1` fallback) and hand-written `GLSL` shaders, `View Transitions API`, native `<dialog>`, bilingual `LT`/`EN` rendering, and Node tests (`test/numbers.test.mjs`).
- **History:** Includes `8` closed specification issues from the August 2026 rebuild and December 2026 career knowledge-base updates (`TOMAS_KNOWLEDGE_BASE.md`).

### `lab4_rekomendacine_sistema` — MovieLens 1M Recommender
- **Repository:** [`Tomauskasz/lab4_rekomendacine_sistema`](https://github.com/Tomauskasz/lab4_rekomendacine_sistema) (`7` commits, `2025-12-11` to `2025-12-14`).
- **Stack:** `Python`, `pandas`, `numpy`, `scikit-learn`, `scipy.sparse`, `Streamlit`, `matplotlib`, and `seaborn`. `PyTorch` is absent from the repository.
- **Benchmark (MovieLens 1M, `min_user=20`, `min_item=20`, `90/10` split, `k=10`):** Compares `Item-KNN` collaborative filtering (`Coverage@10` `0.9862`, `P@10` `0.0268`, `MAE` `0.6996`) and `TF-IDF` content filtering (`Coverage@10` `0.6461`, `P@10` `0.0495`, `nDCG@10` `0.0735`) against a popularity baseline (`P@10` `0.0893`, `nDCG@10` `0.1202`, `Coverage@10` `0.0265`) across `9` metrics.

### `student-face-check-in` — Student Face Check-in System
- **Repository:** [`Tomauskasz/student-face-check-in`](https://github.com/Tomauskasz/student-face-check-in) (`18` commits, `2025-05-08` to `2025-05-09`).
- **Stack:** `FastAPI`, `DeepFace` (`VGG-Face`), `MongoDB`, `Docker Compose`, and `React`/`TypeScript`/`Vite`/`Tailwind CSS`.

### `Simple-Full-Stack-User-Management-System` — User Management System
- **Repository:** [`Tomauskasz/Simple-Full-Stack-User-Management-System`](https://github.com/Tomauskasz/Simple-Full-Stack-User-Management-System) (`2` commits, `2025-05-02`).
- **Stack:** Async `FastAPI` + `Motor`/`MongoDB` backend and `React`/`TypeScript`/`MUI` frontend CRUD directory.

### `claude-codex-windows-notify` — Cross-Agent Windows Notification Bridge
- **Repository:** [`Tomauskasz/claude-codex-windows-notify`](https://github.com/Tomauskasz/claude-codex-windows-notify) (`25` commits, `2026-07-27` to `2026-08-06`, `5` releases `v0.1.0`–`v0.3.2`, MIT license).
- **Capabilities:** PowerShell notification bridge supporting `Codex`, `Claude Code`, and `OpenCode` hooks with `WezTerm` exact-pane focus, host-window fallback, and automated hook/payload tests (`tests/run-tests.ps1`).

### `electric-control-room.wez` — Animated WezTerm Terminal Theme
- **Repository:** [`Tomauskasz/electric-control-room.wez`](https://github.com/Tomauskasz/electric-control-room.wez) (`5` commits, `2026-07-09` to `2026-07-16`, release `v0.1.0`, MIT license, `1` star, listed on `awesome-wezterm`).
- **Capabilities:** Installable `Lua` theme plugin for `WezTerm` featuring a layered animated PNG background and local idle detection (`pause_when_idle`).

### `chopup` — Computer Vision Dataset Utilities
- **Repository:** [`Tomauskasz/chopup`](https://github.com/Tomauskasz/chopup) (`1` commit, `2025-09-08`).
- **Contents:** Four Python scripts (`apply_clahe.py`, `extract_frames.py`, `extract_quadrants.py`, `upload_to_roboflow.py`) using `OpenCV`, `Roboflow`, and `Tkinter`.

### Representative Private & Team Work

- **Autonomous driving research:** Continued simulation development and explored reinforcement learning after the thesis.
- **Workflow automation:** Built tools for drafting professional content, processing voice input, and organizing job searches.
- **Computer vision prototypes:** Built railway safety monitoring and engineering drawing analysis tools.
- **Collaborative web development:** Contributed to a service marketplace application.
- **Developer tools:** Built reusable automation for coordinating AI coding assistants and reviewing their work.

## GitHub Account Inventory & Open-Source Contributions

### Account Totals (`Tomauskasz`, Verified `2026-12-20`)

| Scope | Total | Public | Private | Original | Forks | Archived |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Owned (`Tomauskasz/*`)** | **38** | **29** | **9** | **19** (11 pub, 8 priv) | **19** (18 pub, 1 priv) | **0** |
| Collaborator (non-owned) | 2 | 0 | 2 | 2 | 0 | 0 |
| **Total Accessible** | **40** | **29** | **11** | **21** | **19** | **0** |

### Public Original Repositories (`11`)

| Repository | Active Dates | Language & Stack |
| --- | --- | --- |
| [`CareerCopilot-portfolio`](https://github.com/Tomauskasz/CareerCopilot-portfolio) | `2026-12-20` | Python (`Docling`, `OpenAI`, `Streamlit`, `deepeval`, `prek`) |
| [`etsy-pricing-assistant`](https://github.com/Tomauskasz/etsy-pricing-assistant) | `2026-12-20` | `n8n` JSON templates + Markdown docs |
| [`beamng_beat_me`](https://github.com/Tomauskasz/beamng_beat_me) | `2026-01-28` → `2026-07-22` | Python (`PyTorch`, `MDN`, `BeamNG.tech`) |
| [`my_CV`](https://github.com/Tomauskasz/my_CV) | `2025-03-25` → `2026-12-20` | Vanilla JS/CSS, `WebGL2`/`GLSL`, GitHub Pages |
| [`claude-codex-windows-notify`](https://github.com/Tomauskasz/claude-codex-windows-notify) | `2026-07-27` → `2026-08-06` | PowerShell (`v0.1.0`–`v0.3.2`, MIT) |
| [`electric-control-room.wez`](https://github.com/Tomauskasz/electric-control-room.wez) | `2026-07-09` → `2026-07-16` | Lua (`v0.1.0`, MIT) |
| [`Find_similiar`](https://github.com/Tomauskasz/Find_similiar) | `2025-11-14` → `2025-11-24` | Python (`FastAPI`, `CLIP`, `FAISS`) + `React 18` |
| [`lab4_rekomendacine_sistema`](https://github.com/Tomauskasz/lab4_rekomendacine_sistema) | `2025-12-11` → `2025-12-14` | Python (`pandas`, `scikit-learn`, `scipy.sparse`, `Streamlit`) |
| [`student-face-check-in`](https://github.com/Tomauskasz/student-face-check-in) | `2025-05-08` → `2025-05-09` | TypeScript/`React` + `FastAPI`/`DeepFace`/`MongoDB` |
| [`Simple-Full-Stack-User-Management-System`](https://github.com/Tomauskasz/Simple-Full-Stack-User-Management-System) | `2025-05-02` | TypeScript/`React` + `FastAPI`/`Motor`/`MongoDB` |
| [`chopup`](https://github.com/Tomauskasz/chopup) | `2025-09-08` | Python (`OpenCV`, `Roboflow`, `Tkinter`) |

### Upstream Open-Source Contributions (`18` Public Forks + Upstream PRs)

Authenticated branch comparisons and upstream searches verified contributions to the original projects, including merged code changes.

- **Merged Upstream Fixes & Shipped Co-Authored Work:**
  - [`wezterm/wezterm#7955`](https://github.com/wezterm/wezterm/pull/7955) (`Rust` — merged `2026-11-12`, Windows duplicate blob storage fix). [`wezterm/wezterm#7971`](https://github.com/wezterm/wezterm/pull/7971) (directional pane swapping) was unmerged at the audit cutoff.
  - [`NVIDIA/SkillEvaluator`](https://github.com/NVIDIA/SkillEvaluator) (`Python` — `3` merged PRs: [`#111`](https://github.com/NVIDIA/SkillEvaluator/pull/111), [`#112`](https://github.com/NVIDIA/SkillEvaluator/pull/112), [`#135`](https://github.com/NVIDIA/SkillEvaluator/pull/135), plus `7` issues).
  - [`NVIDIA/SkillSpector#451`](https://github.com/NVIDIA/SkillSpector/pull/451) (`Python` — merged `2026-09-15`, slash-separated prose false-reference fix).
  - [`monid-ai/cli`](https://github.com/monid-ai/cli) (`TypeScript` — `2` merged PRs: [`#5`](https://github.com/monid-ai/cli/pull/5) and [`#4`](https://github.com/monid-ai/cli/pull/4)).
  - [`SSBrouhard/sqlite-axi#17`](https://github.com/SSBrouhard/sqlite-axi/pull/17) (`TypeScript` — merged `2026-08-03`, database open failure fix).
  - [`epicsagas/epic-harness`](https://github.com/epicsagas/epic-harness) (`Rust`/`Axum`/`SQLx`/`Tauri` — upstream releases `v0.9.0` and `v0.9.1` on `2026-11-17` credit `@Tomauskasz` and include co-authored changes for Windows worktree/lock persistence, path masking, and CI skill validation. Fork branch `green` holds `228` commits ahead of upstream).
  - **Curated Directories (Merged):** [`PenguinMiaou/awesome-claude-code-plugins#6`](https://github.com/PenguinMiaou/awesome-claude-code-plugins/pull/6) and [`michaelbrusegard/awesome-wezterm#50`](https://github.com/michaelbrusegard/awesome-wezterm/pull/50).
- **Open & Closed Upstream PRs Across Forks:**
  - **Open:** [`thatdudealso/docker-axi#1`](https://github.com/thatdudealso/docker-axi/pull/1), [`harbor-framework/harbor#2951`](https://github.com/harbor-framework/harbor/pull/2951), [`stablyai/orca#35902`](https://github.com/stablyai/orca/pull/35902), `codex-supermemory#51`, and `awesome-codex-cli#166`.
  - **Closed Unmerged Prototypes:** `antigravity-auth` (`#22`, `#24`), `9router` (`#3011–#3013`), `treehouse#148`, `firstmate#310` (personal account, separate from Copla proposal `#5163`), `no-mistakes#408`, `opencode#40704`, and `claude-supermemory#117`.
  - **Default-Branch State:** Default branches on several forks (`SkillSpector`, `claude-supermemory`, `codex-supermemory`, `harbor`, `opencode`, `orca`, `treehouse`, `no-mistakes`) match upstream code, with original contributions located on feature branches and upstream PRs.

## CV Alignment & Coverage Limits

- **CV & Profile Alignment:** Authoritative December 2026 EN and LT two-page PDF CVs match workspace copies byte-for-byte, maintain `6/6` project parity and `34/34` skill parity, and link only the main GitHub profile (`https://github.com/Tomauskasz`). Public snapshots [`CareerCopilot-portfolio`](https://github.com/Tomauskasz/CareerCopilot-portfolio) and [`etsy-pricing-assistant`](https://github.com/Tomauskasz/etsy-pricing-assistant) back two CV project entries that lacked public repositories in September 2026.
- **Privacy & Redaction Boundaries:** The public audit summarizes private work by capability and omits identifying details and internal records.
- **Repository Audit Depth:** High-volume private repositories and massive upstream forks (`orca`, `opencode`, `wezterm`) were audited via repository structure, metadata, recent commits, and paginated PR/issue searches (`incomplete_results: false`). Line-by-line historical diffs and timed-out branch listings on large forks remain uninspected. The deleted `SkillEvaluator` public fork prevents checking unmerged fork-only branches, with its `3` merged upstream PRs verified directly.
- **Runtime & Academic Verification Limits:** GitOps configurations, release tags, and PR-time test-corpus benchmarks reflect declared state and controlled runs. Live production telemetry, continuous SLAs, customer adoption, and organization-wide time or cost savings remain unverified. Official university diploma, transcript, and HR employment records were not inspected.
