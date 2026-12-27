# Zipeng Wu

<p>
  <a href="mailto:zxw365@student.bham.ac.uk"><img alt="Email" src="https://img.shields.io/badge/email-zxw365%40student.bham.ac.uk-0A66C2?style=flat-square"></a>
  <a href="https://zipengwu.me/"><img alt="Website" src="https://img.shields.io/badge/Website-zipengwu.me-C98A00?style=flat-square"></a>
  <a href="https://scholar.google.com/citations?user=CROGdXYAAAAJ&hl=en"><img alt="Google Scholar" src="https://img.shields.io/badge/Google%20Scholar-Zipeng%20Wu-4285F4?style=flat-square&logo=googlescholar&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/zipeng-wu-a98944189/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Zipeng%20Wu-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://research.birmingham.ac.uk/en/persons/zipeng-wu"><img alt="University of Birmingham profile" src="https://img.shields.io/badge/UoB-research%20profile-A1211B?style=flat-square"></a>
</p>

I am a PhD researcher in Applied Mathematics at the University of Birmingham. My research focuses on temporal representation theory and methods, with applications to non-stationary time-series learning, foundation models, and world models.

I study how representations of temporal structure support comparison, retrieval, forecasting and classification. I built [ZipTime](https://zipengwu.me/ziptime/) and lead development of [TimeInfra](https://timeinfra.tech/), a site for comparing time series tools, datasets, models and benchmarks.

## Research focus

- **Decomposition:** temporal component recovery, mechanism-driven evaluation, and signal feature extraction.
- **Similarity and retrieval:** structural comparison and stationarity-aware retrieval for forecasting.
- **Prediction and regression:** output dependencies, online learning, hierarchical forecasting, and interpretable grouped regression.
- **Current directions:** time series foundation models, classification and clustering, including work on EEG and wearable signals.

## Research map

My research centres on **temporal representation**. Three columns group work on decomposition, similarity and retrieval, and prediction and regression. Current directions appear below, with TOMC Memory inside symbolic representation and compression.

[![Research map in three columns: Decomposition, Similarity and Retrieval, and Prediction and Regression, under the higher-level theme Temporal Representation. Current directions appear below. Accepted semantics-enhanced forecasting work belongs to Similarity and Retrieval. TOMC Memory is research software within Symbolic Representation and Compression, for context compression and task memory.](assets/temporal-representation-black-20261015-v5.png)](assets/temporal-representation-black-20261015-v5.png)

- **Decomposition:** the ICML 2026 component-recovery benchmark and the MIIR 2025 report on battery ultrasound signals. DeTime and TSDecompose-Benchmark are research software outputs.
- **Similarity and retrieval:** SARAF (KDD 2026) uses stationarity-aware historical retrieval for forecasting. EchoTime provides explainable structural comparison.
- **Prediction and regression:** dynamic regressor chains for taxi demand (IJCNN 2020), online kNN regressor chains (ICONIP 2023), and adaptive COVID-19 prediction (Heliyon 2023) address output dependencies and online learning. Hierarchical load forecasting (ICONIP 2022) and iTARGET (BIBM 2024) develop interpretable prediction. iTARGET estimates age from methylation profiles.

The diagram shows an earlier stage of this work. [My current research](https://zipengwu.me/research.html) includes general forecasting models and physiological signals.

**[TOMC Memory](https://github.com/ZipengWu365/TOMC)** belongs to the **Symbolic Representation & Compression** direction. It prepares compact context for AI assistants by computing task-oriented records and combining them with selected source text. Its software also saves and recalls explicit task notes for reuse across assistants. TOMC Memory is research software; the GitHub repository provides the source code, plugin downloads and installation guides.

PAA, SAX, and SAA-SAX are representative literature methods for the symbolic/compression direction. [Paper summaries and connections](https://zipengwu.me/research.html) explain how the individual works fit the programme.

[Related work](https://zipengwu.me/research.html) · [Editable PowerPoint](assets/temporal-representation-black-20261015-v5.pptx)

## Recent highlights

- **[UKRI/AIRR compute allocations](https://zipengwu.me/awards.html)** (2026). I wrote four successful proposals for a total of **40,000 GH200 GPU-hours** on Isambard-AI.
- **University of Birmingham College PhD Scholarship:** full scholarship support for Applied Mathematics PhD study from Jan 2024 to Jul 2027, covering tuition fees and stipend/living costs.
- **ICML 2026:** first-author main-conference paper, **Time-Series Decomposition as a Standalone Task: A Mechanism-Driven Diagnostic Benchmark**.
- **KDD 2026:** co-author on **Stationarity-Aware Retrieval-Augmented Time Series Forecasting**.

## Selected publications

- **AAAI 2027 (accepted)** · **TimeEcho: A Training-Free Retrieval Framework for Time Series Forecasting.** Co-author.
- **[WISP](https://huggingface.co/Zipeng365/WISP) (2026 preprint)** · Composable Representations for Wrist-Worn Activity Recognition. First author. [WristHARBench](https://huggingface.co/datasets/Zipeng365/WristHARBench)
- **ICML 2026 | CORE/ICORE A&#42;**: **Time-Series Decomposition as a Standalone Task: A Mechanism-Driven Diagnostic Benchmark.** First author.
- **KDD 2026 | CORE/ICORE A&#42;**: **Stationarity-Aware Retrieval-Augmented Time Series Forecasting.** Co-author.
- **MIIR 2025 | Technical report**: **Non-contact ultrasound testing of batteries.** Co-author. [Institutional record](https://research.birmingham.ac.uk/en/publications/non-contact-ultrasound-testing-of-batteries/).
- **BIBM 2024 | CORE/ICORE B**: **iTARGET: Interpretable Tailored Age Regression for Grouped Epigenetic Traits.** First author.
- **Heliyon 2023 | JCR Q1**: **A novel online multi-task learning for COVID-19 multi-output spatio-temporal prediction.** First author.
- **ICONIP 2023 | Oral presentation | CORE/ICORE B**: **Correlated Online k-Nearest Neighbors Regressor Chain for Online Multi-output Regression.** First author.
- **ICONIP 2022 | Oral presentation | CORE/ICORE B**: **An Interpretable Multi-target Regression Method for Hierarchical Load Forecasting.** First author.
- **IJCNN 2020 | Oral presentation | CORE/ICORE B**: **A Novel Dynamically Adjusted Regressor Chain for Taxi Demand Prediction.** First author.

## Selected research software

| Project | Research role | Output |
|---|---|---|
| [ZipTime (Zip-5M-v0.1)](https://github.com/ZipengWu365/ZipTime) | Compact 5.2M-parameter zero-shot probabilistic time series foundation model with 100% pure-synthetic pretraining (zero real training data). | Live benchmark verification across Chronos II, GIFT-Eval, fev-bench, CREF, TS-Arena, EPF, and Energy-Arena. [API](https://zipengwu.me/ziptime/access/) · [Results](https://zipengwu.me/ziptime/live/) |
| [TOMC Memory](https://github.com/ZipengWu365/TOMC) | Symbolic representation and context compression for conversational histories, with explicit task memory for AI assistants. | CPU context preparation via Python API and MCP; plugin downloads and installation guides in the official repository. |
| [TSDecompose-Benchmark](https://github.com/ZipengWu365/TSDecompose-Benchmark) | Standalone time-series decomposition evaluated as component recovery; ICML 2026 paper-core results and separately labelled extension tracks. | Benchmark source and paper tables; [dataset](https://huggingface.co/datasets/Zipeng365/TSDecompose-Benchmark) / [interactive leaderboard](https://huggingface.co/spaces/Zipeng365/TSDecompose-Benchmark-Leaderboard) |
| [DeTime](https://github.com/systems-mechanobiology/DeTime) | Time-series decomposition as representation extraction for trend, oscillatory/periodic structure, residuals, and method-specific components. | Python/CLI library; [project page](https://systems-mechanobiology.github.io/DeTime/) |
| [EchoTime](https://github.com/ZipengWu365/EchoTime) | Explainable structural similarity for time series and time-series datasets. | Python package with HTML reports and compact JSON; [project page](https://zipengwu365.github.io/EchoTime/) |

## Interactive research visualizations

**[NeurIPS 2026 Institution Atlas](https://github.com/ZipengWu365/neurips-institution-atlas)** — Explore institutional paper participation through global top-200 treemaps and ten country editions. Search full institution names and download SVG charts or CSV data. An unofficial analysis of a 26 September 2026 snapshot; counting rules and affiliation limitations are documented in the repository.

**[Open the interactive atlas](https://zipengwu365.github.io/neurips-institution-atlas/)** · **[UK edition](https://zipengwu365.github.io/neurips-institution-atlas/?view=united-kingdom)**

[Academic homepage](https://zipengwu.me/) · [Full publication list](https://zipengwu.me/publications.html) · [Research software](https://zipengwu.me/software.html)
