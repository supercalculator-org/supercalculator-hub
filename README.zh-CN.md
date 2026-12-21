[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [Français](./README.fr.md) | [Español](./README.es.md)

# SuperCalculator 主仓库（`www.supercalculator.top`）

> **We make it countless（算尽万象，皆有据可查）。** — *覆盖 20 个一级领域、64,808 个确定性可审计计算器与 16,968 篇权威标准洞察报告，全站在线计算永久免费。*

[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25479952.svg)](https://doi.org/10.5281/zenodo.25479952)
[![Kaggle DOI](https://img.shields.io/badge/Kaggle%20DOI-10.34740%2Fkaggle%2Fdsv%2F24674451-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://doi.org/10.34740/kaggle/dsv/24674451)
[![Hugging Face DOI](https://img.shields.io/badge/HF%20DOI-10.57967%2Fhf%2F12633-FFD21E?style=flat-square&logo=huggingface&logoColor=0F172A)](https://doi.org/10.57967/hf/12633)
[![Website](https://img.shields.io/badge/在线平台-supercalculator.top-3366FF?style=flat-square)](https://www.supercalculator.top/zh-cn)
[![Calculators](https://img.shields.io/badge/已验证算子-64%2C808-10B981?style=flat-square)](https://www.supercalculator.top/zh-cn/explore)
[![Insights](https://img.shields.io/badge/Insights%20报告-16%2C968-6366F1?style=flat-square)](https://www.supercalculator.top/zh-cn/insights)
[![Languages](https://img.shields.io/badge/支持语言-6%20语全量-0F172A?style=flat-square)](./README.md)
[![License](https://img.shields.io/badge/开源协议-MIT%20%2F%20CC--BY--4.0-blue?style=flat-square)](./LICENSE)

---

## 项目简介

**SuperCalculator（超级计算器）** 是面向工程制造、临床医疗、建筑电力、化工农业与金融商业的**确定性算量注册中心与开放知识库**。传统网页计算器往往只给“黑盒数字”却无据可查，而通用大模型在复杂公式和标准查表上容易产生“计算幻觉”；本项目致力于用**可复现、可追溯、锚定真实国际/国家标准**的算子体系桥接这一鸿沟。

本仓库作为整个 SuperCalculator 生态的**规范开源锚点**，已在 **Zenodo**、**Kaggle** 与 **Hugging Face** 获得永久数字对象标识符（DOI）。

---

## 永久标识符（3 个主 DOI）

| 平台 | 角色 | DOI | 链接 |
| :--- | :--- | :--- | :--- |
| **Zenodo** | 主归档与代码快照 | `10.5281/zenodo.25479952` | [https://doi.org/10.5281/zenodo.25479952](https://doi.org/10.5281/zenodo.25479952) |
| **Kaggle** | 可复现数据集基准 | `10.34740/kaggle/dsv/24674451` | [https://doi.org/10.34740/kaggle/dsv/24674451](https://doi.org/10.34740/kaggle/dsv/24674451) |
| **Hugging Face** | 数据集卡与 AI 生态索引 | `10.57967/hf/12633` | [https://doi.org/10.57967/hf/12633](https://doi.org/10.57967/hf/12633) |

---

## 目前已构建资产

| 资产类别 | 当前规模 | 格式与特性 | 在线入口 |
| :--- | :--- | :--- | :--- |
| **确定性计算器算子** | **64,808 个** | SI 单位归一化、S1–S8 SHA-256 哈希审计链、JS/Python 双端对齐、每算子 5 组典型工况预设 | [探索与筛选](https://www.supercalculator.top/zh-cn/explore) |
| **一级学科领域** | **20 个大类** | 压铸铸造、电气电力、建筑结构、机械加工、临床医学、金融商业、数理化生、农业农食、新能源等 | [主题全览](https://www.supercalculator.top/zh-cn/topics) |
| **多语言动态逻辑 SVG** | **388,986 张** | 6 语独立矢量动画图（`<lang>/<id>.svg.br`），Brotli 高强度压缩 | 内嵌于各算子详情页 |
| **Insights 专题与趋势报告** | **16,968 篇** | **12,861 篇**标准矩阵深度专题（`clusters`）+ **4,107 篇**实跑数据对比报告（`trends`） | [阅读 Insights](https://www.supercalculator.top/zh-cn/insights) |
| **全球多语言覆盖** | **6 种语言** | `en`（默认无前缀）、`zh-CN`、`zh-TW`、`ja`、`fr`、`es` 独立规范路由与 `hreflang` | 顶部语言切换器 |

---

## 后续持续发布计划（Roadmap）

本主仓库持续协调并联动分发至 **GitHub、Gitee、Hugging Face、ModelScope、Kaggle** 的子仓库矩阵：

- **专题级独立开源仓库**：基于 16,968 篇 Insights 报告构建，内含多语言 `README.md`、`insights.md` 全文、纯函数 `src/*.js` 与 `src/*.py` 源码、`data/sample_cases.json`、`data/chart_data.json`、零依赖交互页 `preview.html` 与 `LICENSE`。
- **AI Agent 技能规范（`SKILL.md`）与 MCP 配置**：让 AI 智能体与企业工作流直接挂载确定性算力工具，减少公式幻觉。
- **可复现基准数据集**：导出经过实跑校验的 CSV / JSONL 对比数据集，供科研引用与数据分析使用。
- **带水印存证 PDF 样例**：展示 S1–S8 完整计算链路、参数代入与阈值处置建议。

---

## 架构与可信原则

- **Zero-Retention（零云端留存）**：无状态计算引擎不持久化存储用户的业务输入数据。
- **S1–S8 链式审计**：完整记录输入快照、参数校验、单位归一、常量/查表命中、逐步代入、阈值判定、输出与结论。
- **权威标准溯源**：公式锚定真实标准与指南（如 ISO、GB/T、ASME、IEC、ASTM、NADCA、FAO 及循证医学指南）。
- **永久免费承诺**：全站在线计算与带水印 PDF 存证报告永久免费，仅对正式商务去水印 PDF 与高并发 MCP / API 调用收费。

---

## 学术引用

### Zenodo（主归档 DOI）

```bibtex
@software{supercalculator_hub_2026,
  author       = {{TRANSCEND DATA LLC}},
  title        = {SuperCalculator Hub: Deterministic Calculators, Scientific Basis & Multilingual Insights Registry},
  year         = {2026},
  publisher    = {Zenodo},
  version      = {v1.0.0},
  doi          = {10.5281/zenodo.25479952},
  url          = {[https://doi.org/10.5281/zenodo.25479952](https://doi.org/10.5281/zenodo.25479952)}
}
Kaggle 数据集 DOI
代码段
@misc{supercalculator_kaggle_2026,
  author       = {{supercalculator}},
  title        = {SuperCalculator Hub},
  year         = {2026},
  publisher    = {Kaggle},
  doi          = {10.34740/kaggle/dsv/24674451},
  url          = {[https://doi.org/10.34740/kaggle/dsv/24674451](https://doi.org/10.34740/kaggle/dsv/24674451)}
}
Hugging Face 数据集 DOI
代码段
@misc{supercalculator_2026,
  author       = {supercalculator},
  title        = {SuperCalculator (Revision 7e281bb)},
  year         = {2026},
  url          = {[https://huggingface.co/datasets/supercalculator/SuperCalculator](https://huggingface.co/datasets/supercalculator/SuperCalculator)},
  doi          = {10.57967/hf/12633},
  publisher    = {Hugging Face}
}
相关链接
官方网站：https://www.supercalculator.top/zh-cn

探索 64,800+ 计算器：https://www.supercalculator.top/zh-cn/explore

Insights 洞察频道：https://www.supercalculator.top/zh-cn/insights

开源协议：代码与脚本采用 MIT License；文档、分类目录与科学依据索引采用 CC-BY-4.0。

© 2026 TRANSCEND DATA LLC. 版权所有。