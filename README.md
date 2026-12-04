# Spotify ETL project · Part 1 (Bronze and Silver)

ETL course, CUNEF Universidad (professor: Sara Ventas). Group 1: Elena Saez, Marta Albea and Montserrat Rodríguez-Pina.

We build a reproducible Bronze / Silver / Gold pipeline in Databricks on the Kaggle dataset **Spotify Dataset 1921-2020, 600k+ Tracks**. This repository holds Part 1: the Bronze and Silver layers, the quality checks and the technical report. Gold and the loading strategy are covered in Part 2.

## Data source

- Dataset: [Spotify Dataset 1921-2020, 600k+ Tracks](https://www.kaggle.com/datasets/yamaerenay/spotify-dataset-19212020-600k-tracks) (Kaggle). The license and usage terms are the ones published on that page.
- Accessed on: **02/12/2026**.
- Files used: `tracks.csv`, `artists.csv` and `dict_artists.json`.
- The original files are **not** in this repository (they are large). Download them from Kaggle and upload them to the Databricks volume as explained below. The notebooks never modify them.

| File | Size | Records | What one record is |
|---|---|---|---|
| `tracks.csv` | 106.2 MiB | 586,672 | one track (20 columns) |
| `artists.csv` | 61.9 MiB | 1,162,095 | one artist (5 columns) |
| `dict_artists.json` | 317.2 MiB | 1 (the whole file, stored unparsed) | one JSON object: artist ids as keys, a list as each value |

Record counts are the ones obtained when running `01_bronze`. Sizes were read with `dbutils.fs.ls` and divided by 1024 × 1024.

## Requirements

- A Databricks workspace (Databricks Free Edition is enough). Spark and Delta come with it; no extra libraries need to be installed. The notebooks also use Python's standard library (`csv`, `ast`, `uuid`, `datetime`).
- Permission to create a schema and a volume in a catalog (this project uses catalog `workspace`) and to upload files to the volume.

## Notebooks and run order

Run them in this order, in the same Databricks workspace folder (`%run ./00_config` needs `00_config` next to the notebook that calls it).

| Order | Notebook | What it does | Status |
|---|---|---|---|
| 1 | `00_config` | Paths, schema and table names, provenance fields, ingestion time. The only notebook with values to edit. | Done |
| 2 | `01_bronze` | Creates one Bronze Delta table per source, with explicit schemas, file and ingestion metadata, reconciled counts and a parser failure report. | Done |
| 3 | `02_silver_tracks` | Profiling, cleaning and quality rules R-01 to R-10 for tracks. Creates `tracks_silver`, its quarantine, exceptions and quality log. | Done | 
| 4 | `03_silver_artists` | Profiling, cleaning and quality rules A-01 to A-05 for artists. Creates `artists_silver`, its quarantine, exceptions and quality log, and the bridge tables `track_artist_silver` and `artist_genre_silver`. | Done | 
| 5 | `04_quality` | Key checks (K-01, K-02), relationship check B-01, bridge consistency checks, summary of the 18 rules, and before/after summary. | Done | 

`02_silver_tracks` must run before `03_silver_artists`, because the bridge table is built from the artist ids of `tracks_silver`. `04_quality` runs last.

## How to run it

1. In Databricks, use a catalog and create a schema (this project uses catalog `workspace` and schema `etl_project`) and a volume inside it (`source_files`).
2. Upload `tracks.csv`, `artists.csv` and `dict_artists.json` to the volume (Catalog → your schema → volume → Upload).
3. Import the notebooks into one workspace folder. Their names must be exactly `00_config`, `01_bronze`, `02_silver_tracks`, `03_silver_artists` and `04_quality`.
4. Open `00_config` and edit **only** these two lines:
   - `SOURCE_DIR`: the volume folder, for example `/Volumes/workspace/etl_project/source_files`
   - `TARGET_SCHEMA`: the schema where the tables are saved, for example `etl_project`
5. Run each notebook from top to bottom (each one starts with `%run ./00_config`), in the order of the table above.

Everyone in the group must use the **same schema and table names**, because each notebook reads the tables of the previous one by name. Each person runs the notebooks in their own workspace.

## Tables

| Layer | Tables |
|---|---|
| Bronze | `tracks_bronze`, `artists_bronze`, `dict_artists_bronze` |
| Silver, tracks | `tracks_silver`, `tracks_silver_quarantine`, `tracks_silver_exceptions`, `tracks_silver_quality_log` |
| Silver, artists | `artists_silver`, `artists_silver_quarantine`, `artists_silver_exceptions`, `artists_silver_quality_log` |
| Silver, bridges | `track_artist_silver`, `artist_genre_silver`, `track_artist_silver_exceptions` |

## Bronze

| Source | Bronze table | Columns |
|---|---|---|
| `tracks.csv` | `tracks_bronze` | the 20 source columns + `_source_file`, `_source_path`, `_ingested_at` |
| `artists.csv` | `artists_bronze` | the 5 source columns + the 3 provenance fields |
| `dict_artists.json` | `dict_artists_bronze` | `raw_json` (whole file as text) + the 3 provenance fields |

What Bronze does: explicit schema with every column as text (`StringType`), no cleaning, no duplicate removal, no conversion of dates or lists. The CSV reads use `FAILFAST`, so a malformed row stops the read instead of being dropped silently: the parser rejected 0 records in `tracks.csv` and `artists.csv`. For each CSV, the records in the file (counted independently with Python's `csv` module), the records read by Spark and the records saved in Bronze are equal.

`dict_artists.json` is stored unparsed, as one record, because Bronze keeps the source as it comes. It is not used in Silver: it has no genres, followers or popularity, and neither business question needs it.

## Silver and quality

- `tracks_silver` (586,672 rows) and `artists_silver` (1,162,095 rows) keep every Bronze record: nothing was quarantined or removed in this load.
- The bridge tables turn the list-like columns into rows: `track_artist_silver` (757,170 rows) and `artist_genre_silver` (468,680 rows). Song counts must come from `tracks_silver` (distinct `track_id`), never from the bridge rows, which overstate songs by 29.1%.
- 18 quality rules cover completeness, validity, uniqueness, domain and relationships. Records that fail a warning rule are kept and flagged; records that fail a blocking rule go to quarantine; a fail-fast rule stops the run. Results and the before-and-after summary are in `02_silver_tracks`, `03_silver_artists` and `04_quality`, and in the report.
- Two techniques of `03_silver_artists` are not in the practice sessions (`posexplode` and `ast.literal_eval`) and are declared in the notebook where they are used.

## Rerunning

Every table is written with `overwrite`. Running a notebook again replaces its tables with a complete new result; nothing is duplicated, and the original files are not touched. The Bronze tables get a new `_ingested_at` and the Silver tables a new `silver_run_id`. This policy is valid for a complete initial load; an incremental delivery would need another one (for example `append` or `MERGE`). To repeat the whole run safely, run the notebooks again in the order above.

## Report

The technical report (PDF) is delivered with this repository. It contains the ETL flow diagram, the loading strategy, the Silver and quality decisions, the risks and limitations, and the data dictionaries (appendices).

## Contribution record

| Member | Notebooks | Report |
|---|---|---|
| Elena Saez | `00_config`, `01_bronze` | Sections 1 to 5 (context, sources, ETL design, Bronze) |
| Marta Albea | `02_silver_tracks` | Section 6 (preparation of `tracks_silver`) and Appendix A |
| Montserrat Rodríguez-Pina | `03_silver_artists`, `04_quality` | Sections 7 and 8, the B-01 analysis, and Appendix B |

## AI use

The use of AI tools in this project is declared in the AI-use appendix delivered with Part 2.
