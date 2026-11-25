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
git clone <repository-url>
cd <repository-folder>
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m ipykernel install --user --name ddam --display-name "Python (DDAM)"
```

Open the notebooks with Jupyter Lab (`jupyter lab`) or VS Code, using the kernel **Python (DDAM)**.

The Spark session uses `local[*]` and 2 GB of driver memory by default. Override them with environment variables if needed, for example `export DDAM_DRIVER_MEMORY=4g`.

## Data

The data are **not** in this repository: the terms of use do not allow redistributing them.

1. Download the course export from the course Teams channel:
   - `google_local_10m_starter.zip` (35 MB, about 7% of the reviews) for development;
   - `google_local_10m_full.zip` (529 MB, 10.2 M reviews) for the final results.
2. Unzip it in the repository root, so that the folder `google_local_10m/` sits next to `notebooks/`.

The original source is the McAuley Lab, Google Local Data (2021), Washington 10-core shard:
<https://mcauleylab.ucsd.edu/public_datasets/gdrive/googlelocal/>.

In each notebook, `DATASET = "starter"` or `"full"` selects the data.

## What to run, in order

| notebook | content | status |
|---|---|---|
| `notebooks/01_data_understanding.ipynb` | dataset description, project questions, exploratory analysis, list of observed issues | done (starter) |
| `notebooks/02_data_preparation.ipynb` | quality assessment and cleaning | in progress (starter) |
| `notebooks/03_feature_engineering.ipynb` | preprocessing and feature engineering | in progress (starter) |
| `notebooks/04_analysis.ipynb` | analytical questions A1–A3 | to do |
| `notebooks/05_learning.ipynb` | clustering (M1) and classification (M2) | to do |

Outputs are written to `outputs/` (not versioned: run the notebooks to regenerate them).

## Citation

If you use the data, cite the dataset authors:

- Jiacheng Li, Jingbo Shang, Julian McAuley. *UCTopic: Unsupervised Contrastive Learning for Phrase Representations and Topic Mining.* ACL 2022.
- An Yan, Zhankui He, Jiacheng Li, Tianyang Zhang, Julian McAuley. *Personalized Showcases: Generating Multi-Modal Explanations for Recommendations.* SIGIR 2023.
