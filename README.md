# When the alarm is not a fire: cutting automatic false alarm call-outs at London Fire Brigade

**Enterprise Analytics (ISYS6933003), Final Exam (UAS) take-home project**

| | |
|---|---|
| **Name** | Kingbert Novrian Suwono |
| **NIM** | 2802434655 |
| **Class** | LA18 |
| **Report** | [PDF](report/Report_2802434655_Kingbert_Novrian_Suwono.pdf), [Word](report/Report_2802434655_Kingbert_Novrian_Suwono.docx) |
| **Notebook** | [`notebook/2802434655_analysis.ipynb`](notebook/2802434655_analysis.ipynb), [open in Colab](https://colab.research.google.com/github/afterveils/uas-2802434655-lfb-false-alarms/blob/main/notebook/2802434655_analysis.ipynb) |
| **Slides** | [PowerPoint, 8 slides](presentation/Presentation_2802434655_Kingbert_Novrian_Suwono.pptx) |

## Case summary

From November 2025 to October 2026, London Fire Brigade (LFB) attended 50,211 automatic fire alarms where there was no fire. That is 33.7% of its 149,096 incidents and 42.9% of its engine turnouts. Since 29 October 2024 LFB no longer attends automatic alarms in most commercial buildings between 07:00 and 20:30 unless a person confirms a fire. This project takes the view of the Assistant Commissioner for Prevention and Protection, who has to decide which buildings and hours come next. The 2024 policy cut call-outs by 64.9% where it applies, but homes and other buildings where people sleep grew by 14.8%, so the total fell only 4.6%. Without a new rule LFB can expect about 52,758 alarm call-outs in the next 12 months. An integer program selects 11 response rules that save about 11,067 engine turnouts a year, 10.3% of all alarm turnouts, within the fire risk LFB accepted in 2024. The report recommends a six-month pilot in sheltered housing and care homes.

![Data pipeline](pipeline/data_pipeline.png)

## Dataset

| | |
|---|---|
| **Dataset** | London Fire Brigade Incident Records, London Datastore |
| **URL** | https://data.london.gov.uk/dataset/london-fire-brigade-incident-records-em8xy |
| **License** | [Open Government Licence v2.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/2/) |
| **Period used** | 1 January 2018 to 30 October 2026, downloaded on 13 December 2026 |
| **Size** | 1,068,538 incidents and 39 columns. The cleaned table keeps every incident and has 22 columns |

Contains public sector information licensed under the Open Government Licence v2.0.

## Key questions

| # | Type | Question |
|---|---|---|
| KQ1 | Descriptive | How much of LFB's workload comes from automatic false alarms, and what did the October 2024 policy change? |
| KQ2a | Predictive | How many alarm call-outs should LFB expect over the next 12 months if nothing changes? |
| KQ2b | Predictive | When an alarm comes in, how likely is it to be a real fire, given what is known at that moment? |
| KQ3 | Prescriptive | Which premises and hours should get a lighter first response next, so that the most engine turnouts are saved within a fire risk LFB has already accepted? |

## Dashboard (public, no login)

- **Interactive HTML:** https://afterveils.github.io/uas-2802434655-lfb-false-alarms/ (source: [`dashboard/dashboard.html`](dashboard/dashboard.html), also works offline)
- **Power BI (Publish to web):** https://app.powerbi.com/view?r=eyJrIjoiNjA3NWFkN2UtMzEyYS00NWFhLWE2ZGEtMmMwODFkNzgwODdiIiwidCI6IjM0ODViOTYzLTgyYmEtNGE2Zi04MTBmLWI1Y2MyMjZmZjg5OCIsImMiOjEwfQ%3D%3D (source: [`dashboard/LFB_False_Alarms.pbix`](dashboard/LFB_False_Alarms.pbix))
- **Screenshots:** [`dashboard/screenshots/`](dashboard/screenshots/)

| Power BI page | HTML section | Answers |
|---|---|---|
| Workload | How much work do automatic false alarms cause? | KQ1 |
| 2024 policy | What did the October 2024 policy change? | KQ1 |
| Forecast and fire risk | How many alarm call-outs should the Brigade expect next year? Which alarms are likely to be a real fire? | KQ2a, KQ2b |
| Response plan | Which buildings should get a lighter first response next? | KQ3 |

## Repository structure

```
uas-2802434655-lfb-false-alarms/
├── README.md
├── index.html                  # GitHub Pages entry, opens dashboard/dashboard.html
├── requirements.txt            # every library with its version
├── report/                     # final report, Word and PDF
├── notebook/
│   ├── 2802434655_analysis.ipynb
│   └── figures/                # figures used in the report
├── dashboard/
│   ├── dashboard.html          # interactive version, one file
│   ├── template.html           # page layout, filled with data by the notebook
│   ├── LFB_False_Alarms.pbix
│   └── screenshots/
├── data/
│   ├── raw/                    # LFB records as Parquet, values unchanged
│   └── processed/              # cleaned table, and powerbi/ with 17 CSV tables for both dashboards
├── pipeline/
│   └── data_pipeline.png
└── presentation/               # slides with speaker notes
```

## How to run the notebook

**Google Colab**

1. Open the [notebook in Colab](https://colab.research.google.com/github/afterveils/uas-2802434655-lfb-false-alarms/blob/main/notebook/2802434655_analysis.ipynb).
2. Choose **Runtime > Run all**. The first code cell clones this repository and installs the libraries Colab does not have. A full run takes about 5 minutes.

**Local computer** (Python 3.13)

```bash
git clone https://github.com/afterveils/uas-2802434655-lfb-false-alarms.git
cd uas-2802434655-lfb-false-alarms
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cd notebook
jupyter nbconvert --to notebook --execute --inplace 2802434655_analysis.ipynb
```

You can also open the notebook in Jupyter or VS Code and choose **Restart & Run All**. It uses relative paths and a fixed random seed. A run rewrites the tables in `data/processed/`, the figures, `dashboard/dashboard.html` and `requirements.txt`. The forecast can differ by one call-out between computers because of rounding in the optimizer.

The original LFB workbooks are 153 MB and 90 MB, above GitHub's file limit, so `data/raw/` holds the same records as Parquet. If those files are missing, the notebook downloads the workbooks again. LFB updates the second workbook every month, and the notebook cuts it at 30 October 2026.

## AI use statement

Claude Code with the model Claude Opus 5.5 (Anthropic) was used to compare candidate datasets, write and run the notebook code, build both dashboards and the pipeline diagram, and draft the report, the slides and this README. No data was generated by AI. Every figure comes from the published LFB records and can be reproduced with the notebook. Appendix A of the report lists the tasks, example prompts and what was changed after checking.
