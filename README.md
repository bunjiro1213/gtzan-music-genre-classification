# GTZAN Music Genre Classification

Aidan Yu and Bunjiro Yamada · Boston University DS 340 final project

This project compares a PyTorch CNN and an XGBoost baseline on the same 200 GTZAN test songs. Both models use the song-level split in [`split_manifest.csv`](split_manifest.csv). The project also evaluates both models on 30 additional songs.

## Review the submitted results

You can review the saved notebook outputs and CSVs without installing anything or retraining either model.

- [Model comparison](Model_Comparison.ipynb) shows test metrics, per-genre recall, and confusion matrices. The submitted song-level test accuracies are **82.5% for CNN v2** and **68.5% for XGBoost**.
- [XGBoost results](xgboost/results/) contains metrics, predictions, and confusion matrices from the Colab run used in the paper. A local rerun reached 70.5% test accuracy. Its outputs appear in the saved baseline notebook, and its model is the one used for the custom-song evaluation.
- [Custom-song summary](custom_test/results/custom_test_summary.csv) and [per-song predictions](custom_test/results/custom_test_predictions.csv) show how the saved models performed on the 30 additional songs.

## Rerun the model comparison in Colab

1. From a local copy of this repository, open [`Model_Comparison.ipynb`](Model_Comparison.ipynb) in Google Colab.
2. Make a copy of [`cnn_v2_test_predictions (1).csv`](cnn_v2_test_predictions%20%281%29.csv) named exactly `cnn_v2_test_predictions.csv`. Keep the name of [`xgb_predictions_test.csv`](xgboost/results/xgb_predictions_test.csv) as provided.
3. Run the notebook from top to bottom. When the upload prompt appears, select both CSVs. The notebook should print `Matched test songs: 200` and show the metrics and plots.

## Rerun training or the custom-song evaluation

These notebooks download [GTZAN from Kaggle](https://www.kaggle.com/datasets/andradaolteanu/gtzan-dataset-music-genre-classification) during execution. Use a working copy if you want to preserve the submitted output files.

### CNN training in Colab

1. Open [`GTZAN_CNN.ipynb`](GTZAN_CNN.ipynb) in Colab and select a GPU runtime.
2. Run the cells in order. At the upload prompt, select the repository's `split_manifest.csv`.
3. The notebook trains both CNN versions, evaluates CNN v2, and writes `genre_cnn_v2.pt` and `cnn_v2_test_predictions.csv` to the Colab session. Two optional cells save copies to Google Drive. To run without mounting Drive, skip the cell containing `drive.mount(...)` and the later cell that saves predictions to `/content/drive/MyDrive/`.

### **AI Usage**

Throughout this project, we used generative AI tools such as ChatGPT to help understand machine learning concepts, develop and debug code, troubleshoot errors, and create visualizations. We also used AI to help organize, draft, and revise parts of our paper. We reviewed the generated code, conducted the experiments ourselves, and verified the results reported in this paper.