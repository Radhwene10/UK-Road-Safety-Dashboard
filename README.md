# UK Road Safety: who is at risk, when, and where?

A two-page Power BI dashboard on five years of police-reported road collisions in Great Britain (2021 to 2025), with a Python script that cleans the raw data.

Final project for *Data Visualization and Dashboard Design*, Tunis Business School, University of Tunis, 2026/27.

![Who and when page](images/who-and-when.png)

![Where and why page](images/where-and-why.png)

*Screenshots show 2024.*

## Questions and findings

The dashboard is designed for road-safety planners. Its main measure is the **KSI rate**: the share of casualties who were killed or seriously injured.

| Question | Finding |
|---|---|
| Is road safety improving? | Partly. Deaths fell from 1,711 (2022) to 1,538 (2025), but the KSI rate rose from 19.4% (2021) to 22.9% (2025). Part of that rise comes from a change in how police record injuries. |
| Who is most likely to be seriously hurt? | In 2025, the KSI rate was 38.6% for motorcyclists, 31.0% for pedestrians and 26.8% for cyclists, against 16.3% for car occupants. |
| When are collisions most severe? | At night. The 2025 KSI rate was about 25% to 32% between 22:00 and 05:00, against 18% to 22% on weekday mornings. |
| Where, and why? | In 2025, the KSI rate was 29.8% on 60 mph roads against 22.0% on 30 mph roads, and 25.6% in rural areas against 21.3% in urban areas. |

## Data

The data is **not included in this repository** because the files are too large (about 2.1 million rows in total).

**Download it here:** [Road Safety Data, UK Department for Transport](https://www.data.gov.uk/dataset/road-accidents-safety-data)

| File | One row is | Rows |
|---|---|---|
| `dft-road-casualty-statistics-collision-last-5-years.csv` | One collision | 513,801 |
| `dft-road-casualty-statistics-vehicle-last-5-years.csv` | One vehicle | 937,265 |
| `dft-road-casualty-statistics-casualty-last-5-years.csv` | One casualty | 652,821 |

This project used the files covering 1 January 2021 to 31 December 2025. The DfT updates the "last 5 years" files, so a later download may cover different years and give different results.

## How it works

```
Raw CSVs  ->  ETL/main.py  ->  Cleaned CSVs  ->  Power Query  ->  Data model + DAX  ->  Dashboard
```

`ETL/main.py` keeps the needed columns, replaces `-1` with blanks in numeric fields, converts dates, and turns codes into labels using the DfT data guide.

The Power BI model has three fact tables (collisions, vehicles, casualties), a date table, a location table and 11 DAX measures. Total casualties and deaths for 2024 match the DfT annual report.

![Power BI data model with three fact tables and two dimension tables](images/Data-model.png)

## Run the cleaning script

1. Install Python 3, then the dependencies:

   ```
   pip install -r requirements.txt
   ```

2. Download the three CSV files and put them in the `ETL` folder. Keep the file names shown above.

3. Run the script from the `ETL` folder:

   ```
   cd ETL
   python main.py
   ```

The cleaned files are saved in `ETL/cleaned`. To clean one table only, add for example `--table collision`.

## Open the dashboard

Download the `.pbix` file from this repository's **Releases** page and open it in Power BI Desktop. To refresh the data, first point each query to your own cleaned CSV files in **Transform data > Data source settings**.

## Known limitations

- The KSI rate uses severity as reported by the police. The DfT headline figure uses adjusted severity, which is better for comparing years (2024: 21.6% here, about 23.0% from the DfT).
- 2021 is the first year in the data, so its year-on-year comparisons are not meaningful.

The full list is in the [process document](docs/UK_Road_Safety_M4_Process_Document.pdf).

## Team

Every member worked on every stage. Each one also led an area:

| Member | Lead area |
|---|---|
| Radhwene Ayari | Data cleaning (Python) |
| Jasser Sghaier | Data model |
| Khouloud Gabsi | Dashboard development |
| El Mouayed Belleh Chakir | Report and presentation |

Instructor: Ghada Ben Belgacem

## Documents

- [Process document (PDF)](docs/UK_Road_Safety_M4_Process_Document.pdf)
- [Presentation (PPTX)](docs/UK_Road_Safety_M4_Presentation.pptx)

## Data licence

Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). Source: UK Department for Transport.
