<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img alt="Shreyansh Goyal, Machine Learning Engineer, and measured outcomes ledger across production credit risk systems" src="assets/hero-light.svg" width="100%">
</picture>

[Email](mailto:shreyanshgoyal1203@gmail.com) · [LinkedIn](https://www.linkedin.com/in/shreyansh-goyal-iitb/) · [YouTube Demos](https://www.youtube.com/channel/UC8FL_0D_8R-9dIOSmV_KKpA) · Singapore (full-time May to Aug 2027 and 16 h/week during term under MOM Student's Pass exemption)

## Selected work

| Project | Stack | Measured result | Links |
|---|---|---|---|
| **Credit Scoring Service** | FastAPI, LightGBM, Pydantic, Docker, GCP Cloud Run | `0.8189` test AUC (`0.6378` Gini); 100-request tumbling-window PSI drift monitor (`0/8` normal vs `8/8` shifted flagged); 20-row golden regression gate (`1e-5` tolerance) and CI smoke tests live on Cloud Run Singapore. | [Repo](https://github.com/ShreyanshGoyal/credit-scoring-service) · [Live Demo](https://credit-scoring-service-1042616833497.asia-southeast1.run.app/) |
| **Shopping Assist** | Python, ONNX `bge-small-en-v1.5`, listwise reranking | Solo 4,216 LOC conversational search agent over 50k products reaching `0.9746` TechnicalScore (`1.000` HitRate@10, `0.9883` MRR, `0` LLM tokens) on 200-session eval (vs `0.1067` baseline); adversarial simulator (`n=120`) exposed lexical collapse (`0.3479`) and lifted robust score to `0.7903` across 9 falsifications. | [Repo](https://github.com/ShreyanshGoyal/shopping_assist) · [Video Demo (4:15)](https://www.youtube.com/watch?v=zikCLpdfRzk) |
| **Paper-to-Playground** | FastAPI, JavaScript, Canvas 2D, Gemini API, Docker | Solo ~5k LOC verify-and-repair agent converting arXiv papers into zero-network CSP-sandboxed (`default-src 'none'`) simulations with deterministic `mulberry32` checks and up to 2 self-repair rounds (`4/4` quantitative claims across Adam, CLR, Nucleus Sampling, Attention; `$0.36-$0.51`/run), simulatability gate, HMAC-SHA256 cache signing, and spend caps. | [Repo](https://github.com/ShreyanshGoyal/paper-playground) · [Video Demo (2:34)](https://www.youtube.com/watch?v=y5-Zx2fSneM) |
| **Quorum** *(ML & Federated Learning Lead)* | PyTorch, IsolationForest, IBM LinuxONE (s390x), Granite 4.0 | Federated ICU outbreak modeling across 4 hospital networks (2,205 PhysioNet eICU stays, `0.876` ROC-AUC; `0.727` vs `0.725` centralized upper bound in leak-free 13-feature ablation); IsolationForest + cosine-drift Integrity Gate quarantined sign-flipped updates (preventing `0.873 -> 0.822` AUC drop). | [Repo](https://github.com/Sakshamgupta90/quorum) · [Video Demo (2:54)](https://www.youtube.com/watch?v=npVoCScla3A) |
| **spendcap** | Python, zero dependencies, GitHub Actions OIDC | In-process USD budget enforcement and closed-form quadratic loop-cost estimator for Anthropic and OpenAI agent loops (sync and async, cache-aware); halts runaway loops before breach (stopping a 200-turn `$30.69` loop at turn 55 under a `$1.00` cap), shipped with `38` tests across Python 3.9, 3.12, and 3.13. | [Repo](https://github.com/ShreyanshGoyal/spendcap) · [PyPI](https://pypi.org/project/spendcap/) |

### Graduate research and course highlights

| Project | Stack | Result | Links |
|---|---|---|---|
| **Deterministic TMD** *(NTU AI6103 Deep Learning)* | BERT, InfoGAN, adversarial training, AG News | Replaced EMNLP '22 TMD's 30-sample InfoGAN random search with a single-step learned projection encoder over adversarially trained BERT (`n=1,000`), lifting robust accuracy to `81.4%` PWWS (`+11.4` pts), `80.7%` TextFooler (`+30.7` pts), `79.1%` BERT-Attack (`+23.9` pts), and `80.8%` unseen DeepWordBug (`p < 0.0001`) at `1.10x` vs `2.08x` plain-BERT latency. | Private repo · [Video Demo (4:59)](https://www.youtube.com/watch?v=K9OdzOhPQy8) |
| **Emoji-Attack Defense for LLM Safety Guards** | CANINE-s, Llama Guard | Learned character-level text normaliser that cleans adversarial emoji, zero-width, spacing, and look-alike character obfuscations before a safety classifier, restoring Llama Guard's harmful-content detection to near its no-attack rate without retraining the guard. | Private repo |
| **Everyone Is Moving Towards Computer Science** *(NTU SD6105, with Gu Xinran)* | D3.js, arXiv metadata, Semantic Scholar | Visual analysis of `2.47M` arXiv papers (2008 to 2025) and their citations; uncovered `157,433` alias-only cross-listings disproving a naive cross-listing drop, and measured a `30.9x` first-minute submission spike after arXiv's daily cutoff. | [Video Story (5:46)](https://www.youtube.com/watch?v=9biiaNql1Do) |

## Experience

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/trail-dark.svg">
  <img alt="Experience and education record from 2019 to present across IIT Bombay, UGRO Capital, MyShubhLife, NTU Singapore, and a research attachment" src="assets/trail-light.svg" width="100%">
</picture>

**Research Attachment** · Earth-observation ML · *Dec 2026 - Present* · Singapore
- Research on Earth-observation foundation models

**MyShubhLife (GROx Technologies)** · Lead Machine Learning Engineer · *Jan 2025 - Jun 2026* · Bengaluru
- Shipped a 30-day **early-warning system** (two-segment ensemble across clean and failed-auto-debit borrowers on recency features) at **0.87 test AUC**; collections prioritisation cut **roll-forward rates 8%** over one quarter.
- Raised default-prediction **test AUC 0.65 -> 0.75** over a logistic baseline using a **counterparty graph neural network** trained on **37K borrowers / 100K bank statements / 150M+ transactions** within production latency budgets.
- Owned the **Gro Score credit-scoring API** on AWS with automated validation suites, feature ablations, and schema/completeness gates on third-party bank-statement payloads that caught truncated or malformed JSON before scoring and triggered upstream re-pulls.
- Built **7-day cash-flow forecasters** over **180-day** transaction histories (**12.5% MAPE**, stable backtests across cohorts) and productionised the feature and evaluation suite used across credit-limit experiments and quarterly underwriting policy reviews.

**UGRO Capital** · Analyst, ML Processes · *Jun 2023 - Dec 2024* · Mumbai
- Containerised TensorFlow scoring models and migrated serving from an 8-core EC2 instance to **AWS Lambda**, cutting **infra cost 74%** and end-to-end latency **60 s -> 28 s** while removing the peak-hour capacity ceiling across all UGRO lending products (**~US$30M / INR 250 Cr** in monthly disbursals).
- Rebuilt the **tax-filing (GST) default model** (logistic regression, random forest, and spline-smoothed ANN over proprietary filing-pattern features), lifting **test Gini 16 -> 36** (train 38) on 30+ DPD at 12 months; features reused across multiple lending products.
- Built the pre-release **monitoring and regression-test suite** (schema checks, feature sanity tests, latency SLO gates, drift alerts, automated reports) gating production deploys.

## Upstream open-source work

| Repository | PR | Fix |
|---|---|---|
| `Nixtla/neuralforecast` | [#1579](https://github.com/Nixtla/neuralforecast/pull/1579) | Initialized static scalers in distributed prediction and simulation workers. |
| `fastmachinelearning/hls4ml` | [#1521](https://github.com/fastmachinelearning/hls4ml/pull/1521) | Rejected unsupported `Conv1D` dilation rates during Keras-to-HLS conversion. |
| `pykeen/pykeen` | [#1604](https://github.com/pykeen/pykeen/pull/1604) | Fixed filtered evaluation entity-ID `IndexError` for inductive models. |
| `skrub-data/skrub` | [#2216](https://github.com/skrub-data/skrub/pull/2216) | Enabled `DropSimilar` on Polars DataFrames without requiring PyArrow. |
| `asreview/asreview` | [#2576](https://github.com/asreview/asreview/pull/2576) | Unified webapp pytest `project` fixture return types across auth modes. |
| `google/grain` | [#1362](https://github.com/google/grain/pull/1362) | Handled unparsed Abseil worker profiling flag with safe default fallback (merged via Copybara from `#1361`). |

Four additional merged bugfix PRs (all with regression tests) across `sbi-dev/sbi`, `QuantClimate/GPJax`, `aimclub/FEDOT`, and `mozilla/ai-dev`.

## Education

- **Nanyang Technological University (NTU), Singapore** · MSc in Data Science, College of Computing and Data Science (*Aug 2026 - Dec 2027, Expected*)
- **Indian Institute of Technology (IIT) Bombay** · B.Tech, Mechanical Engineering (*2019 - 2023*)

## Systems and tools

- **Languages:** Python (NumPy, pandas, Polars), SQL, C++
- **Modeling:** PyTorch, TensorFlow/Keras, scikit-learn, XGBoost, LightGBM, CatBoost, GNNs, Transformers, time-series forecasting, credit scorecards, ONNX
- **Production & MLOps:** AWS (Lambda, EC2, S3, CloudWatch), GCP Cloud Run, Docker, FastAPI, PostgreSQL, GitHub Actions CI, PSI drift and golden-row regression monitoring

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
  <img alt="Shreyansh Goyal, Singapore, shreyanshgoyal1203@gmail.com" src="assets/footer-light.svg" width="100%">
</picture>

[Email](mailto:shreyanshgoyal1203@gmail.com) · [LinkedIn](https://www.linkedin.com/in/shreyansh-goyal-iitb/) · [GitHub](https://github.com/ShreyanshGoyal)
