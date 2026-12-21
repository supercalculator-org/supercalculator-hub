[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [Français](./README.fr.md) | [Español](./README.es.md)

# SuperCalculator Hub (`www.supercalculator.top`)

> **We make it countless.** — *64 808 calculateurs déterministes et auditables et 16 968 rapports Insights fondés sur des normes dans 20 disciplines, gratuits en ligne.*

[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25479952.svg)](https://doi.org/10.5281/zenodo.25479952)
[![Kaggle DOI](https://img.shields.io/badge/Kaggle%20DOI-10.34740%2Fkaggle%2Fdsv%2F24674451-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://doi.org/10.34740/kaggle/dsv/24674451)
[![Hugging Face DOI](https://img.shields.io/badge/HF%20DOI-10.57967%2Fhf%2F12633-FFD21E?style=flat-square&logo=huggingface&logoColor=0F172A)](https://doi.org/10.57967/hf/12633)
[![Website](https://img.shields.io/badge/Plateforme-supercalculator.top-3366FF?style=flat-square)](https://www.supercalculator.top/fr)
[![Calculators](https://img.shields.io/badge/Mod%C3%A8les%20v%C3%A9rifi%C3%A9s-64%2C808-10B981?style=flat-square)](https://www.supercalculator.top/fr/explore)
[![Insights](https://img.shields.io/badge/Rapports%20Insights-16%2C968-6366F1?style=flat-square)](https://www.supercalculator.top/fr/insights)
[![Languages](https://img.shields.io/badge/Langues-6%20(EN%2FZH%2FTW%2FJA%2FFR%2FES)-0F172A?style=flat-square)](./README.md)
[![License](https://img.shields.io/badge/Licence-MIT%20%2F%20CC--BY--4.0-blue?style=flat-square)](./LICENSE)

---

## Présentation

**SuperCalculator** est un registre mondial de calcul déterministe et un centre de connaissances ouvert couvrant **20 disciplines clés** (ingénierie, médecine clinique, sciences, agriculture et finance). Alors que les calculateurs web classiques fournissent souvent des résultats « boîte noire » sans citation et que l'IA générative hallucine parfois des formules, SuperCalculator repose sur des modèles reproductibles, traçables et ancrés dans des normes reconnues.

Ce dépôt principal sert de **référence ouverte canonique** pour l'ensemble de l'écosystème SuperCalculator, indexé sur **Zenodo**, **Kaggle** et **Hugging Face** avec des identifiants numériques d'objet (DOI) permanents.

---

## Identifiants permanents (3 DOI canoniques)

| Plateforme | Rôle | DOI | Lien |
| :--- | :--- | :--- | :--- |
| **Zenodo** | Archive principale & instantané de code | `10.5281/zenodo.25479952` | [https://doi.org/10.5281/zenodo.25479952](https://doi.org/10.5281/zenodo.25479952) |
| **Kaggle** | Jeu de données reproductible | `10.34740/kaggle/dsv/24674451` | [https://doi.org/10.34740/kaggle/dsv/24674451](https://doi.org/10.34740/kaggle/dsv/24674451) |
| **Hugging Face** | Fiche dataset & index IA | `10.57967/hf/12633` | [https://doi.org/10.57967/hf/12633](https://doi.org/10.57967/hf/12633) |

---

## Ressources disponibles

| Catégorie | Échelle | Format & caractéristiques | Accès en ligne |
| :--- | :--- | :--- | :--- |
| **Calculateurs déterministes** | **64 808** modèles | Normalisation SI, chaîne d'audit S1–S8 SHA-256, parité JS/Python, 5 scénarios types par modèle | [Explorer le registre](https://www.supercalculator.top/fr/explore) |
| **Disciplines principales** | **20** domaines | Fonderie sous pression, électricité, génie civil, mécanique, médecine clinique, finance, sciences, agriculture, etc. | [Parcourir les thèmes](https://www.supercalculator.top/fr/topics) |
| **Diagrammes SVG dynamiques** | **388 986** fichiers | Schémas vectoriels animés en 6 langues (`<lang>/<id>.svg.br`), compressés en Brotli | Intégrés aux pages calculateurs |
| **Rapports Insights & Tendances** | **16 968** rapports | **12 861** analyses approfondies (`clusters`) + **4 107** rapports comparatifs (`trends`) avec données JSON | [Lire les Insights](https://www.supercalculator.top/fr/insights) |
| **Couverture multilingue** | **6 langues** | `en` (par défaut), `zh-CN`, `zh-TW`, `ja`, `fr`, `es` avec routes canoniques et `hreflang` | Sélecteur de langue |

---

## Feuille de route des publications ouvertes

Ce dépôt coordonne les dépôts satellites distribués sur **GitHub, Gitee, Hugging Face, ModelScope et Kaggle** :

- **Dépôts thématiques autonomes** : créés à partir des 16 968 rapports Insights, incluant `README.md` multilingue, `insights.md`, code pur `src/*.js` & `src/*.py`, `data/sample_cases.json`, `data/chart_data.json`, `preview.html` autonome et `LICENSE`.
- **Compétences IA (`SKILL.md`) & configurations MCP** : définitions d'outils standardisées permettant aux agents IA d'exécuter des calculs déterministes.
- **Jeux de données de référence** : exports CSV / JSONL vérifiés pour l'analyse et la citation scientifique.
- **Exemples PDF auditables** : rapports avec filigrane illustrant la chaîne S1–S8.

---

## Architecture et confiance

- **Moteur Zero-Retention (sans état)** : aucune conservation des données d'entrée utilisateur dans des bases serveur.
- **Chaîne d'audit S1–S8** : suivi complet *Entrées → Validation → Normalisation SI → Constantes → Substitution → Seuils → Sortie → Conclusion* avec empreintes SHA-256.
- **Ancrage normatif** : modèles alignés sur des normes internationales et nationales (ISO, GB/T, ASME, IEC, ASTM, NADCA, FAO et recommandations cliniques).
- **Cœur gratuit** : calculs en ligne et rapports PDF avec filigrane gratuits ; financement par les PDF commerciaux sans filigrane et les accès MCP / API haute concurrence.

---

## Comment citer

### Zenodo (DOI d'archive principal)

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
### Kaggle Dataset DOI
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
### Hugging Face Dataset DOI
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
## Liens et licence
Plateforme officielle : https://www.supercalculator.top/fr

Explorer les calculateurs : https://www.supercalculator.top/fr/explore

Insights & normes : https://www.supercalculator.top/fr/insights

Licence : code et scripts sous MIT License ; documentation, taxonomie et index normatif sous CC-BY-4.0.

© 2026 TRANSCEND DATA LLC. Tous droits réservés.