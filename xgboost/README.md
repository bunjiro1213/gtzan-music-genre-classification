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

**Run it.** Upload `split_manifest.csv` from the repo root with Colab's Files panel (folder icon on the left), then run top to bottom. If no manifest is uploaded, the notebook creates one in `results/`; push that to the repo root so both models use the same split.

**Save the notebook back.** Use **File → Save a copy in GitHub**, with the same repo, branch and path, and a commit message. Note that **Ctrl+S only saves to Google Drive, not GitHub**.

**Commit the results.** Outputs are written to `results/` in the Colab runtime, which is wiped when the runtime resets. Download them from the Files panel, then commit them to `xgboost/results/` or `cnn/results/`.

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

Jupyter runs the notebook from its own folder (`xgboost/`), so it reads `split_manifest.csv` from the repo root and writes outputs to `xgboost/results/`. Your numbers can differ slightly from the Colab run. Report numbers for the paper from a single environment.

## What to commit / not commit

* **Commit:** notebooks, `split_manifest.csv`, metrics JSON, prediction CSVs, confusion-matrix PNGs, small saved models.
* **Don't commit:** the GTZAN dataset or its audio, `kaggle.json`, tokens. `.gitignore` covers these. The one exception is `custom_test/audio/`, the 30 songs the custom-test pipeline needs, which is why this repo must stay **private**.
