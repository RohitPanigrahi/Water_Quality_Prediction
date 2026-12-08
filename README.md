# Water Quality Prediction

This project explores whether a water sample is likely to be potable based on its measured chemical and physical properties. I used the supplied water potability dataset to inspect the data, handle missing values, train a few classification models, and compare how well they identify potable and non-potable samples.

## Project overview

The dataset contains 3,276 samples and nine input features:

- pH
- Hardness
- Solids
- Chloramines
- Sulfate
- Conductivity
- Organic carbon
- Trihalomethanes
- Turbidity

The target column is `Potability`, where `0` represents non-potable water and `1` represents potable water.

## What the notebook does

1. Loads the dataset and checks its structure, data types, summary statistics, missing values, duplicates, and target distribution.
2. Cleans the data and separates the input features from the target.
3. Visualizes feature distributions, class balance, and correlations.
4. Splits the data into training and testing sets using stratification.
5. Builds preprocessing pipelines and trains Logistic Regression, Decision Tree, and Random Forest classifiers.
6. Compares the models using accuracy, precision, recall, and F1-score.
7. Reviews confusion matrices, classification reports, and tree-based feature importance.
8. Saves the best-performing pipeline and the evaluation outputs.

Missing numeric values are imputed with the median inside each model pipeline. This keeps imputation fitted on the training data rather than using information from the test set.

## Results

On the held-out test set, Random Forest achieved the highest F1-score among the three tested models:

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Random Forest | 0.6494 | 0.5691 | 0.4180 | 0.4820 |
| Decision Tree | 0.5945 | 0.4797 | 0.4609 | 0.4701 |
| Logistic Regression | 0.6098 | 0.0000 | 0.0000 | 0.0000 |

These results are a starting point for analysis, not evidence that the model can certify drinking water as safe. In particular, the potable-class recall shows that the selected model misses a substantial share of potable samples, so further validation and improvement would be needed before any real-world use.

## Project files

- `Water_Quality_Prediction.ipynb` - main notebook containing the analysis and model training.
- `water_potability.csv` - dataset used by the notebook.
- `requirements.txt` - Python packages needed to run the project.
- `models/` - saved trained pipeline.
- `results/` - model comparison and feature-importance CSV files.

## Run the project

Open the project folder in VS Code, then run these commands in the integrated terminal:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

If PowerShell blocks activation, you can use Command Prompt instead:

```cmd
.venv\Scripts\activate.bat
```

Open `Water_Quality_Prediction.ipynb`, select the `.venv` Python kernel, and run the cells from top to bottom. Keep `water_potability.csv` in the same folder as the notebook.

## Notes

This is an educational machine-learning project. Model predictions should not be used as a substitute for laboratory testing or official drinking-water standards.
