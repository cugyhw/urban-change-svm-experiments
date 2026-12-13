# Exploratory SVM code for urban redevelopment mapping

This repository contains **selected and sanitized code from the authors’ exploratory SVM experiments** associated with the manuscript *Mechanism-enhanced deep learning for urban redevelopment mapping*.

> **Scope:** partial code disclosure only. This repository is **not** a complete release of the proposed GeoAI framework, and it **cannot independently reproduce** the reported 83.67% accuracy or the paper’s spatial maps. The complete DPSM/VGG16 visual feature extraction pipeline, private feature tables, labels, processed imagery and full prediction data are **not included**.

## Repository contents

| File | Purpose |
| --- | --- |
| `notebooks/svm_5feature_exploratory.ipynb` | Selected original notebook branch: four positional contextual columns + `RGs_1`; min-max preprocessing; 80/20 split; RBF SVM training; grid-search example. |
| `notebooks/svm_6feature_exploratory.ipynb` | Alternative experimental branch with four positional contextual columns + `RGs_1` and `RGs_2`. |
| `requirements.txt` | Python packages needed to open and run the selected cells. |
| `.gitignore` | Prevents accidental inclusion of local datasets, outputs and model binaries. |

These two exploratory alternatives both occur in the original experimental notebook. **The available notebook alone does not establish which configuration corresponds to the final reported article result.**

## Data access and input expectations

Study data and intermediary feature tables are not distributed here. The examples expect a locally available CSV at `../data/private_training_features.csv` relative to the `notebooks/` directory, which the user must supply under applicable data permissions. The original exploratory selection uses **zero-based column indices 46, 50, 53, and 59** plus named columns `RGs_1` (and `RGs_2` for six-feature branch). The **last column** is read as a label. Label `2` is mapped to `1` in the original cell.

The original training table columns and ordering must match this legacy selection exactly. The notebook does not derive the contextual indicators or compute DPSM image embeddings. No example dataset is packaged, and no claim is made that third-party providers authorized public redistribution of their original data.

## Original exploratory settings and important limitations

- `train_test_split(test_size=0.2, random_state=66)` on a local feature table.
- `SVC(kernel="rbf", C=100, probability=True)`.
- Cross-validation (`GridSearchCV` with 5 folds) for an exploratory range of `C` values.
- **Important**: the selected legacy notebooks apply min-max scaling before the train/test split. This may leak information from hold-out data and must not be treated as a methodological endorsement or leakage-free evaluation.
- The input feature sets and preprocessing vary across the source notebook. Predictions for the 86k image pairs and the independent 300-pair evaluation involve other private CSVs and steps not represented in this public excerpt.
- No result values are claimed or embedded in the public notebooks; all saved execution outputs were removed.

## Running locally (only if you already have legally accessible feature data)

1. `python -m pip install -r requirements.txt`
2. Provide an **authorized** feature CSV under `data/private_training_features.csv` in your local repository checkout; this folder is ignored by Git.
3. Open a notebook from `notebooks/` and run the cells in order.
4. Inspect the source and feature schema carefully before interpreting outputs.

## Data and code availability

This repository makes **some original exploratory SVM code** available. It does **not** make the research datasets, complete model pipeline, original Google Street View imagery or study’s derived analysis data available. The authors should describe these distinctions accurately in the manuscript’s data and code availability statement.

## License

No reuse license has been assigned in this starter package. Please agree with all co-authors on a license and verify permission to publish before adding a `LICENSE` file and publishing the repository.
