# DS 4021: Predicting Heart Disease

**Group:** Mark Espiritu, Alicia Yoo, Esther Yun
**Course:** DS 4021, Fall 2026

## Research question
To what extent can patient demographic and clinical characteristics, such as age, blood pressure, cholesterol levels, and heart rate, predict the presence of heart disease?

## Data
UCI Heart Disease dataset (Cleveland subset, 303 samples, 13 features): https://archive.ics.uci.edu/dataset/45/heart+disease

- `Data/development_set.csv`: 80% of the data (242 rows), the training set used for all exploration, tuning, and model building.
- `Data/reporting_set.csv`: 20% held-out reporting set (61 rows), used only once, in the final reporting-set evaluation.
- The split was created with `NOTEBOOKS/split_data.py` (seed 4021, stratified on heart disease status).

## Contents of this repository

### Section 1: Software and platform
All notebooks are Jupyter notebooks (Python 3). Each member ran their notebook in their own environment:

| Notebook | Python | Key packages | Operating system |
|---|---|---|---|
| Descriptive analysis (Mark) | 3.9.23 | pandas, numpy, matplotlib, seaborn | MacOS |
| Student 1 (Alicia) | 3.12.12 | pandas, numpy, scikit-learn, matplotlib, seaborn | MacOS |
| Student 2 (Esther) | 3.14.7 | pandas 3.1.2, numpy 2.5.5, scikit-learn 1.9.1, matplotlib 3.11.2, seaborn 0.13.2 | MacOS |
| Student 3 (Mark) | 3.9.23 | pandas, numpy, scikit-learn, matplotlib, seaborn, PyTorch 2.8.0 | MacOS |
| Final reporting evaluation (Esther) | 3.14.7 | numpy, pandas, scikit-learn, matplotlib | MacOS | 

### Section 2: Map of documentation
```
DS4021-Heart-Disease/
├── README.md
├── final_report.pdf                          Introduction, Methods, Results, and Discussion
├── Data/
│   ├── development_set.csv                   training set (80%)
│   └── reporting_set.csv                     held-out reporting set (20%)
├── NOTEBOOKS/
│   ├── 00_descriptive_analysis.ipynb         exploratory visualizations + summary statistics
│   ├── 01_student1_logreg_svm.ipynb          penalized logistic regression + SVM
│   ├── 02_student2_ensemble_methods.ipynb    Random Forest + Gradient Boosting
│   ├── 03_student3_neural_network.ipynb      PyTorch neural network
│   ├── 04_final_reporting_evaluation.ipynb   model selection using the best CV ROC-AUC + final reporting-set evaluation
│   └── split_data.py                         creates the development/reporting split
└── OUTPUT/
    ├── Student 1: cv_results_logreg_all_configs.csv, cv_results_svm_all_configs.csv,
    │   cv_results_logreg_svm_best.csv, logreg_coefficients.png,
    │   logreg_hyperparameter_heatmap.png, svm_hyperparameter_effects.png,
    │   logreg_svm_confusion_roc.png, logreg_svm_metric_comparison.png
    ├── Student 2: cv_results_rf_all_configs.csv, cv_results_gb_all_configs.csv,
    │   cv_results_rf_best.csv, cv_results_gb_best.csv, cv_folds_rf_best.csv,
    │   cv_folds_gb_best.csv, cv_results_ensemble_comparison.csv, rf_best_params.json,
    │   gb_best_params.json, oof_predictions_rf_gb.csv, rf_hyperparameter_effects.png,
    │   gb_hyperparameter_effects.png, ensemble_confusion_matrix_roc.png,
    │   ensemble_feature_importances.png, ensemble_per_fold_metrics.png
    ├── Student 3: cv_results_nn_all_configs.csv, cv_results_nn_best.csv,
    │   nn_best_params.json, nn_hyperparameter_effects.png,
    │   nn_confusion_matrix_roc.png, nn_training_curves.png
    ├── Descriptive: desc_summary_by_group.csv, desc_categorical_by_group.csv,
    │   desc_target_distribution.png, desc_continuous_distributions.png,
    │   desc_continuous_boxplots.png, desc_categorical_disease_rates.png,
    │   desc_correlation_heatmap.png
    └── Final reporting evaluation: final_cv_model_comparison.csv, final_cv_model_comparison.png, 
        final_selected_model.json, final_reporting_set_results.csv, 
        final_reporting_set_predictions.csv, final_reporting_confusion_roc.png
```

### Section 3: Group member responsibilities
| Group member | Assignment | Models | Notebook |
|---|---|---|---|
| Alicia Yoo | Student 1 | Penalized logistic regression (ElasticNet) and Support Vector Machine | `NOTEBOOKS/01_student1_logreg_svm.ipynb` |
| Esther Yun | Student 2 | Random Forest (bagging) and Gradient Boosting (boosting) | `NOTEBOOKS/02_student2_ensemble_methods.ipynb` |
| Mark Espiritu | Student 3 | Feed-forward neural network (PyTorch) | `NOTEBOOKS/03_student3_neural_network.ipynb` |
