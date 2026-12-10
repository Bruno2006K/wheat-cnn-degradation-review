# Predictive degradation of CNNs with transfer learning under environmental variability in wheat leaf images: A systematic review

Supplementary material for the preprint by **Bruno Luis Angel Ordoñez Gonzales** and **Walter Cueva Chavez**
(Computer and Systems Engineering Program, Faculty of Engineering, Universidad Privada Antenor Orrego, Trujillo, Peru).

- **Preprint:** Zenodo — [10.5281/zenodo.25028688](https://doi.org/10.5281/zenodo.25028688)
- **Submitted to:** Computers and Electronics in Agriculture (not peer reviewed)

## Contents

```
README.md
LICENSE
data/
├── review_database.xlsx                  Full review database (Excel)
├── included_studies.csv                  The 46 included studies (Table B.1, English)
└── csv/                                  One CSV per sheet of the Excel file
    ├── 1_records_screened_308.csv        308 screened records, main columns only
    ├── 1_records_screened_308_full.csv   308 screened records, all 42 columns
    ├── 2_included_by_abstract_63.csv     63 records included after title/abstract screening
    ├── 3_included_full_text_46.csv       46 studies included after full-text reading
    ├── 4_search_strategy.csv             Search strategy and export counts per database
    ├── 5_protocol_PECO.csv               Review protocol (questions and PECO framework)
    └── 6_selection_criteria.csv          Screening and coding criteria
```

| Excel sheet | CSV | Rows | Description |
|---|---|---|---|
| `BD-ARTICULOS` | `1_records_screened_308*.csv` | 308 | Every screened record: source, bibliographic data, open-access verification, abstract, translated abstract, title/abstract coding of the five questions, decision and reason, and full-text coding. |
| `BD-ARTICULOS-RESUMEN` | `2_included_by_abstract_63.csv` | 63 | Records that passed title/abstract screening, with their coding. |
| `BD-ARTICULOS-CONTENIDO` | `3_included_full_text_46.csv` | 46 | Studies included in the synthesis, with the full-text evidence for each question and the contribution level (High / Medium). |
| `Estrategia de Busqueda` | `4_search_strategy.csv` | 17 | Databases, queries, exported files and record counts. |
| `Protocolo PECO` | `5_protocol_PECO.csv` | 17 | Research questions, PECO definitions, inclusion/exclusion and extraction plan. |
| `Criterio de Seleccion` | `6_selection_criteria.csv` | 20 | Criteria used for screening, open-access verification and coding. |

> **Note:** the database was built in Spanish, so column names and coding are in Spanish. The question columns P1–P5 in the database correspond to GQ and SQ1–SQ4 in the preprint. CSV files are UTF-8 encoded.

## Research questions

| ID | Question |
|---|---|
| GQ | What degree of predictive degradation is reported for CNN models with transfer learning applied to wheat leaf images under environmental variability, relative to ideal capture conditions? |
| SQ1 | Backbone architectures |
| SQ2 | Environmental perturbations |
| SQ3 | Data and pre-training |
| SQ4 | Evaluation metrics |

## Review workflow

| Stage | Records |
|---|---|
| Exported from ScienceDirect, Scopus, Web of Science and PubMed | 296 |
| Added from complementary search | 40 |
| Screened by title and abstract (after duplicate removal) | 308 |
| Assessed in full text | 63 |
| **Included in the synthesis** (2019–2026, Scimago-ranked journals) | **46** |

The exact database queries are listed in Appendix A of the preprint.

## Included studies (n = 46)

Ordered by contribution and author. "Questions answered" lists those the study answered with its own data.

| # | Study | Journal | Task | Questions answered | Contribution |
|---|---|---|---|---|---|
| 1 | Atanasov et al. (2025) | Applied Sciences | Segmentation | SQ1, SQ2, SQ4 | High |
| 2 | Hassan et al. (2024) | Alexandria Engineering Journal | Segmentation | GQ, SQ1, SQ2, SQ4 | High |
| 3 | Jiang et al. (2024) | Plants (Basel) | Detection | GQ, SQ3, SQ4 | High |
| 4 | Kaur et al. (2026) | Journal of the Saudi Society of Agricultural Sciences | Classification | GQ, SQ2, SQ4 | High |
| 5 | Long et al. (2023) | Plant Pathology | Classification | SQ1, SQ2, SQ3, SQ4 | High |
| 6 | Mao et al. (2026) | Nongye Gongcheng Xuebao/Transactions of the Chinese Society of Agricultural Engineering | Segmentation | GQ, SQ1, SQ4 | High |
| 7 | Schirrmann et al. (2021) | Frontiers in Plant Science | Classification | GQ, SQ2, SQ4 | High |
| 8 | Zenkl et al. (2025) | Computers and Electronics in Agriculture | Segmentation | SQ2, SQ3, SQ4 | High |
| 9 | Zhou et al. (2024) | Frontiers in Plant Science | Classification | GQ, SQ1, SQ2, SQ4 | High |
| 10 | Anwar et al. (2023) | Sensors | Segmentation | SQ3, SQ4 | Medium |
| 11 | Arslan et al. (2026) | Scientific Reports | Classification | SQ4 | Medium |
| 12 | Chen et al. (2025) | Frontiers in Plant Science | Classification | SQ3, SQ4 | Medium |
| 13 | Cheng et al. (2023) | Plants (Basel) | Detection | SQ1, SQ3, SQ4 | Medium |
| 14 | Dong et al. (2024) | Scientific Reports | Classification | SQ1, SQ3, SQ4 | Medium |
| 15 | Genaev et al. (2021) | Plants (Basel) | Classification | SQ3, SQ4 | Medium |
| 16 | Jiang et al. (2022) | Remote Sensing | Classification | SQ1, SQ3 | Medium |
| 17 | Jouini et al. (2024) | AgriEngineering | Classification | SQ1, SQ4 | Medium |
| 18 | Kumar et al. (2025) | Current Plant Biology | Classification | SQ3, SQ4 | Medium |
| 19 | Li et al. (2023) | Applied Sciences | Classification | SQ1, SQ4 | Medium |
| 20 | Li et al. (2025) | Agriculture (Switzerland) | Classification | SQ1, SQ3, SQ4 | Medium |
| 21 | Lin et al. (2019) | IEEE Access | Classification | SQ3, SQ4 | Medium |
| 22 | Liu et al. (2022) | Frontiers in Plant Science | Detection | — | Medium |
| 23 | Liu et al. (2024) | Plant Phenomics | Segmentation | SQ1, SQ4 | Medium |
| 24 | Mahmood et al. (2025) | Scientific Reports | Classification | SQ4 | Medium |
| 25 | Mathieu et al. (2024) | Plant Methods | Segmentation | SQ3, SQ4 | Medium |
| 26 | Mi et al. (2020) | Frontiers in Plant Science | Classification | SQ1, SQ4 | Medium |
| 27 | Nigam et al. (2025) | Frontiers in Plant Science | Classification | SQ1, SQ3, SQ4 | Medium |
| 28 | Önler and Köycü (2024) | Applied Sciences | Detection | SQ3, SQ4 | Medium |
| 29 | Pan et al. (2021) | Sensors | Segmentation | SQ1, SQ4 | Medium |
| 30 | Qian et al. (2025) | Agriculture (Switzerland) | Detection | SQ4 | Medium |
| 31 | Qiao et al. (2026) | Smart Agricultural Technology | Classification | SQ1, SQ4 | Medium |
| 32 | Qu et al. (2024) | IEEE Access | Detection | SQ4 | Medium |
| 33 | Shafi et al. (2023) | IEEE Access | Classification | SQ1, SQ4 | Medium |
| 34 | Tegegne et al. (2025) | Discover Applied Sciences | Classification | SQ1, SQ4 | Medium |
| 35 | Wen et al. (2023) | Life (Basel) | Classification | SQ1, SQ3, SQ4 | Medium |
| 36 | Wen et al. (2024) | Plants (Basel) | Classification | SQ1, SQ3, SQ4 | Medium |
| 37 | Xie et al. (2025) | Agronomy (Basel) | Classification | SQ1, SQ4 | Medium |
| 38 | Yang and Yao (2024) | Smart Agriculture (Zhihui Nongye) | Detection | SQ4 | Medium |
| 39 | Yao et al. (2023) | Open Life Sciences | Classification | SQ3, SQ4 | Medium |
| 40 | Yao et al. (2024) | IEEE Access | Detection | SQ4 | Medium |
| 41 | Yousafzai et al. (2025) | IEEE Access | Classification | SQ1, SQ3, SQ4 | Medium |
| 42 | Zang et al. (2025) | Frontiers in Plant Science | Segmentation | SQ4 | Medium |
| 43 | Zhang et al. (2019) | Remote Sensing | Classification | SQ4 | Medium |
| 44 | Zhang et al. (2021) | Remote Sensing | Segmentation | SQ4 | Medium |
| 45 | Zhang et al. (2022) | Frontiers in Plant Science | Classification | SQ1 | Medium |
| 46 | Zhong et al. (2025) | International Journal of Advanced Computer Science and Applications | Detection | SQ4 | Medium |

## How to cite

> Ordoñez Gonzales, B. L. A., & Cueva Chavez, W. (2026). *Predictive degradation of CNNs with transfer learning under environmental variability in wheat leaf images: A systematic review* [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.25028688

## License

The data in this repository are released under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE).
