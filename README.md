# Diabetes Prediction System Using Machine Learning

## About the Project

This project uses machine learning to predict diabetes based on health-related indicators. I trained and compared three classification models to find which model performs better.


## Dataset

- **Dataset Name:**  CDC Diabetes Health Indicators (UCI dataset 891)
- **Source:** Behavioral Risk Factor Surveillance System (BRFSS) survey responses from 2015. Distinguish the survey year from the UCI repository posting
date.
- **Total Records:** 253,680
- **Input Features:** 21
- **Target Column:** Diabetes_binary

**Official Dataset Link:** https://archive.ics.uci.edu/dataset/891

## Models Used

I trained and compared the following models:

1. Logistic Regression
2. Support Vector Machine (SVM)
3. Random Forest

### Model Comparison

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.7316 | 0.3108 | 0.7608 | 0.4413 |
| SVM | 0.7275 | 0.3083 | 0.7686 | 0.4400 |
| Random Forest | 0.8249 | 0.3867 | 0.4381 | 0.4108 |

Logistic Regression was selected as the final model because it achieved the highest F1-score and ROC-AUC.

## Project Files

- `diabetes_prediction.ipynb` – Complete project notebook with code, explanations, plots, model evaluation and prediction demo.
- `summary.md` – One-page project summary.
- `requirements.txt` – Required Python packages.
- `diabetes_binary_health_indicators_BRFSS2015.csv` – Dataset used in this project.

## How to Run

1. Download or clone this repository.
2. Make sure Python is installed on your computer.
3. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Open `diabetes_prediction.ipynb` in Jupyter Notebook or VS Code.
5. Run all cells from the beginning.

Make sure the CSV file is in the same folder as the notebook.

## Medical Disclaimer

This project is created for educational purposes only. It is not a medical diagnosis tool and should not be used to make medical decisions. Always consult a qualified healthcare professional for medical advice.
