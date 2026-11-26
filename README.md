# House Prices: Advanced Regression Techniques

Predicting house sale prices using the Kaggle House Prices dataset.

## Author

Arthur Jraghatspanyan

## Project Overview

This project explores the Ames housing data and builds regression models to predict house sale prices.

The work includes exploratory data analysis, missing-value handling, outlier review, feature engineering, categorical encoding, cross-validation, model tuning, and a Kaggle submission.

## Data

The original Kaggle files are stored in `data/raw/`. Processed data is saved in `data/processed/`.

- Training rows used for modeling: 1,458
- Test rows: 1,459
- Two unusual training records (Id 524 and Id 1299) were excluded after review.
- Three features were created: `TotalOutdoorSF`, `YearsSinceRemodel`, and `HasGarage`.

## Models and Results

Models were evaluated with 5-fold cross-validation using RMSE on `log(SalePrice)`. A lower RMSE indicates a better result.

| Model | Mean 5-Fold CV RMSE |
|---|---:|
| Baseline | 0.39929 |
| Ridge Regression | 0.12741 |
| Random Forest | 0.13907 |
| Gradient Boosting | 0.12464 |
| Tuned Gradient Boosting | 0.12116 |

The selected model was **Tuned Gradient Boosting**, with these parameters:

- `learning_rate`: 0.05
- `max_depth`: 3
- `n_estimators`: 300

**Kaggle score:** 0.13528

## How to Run

1. Open the project folder in Visual Studio Code.
2. Create and activate the virtual environment:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install the required libraries:

   ```bash
   python -m pip install numpy pandas matplotlib seaborn scikit-learn jupyter ipykernel
   ```

4. In VS Code, select the project `.venv` as the notebook kernel.
5. Run `notebooks/01_EDA.ipynb` from top to bottom.
6. Then run `notebooks/02_Models.ipynb` from top to bottom.

The notebooks read the Kaggle data from `data/raw/` and save processed files, results, and the submission under the project folders.

## Outputs

- Processed data: `data/processed/train_processed.csv` and `data/processed/test_processed.csv`
- Model comparison table: `results/model_comparison.csv`
- Exploratory figures: `results/figures/`
- Kaggle submission: `submissions/submission_Tuned_Gradient_Boosting.csv`
- Kaggle score screenshot: `submissions/kaggle_score.png`

## AI Tools and Public Notebooks

- **AI tool:** ChatGPT