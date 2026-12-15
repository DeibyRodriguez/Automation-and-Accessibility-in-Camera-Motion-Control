# Automation and Accessibility in Camera Motion Control: reproducibility package

Data, scripts, tables and figures for the article *Automation and Accessibility in Camera Motion Control: Scientometric Analysis with Emphasis on Motorized Rigs (2015–2025)*, submitted to DecisionTech Review. The manuscript is `Sci_26_MotionCam_Camera_Motion_Control.docx`.

## Corpus
- Scopus: 144 records, 32 excluded on manual screening, 112 retained.
- Web of Science Core Collection: 44 records, 6 excluded, 38 retained.
- Merged with BibFusion (Britto, Robledo & Zuluaga, 2026) and preprocessed with MetricSci: 115 unique documents, 1,730 citations.

## Structure
| Folder | Contents |
|---|---|
| `Tables/` | Tables 1–3 of the article (.docx), with captions and notes. |
| `Scripts/Figures/` | The authors' analysis notebooks (.ipynb and .txt) for annual production, countries, journals and authors, built on the MetricSci/BibFusion workflow. |
| `Scripts/Tables/` | The authors' notebooks for the country and journal tables. |
| `Scripts/Final_outputs/` | Scripts that produce the published Figures 1–4 and Tables 1–3. They adapt the authors' notebooks (journal figure style, larger fonts, author identities merged by normalized name and ORCID, quartiles recomputed by ISSN and publication year) and were prepared with generative AI support, as stated in the article. |
| `Papers/` | `corpus_115_documents.csv`: the 115 analysed documents with DOI (no full texts, publisher copyright). |
| `Figures/figure 1` … `figure 4` | Figures as published (300 dpi). |
| `Data/data raw/` | **Empty on purpose**: Scopus/WoS exports cannot be redistributed and the SCImago file exceeds GitHub's size limit. Its README explains what to place there. |
| `Data/data cleaned/` | BibFusion/MetricSci workbook (`user_data_template.xlsx`, abstracts removed), the 32 excluded Scopus records with reasons, and dropped author signatures. |
| `Data/data tidyed/` | Analysis-ready tables (countries, sources, quartiles per document, author networks), summary numbers and `figures_check.json`. |

## Reproducing
To reproduce the published outputs, open the notebooks in `Scripts/Final_outputs/` in Jupyter or Google Colab and run them from that folder. Each notebook installs its dependencies, writes the script and runs it on `Data/data cleaned/user_data_template.xlsx`. Figures 1–4 regenerate identically from the files in this repository (fixed `PYTHONHASHSEED=6`). `Tables_Indicators_SCImago` also needs the raw exports and `scimago.csv` in `Data/data raw/`.
