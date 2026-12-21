[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [Français](./README.fr.md) | [Español](./README.es.md)

# SuperCalculator 主倉庫（`www.supercalculator.top`）

> **We make it countless（算盡萬象，皆有據可查）。** — *覆蓋 20 個一級領域、64,808 個確定性可審計計算器與 16,968 篇權威標準洞察報告，全站線上計算永久免費。*

[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25479952.svg)](https://doi.org/10.5281/zenodo.25479952)
[![Kaggle DOI](https://img.shields.io/badge/Kaggle%20DOI-10.34740%2Fkaggle%2Fdsv%2F24674451-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://doi.org/10.34740/kaggle/dsv/24674451)
[![Hugging Face DOI](https://img.shields.io/badge/HF%20DOI-10.57967%2Fhf%2F12633-FFD21E?style=flat-square&logo=huggingface&logoColor=0F172A)](https://doi.org/10.57967/hf/12633)
[![Website](https://img.shields.io/badge/線上平台-supercalculator.top-3366FF?style=flat-square)](https://www.supercalculator.top/zh-tw)
[![Calculators](https://img.shields.io/badge/已驗證算子-64%2C808-10B981?style=flat-square)](https://www.supercalculator.top/zh-tw/explore)
[![Insights](https://img.shields.io/badge/Insights%20報告-16%2C968-6366F1?style=flat-square)](https://www.supercalculator.top/zh-tw/insights)
[![Languages](https://img.shields.io/badge/支援語言-6%20語全量-0F172A?style=flat-square)](./README.md)
[![License](https://img.shields.io/badge/開源協議-MIT%20%2F%20CC--BY--4.0-blue?style=flat-square)](./LICENSE)

---

## 專案簡介

**SuperCalculator（超級計算器）** 是面向工程製造、臨床醫療、建築電力、化工農業與金融商業的**確定性算量註冊中心與開放知識庫**。傳統網頁計算器往往只給「黑盒數字」卻無據可查，而通用大模型在複雜公式和標準查表上容易產生「計算幻覺」；本專案致力於用**可復現、可追溯、錨定真實國際/國家標準**的算子體系橋接這一鴻溝。

本倉庫作為整個 SuperCalculator 生態的**規範開源錨點**，已在 **Zenodo**、**Kaggle** 與 **Hugging Face** 獲得永久數位物件識別碼（DOI）。

---

## 永久識別碼（3 個主 DOI）

| 平台 | 角色 | DOI | 連結 |
| :--- | :--- | :--- | :--- |
| **Zenodo** | 主歸檔與程式碼快照 | `10.5281/zenodo.25479952` | [https://doi.org/10.5281/zenodo.25479952](https://doi.org/10.5281/zenodo.25479952) |
| **Kaggle** | 可復現資料集基準 | `10.34740/kaggle/dsv/24674451` | [https://doi.org/10.34740/kaggle/dsv/24674451](https://doi.org/10.34740/kaggle/dsv/24674451) |
| **Hugging Face** | 資料集卡與 AI 生態索引 | `10.57967/hf/12633` | [https://doi.org/10.57967/hf/12633](https://doi.org/10.57967/hf/12633) |

---

## 目前已建置資產

| 資產類別 | 當前規模 | 格式與特性 | 線上入口 |
| :--- | :--- | :--- | :--- |
| **確定性計算器算子** | **64,808 個** | SI 單位歸一化、S1–S8 SHA-256 雜湊審計鏈、JS/Python 雙端對齊、每算子 5 組典型工況預設 | [探索與篩選](https://www.supercalculator.top/zh-tw/explore) |
| **一級學科領域** | **20 個大類** | 壓鑄鑄造、電氣電力、建築結構、機械加工、臨床醫學、金融商業、數理化生、農業農食、新能源等 | [主題全覽](https://www.supercalculator.top/zh-tw/topics) |
| **多語言動態邏輯 SVG** | **388,986 張** | 6 語獨立向量動畫圖（`<lang>/<id>.svg.br`），Brotli 高強度壓縮 | 內嵌於各算子詳情頁 |
| **Insights 專題與趨勢報告** | **16,968 篇** | **12,861 篇**標準矩陣深度專題（`clusters`）+ **4,107 篇**實跑資料對比報告（`trends`） | [閱讀 Insights](https://www.supercalculator.top/zh-tw/insights) |
| **全球多語言覆蓋** | **6 種語言** | `en`（預設無前綴）、`zh-CN`、`zh-TW`、`ja`、`fr`、`es` 獨立規範路由與 `hreflang` | 頂部語言切換器 |

---

## 後續持續發布計畫（Roadmap）

本主倉庫持續協調並聯動分發至 **GitHub、Gitee、Hugging Face、ModelScope、Kaggle** 的子倉庫矩陣：

- **專題級獨立開源倉庫**：基於 16,968 篇 Insights 報告建置，內含多語言 `README.md`、`insights.md` 全文、純函式 `src/*.js` 與 `src/*.py` 原始碼、`data/sample_cases.json`、`data/chart_data.json`、零依賴互動頁 `preview.html` 與 `LICENSE`。
- **AI Agent 技能規範（`SKILL.md`）與 MCP 配置**：讓 AI 代理與企業工作流直接掛載確定性算力工具，減少公式幻覺。
- **可復現基準資料集**：匯出經過實跑校驗的 CSV / JSONL 對比資料集，供科研引用與資料分析使用。
- **帶浮水印存證 PDF 樣例**：展示 S1–S8 完整計算鏈路、參數代入與閾值處置建議。

---

## 架構與可信原則

- **Zero-Retention（零雲端留存）**：無狀態計算引擎不持久化儲存使用者的業務輸入資料。
- **S1–S8 鏈式審計**：完整記錄輸入快照、參數校驗、單位歸一、常數/查表命中、逐步代入、閾值判定、輸出與結論。
- **權威標準溯源**：公式錨定真實標準與指南（如 ISO、GB/T、ASME、IEC、ASTM、NADCA、FAO 及循證醫學指南）。
- **永久免費承諾**：全站線上計算與帶浮水印 PDF 存證報告永久免費，僅對正式商務去浮水印 PDF 與高並發 MCP / API 呼叫收費。

---

## 學術引用

### Zenodo（主歸檔 DOI）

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
```
### Kaggle 資料集 DOI
```bibtex
@misc{supercalculator_kaggle_2026,
  author       = {{supercalculator}},
  title        = {SuperCalculator Hub},
  year         = {2026},
  publisher    = {Kaggle},
  doi          = {10.34740/kaggle/dsv/24674451},
  url          = {[https://doi.org/10.34740/kaggle/dsv/24674451](https://doi.org/10.34740/kaggle/dsv/24674451)}
}
```
### Hugging Face 資料集 DOI
```bibtex
@misc{supercalculator_2026,
  author       = {supercalculator},
  title        = {SuperCalculator (Revision 7e281bb)},
  year         = {2026},
  url          = {[https://huggingface.co/datasets/supercalculator/SuperCalculator](https://huggingface.co/datasets/supercalculator/SuperCalculator)},
  doi          = {10.57967/hf/12633},
  publisher    = {Hugging Face}
}
```
## 相關連結
官方網站：https://www.supercalculator.top/zh-tw

探索 64,800+ 計算器：https://www.supercalculator.top/zh-tw/explore

Insights 洞察頻道：https://www.supercalculator.top/zh-tw/insights

開源協議：程式碼與腳本採用 MIT License；文件、分類目錄與科學依據索引採用 CC-BY-4.0。

© 2026 TRANSCEND DATA LLC. 版權所有。