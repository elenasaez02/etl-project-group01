# ETL Project – Spotify Dataset (Group 01)

ETL project in Databricks with the Kaggle dataset **"Spotify Dataset 1921-2020, 600k+ Tracks"**.
The data is loaded into a Bronze layer, cleaned and checked in a Silver layer and (in Part 2) summarised in a Gold layer.

Team: Montserrat Rodríguez-Pina, Elena Saez & Marta Albea · CUNEF Universidad · 

## 1. Input data

Three files from the Kaggle dataset:

| File | Content | Rows |
|---|---|---|
| `tracks.csv` | One row per track (20 columns) | 586,672 |
| `artists.csv` | One row per artist (id, followers, genres, name, popularity) | 1,162,095 |
| `dict_artists.json` | One JSON object with artist information | 1 |

They must be stored in a Unity Catalog volume: `/Volumes/workspace/etl_project/source_files/`
(they are not included in this repository because of their size).

`dict_artists.json` is loaded in Bronze to keep a raw copy of the dataset, but it is not used in Silver or Gold.

## 2. Requirements

- Databricks Free Edition, catalog `workspace`.
- Compute: **Serverless** (General compute, not a SQL warehouse).
- Permission to create a schema and a volume.
- No extra libraries: only PySpark, which is already available in Databricks.

## 3. Setup (once)

1. Create the schema and the volume (in a notebook cell or in the SQL editor):
   ```sql
   CREATE SCHEMA IF NOT EXISTS workspace.etl_project;
   CREATE VOLUME IF NOT EXISTS workspace.etl_project.source_files;
   ```
2. Upload `tracks.csv`, `artists.csv` and `dict_artists.json` to the volume
   (Catalog → workspace → etl_project → source_files → Upload to this volume).
3. Import the notebooks from the `notebooks/` folder into your workspace.

## 4. What to configure

Only the first code cells of each notebook (section `0. Configuration`):

| Variable | Value used | Meaning |
|---|---|---|
| `SOURCE_DIR` | `/Volumes/workspace/etl_project/source_files` | Folder with the three original files |
| `TARGET_SCHEMA` | `etl_project` | Schema where all tables are saved |

The catalog is read from the session. Table names are defined in the same cells. The configuration cells are the same in every notebook, so if a value changes it must be changed in all of them.

## 5. Run order

Open each notebook, connect to Serverless and click **Run all**, in this order:

1. `01_bronze`
2. `02_silver`
3. `03_gold` 

Each notebook ends with a summary table that should show the numbers.

## 6. Tables created

| Layer | Table | Content |
|---|---|---|
| Bronze | `tracks_bronze`, `artists_bronze` | Raw copy of each CSV, all columns as text, plus `_source_file`, `_source_path`, `_ingested_at` |
| Bronze | `dict_artists_bronze` | The JSON file as one text value (`raw_json`), plus the same three columns |
| Silver | `tracks_silver` | Clean tracks with correct types |
| Silver | `tracks_quarantine` | Tracks that fail a blocking rule (empty in this dataset) |
| Silver | `artists_silver` | Clean artists with correct types |
| Silver | `artists_quarantine` | Artists that fail a blocking rule (empty in this dataset) |
| Silver | `track_artist_silver` | One row per (track, artist) |

## 7. Expected results

| Step | Result |
|---|---|
| Bronze | tracks 586,672 · artists 1,162,095 · dict_artists 1 (rows in file = rows read = rows saved) |
| Silver tracks | 586,672 accepted · 0 quarantined |
| Silver artists | 1,162,095 accepted · 0 quarantined |
| `track_artist_silver` | 757,170 rows |

## 8. Quality checks (Silver)

| Rule | Check | Type | If it fails | Result |
|---|---|---|---|---|
| T-01 | `track_id` is not null | completeness | quarantine | 0 |
| T-02 | `popularity` between 0 and 100 | validity | quarantine | 0 |
| T-03 | `duration_ms` > 0 | validity | quarantine | 0 |
| T-04 | `name` is not null | completeness | warning | 71 |
| T-05 | `tempo` > 0 | domain | warning | 328 |
| T-06 | `track_id` is unique | uniqueness | stop (assert) | 0 duplicates |
| A-01 | `artist_id` is not null | completeness | quarantine | 0 |
| A-02 | `popularity` between 0 and 100 | validity | quarantine | 0 |
| A-03 | `followers` is not null | completeness | warning | 11 |
| A-04 | `artist_id` is unique | uniqueness | stop (assert) | 0 duplicates |
| B-01 | every `artist_id` in `track_artist_silver` exists in `artists_silver` | relationship | warning | 26,224 rows (3.46%), 16,728 ids |

Also in every table: accepted rows + quarantined rows = input rows.

B-01 means that some artists that appear in `tracks.csv` are not in `artists.csv`. The tracks are kept, and in Gold the artist information is empty for those rows.

## 9. Running it again

Every notebook can be run again from the top:

- Bronze and Silver tables are saved with `overwrite` (Silver tables are dropped first), so running again does not duplicate rows.
- Each notebook reads the tables of the previous layer, never its own output.
- Each notebook checks its row counts with `assert`. If a number does not match, the notebook stops with a message.

## 10. Repository

```
notebooks/   01_bronze, 02_silver, 03_gold
README.md
```
