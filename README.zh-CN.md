<p align="center">
  <img src="assets/banner.svg" alt="Xuhan Li — Machine Learning, Data Science, Applied AI" width="100%">
</p>

# 李叙翰 · Xuhan Li

**南方科技大学 2026 级 · 树礼书院 · 深圳**

专注**可靠机器学习、统计建模、信息检索与证据驱动的 AI 应用**：把真实赛题做成「数据 → 建模 → 验证 → 可复现交付」的端到端方案。

[![Website](https://img.shields.io/badge/Website-lgdlxh.github.io-2f6f4e?logo=githubpages&logoColor=white)](https://lgdlxh.github.io)
[![GitHub](https://img.shields.io/badge/GitHub-lgdlxh-1f6feb?logo=github&logoColor=white)](https://github.com/lgdlxh)
[![Email](https://img.shields.io/badge/Email-2129210062%40qq.com-8957e5?logo=maildotru&logoColor=white)](mailto:2129210062@qq.com)
![Location](https://img.shields.io/badge/Shenzhen-China-6e7781?logo=googlemaps&logoColor=white)

[English](README.md) · **简体中文**

---

## 🔬 关于我

- **方向：** 可靠机器学习、统计建模、信息检索、证据驱动的 LLM 应用。
- **习惯：** 先看评测协议——审泄漏、看校准、报不确定性，再谈榜单分数。
- **背景：** 南方科技大学 2026 级，树礼书院，深圳。

## ⭐ 代表项目

| 项目 | 展示什么 |
|---|---|
| [**zindi-financial-stress-prediction**](https://github.com/lgdlxh/zindi-financial-stress-prediction) | 结构 probit + 有限队列边际化 + 残差修正；四套验证视角与配对 split 检验。Public LB **0.7445**；队内最高 **0.7464**（公开榜快照第 4）；最终锁榜 **CX22 + B38**。 |
| [**zindi-genai-for-good-cities**](https://github.com/lgdlxh/zindi-genai-for-good-cities) | 600 道市政问答的端到端 LLM 流水线：188 个源文件 → 63 个源包 → 85 个工作块；交付 **600/600** 题、**1,886** 条证据定位、引用 **149** 个源文件、**0** 题无证据数字。 |
| [**readmit-30**](https://github.com/lgdlxh/readmit-30) | 患者隔离的 30 天再入院基准：101,766 条原始就诊 → 99,343 条合格就诊；LightGBM + Platt 校准；AUPRC **0.2181**、Recall@10% **0.2228**、Brier Skill **0.0407**；固定容量 Top-K + 患者簇 bootstrap。 |

### 实验亮点 · 为什么必须按患者隔离

![READMIT-30 基线模型指标对比](https://raw.githubusercontent.com/lgdlxh/readmit-30/main/figures/metrics_comparison.png)

在 READMIT-30 里，一条按行随机的诊断性划分会让 **35.27%** 的测试就诊来自训练集已见过的患者，并把 AUPRC 从 **0.2181**（按患者隔离）虚高到 **0.2351**。基准坚持患者组严格不重叠——泄漏出来的好看分数不是更好的模型。

## 🏆 竞赛亮点

| 赛事 | 结果（快照） | 说明 |
|---|---|---|
| [GenAI for Good: Cities](https://zindi.world/competitions/GenAI-for-Good-Challenge) · Zindi | **600/600** 题 · **1,886** 条证据 | IEEE HT × UNDP；看证据覆盖，不是榜单分 |
| **Financial Stress Prediction** · Zindi | 队伍公开榜快照 **#4** · 队内最高 **0.7464** · 个人 **0.7445** | 仅公开榜快照 |
| [TelcoRetrieve](https://zindi.world/competitions/telcoretrieve-challenge-unlocking-telco-knowledge) · Zindi | Public Score **0.9281** · 公开 100 题 **97%** | 进行中 |
| [AMD Physical AI Safety](https://zindi.world/competitions/amd-global-physical-ai-safety-challenge) · Zindi | Public LB **0.8505** | 进行中 |
| **AI4E CAD2BIM** · 天池 | 线上 **80.44** | 进行中 |
| **AI4E PNG2SVG** · 天池 | 线上 **72.62** · 第 **78** 名 | 进行中 |

完整方法摘要见 [**ai-competitions**](https://github.com/lgdlxh/ai-competitions)。进行中的比赛只写方法与成绩，不公开代码、数据与提交文件。

## 🧪 正在探索

- **决策导向的评估：** AUROC 之外的指标——AUPRC、概率校准、固定容量召回、患者簇 bootstrap 区间。
- **检索与证据定位：** 分块、可追溯 locator、LLM 答案的数字一致性检查。
- **稳健表格建模：** 分布偏移、公开榜噪声下的可复现验证设计。

## 🛠 技术栈

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-2f6f4e)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## 📫 联系

- **个人站：** [lgdlxh.github.io](https://lgdlxh.github.io)（[English site](https://lgdlxh.github.io/en/)）
- **Email：** [2129210062@qq.com](mailto:2129210062@qq.com)
- **GitHub：** [@lgdlxh](https://github.com/lgdlxh)

*把真实赛题做成可复现的东西。*