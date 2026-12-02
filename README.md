# Spotify ETL project · Part 1 (Bronze and Silver)

ETL course, CUNEF Universidad (professor: Sara Ventas). Group 1: Elena Saez, Marta Albea and Montserrat Rodríguez-Pina.

We build a reproducible Bronze / Silver / Gold pipeline in Databricks on the Kaggle dataset **Spotify Dataset 1921-2020, 600k+ Tracks**. This repository holds Part 1: the Bronze and Silver layers, the quality checks and the technical report.

## Data source

- Dataset: [Spotify Dataset 1921-2020, 600k+ Tracks](https://www.kaggle.com/datasets/yamaerenay/spotify-dataset-19212020-600k-tracks) (Kaggle). The license and usage terms are the ones published on that page.
- Files used: `tracks.csv`, `artists.csv` and `dict_artists.json`.
- The original files are **not** in this repository (they are large). Download them from Kaggle and upload them to the Databricks volume as explained below. The notebooks never modify them.

| File | Size | Records | What one record is |
|---|---|---|---|
| `tracks.csv` | 106.2 MiB | 586,672 | one track (20 columns) |
| `artists.csv` | 61.9 MiB | 1,162,095 | one artist (5 columns) |
| `dict_artists.json` | 317.2 MiB | 1 (the whole file, stored unparsed) | one JSON object: artist ids as keys, a list as each value |

Record counts are the ones obtained when running `01_bronze`. Sizes were read with `dbutils.fs.ls` and divided by 1024 × 1024.

## Notebooks and run order

Run them in this order, in the same Databricks workspace folder (`%run ./00_config` needs `00_config` next to the notebook that calls it).

| Order | Notebook | What it does | Status |
|---|---|---|---|
| 1 | `00_config` | Paths, schema and table names, provenance fields, ingestion time. The only notebook with values to edit. | Done |
| 2 | `01_bronze` | Creates one Bronze Delta table per source, with explicit schemas, file and ingestion metadata, reconciled counts and a parser failure report. | Done |
| 3 | Silver notebooks | Profiling, cleaning, keys, relationships and data dictionary (Marta and Montse). | Added to this table when they are in the repository |
| 4 | `04_quality` | Quality checks with failure counts, treatment and before/after summary (Elena). | Pending |

## How to run it

1. In Databricks, use a catalog and create a schema (this project uses catalog `workspace` and schema `etl_project`) and a volume inside it (`source_files`).
2. Upload `tracks.csv`, `artists.csv` and `dict_artists.json` to the volume (Catalog → your schema → volume → Upload).
3. Import the notebooks into one workspace folder. Their names must be exactly `00_config`, `01_bronze`, and so on.
4. Open `00_config` and edit **only** these two lines:
   - `SOURCE_DIR`: the volume folder, for example `/Volumes/workspace/etl_project/source_files`
   - `TARGET_SCHEMA`: the schema where the tables are saved, for example `etl_project`
5. Run `01_bronze` from top to bottom (it starts with `%run ./00_config`), then the next notebooks in the order above.

Everyone in the group must use the **same schema and table names**, because Silver and the quality checks read the Bronze tables by name. Each person runs the notebooks in their own workspace.

## Bronze tables

| Source | Bronze table | Columns |
|---|---|---|
| `tracks.csv` | `tracks_bronze` | the 20 source columns + `_source_file`, `_source_path`, `_ingested_at` |
| `artists.csv` | `artists_bronze` | the 5 source columns + the 3 provenance fields |
| `dict_artists.json` | `dict_artists_bronze` | `raw_json` (whole file as text) + the 3 provenance fields |

What Bronze does: explicit schema with every column as text (`StringType`), no cleaning, no duplicate removal, no conversion of dates or lists. The CSV reads use `FAILFAST`, so a malformed row stops the read instead of being dropped silently: the parser rejected 0 records in `tracks.csv` and `artists.csv`. For each CSV, the records in the file (counted independently with Python's `csv` module), the records read by Spark and the records saved in Bronze are equal.

`dict_artists.json` is stored unparsed, as one record, because Bronze keeps the source as it comes. Whether it adds anything beyond `artists.csv` is decided in Silver.

## Rerunning

Every Bronze table is written with `overwrite` (full load). Running a notebook again replaces the table with the complete load of the original file and a new `_ingested_at`; nothing is duplicated, and the original files are not touched. This policy is valid for a complete initial load; an incremental delivery would need another one (for example `append` or `MERGE`).

## Report

The technical report (PDF) is delivered with this repository. It contains the ETL flow diagram, the loading strategy and the justification of the storage format (Delta).

## AI use

The use of AI tools in this project is declared in the AI-use appendix that accompanies the report.
