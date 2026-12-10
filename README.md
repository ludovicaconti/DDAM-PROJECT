# Reputation disagreement on Google Maps — DDAM project 2026/27

Group project for *Distributed Data Analysis and Mining* (MSc Data Science and Business Informatics, University of Pisa).

We study **why some businesses attract highly polarised ratings** on Google Maps, using the *Google Local Data (2021)* reviews for Washington State and **PySpark**.

| # | question |
|---|---|
| A1 | Which kinds of businesses (category, price level) attract the most polarised ratings? |
| A2 | How does disagreement develop over time? |
| A3 | Do reviewer characteristics and geographic context go together with higher disagreement? |
| M1 | Do businesses fall into distinct rating profiles? (clustering: K-means vs. Bisecting K-means) |
| M2 | Can we predict whether a business is highly polarised without using its own ratings? (classification: 2 algorithms × 2 data versions + baselines) |

## Setup

Requirements: **Python 3.10+** and **Java 17+** (`java -version`).

```bash
git clone https://github.com/ludovicaconti/DDAM-PROJECT.git
cd DDAM-PROJECT
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m ipykernel install --user --name ddam --display-name "Python (DDAM)"
```

Open the notebooks with Jupyter Lab (`jupyter lab`) or VS Code, using the kernel **Python (DDAM)**.

Spark runs locally (`local[*]`). The driver memory is 8 GB in the final notebooks and 2 GB in the starter ones. You can change it before starting Jupyter, for example `export DDAM_DRIVER_MEMORY=4g`.

## Data

The data are **not** in this repository.
1. Download the course export from the course Teams channel:
   - `google_local_10m_starter.zip` (35 MB, about 7% of the reviews) for development;
   - `google_local_10m_full.zip` (529 MB, 10.2 M reviews) for the final results.
2. Unzip it in the repository root, so that the folder `google_local_10m/` sits next to the notebook folders.

The original source is the McAuley Lab, Google Local Data (2021), Washington 10-core shard:
<https://mcauleylab.ucsd.edu/public_datasets/gdrive/googlelocal/>.

## Two folders of notebooks

- `notebook_full_dataset/` contains the **final notebooks**, run on the full dataset (`DATASET = "full"`). All the numbers in the report come from here.
- `notebooks/` contains earlier versions of notebooks 01–05, set to the starter sample (`DATASET = "starter"`), which we used during development.

To reproduce the report, use `notebook_full_dataset/`. To switch dataset, change `DATASET` in the first code cell of a notebook.

## What to run, in order

Run 02 and 03 first: they save the clean data and the features that the other notebooks read. After that, 04 to 07 can run in any order.

| notebook | what it does | reads |
|---|---|---|
| `01_data_understanding` | first look at the data and list of the problems we found | raw data |
| `02_data_preparation` | cleaning: missing values, duplicates, invalid values | raw data |
| `03_feature_engineering` | review-level and business-level features, polarisation label | output of 02 |
| `04_data_analysis` | analytical questions A1, A2, A3 | output of 03 |
| `05_clustering` | M1: K-means vs. Bisecting K-means | output of 03 |
| `06_classification` | M2: logistic regression vs. decision tree, two data versions, baselines | output of 03 |
| `07_text_analysis` | text of the 1-star and 5-star reviews of polarised businesses | output of 03 (full) |

Notebook 07 exists only in `notebook_full_dataset/` and always reads the features of the full dataset, so it needs 02 and 03 run on the full data first.

Each notebook writes its results to `outputs/<number>_<name>_<dataset>/`. This folder is not on GitHub, running the notebooks recreates it.
