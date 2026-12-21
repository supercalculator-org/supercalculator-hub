[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [Français](./README.fr.md) | [Español](./README.es.md)

# SuperCalculator Hub (`www.supercalculator.top`)

> **We make it countless.** — *64,800+ deterministic, auditable calculators & 16,900+ standard-backed Insights reports across 20 disciplines, free forever online.*[cite: 7, 9, 10]

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)
[![Website](https://img.shields.io/badge/Live%20Platform-supercalculator.top-3366FF?style=flat-square)](https://www.supercalculator.top)
[![Calculators](https://img.shields.io/badge/Verified%20Models-64%2C808-10B981?style=flat-square)](https://www.supercalculator.top/explore)
[![Insights](https://img.shields.io/badge/Insights%20Reports-16%2C968-6366F1?style=flat-square)](https://www.supercalculator.top/insights)
[![Languages](https://img.shields.io/badge/Languages-6%20(EN%2FZH%2FTW%2FJA%2FFR%2FES)-0F172A?style=flat-square)](./README.zh-CN.md)
[![Architecture](https://img.shields.io/badge/Privacy-Zero--Retention%20Stateless-16A34A?style=flat-square)](#architecture--trust)
[![License](https://img.shields.io/badge/License-MIT%20%2F%20CC--BY--4.0-blue?style=flat-square)](./LICENSE)

---

## Overview

**SuperCalculator** is a global deterministic computation registry and open knowledge hub covering **20 primary engineering, clinical, scientific, agricultural, and financial disciplines**[cite: 7, 9]. Every critical decision relies on accurate math—yet traditional web calculators return black-box numbers without citations, while generative AI frequently hallucinates formulas.

This hub repository serves as the **canonical Zenodo / DataCite DOI anchor** for the entire SuperCalculator open ecosystem, indexing our calculator taxonomy, scientific standards mapping, multi-language Insights matrix, AI Agent Skills (`SKILL.md`), and Model Context Protocol (MCP) specifications.

---

## What Is Currently Available

| Asset Category | Scale | Format & Highlights | Live Entry |
| :--- | :--- | :--- | :--- |
| **Deterministic Calculators** | **64,808** verified models[cite: 10] | SI unit normalization, S1–S8 SHA-256 audit chain, JS/Python dual parity, 5 typical operating presets per model | [Explore Registry](https://www.supercalculator.top/explore) |
| **Primary Disciplines** | **20** domains[cite: 7] | Die Casting, Electrical, Civil, Mechanical, Clinical Medicine, Finance, Math, Physics, Chemistry, Agriculture, etc. | [Browse Topics](https://www.supercalculator.top/topics) |
| **Multilingual Dynamic SVGs** | **388,986** vector assets | 6-language animated logic diagrams (`<lang>/<id>.svg.br`), Brotli compressed | Integrated in Calculator Pages |
| **Insights Deep Dives & Trends** | **16,968** reports | **12,861** standard-matrix deep dives (`clusters`) + **4,107** data-comparison reports (`trends`) with chart JSON | [Read Insights](https://www.supercalculator.top/insights) |
| **Multilingual Coverage** | **6 languages** | `en` (default), `zh-CN`, `zh-TW`, `ja`, `fr`, `es` with independent canonical routes & `hreflang` | Top-bar Language Switcher |

---

## Upcoming Open Releases (Roadmap)

This hub will continuously coordinate and link out to satellite repositories distributed across **GitHub, Gitee, HuggingFace, ModelScope, and Kaggle**:

- **Topic-Level Open Repositories** (`<english-title-slug>`): Standalone repos built from our 16,968 Insights reports, each packaged with `README.md` (multilingual), `insights.md`, pure `src/*.js` & `src/*.py` implementations, `data/sample_cases.json`, `data/chart_data.json`, zero-dependency `preview.html`, and `LICENSE`.
- **AI Agent Skills (`SKILL.md`) & MCP Configs**: Standardized tool definitions enabling Claude, Cursor, Gemini, and enterprise workflows to invoke deterministic calculations with zero hallucination.
- **Reproducible Benchmark Datasets**: CSV / JSONL comparison datasets derived from verified calculator runs for data science and academic citation on Kaggle and HuggingFace.
- **Auditable PDF Evidence Samples**: Watermarked S1–S8 sample reports demonstrating traceable inputs, unit conversions, constants, and threshold advisories.

---

## Architecture & Trust

- **Zero-Retention (Stateless) Engine**: Calculations run deterministically without persisting user input payloads in server databases[cite: 9, 12].
- **S1–S8 Audit Chain**: Every run tracks *Input Snapshot → Validation → Unit Normalization → Constants/Lookup → Step Substitution → Threshold Check → Output → Conclusion* with chained SHA-256 hashes[cite: 12].
- **Standard-Grounded Knowledge**: Models anchor to real engineering and clinical standards (e.g., ISO, GB/T, ASME, IEC, ASTM, NADCA, FAO, and evidence-based medical guidelines)[cite: 9, 10, 11].
- **Free Forever Core**: All online calculations and watermarked PDF evidence reports are free; commercial watermark-free PDF deliverables and high-concurrency MCP / API access sustain the platform.

---

## How to Cite (Zenodo / DataCite DOI)

Replace `10.5281/zenodo.XXXXXXX` with the minted Zenodo DOI after publishing the first GitHub Release (`v1.0.0`):

```bibtex
@software{supercalculator_hub_2026,
  author       = {{TRANSCEND DATA LLC}},
  title        = {SuperCalculator Hub: Deterministic Calculators, Scientific Basis & Multilingual Insights Registry},
  year         = {2026},
  publisher    = {Zenodo},
  version      = {v1.0.0},
  doi          = {10.5281/zenodo.XXXXXXX},
  url          = {[https://doi.org/10.5281/zenodo.XXXXXXX](https://doi.org/10.5281/zenodo.XXXXXXX)}
}
