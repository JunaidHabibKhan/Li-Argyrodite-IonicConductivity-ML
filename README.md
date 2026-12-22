# Predicting ionic conductivity in argyrodite solid electrolytes

Lithium argyrodites (Li₆₋ₓPS₅₋ₓX₁₊ₓ, X = Cl, Br, I) are promising solid electrolytes for all-solid-state batteries, and their ionic conductivity depends strongly on composition. This project predicts the conductivity of an argyrodite from its chemical formula, sample form and temperature.

- **Data:** 898 experimental impedance-spectroscopy measurements of 235 compositions, collected from 73 papers
- **Features:** 37 inputs, including descriptors designed for the halide and tetrahedral sites of the argyrodite structure
- **Models:** random forest, XGBoost, LightGBM and CatBoost compared, then CatBoost tuned
- **Result:** test R² of 0.73 and a mean absolute error of 0.26 log units, equal to a factor of about 1.8 in conductivity

![Predicted against measured conductivity for the training and test sets](figures/predicted_vs_measured.png)

## Results

The target is log₁₀ σ, where σ is the total ionic conductivity in S cm⁻¹. Models were compared by repeated cross-validation (5 folds × 3 repeats) on the training set.

| Model | Cross-validated R² |
|---|---|
| **CatBoost, tuned** (depth 4, L2 = 3) | **0.755** |
| CatBoost | 0.748 ± 0.043 |
| XGBoost | 0.747 ± 0.041 |
| Random forest | 0.732 ± 0.047 |
| LightGBM | 0.732 ± 0.042 |

The tuned CatBoost model was then evaluated on a random 20% test set:

| Set | Measurements | R² | MAE (log₁₀ units) | RMSE (log₁₀ units) |
|---|---|---|---|---|
| Training | 718 | 0.846 | 0.192 | 0.330 |
| **Test** | 180 | **0.731** | **0.255** | **0.417** |

The cross-validated and test scores agree closely.

### What drives the prediction

![The 15 most important features of the tuned CatBoost model](figures/feature_importance.png)

- **Temperature** (`inv_T`) is the most important input, as expected from the Arrhenius behaviour of ion transport.
- **Mean halide-site radius** (`halide_radius_mean`) ranks second. Cl⁻ is close in size to S²⁻ and mixes onto its sites more easily than I⁻, which opens fast Li⁺ pathways.
- **Iodine content, lithium per anion and antimony content** come next. They describe the halide chemistry, the concentration of charge carriers and substitution on the phosphorus site.

## Method

1. **Select the data.** Keep experimental argyrodite rows measured by impedance spectroscopy with a reported total conductivity.
2. **Build the features.** Parse each formula into element amounts, including groups such as (BH₄), then calculate site descriptors: halide content, radius and electronegativity, fraction of phosphorus substituted, and lithium per anion. Temperature enters as 1000/T.
3. **Compare and tune.** Compare four tree-based models, then tune CatBoost by grid search over tree depth and L2 regularisation, using the training set only.
4. **Evaluate.** Score the final model once on the test set.

## Run the notebook

The dataset is not included in this repository. The notebook shows all saved results without it. To rerun the analysis, place the dataset at `data/SSE_updated.xlsx`, then:

```bash
git clone https://github.com/JunaidHabibKhan/Li-Argyrodite-IonicConductivity-ML.git
cd Li-Argyrodite-IonicConductivity-ML
pip install -r requirements.txt
cd notebooks
jupyter notebook argyrodite_conductivity.ipynb
```

| Path | Contents |
|---|---|
| [`notebooks/argyrodite_conductivity.ipynb`](notebooks/argyrodite_conductivity.ipynb) | Full analysis, from raw data to the tuned model |
| [`figures/`](figures) | Figures from the notebook |

## Authors

Junaid Habib, Waleed Nasir, Muhammad Saad Nawaz and Zafar Iqbal

Data-driven Research on Advanced Materials (DREAM), Islamabad, Pakistan

Repository maintained by **Junaid Habib** · [GitHub profile](https://github.com/JunaidHabibKhan)
