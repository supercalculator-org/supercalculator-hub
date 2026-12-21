[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [Français](./README.fr.md) | [Español](./README.es.md)

# SuperCalculator Hub（`www.supercalculator.top`）

> **We make it countless（無数の計算に、確かな根拠を）。** — *20 分野・64,808 件の決定論的・監査可能な計算機と 16,968 件の標準準拠 Insights レポートを、オンラインでずっと無料で提供。*

[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25479952.svg)](https://doi.org/10.5281/zenodo.25479952)
[![Kaggle DOI](https://img.shields.io/badge/Kaggle%20DOI-10.34740%2Fkaggle%2Fdsv%2F24674451-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://doi.org/10.34740/kaggle/dsv/24674451)
[![Hugging Face DOI](https://img.shields.io/badge/HF%20DOI-10.57967%2Fhf%2F12633-FFD21E?style=flat-square&logo=huggingface&logoColor=0F172A)](https://doi.org/10.57967/hf/12633)
[![Website](https://img.shields.io/badge/公式サイト-supercalculator.top-3366FF?style=flat-square)](https://www.supercalculator.top/ja)
[![Calculators](https://img.shields.io/badge/検証済みモデル-64%2C808-10B981?style=flat-square)](https://www.supercalculator.top/ja/explore)
[![Insights](https://img.shields.io/badge/Insights%20レポート-16%2C968-6366F1?style=flat-square)](https://www.supercalculator.top/ja/insights)
[![Languages](https://img.shields.io/badge/対応言語-6%20言語-0F172A?style=flat-square)](./README.md)
[![License](https://img.shields.io/badge/ライセンス-MIT%20%2F%20CC--BY--4.0-blue?style=flat-square)](./LICENSE)

---

## 概要

**SuperCalculator（スーパー計算機）** は、工学・製造・臨床医学・建築電気・化学農業・金融ビジネスにわたる **20 分野** の決定論的計算レジストリおよびオープンナレッジハブです。従来のオンライン計算機は根拠のないブラックボックス数値を返すことが多く、生成 AI は数式や規格参照でハルシネーションを起こしがちです。本プロジェクトは、国際規格・国家規格に裏打ちされた再現性と追跡可能性を備えた計算体系でその課題を解決します。

本リポジトリは SuperCalculator エコシステム全体の**公式オープンアンカー**として、**Zenodo**・**Kaggle**・**Hugging Face** にて永続的なデジタルオブジェクト識別子（DOI）を取得しています。

---

## 永続識別子（3 つの公式 DOI）

| プラットフォーム | 役割 | DOI | リンク |
| :--- | :--- | :--- | :--- |
| **Zenodo** | 公式アーカイブ・コードスナップショット | `10.5281/zenodo.25479952` | [https://doi.org/10.5281/zenodo.25479952](https://doi.org/10.5281/zenodo.25479952) |
| **Kaggle** | 再現可能なデータセットベンチマーク | `10.34740/kaggle/dsv/24674451` | [https://doi.org/10.34740/kaggle/dsv/24674451](https://doi.org/10.34740/kaggle/dsv/24674451) |
| **Hugging Face** | データセットカード・AI エコシステム索引 | `10.57967/hf/12633` | [https://doi.org/10.57967/hf/12633](https://doi.org/10.57967/hf/12633) |

---

## 現在利用可能なアセット

| カテゴリ | 規模 | 形式・特徴 | リンク |
| :--- | :--- | :--- | :--- |
| **決定論的計算機モデル** | **64,808 件** | SI 単位正規化、S1–S8 SHA-256 監査チェーン、JS/Python デュアル実装、各モデル 5 ケースのプリセット | [検索・探索](https://www.supercalculator.top/ja/explore) |
| **対象分野** | **20 分野** | ダイカスト、電気電力、建築土木、機械加工、臨床医学、金融、数学・物理・化学、農業、新エネルギー等 | [トピック一覧](https://www.supercalculator.top/ja/topics) |
| **多言語動的 SVG** | **388,986 点** | 6 言語別のベクター論理図（`<lang>/<id>.svg.br`）、Brotli 圧縮 | 各計算機ページに統合 |
| **Insights レポート** | **16,968 件** | 規格マトリクス深掘り解説（`clusters`）**12,861 件** ＋ 実測比較レポート（`trends`）**4,107 件** | [Insights を読む](https://www.supercalculator.top/ja/insights) |
| **多言語対応** | **6 言語** | `en`（デフォルト）、`zh-CN`、`zh-TW`、`ja`、`fr`、`es` の独立ルートと `hreflang` | ヘッダーの言語切替 |

---

## 今後の公開ロードマップ

本ハブは **GitHub、Gitee、Hugging Face、ModelScope、Kaggle** へ展開される各サテライトリポジトリを統合管理します。

- **トピック別独立オープンリポジトリ**：16,968 件の Insights に基づき、多言語 `README.md`、`insights.md`、純粋関数 `src/*.js` / `src/*.py`、`data/sample_cases.json`、`data/chart_data.json`、単一ファイル `preview.html`、`LICENSE` を同梱して公開予定。
- **AI Agent スキル（`SKILL.md`）＆ MCP 設定**：AI エージェントや業務フローから決定論的計算を直接呼び出し、ハルシネーションを抑制。
- **再現可能なベンチマークデータセット**：検証済みの比較 CSV / JSONL データセットを公開。
- **透かし入り監査 PDF サンプル**：S1–S8 の計算根拠・単位変換・閾値判定を示すレポート見本。

---

## アーキテクチャと信頼性

- **Zero-Retention（ゼロデータ保持）**：ステートレス設計により、ユーザーの入力データをサーバーに保存しません。
- **S1–S8 監査チェーン**：入力スナップショット、検証、単位正規化、定数参照、逐次代入、閾値判定、出力、結論を SHA-256 で連鎖記録します。
- **規格準拠**：ISO、GB/T、ASME、IEC、ASTM、NADCA、FAO、各種臨床ガイドラインなどの実在規格に基づいています。
- **基本無料**：オンライン計算および透かし入り PDF 監査レポートは無料で利用でき、透かしなし商用 PDF と高並列 MCP / API が収益基盤となっています。

---

## 引用方法

### Zenodo（公式アーカイブ DOI）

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
### Kaggle データセット DOI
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
### Hugging Face データセット DOI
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
## リンク・ライセンス
公式サイト：https://www.supercalculator.top/ja

64,800+ 計算機を探索：https://www.supercalculator.top/ja/explore

Insights チャンネル：https://www.supercalculator.top/ja/insights

ライセンス：コード・スクリプトは MIT License、ドキュメント・分類体系・科学的根拠インデックスは CC-BY-4.0。

© 2026 TRANSCEND DATA LLC. All rights reserved.