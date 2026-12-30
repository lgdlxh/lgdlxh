<p align="center">
  <img src="assets/banner.svg" alt="Xuhan Li — Machine Learning, Data Science, Applied AI" width="100%">
</p>

# Hi, I'm Xuhan Li · 李叙翰

**Undergraduate at Southern University of Science and Technology (SUSTech)** · 树礼书院 · Shenzhen, China

I build reliable machine learning systems and study how AI behaves under real-world constraints: leakage-free validation, calibrated probabilities, traceable evidence, and reproducible experiments.

[![Website](https://img.shields.io/badge/Website-lgdlxh.github.io-2f6f4e?logo=githubpages&logoColor=white)](https://lgdlxh.github.io/en/)
[![GitHub](https://img.shields.io/badge/GitHub-lgdlxh-1f6feb?logo=github&logoColor=white)](https://github.com/lgdlxh)
[![Email](https://img.shields.io/badge/Email-2129210062%40qq.com-8957e5?logo=maildotru&logoColor=white)](mailto:2129210062@qq.com)
![Location](https://img.shields.io/badge/Shenzhen-China-6e7781?logo=googlemaps&logoColor=white)

**English** · [简体中文](README.zh-CN.md) · [Chinese site](https://lgdlxh.github.io/)

---

## 🔬 About Me

- **Focus:** reliable machine learning, statistical modeling, information retrieval, and evidence-grounded LLM applications.
- **Working style:** start from the evaluation protocol — audit leakage, calibration, and uncertainty before optimizing a leaderboard score.
- **Background:** SUSTech Class of 2026, 树礼书院 (Shuli College), Shenzhen.

## ⭐ Featured Projects

| Project | What it demonstrates |
|---|---|
| [**zindi-financial-stress-prediction**](https://github.com/lgdlxh/zindi-financial-stress-prediction) | Structural probit + finite-cohort marginalization + residual correction, with four validation views and paired-split checks. Public LB **0.7445**; team best **0.7464** (public #4 snapshot); final lock **CX22 + B38**. |
| [**zindi-genai-for-good-cities**](https://github.com/lgdlxh/zindi-genai-for-good-cities) | End-to-end LLM answer pipeline for 600 municipal questions: 188 source files → 63 source packets → 85 work chunks. Delivered **600/600** questions with **1,886** evidence locators, **149** sources cited, and **0** unsupported numbers. |
| [**readmit-30**](https://github.com/lgdlxh/readmit-30) | Patient-isolated 30-day readmission benchmark: 101,766 raw encounters → 99,343 eligible encounters; LightGBM + Platt calibration; AUPRC **0.2181**, Recall@10% **0.2228**, Brier Skill **0.0407**; fixed-capacity Top-K with patient-cluster bootstrap. |

### Experiment highlight · why patient-level splitting matters

![READMIT-30: baseline metric comparison](https://raw.githubusercontent.com/lgdlxh/readmit-30/main/figures/metrics_comparison.png)

In READMIT-30, a diagnostic row-random split lets **35.27%** of test encounters come from patients already seen in training and inflates AUPRC from **0.2181** (patient-isolated) to **0.2351**. The benchmark keeps patient groups strictly disjoint — because a better-looking score from a leaky split is not a better model.

## 🏆 Competition Highlights

| Competition | Result (snapshot) | Notes |
|---|---|---|
| [GenAI for Good: Cities](https://zindi.world/competitions/GenAI-for-Good-Challenge) · Zindi | **600/600** questions · **1,886** evidence rows | IEEE HT × UNDP; evidence coverage, not a leaderboard score |
| **Financial Stress Prediction** · Zindi | Team public **#4** snapshot · team best **0.7464** · personal **0.7445** | Public leaderboard snapshot only |
| [TelcoRetrieve](https://zindi.world/competitions/telcoretrieve-challenge-unlocking-telco-knowledge) · Zindi | Public Score **0.9281** · **97%** on the 100 public questions | Ongoing |
| [AMD Physical AI Safety](https://zindi.world/competitions/amd-global-physical-ai-safety-challenge) · Zindi | Public LB **0.8505** | Ongoing |
| **AI4E CAD2BIM** · Tianchi | Online **80.44** | Ongoing |
| **AI4E PNG2SVG** · Tianchi | Online **72.62** · rank **#78** | Ongoing |

Full method summaries: [**ai-competitions**](https://github.com/lgdlxh/ai-competitions). Ongoing competitions are documented as method + score only — no code, data, or submission files are published.

## 🧪 Currently Exploring

- **Decision-aware evaluation:** metrics beyond AUROC — AUPRC, calibration, fixed-capacity recall, patient-cluster bootstrap intervals.
- **Retrieval & evidence grounding:** chunking, traceable locators, numerical consistency checks for LLM answers.
- **Robust tabular modeling:** distribution shift, noisy public leaderboards, and reproducible validation design.

## 🛠 Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-2f6f4e)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## 📫 Contact

- **Website:** [lgdlxh.github.io/en](https://lgdlxh.github.io/en/) (Chinese: [lgdlxh.github.io](https://lgdlxh.github.io/))
- **Email:** [2129210062@qq.com](mailto:2129210062@qq.com)
- **GitHub:** [@lgdlxh](https://github.com/lgdlxh)

*Building reliable machine learning systems through rigorous experiments.*