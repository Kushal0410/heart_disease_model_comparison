Heart Disease Prediction — ML Model Comparison

Predicting the presence of heart disease from clinical measurements, comparing three classification algorithms end-to-end: Logistic Regression, Random Forest, and K-Nearest Neighbors (KNN).

Repository Contents

FileDescriptionheart_disease_model_comparison.ipynbFull Jupyter/Colab notebook — preprocessing, feature engineering, training, evaluation, and conclusionsheart.csvDataset (1,025 patient records, 13 clinical features + target)

Dataset

A cleaned version of the UCI Cleveland Heart Disease dataset, with 1,025 rows and 13 features:

FeatureDescriptionageAge in yearssex0 = female, 1 = malecpChest pain type (0–3)trestbpsResting blood pressure (mm Hg)cholSerum cholesterol (mg/dl)fbsFasting blood sugar > 120 mg/dl (1 = true)restecgResting ECG results (0–2)thalachMaximum heart rate achievedexangExercise-induced angina (1 = yes)oldpeakST depression induced by exerciseslopeSlope of the peak exercise ST segment (0–2)caNumber of major vessels colored by fluoroscopy (0–4)thalThalassemia type (0–3)target1 = heart disease present, 0 = no heart disease

No missing values are present in the dataset.

Pipeline


Load, Explore & Preprocess

Checked for missing values (none found)
One-hot encoded nominal categorical features (cp, restecg, slope, thal)
80/20 stratified train/test split
Standardized features with StandardScaler



Feature Engineering

Correlation analysis against the target
Correlation heatmap to check multicollinearity
Random Forest feature importance ranking
Decision rationale for which features matter most



Model Training

Logistic Regression (linear baseline)
Random Forest Classifier (ensemble, non-linear)
K-Nearest Neighbors (instance-based)



Evaluation

Accuracy, Precision, Recall, F1-score comparison table
Bar chart comparing all metrics across models
ROC curves with AUC scores



Best Model Analysis

Automatic selection of the best model by F1-score
Confusion matrix and classification report
Explanation of why the winning model performed best
Final 5-line conclusion




How to Run

Option 1: Google Colab (recommended)


Open Google Colab
Upload heart_disease_model_comparison.ipynb (File > Upload notebook)
Run all cells (Runtime > Run all)
When prompted, upload heart.csv


Option 2: Local Jupyter

bashgit clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook heart_disease_model_comparison.ipynb

Make sure heart.csv is in the same folder as the notebook, then run all cells.

Requirements

pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter

Results Summary

The notebook outputs a full comparison table (Accuracy / Precision / Recall / F1) for all three models along with ROC-AUC curves, and identifies the best-performing model with a confusion matrix and written explanation. See the notebook for exact numbers, since results are generated at run time.

📝 License

This project is provided for educational purposes.
