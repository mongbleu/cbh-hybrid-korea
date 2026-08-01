# CBH-CR hybrid model (Republic of Korea)

Predicts **crown base height (CBH)** and **crown ratio (CR)** for tree species in the Republic of Korea
from National Forest Inventory (NFI) data, and produces nationwide **5 m CBH/CR maps**. The model is a
hybrid of an allometric baseline (Hasenauer–Monserud logistic CR) and an XGBoost residual/stacking layer.

Code accompanying the manuscript *"A Hybrid Allometric-Machine Learning Model for Crown Base Height
Prediction in the Republic of Korea"* (Ecological Informatics, ECOINF-D-25-04526). All performance is
reported on **plot-disjoint** cross-validation.

## Repository layout
- `src/` — the pipeline scripts:
  - `wp0_plot_disjoint_retrain.py` — fit the allometric baseline + XGBoost hybrid with tree- vs.
    plot-disjoint splits (training).
  - `wp0_build_table2.py` — assemble the per-species performance table (Table 2).
  - `wp0_hybrid_overfit_check.py` — train-vs.-held-out overfitting evidence.
  - `wp_b4_predict_maps.py` — nationwide 5 m CBH/CR prediction from the trained model bundle.
  - `wp_b5_category_table.py` / `wp_b5_boxplots.py` / `wp_b5_perclass_bias.py` — category table,
    prediction-vs.-NIFS box-plots, and per-class bias.
  - `SamplingImsang.py` — class-conditional sampling of continuous stand attributes for mapping.
- `result/Baseline3/hybrid-model/` — the trained model bundle (`model/hybrid_model.joblib`) and the
  aggregate result tables (per-species baseline/hybrid metrics, Table 2, per-class bias, validation report).
- `test/` — a small reproducibility smoke test and the shippable reference table;
  `test/data/data-requirements.txt` lists every input and whether it is shipped or must be obtained.

All paths in the scripts are **relative to the repository root** (or configurable via an environment
variable for the large rasters). Clone the repo, place any obtained data as described below, and run the
scripts **from the repository root**.

## Environment
Python 3.9 + a geospatial/ML stack. Two pinned conda environments are provided:
```bash
conda env create -f geo-ml3.yml   # model fitting / evaluation (CPU)
conda env create -f geo-ml4.yml   # nationwide mapping (GPU: CuPy/CUDA)
```

## Reproducing the results
```bash
conda activate geo-ml3
python src/wp0_plot_disjoint_retrain.py --model baseline --mode plot   # plot-disjoint baseline
python src/wp0_plot_disjoint_retrain.py --model hybrid   --mode plot   # plot-disjoint hybrid
python src/wp0_build_table2.py                                          # -> Table2_model_performance.csv
python src/wp_b5_boxplots.py                                            # prediction-vs.-NIFS box-plots
```
Determinism: one global `SEED = 100`.

Nationwide mapping (`wp_b4_predict_maps.py`, `wp_b5_category_table.py`) requires the large 5 m rasters,
which are not shipped (see below). Point the scripts at your local raster folder:
```bash
export CBH_RASTER_DIR=/path/to/rasters        # Windows: set CBH_RASTER_DIR=D:\path\to\rasters
```

## Data availability
This code is openly available on GitHub (https://github.com/mongbleu/cbh-hybrid-korea) and archived on
Zenodo — **DOI: [10.5281/zenodo.21736584](https://doi.org/10.5281/zenodo.21736584)** (concept DOI, always
resolves to the latest version).

This repository ships **code, the trained model, and aggregate result tables only**. The National Forest
Inventory (6th/7th) tree records and the NIFS forest-type (Imsang) data are held by the Korea Forest
Service and the National Institute of Forest Science and are **not redistributed here** owing to
licensing; the multi-GB terrain rasters are archived separately.

`test/data/data-requirements.txt` lists every required input and whether it is included or must be
obtained. To reproduce from raw data, obtain:
- **NFI (6th/7th)** tree records — Korea Forest Service / NIFS National Forest Inventory (request access).
- **NIFS Imsang** forest-type geodatabase — National Institute of Forest Science.
- **Terrain** (DEM/slope/aspect, EPSG:5179) — national DEM source; reproject to EPSG:5179.

Place obtained tabular files under `data/` (the model reads `data/NFI6-7_cleaned2.csv`) and rasters under
your `CBH_RASTER_DIR`.

## Results & honest limitations
- Under plot-disjoint evaluation the hybrid's **median per-species R² is 0.11** (pooled 0.19); the earlier
  tree-level split reported 0.18 (pooled 0.25) — an inflation of ~40% from within-plot leakage.
- **Many species have low or non-positive R²** (6 of 36 are R² ≤ 0 under plot-disjoint CV). We report
  R², RMSE, MAE, and bias per species; results are **not** uniformly strong and should not be over-read.
- CBH is an **observed** NFI field; CR = (H − CBH)/H is the modeling target.

## Citation & license
See `CITATION.cff`. Code is released under the **MIT License** (`LICENSE`); the license covers code only,
not the data. Archived on Zenodo — concept DOI **10.5281/zenodo.21736584**
(this release, v1: 10.5281/zenodo.21736585).
