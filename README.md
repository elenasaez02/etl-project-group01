# ETL Project – Spotify Dataset (Group 01)

ETL project in Databricks with the Kaggle dataset **"Spotify Dataset 1921-2020, 600k+ Tracks"**.
The data is loaded into a Bronze layer, cleaned and checked in a Silver layer and summarised in a Gold layer that answers two business questions.

Team: Montserrat Rodríguez-Pina, Elena Saez & Marta Albea · CUNEF Universidad

## 1. Input data

Three files from the Kaggle dataset:

| File | Content | Rows |
|---|---|---|
| `tracks.csv` | One row per track (20 columns) | 586,672 |
| `artists.csv` | One row per artist (id, followers, genres, name, popularity) | 1,162,095 |
| `dict_artists.json` | One JSON object with artist information | 1 |

They must be stored in a Unity Catalog volume: `/Volumes/workspace/etl_project/source_files/` (they are not included in this repository because of their size).

`dict_artists.json` is loaded in Bronze to keep a raw copy of the dataset, but it is not used in Silver or Gold.

## 2. Requirements

- Databricks Free Edition, catalog `workspace`.
- Compute: **Serverless** (General compute, not a SQL warehouse).
- Permission to create a schema and a volume.
- No extra libraries: only PySpark, which is already available in Databricks.

## 3. Setup (once)

1. Create the schema and the volume by running this in a notebook cell (Serverless compute):
   ```python
   spark.sql("CREATE SCHEMA IF NOT EXISTS workspace.etl_project")
   spark.sql("CREATE VOLUME IF NOT EXISTS workspace.etl_project.source_files")
   ```
2. Upload `tracks.csv`, `artists.csv` and `dict_artists.json` to the volume
   (Catalog → workspace → etl_project → source_files → Upload to this volume).
3. Import the notebooks from the `notebooks` folder into your workspace.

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

`01_bronze` and `02_silver` end with a summary table that should show the numbers of section 7. `03_gold` ends with the checks of its sections 4 and 5 (read back, joins, repeatability, evidence for the report).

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
| Gold | `gold_popular_profile` | One row per decade and popularity group (`most_popular` or `rest`): audio features, explicit tracks and artist followers. Answers: what do the most popular tracks have in common? |
| Gold | `gold_audio_by_decade` | One row per decade: average audio features. Answers: how have the audio features changed over time? |

## 7. Expected results

| Step | Result |
|---|---|
| Bronze | tracks 586,672 · artists 1,162,095 · dict_artists 1 (rows in file = rows read = rows saved) |
| Silver tracks | 586,672 accepted · 0 quarantined |
| Silver artists | 1,162,095 accepted · 0 quarantined |
| `track_artist_silver` | 757,170 rows |
| `gold_popular_profile` | 23 rows · 541,982 tracks used (44,690 left out: popularity 0) · 10.5% of them `most_popular` |
| `gold_audio_by_decade` | 12 rows · 586,672 tracks (all of them) |
| `03_gold`, section 2.10 | Independent check of table A: the tracks of each decade calculated with SQL from `tracks_silver` are the same as in the table |
| `03_gold`, section 3.6 | Years of the decade 2020: 2020 (13,937 tracks) and 2021 (6,281 tracks) |
| `03_gold`, section 4 | Joins: 757,170 rows before and after · 7,235 tracks (1.33%) without artist in `artists_silver` · both Gold tables have the expected rows and tracks (23 and 12 rows) |
| `03_gold`, section 5 | Evidence for the report: tracks with popularity 0 (44,690), formats of `release_date` (136,489 / 2,102 / 448,081), names with extra spaces (0 in tracks, 50 in artists) |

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

## 9. Quality checks (Gold)

| Check | Table | Type | If it fails |
|---|---|---|---|
| The Silver tables have the expected rows | all | completeness | stop (assert) |
| The joins do not change the number of rows (thresholds, artists, artist info) | `gold_popular_profile` | consistency | stop (assert) |
| Every track is in exactly one group (sum of `n_tracks` = tracks selected) | `gold_popular_profile` | completeness | stop |
| Tracks per decade calculated with SQL from `tracks_silver` = tracks per decade of the table | `gold_popular_profile` | independent validation | stop (assert) |
| No repeated (`decade`, `popularity_group`); every decade has `most_popular` | `gold_popular_profile` | uniqueness | stop |
| No missing or repeated decade, no empty value, `n_tracks` equal to `tracks_silver` per decade | `gold_audio_by_decade` | completeness, uniqueness, consistency | stop |
| Saved table has the rows and tracks that were built | both | consistency | stop (assert) |
| Expected rows (23 and 12) and expected tracks (541,982 and 586,672) after each run | both | repeatability | stop (assert) |

B-01 means that some artists that appear in `tracks.csv` are not in `artists.csv`. The tracks are kept, and in Gold the artist information is empty for those rows.

## 10. Running it again

Every notebook can be run again from the top:

- Bronze and Silver tables are saved with `overwrite` (Silver tables are dropped first), so running again does not duplicate rows.
- Each notebook reads the tables of the previous layer, never its own output.
- Gold tables are dropped and saved again with `overwrite`.
- Each notebook checks its row counts with `assert`. If a number does not match, the notebook stops with a message.
- To check repeatability, run `03_gold` with Run all twice. Both times section 4.3 must finish with "Both Gold tables have the expected numbers".

## 11. Decisions

- **Most popular**: tracks at or above the 90th percentile of popularity in their own decade (popularity is a snapshot, so old tracks have lower values than recent ones).
- **Popularity 0**: it is a valid value, but it does not say whether a track is popular, so those tracks are left out of `gold_popular_profile` and counted. They are kept in `gold_audio_by_decade`, which does not use popularity.
- **Several artists per track**: the artist data is reduced to one row per track (number of artists and the highest follower count) before joining, so no track is counted twice.
- **Tempo 0**: ignored in the averages (it is not a real tempo).
- **Tracks without artist data**: kept. `pct_with_followers` shows how reliable the follower averages are.

## 12. Loading strategy

All Gold and Silver tables use a full overwrite. The dataset is historical and static (it does not change between runs) and it is small (about 586,000 tracks), so rebuilding every table is fast, simple and always gives the same result. An incremental load would add complexity without any benefit.

## 13. What changed since Part 1

We rewrote Part 1 after the professor's feedback to make the project simpler to run and to understand. The final version uploaded to the repository changes the following:

- **Notebooks:** five notebooks became three (`01_bronze`, `02_silver`, `03_gold`). The missing `00_config (2)` and the `%run` calls are gone: each notebook has its own configuration.
- **Schema:** everything is saved in one schema (`etl_project`), not in two.
- **Quality rules:** 18 rules became 11 rules that the data can really fail or that the tables need.
- **Bridge table:** `track_artist_silver` no longer has the columns `artist_order` and `n_artists`.
- **Report figures:** every figure of the report now has an output in a notebook (see `03_gold`, section 5 and the sections named in the report).
- **Text:** Markdown cells were rewritten so they describe what the code does.
- **New in Part 2:** 03_gold with two Gold tables, independent validation, final checks and evidence.


## 14. Who did what

| Member | Contribution |
|---|---|
| Montserrat Rodríguez-Pina | Correction of Part 1 (`01_bronze` and `02_silver`), `gold_popular_profile` (section 2 of `03_gold`) and assembling `03_gold` |
| Elena Saez | `gold_audio_by_decade` (section 3 of `03_gold`) and cross-check of table A |
| Marta Albea | Final checks and evidence (sections 4 and 5 of `03_gold`), README and report |

## 15. Use of AI

We used Claude as a support tool during the whole project. We used it to understand concepts, to review our notebooks with the professor's feedback and notes, to suggest corrections to the Markdown text and the code and to help us draft and improve the README and this report. We asked it to keep to the techniques seen in class and to declare the few functions that are not from class. We did not accept its output without checking it: we ran all the notebooks in Databricks, compared every figure of the README and the report with the notebook outputs and decided ourselves the grain of the tables, the definition of "most popular" and the treatment of popularity 0.

## 16. Repository

```
notebooks/   01_bronze, 02_silver, 03_gold
README.md
Report_Final.pdf
AI_statement.pdf
```
