<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/hero-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/hero-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img alt="Shreyansh Goyal, machine learning engineer in Singapore. Default model AUC 0.65 to 0.75, early-warning AUC 0.87, scoring latency 60 s to 28 s, GST default Gini 16 to 36." src="assets/hero-light.svg" width="100%">
</picture>

I build credit-risk models and run them in production. I spent three years doing that at UGRO Capital and MyShubhLife in India, and I am now an MSc Data Science student at NTU Singapore, graduating Dec 2027.

**Looking for a Summer 2027 data science or ML internship in Singapore.** I can work full-time from May to Aug 2027, and 16 h/week in term, under MOM's Student's Pass exemption.

[Email](mailto:shreyanshgoyal1203@gmail.com) · [LinkedIn](https://www.linkedin.com/in/shreyansh-goyal-iitb/) · [Video demos](https://www.youtube.com/channel/UC8FL_0D_8R-9dIOSmV_KKpA)

## Selected work

**[Credit Scoring Service and Incident Agent](https://github.com/ShreyanshGoyal/credit-scoring-service)** · [Live demo](https://credit-scoring-service-1042616833497.asia-southeast1.run.app/) (takes 10 to 15 s to wake)<br>
A credit-scoring API with the checks I would want in production: input validation, drift monitoring, golden-row regression tests, and a container smoke test in CI. The drift monitor flags 0 of 8 features on normal traffic and 8 of 8 on a simulated population shift. The scoring model is trained on synthetic data (AUC 0.82).

The incident agent investigates alerts on a second credit model. Hand-written rules run first, and a Claude agent with read-only tools takes only the alerts they cannot explain. A person must approve any action. On 60 simulated incidents, rules plus agent found the exact cause in 52, against 43 for the rules alone (p = 0.004). Of the 9 extra cases, 8 were fault types the rules do not cover. Neither got any of the 6 cases where the right answer was "not enough evidence", and a smaller model, Claude Haiku 5.5, lost to the rules on an earlier set (65 against 76 of 82). The demo replays saved agent runs and does not call a model.<br>
<sub>FastAPI · LightGBM · Claude · SQL · Docker · Cloud Run</sub>

**[Shopping Assist](https://github.com/ShreyanshGoyal/shopping_assist)** · [Video (4:15)](https://www.youtube.com/watch?v=zikCLpdfRzk)<br>
A product-search agent for TechJam 2026 that scored 0.975 on the official benchmark, against 0.107 for the baseline. I suspected the benchmark mostly rewarded text matching, so I built a second one with an LLM-simulated customer who paraphrases. The same agent fell to 0.35. Adding LLM slot extraction, dense retrieval, and reranking raised it to 0.79.<br>
<sub>Python · ONNX · Gemini API · solo project</sub>

**[Paper-to-Playground](https://github.com/ShreyanshGoyal/paper-playground)** · [Video (2:34)](https://www.youtube.com/watch?v=y5-Zx2fSneM)<br>
An LLM agent that turns an arXiv paper into an interactive simulation. It extracts testable claims, writes the code, runs it in a sandbox with no network access, checks each claim numerically, and repairs failures in up to two rounds. All 16 claims passed in saved runs on four papers, at $0.36 to $0.51 each. It declines papers it cannot simulate, such as GPT-3.<br>
<sub>FastAPI · JavaScript · Gemini API · Docker · solo project</sub>

**[Quorum](https://github.com/Sakshamgupta90/quorum)** · [Video (2:54)](https://www.youtube.com/watch?v=npVoCScla3A)<br>
Federated learning for severe infection risk across four hospital networks, built with Saksham Gupta for the IBM Z Datathon 2026. I did the machine learning. On real de-identified ICU data the shared model reaches 0.727 AUC, level with pooling all the data (0.725), once the inputs that help define the label are removed. With them it reaches 0.876. A screening step also caught a simulated tampered update.<br>
<sub>PyTorch · scikit-learn · IBM LinuxONE</sub>

**[spendcap](https://github.com/ShreyanshGoyal/spendcap)** · [PyPI](https://pypi.org/project/spendcap/)<br>
A small Python library that tracks LLM API spend inside your process and blocks the next call once a budget is used up. In the demo it stops a simulated 200-turn, $30.69 agent loop at turn 55 under a $1.00 cap.<br>
<sub>Python · zero dependencies · 38 tests</sub>

## Upstream open-source work

Ten merged fixes, each with tests, including:

- **[Nixtla/neuralforecast #1579](https://github.com/Nixtla/neuralforecast/pull/1579)**: initialise static scalers on distributed prediction workers
- **[pykeen/pykeen #1604](https://github.com/pykeen/pykeen/pull/1604)**: fix filtered evaluation for inductive models
- **[fastmachinelearning/hls4ml #1521](https://github.com/fastmachinelearning/hls4ml/pull/1521)**: reject unsupported Conv1D dilation instead of converting it wrongly
- **[skrub-data/skrub #2216](https://github.com/skrub-data/skrub/pull/2216)**: let `DropSimilar` work on Polars data without PyArrow
- **[asreview/asreview #2576](https://github.com/asreview/asreview/pull/2576)**: return one consistent type from the test project fixture
- **[google/grain #1361](https://github.com/google/grain/pull/1361)**: handle an unparsed profiling flag (merged by Google as [#1362](https://github.com/google/grain/pull/1362))

The other four are in [sbi](https://github.com/sbi-dev/sbi/pull/1983), [GPJax](https://github.com/QuantClimate/GPJax/pull/699), [FEDOT](https://github.com/aimclub/FEDOT/pull/1440), and [mozilla/ai-dev](https://github.com/mozilla/ai-dev/pull/6334).

## Experience

**Research Attachment, Earth-observation ML** · Singapore · *Dec 2026 to present*
- Research on Earth-observation foundation models

**Lead Machine Learning Engineer, MyShubhLife (GROx Technologies)** · Bengaluru · *Jan 2025 to Jun 2026, promoted Apr 2026*
- Shipped an **early-warning system** that predicts default 30 days ahead (**test AUC 0.87**). Its risk tiers prioritise collections and cut **roll-forward rates by 8%** over one quarter.
- Raised default-prediction **test AUC from 0.65 to 0.75** over a logistic baseline with a **graph neural network** linking borrowers through shared counterparties (37K borrowers, 150M+ transactions).
- Owned the **Gro Score credit-scoring API** on AWS, with checks that caught truncated or malformed bank-statement data before it was scored.
- Built **7-day cash-flow forecasters** on 180-day transaction histories (**12.5% MAPE**).

**Analyst, ML Processes, UGRO Capital** · Mumbai · *Jun 2023 to Dec 2024*
- Moved TensorFlow model serving from EC2 to **AWS Lambda**, cutting **infrastructure cost by 74%** and latency **from 60 s to 28 s**. The API scores applications for about US$30M in monthly disbursals.
- Rebuilt the **tax-filing (GST) default model**, lifting **test Gini from 16 to 36** (train 38).
- Built the **monitoring and regression-test suite** that every production deployment had to pass.

## Education

- **Nanyang Technological University, Singapore**: MSc in Data Science, *Aug 2026 to Dec 2027 (expected)*
- **Indian Institute of Technology (IIT) Bombay**: B.Tech in Mechanical Engineering, *2019 to 2023*

<details>
<summary><b>NTU coursework</b></summary>
<br>

**Deterministic TMD** (AI6103 Deep Learning, private repo) · [Video (4:59)](https://www.youtube.com/watch?v=K9OdzOhPQy8)<br>
A defense for BERT text classifiers against word-substitution attacks. It replaces the 30-sample random search in TMD (EMNLP 2022) with one learned projection step on an adversarially trained BERT. On 1,000 AG News sentences it keeps 73% to 81% accuracy under TextFooler over two seeds, against 50% for TMD, at 1.10x the inference time of plain BERT instead of 2.08x.

**Everyone Is Moving Towards Computer Science** (SD6105, with Gu Xinran) · [Video (5:46)](https://www.youtube.com/watch?v=9biiaNql1Do)<br>
A visual story from the metadata of 2.47M arXiv papers, built with D3.js. We traced an apparent drop in cross-listing to 157,433 listings that were only category aliases.

</details>

## Tools

- **Languages:** Python (NumPy, pandas, Polars), SQL, C++
- **Modelling:** PyTorch, TensorFlow/Keras, scikit-learn, XGBoost, LightGBM, CatBoost, GNNs, time-series forecasting, credit scorecards, ONNX
- **Production:** AWS (Lambda, EC2, S3, CloudWatch), GCP Cloud Run, Docker, FastAPI, PostgreSQL, GitHub Actions
