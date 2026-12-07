# DS 340: GTZAN Music Genre Classification

Aidan Yu & Bunjiro Yamada, Boston University DS 340 final project (due Dec 8, 2026).

We classify songs into the ten GTZAN genres and compare two models on **the same song-level test split**:

| Model | Owner | Input | Notebook |
|---|---|---|---|
| Mel-spectrogram CNN (PyTorch) | Bunjiro | log-mel spectrograms of 3-second windows, probabilities averaged per song | `cnn/` |
| XGBoost baseline | Aidan | the 57 hand-engineered features in GTZAN's `features_30_sec.csv` (one row per song) | `xgboost/GTZAN_XGBoost_Baseline.ipynb` |

Dataset: [GTZAN on Kaggle](https://www.kaggle.com/datasets/andradaolteanu/gtzan-dataset-music-genre-classification). It is downloaded with `kagglehub` inside each notebook and is **not** stored in this repo.

## Repo layout

```
split_manifest.csv      canonical song-level split shared by BOTH models (filename,label,split)
requirements.txt        pinned package versions (for running locally)
xgboost/
  GTZAN_XGBoost_Baseline.ipynb
  results/              committed outputs: metrics, predictions, confusion matrices, saved model
cnn/                    Bunjiro's CNN notebook(s) and results
```

## The shared split (`split_manifest.csv`)

* Split is by **original song**: stratified 64% train / 16% val / 20% test, `random_state=42`, songs sorted by filename first.
* `jazz.00054.wav` is excluded because its audio file can't be opened, which leaves 999 songs (639 / 160 / 200).
* Every 3-second window inherits its song's split. Songs not in the manifest are skipped, not assigned a default split.
* Both notebooks **load** this file and never regenerate it. If it ever has to change, both models are retrained.
* Not artist-aware: GTZAN has reported duplicates and artist overlap, which we haven't corrected for.

## Workflow: GitHub for files, Colab for running

**Open a notebook in Colab.** Use Colab's **File → Open notebook → GitHub** tab (tick *Include private repos* the first time), or a direct link:

```
https://colab.research.google.com/github/OWNER/REPO/blob/main/xgboost/GTZAN_XGBoost_Baseline.ipynb
```

**Run it.** Section 1 clones this repo into the Colab runtime so the notebook can read `split_manifest.csv`.
* Set `GITHUB_REPO` in section 1.
* If the repo is private, create a GitHub **fine-grained token** with read-only access to this repo only, and add it in Colab's **Secrets** panel (🔑) as `GITHUB_TOKEN`. Never paste a token into a cell.

**Save the notebook back.** Use **File → Save a copy in GitHub**, with the same repo, branch and path, and a commit message. Note that **Ctrl+S only saves to Google Drive, not GitHub**.

**Commit the results.** Colab saves outputs to Google Drive (`MyDrive/DS340_GTZAN/...`). Copy the small result files into `xgboost/results/` or `cnn/results/` and commit them from a laptop clone.

Rules that keep this from going wrong:
* **One owner per notebook.** "Save a copy in GitHub" overwrites; it doesn't merge. Aidan edits `xgboost/`, Bunjiro edits `cnn/`.
* **Re-open from GitHub at the start of each session**, so you're not working on a stale copy.
* **Don't put the git clone inside Google Drive or OneDrive.** Cloud sync can corrupt the `.git` folder.

## Running locally (optional)

```
git clone https://github.com/OWNER/REPO.git
cd REPO
pip install -r requirements.txt
jupyter notebook
```

The notebook detects that it's not in Colab. It finds the repo root itself and writes outputs to `xgboost/results/`. Your numbers can differ slightly from the Colab run. Report numbers for the paper from a single environment.

## What to commit / not commit

* **Commit:** notebooks, `split_manifest.csv`, metrics JSON, prediction CSVs, confusion-matrix PNGs, small saved models.
* **Don't commit:** the dataset or any audio, `kaggle.json`, tokens. `.gitignore` covers these.
