# Raw data

London Fire Brigade Incident Records, London Datastore, Open Government Licence v2.
Source page: https://data.london.gov.uk/dataset/london-fire-brigade-incident-records-em8xy

| File | Content |
|---|---|
| `lfb_incidents_2018_2023.parquet` | `LFB Incident data from 2018 - 2023.xlsx`, all 39 columns, values as text |
| `lfb_incidents_2024_2026.parquet` | `LFB Incident data from 2024 onwards.xlsx`, cut at 30 October 2026 |
| `meta.json` | Source, licence, period and size of the snapshot |

The original workbooks are 153 MB and 90 MB, above the file limit of GitHub, so the same records are kept as Parquet. LFB overwrites the second workbook every month. If the Parquet files are missing, the notebook downloads the workbooks again.

Contains public sector information licensed under the Open Government Licence v2.0.
