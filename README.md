# Yas Island Off-Plan Property Appreciation Model

Predicting how much an off-plan villa or townhouse on Yas Island, Abu Dhabi appreciates between the **developer's launch sale** and the **first resale after handover**, using Abu Dhabi Real Estate Centre (ADREC) transaction records from 2019 to 2026.

The dataset has **no unit identifier**, so the core engineering problem was reconstructing which launch transaction and which resale transaction refer to the same property, then proving the resulting model measures genuine appreciation rather than data artefacts.

> **The narrative version** of this project, written for a non-technical reader, is in **[Project Story.md](Project%20Story.md)**. It covers how the data was collected, what went wrong, and why each decision was made.

---

## Key Results

Held-out test set of 288 units, never seen during training or preprocessing:

| Metric | XGBoost | Mean baseline |
|---|---|---|
| MAE | **1.74 pp** | 7.77 pp |
| RMSE | **4.05** | |
| R² | **0.841** | |
| Error reduction | **78%** | |

**Two regimes are reported, not just the flattering one:**

| Regime | What it tests | Result |
|---|---|---|
| **Within-project** (random split) | New units in communities with existing resale history | R² 0.841, beats baseline by 78% |
| **Cross-project** (`GroupKFold`) | Entirely unseen developments | MAE 10.07 vs baseline 8.46, **fails to beat baseline** |

The cross-project failure is a property of the data, not the algorithm: only **20 distinct `project × community × layout` groups** survive matching, too few to generalise to new developments.

A learning-curve section additionally diagnoses the model as **overfitting**: training error 0.91 against validation 2.50, a 64% gap, though validation skill still holds at 70% above baseline.

---

## Quick Start

```bash
git clone https://github.com/GhaithAlqaydi/Data-Science-Real-Estate.git
cd Data-Science-Real-Estate

python -m venv .venv
.venv\Scripts\activate        # Windows
source .venv/bin/activate     # macOS / Linux

pip install -r requirements.txt
jupyter notebook
```

**To score a unit:** open `Testing.ipynb` and run to **Section 7, Try the Model**. It loads the committed artefacts, so no retraining is needed. Edit the values in the example cell and re-run it:

```python
predict_unit(
    sold_area     = 166.05,
    plot_area     = 202.55,
    price         = 2_216_668,
    purchase_date = '2022-05-24',
    property_type = 'townhouse / attached villa',
    layout        = '3 beds',
    community     = 'YN7',
    project       = 'Noya - Phase 2 - Viva',
)
```

Community and project must match, and layouts differ by development:

| Community | Development | Valid layouts |
|---|---|---|
| `YN7` | `Noya - Phase 1`, `Noya - Phase 2 - Viva` | 2, 3, 4 beds |
| `YN7` | `Noya - Phase 3 - Luma` | 3, 4, 5 beds |
| `YN5` | `Yas Acres - The Magnolias` | 2, 3, 4, 5 beds |
| `YN4` | `Yas Acres - The Cedars` | 2, 3, 4 beds |
| `YN6` | `Yas Acres - The Aspens`, `Yas Acres - The Redwoods` | 3, 4 beds |

Anything outside these raises a `ValueError` listing the valid options, rather than returning a confident-looking number with no basis behind it.

**Every prediction returns a segment-specific error band**, which is part of the answer rather than a footnote:

| Segment | Held-out MAE | | Segment | Held-out MAE |
|---|---|---|---|---|
| 2 beds | 0.88 | | YN7 | 1.01 |
| 5 beds | 1.24 | | YN4 | 2.03 |
| 4 beds | 1.98 | | YN5 | 2.16 |
| 3 beds | 2.08 | | **YN6** | **4.78** |

> **Not investment advice.** The model describes historical patterns across 7 developments in 4 communities on one island.

---

## Repository Files

| File | Purpose |
|---|---|
| `Training.ipynb` | Full pipeline in 10 sections: cleaning, unit matching, EDA, feature engineering, model comparison, learning curves, evaluation. Produces all three artefacts below. |
| `Testing.ipynb` | Standalone evaluation in 7 sections. Loads the saved artefacts, scores the held-out set, breaks error down by segment, and provides the runnable prediction interface. |
| `raw_data.csv` | Source data, 10,868 ADREC villa and townhouse transactions, 2019 to 2026. |
| `test_data.csv` | 288 held-out rows, saved **before** any preprocessing so the test notebook cannot leak information. |
| `best_model.pkl` | Trained XGBoost regressor. |
| `transformers.pkl` | Fitted one-hot encoders, `MinMaxScaler`, exact feature order, and the training-set target mean used for the baseline. |
| `Project Story.md` | The narrative write-up, also available as HTML and PDF. |
| `correlation_heatmap.png` | Feature correlation map, referenced by the story. |
| `requirements.txt` | Pinned dependency versions. |

**Run order:** `Training.ipynb` first (roughly 2 to 3 minutes; the matching loop scans 3,464 launches against 861 resales), then `Testing.ipynb`. Both are seeded with `RANDOM_SEED = 42` and reproduce the figures quoted here exactly. `Testing.ipynb` also runs standalone against the committed artefacts.

---

## Methodology

### Target

```
Appreciation % = (Resale price/sqm ÷ Launch price/sqm − 1) × 100
```

### Reconstructing unit pairs

| Constraint | Rule |
|---|---|
| Scope | `District = Yas Island` |
| Launch leg | `Sale_Type = off-plan` **and** `Sequence = primary`, a genuine developer launch rather than an investor flipping during construction |
| Resale leg | `Sale_Type = ready` **and** `Sequence = secondary`, since a developer sells a unit *primary* only once |
| Exact match | `Layout`, `District`, `Community`, `Project` |
| Tolerance match | `Sold_Area` and `Plot_Area` within ±1%, absorbing registry rounding |
| Resale chosen | Earliest ready transaction **strictly after** the launch date |

### Pipeline funnel

```
10,868  raw transactions
   ↓  −4,407 outside Yas Island, −158 unclassified layouts, −32 implausible plot ratios
 6,269  clean records  →  3,464 launches + 861 resales
   ↓  unit matching
 1,738  raw matched pairs
   ↓  −112 same-price transfers      (administrative re-registrations)
   ↓   −30 short holds (<0.25 yr)     (same-period flips)
   ↓   −63 appreciation outliers      (3 × IQR)
   ↓   −83 duplicate feature rows     (batch registrations that leak across a split)
   ↓   −10 pairs in groups <6 pairs   (too small to estimate)
 1,440  modelling pairs across 20 groups  →  1,152 train / 288 test
```

### Features

22 columns: 5 numeric (`Sold_Area`, `Plot_Area`, `Price`, `D_per_sqm`, `Date_Number`) plus one-hot encodings of `Property_Type`, `Layout`, `Community` and `Project`.

Excluded: `Years_To_Ready_Sale` (unknown at purchase time), `Share`, `Sequence` and `District` (all constant), `Group` (validation key only).

### Leakage controls

- Encoders and scaler are **fitted on training data only**, then transform-only on test and inference.
- The group key `project|community|layout` drives cross-project validation but is **never a feature**.
- The held-out set is written to disk **before** preprocessing.
- The test-set baseline uses the **training** mean, persisted in `transformers.pkl`. Using the test set's own mean would leak test information into the reference.
- The learning-curve section carves its validation split out of **train**, leaving the test set untouched.

---

## Limitations

- **Type-level, not unit-level.** Areas identify a unit *type*, not an individual address, so a launch shares its resale price with other launches of the same type. Even at exact area equality, 76% of launches match more than one resale.
- **20 groups is too few for new-development forecasting.** The model applies to communities already in the data.
- **Geographic scope is Yas Island only.** Al Saadiyat Island was excluded after contributing just 38 pairs with a 10.7 point error margin; Al Reem Island produced no matched pairs at all.
- **Segment reliability varies**, from ±0.88 on 2-bed units to ±4.78 in YN6.

**Next step:** source more distinct developments. Group count, not algorithm choice, is the binding constraint. Noya Phases 4 and 5, The Sustainable City and Yas Riva together hold over 1,300 launches awaiting handover.

---

## Tech Stack

`pandas` · `numpy` · `scikit-learn` · `xgboost` · `lightgbm` · `matplotlib` · `seaborn` · `jupyter`

**Models compared:** Ridge, Random Forest, Gradient Boosting, XGBoost and LightGBM, evaluated under `KFold` and `GroupKFold` against a `DummyRegressor` baseline.
