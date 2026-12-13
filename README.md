# Urban redevelopment mapping: exploratory SVM code

![Development status](https://img.shields.io/badge/Status-Ongoing_Updates-2563EB)
![Release scope](https://img.shields.io/badge/Release-Partial_Code_Only-6B7280)

> [!IMPORTANT]
> **ONGOING UPDATES | INITIAL PARTIAL CODE RELEASE**
>
> This repository is being maintained as an **incremental research-code release**. We intend to add more reviewed code, documentation, and, where permissions allow, supporting materials in future updates. **No release date or commitment to disclose restricted research data is implied.**

## Overview and scope

This repository contains **selected, output-cleared exploratory SVM classification code** used during research on geographic-context-informed urban redevelopment mapping.

**This is not an end-to-end reproduction package.** It does not include the complete visual feature extraction pipeline (DPSM/VGG16), private feature tables, labels, street-view imagery, or full prediction data. The repository **cannot independently reproduce** the reported study accuracy or its spatial maps.

The code is shared to document *part of the classification-stage experiments*, rather than to claim that the full research system is publicly available.

## Available files

| File | Description |
| --- | --- |
| `notebooks/svm_5feature_exploratory.ipynb` | A selected exploratory branch using four contextual columns and `RGs_1`, with SVM training and hyperparameter search. |
| `notebooks/svm_6feature_exploratory.ipynb` | An alternative experimental branch with four contextual columns plus `RGs_1` and `RGs_2`. |
| `requirements.txt` | Python package dependencies for the notebooks. |
| `.gitignore` | Suggested exclusions for local data and generated outputs. |
| `CHANGELOG.md` | A chronological record of published repository changes. |
| `UPDATE_ROADMAP.md` | Tentative additions under consideration, not promises. |

**Important:** The legacy notebook includes more than one feature configuration. The code excerpt does not establish which configuration, if any, reproduces the final evaluation reported in the associated research.

## Development status and future updates

**Status: Ongoing updates planned (incremental release).**

This first public code package is deliberately limited. Future additions **may** include more precise input schema documentation, reviewed SVM scripts, reproducibility notes, selected feature-processing code, or other materials that can be shared lawfully and with co-author approval. See [UPDATE_ROADMAP.md](UPDATE_ROADMAP.md). Restricted image datasets and private derived tables are **not promised** for release.

## Data requirements

**No research dataset is distributed.** The notebooks expect an *authorized local* CSV at `../data/private_training_features.csv` relative to the `notebooks/` directory. The source selection assumes zero-based feature-column indices `46`, `50`, `53`, and `59`, plus named columns `RGs_1` (and `RGs_2` in the six-feature branch); the last column is treated as a label, with label `2` mapped to `1`.

The data schema and ordering must match this legacy format. These scripts do **not** generate these features from raw street-view images or calculate DPSM embeddings. Do not upload licensed original imagery, private property information, or research data without authorization.

## Implementation notes and limitations

- Original experimental split: `train_test_split(test_size=0.2, random_state=66)`.
- Exploratory classification: `SVC(kernel='rbf', C=100, probability=True)`.
- Sample hyperparameter search: `GridSearchCV` over candidate `C` values with five-fold cross-validation.
- **Preprocessing caveat:** These historical excerpts apply min-max normalization *before* the train/test split, which could lead to data leakage. They are supplied for documentation, not as a recommended evaluation protocol.
- The input variables and workflows differ between exploratory branches; full predictions and independent held-out evaluation are not included.
- All stored notebook outputs have been removed; no metrics are represented as newly verified.

## Running the notebooks (requires your own authorized data)

1. Install packages: `python -m pip install -r requirements.txt`.
2. Place an authorized feature CSV in `data/private_training_features.csv` on your local machine. Do not commit it to the repository.
3. Open either file in `notebooks/` with Jupyter and run the cells in order.
4. Check the feature schema, preprocessing, and evaluation design before interpreting any results.

## Data and code availability

This repository provides **partial exploratory SVM code only**. Original third-party imagery, research-generated datasets, and the complete model implementation are not currently available through this repository. Any future extension is conditional on rights, institutional requirements, and author approval.
## Partial Geospatial Classification Results

**Status: Ongoing Updates**

A subset of the research-generated geospatial classification results is provided in `urban-change-svm-experiments.zip`.

The dataset contains spatial geometries and a selected SVM prediction field (`SVM`). Other original research attributes have been excluded.

This release does not include the original Google Street View imagery, the complete processed research dataset, or the full model implementation.

Additional code, documentation, and supporting materials may be released in future updates, subject to verification and applicable data-sharing permissions.

## Licensing

No open-source reuse license has been assigned to this starter package. Public visibility does **not** automatically grant reuse rights. A license may be added later after permission and co-author review.
