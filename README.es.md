[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [Français](./README.fr.md) | [Español](./README.es.md)

# SuperCalculator Hub (`www.supercalculator.top`)

> **We make it countless.** — *64.808 calculadoras deterministas y auditables y 16.968 informes Insights respaldados por normas en 20 disciplinas, gratis en línea.*

[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25479952.svg)](https://doi.org/10.5281/zenodo.25479952)
[![Kaggle DOI](https://img.shields.io/badge/Kaggle%20DOI-10.34740%2Fkaggle%2Fdsv%2F24674451-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://doi.org/10.34740/kaggle/dsv/24674451)
[![Hugging Face DOI](https://img.shields.io/badge/HF%20DOI-10.57967%2Fhf%2F12633-FFD21E?style=flat-square&logo=huggingface&logoColor=0F172A)](https://doi.org/10.57967/hf/12633)
[![Website](https://img.shields.io/badge/Plataforma-supercalculator.top-3366FF?style=flat-square)](https://www.supercalculator.top/es)
[![Calculators](https://img.shields.io/badge/Modelos%20verificados-64%2C808-10B981?style=flat-square)](https://www.supercalculator.top/es/explore)
[![Insights](https://img.shields.io/badge/Informes%20Insights-16%2C968-6366F1?style=flat-square)](https://www.supercalculator.top/es/insights)
[![Languages](https://img.shields.io/badge/Idiomas-6%20(EN%2FZH%2FTW%2FJA%2FFR%2FES)-0F172A?style=flat-square)](./README.md)
[![License](https://img.shields.io/badge/Licencia-MIT%20%2F%20CC--BY--4.0-blue?style=flat-square)](./LICENSE)

---

## Descripción general

**SuperCalculator** es un registro global de cálculo determinista y un centro abierto de conocimiento que abarca **20 disciplinas principales** de ingeniería, medicina clínica, ciencias, agricultura y finanzas. Frente a las calculadoras web tradicionales sin trazabilidad y a las alucinaciones matemáticas de la IA generativa, SuperCalculator ofrece modelos reproducibles, auditables y respaldados por estándares internacionales.

Este repositorio principal actúa como el **ancla abierta canónica** de todo el ecosistema SuperCalculator, indexado en **Zenodo**, **Kaggle** y **Hugging Face** mediante identificadores digitales permanentes (DOI).

---

## Identificadores permanentes (3 DOI canónicos)

| Plataforma | Función | DOI | Enlace |
| :--- | :--- | :--- | :--- |
| **Zenodo** | Archivo principal y snapshot de código | `10.5281/zenodo.25479952` | [https://doi.org/10.5281/zenodo.25479952](https://doi.org/10.5281/zenodo.25479952) |
| **Kaggle** | Benchmark de conjuntos de datos | `10.34740/kaggle/dsv/24674451` | [https://doi.org/10.34740/kaggle/dsv/24674451](https://doi.org/10.34740/kaggle/dsv/24674451) |
| **Hugging Face** | Tarjeta de dataset e índice de IA | `10.57967/hf/12633` | [https://doi.org/10.57967/hf/12633](https://doi.org/10.57967/hf/12633) |

---

## Activos disponibles actualmente

| Categoría | Escala | Formato y características | Acceso en línea |
| :--- | :--- | :--- | :--- |
| **Calculadoras deterministas** | **64.808** modelos | Normalización SI, cadena de auditoría S1–S8 SHA-256, paridad JS/Python, 5 escenarios por modelo | [Explorar registro](https://www.supercalculator.top/es/explore) |
| **Disciplinas principales** | **20** dominios | Fundición a presión, electricidad, civil, mecánica, medicina clínica, finanzas, ciencias, agricultura, etc. | [Ver temas](https://www.supercalculator.top/es/topics) |
| **Diagramas SVG dinámicos** | **388.986** archivos | Gráficos vectoriales animados en 6 idiomas (`<lang>/<id>.svg.br`), comprimidos con Brotli | Integrados en cada calculadora |
| **Informes Insights y tendencias** | **16.968** informes | **12.861** análisis profundos (`clusters`) + **4.107** informes comparativos (`trends`) con JSON | [Leer Insights](https://www.supercalculator.top/es/insights) |
| **Cobertura multilingüe** | **6 idiomas** | `en` (predeterminado), `zh-CN`, `zh-TW`, `ja`, `fr`, `es` con rutas canónicas y `hreflang` | Selector de idioma |

---

## Hoja de ruta de publicaciones abiertas

Este repositorio coordina y enlaza los repositorios satélite distribuidos en **GitHub, Gitee, Hugging Face, ModelScope y Kaggle**:

- **Repositorios temáticos independientes**: generados a partir de los 16.968 informes Insights, con `README.md` multilingüe, `insights.md`, funciones puras `src/*.js` y `src/*.py`, `data/sample_cases.json`, `data/chart_data.json`, `preview.html` sin dependencias y `LICENSE`.
- **Habilidades para agentes IA (`SKILL.md`) y configuración MCP**: definiciones estándar para invocar cálculos deterministas desde agentes y flujos empresariales.
- **Conjuntos de datos reproducibles**: exportaciones CSV / JSONL verificadas para análisis y citación científica.
- **Muestras PDF auditables**: informes con marca de agua que ilustran la cadena S1–S8.

---

## Arquitectura y confianza

- **Motor Zero-Retention (sin estado)**: no almacena los datos de entrada del usuario en bases de datos del servidor.
- **Cadena de auditoría S1–S8**: registra *Entradas → Validación → Normalización SI → Constantes → Sustitución → Umbrales → Salida → Conclusión* con hashes SHA-256.
- **Respaldo normativo**: modelos alineados con normas internacionales y nacionales (ISO, GB/T, ASME, IEC, ASTM, NADCA, FAO y guías clínicas).
- **Núcleo gratuito**: cálculos en línea e informes PDF con marca de agua gratuitos; sostenido mediante PDF comerciales sin marca de agua y acceso MCP / API de alta concurrencia.

---

## Cómo citar

### Zenodo (DOI de archivo principal)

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
## Enlaces y licencia
Plataforma oficial: https://www.supercalculator.top/es

Explorar calculadoras: https://www.supercalculator.top/es/explore

Insights y normas: https://www.supercalculator.top/es/insights

Licencia: código y scripts bajo MIT License; documentación, taxonomía e índice normativo bajo CC-BY-4.0.

© 2026 TRANSCEND DATA LLC. Todos los derechos reservados.