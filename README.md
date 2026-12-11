# HR Employee Attrition CRISP-DM 

![Intro](assets/intro.jpeg)

This project focuses on **Data Mining** using the **CRISP-DM methodology** and the **HR Employee Attrition** dataset, which contains employee information and job-related characteristics. The dataset was used to explore factors associated with employee attrition.

The main objective was to identify employee characteristics related to attrition and develop predictive and descriptive models to better understand and predict employee turnover. Another goal was to explore how these insights could support the selection of employee retention strategies under a limited company budget.

The project followed the CRISP-DM phases, including business understanding, data understanding, data preparation, modeling, evaluation, and deployment considerations. Predictive and descriptive models were developed and compared, and their potential practical applications were evaluated.

## Project Structure

```yaml
hr-employee-attrition-crispdm
├── assets/
│   ├── example-report.html       # Example HTML report
│   └── intro.jpeg                # Project introduction image
│
├── docs/
│   ├── data-hr-eda-report.html   # Exploratory Data Analysis (EDA) report
│   └── final-report.html         # Final project report
│
├── scripts/
│   ├── assignment_final.ipynb   # Final assignment notebook
│   └── attrition_crispdm.ipynb  # Alternative analysi
│
├── LICENSE                      # Project license
└── README.md                    # Project documentation
```

## Technology Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=black)

![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)
![Imbalanced-learn](https://img.shields.io/badge/Imbalanced--learn-4B8BBE?style=for-the-badge)
![KModes](https://img.shields.io/badge/KModes-6A5ACD?style=for-the-badge)
![FG Data Profiling](https://img.shields.io/badge/FG--Data--Profiling-808080?style=for-the-badge)

## Dataset

The project uses the [HR Employee Attrition](https://www.kaggle.com/datasets/itssuru/hr-employee-attrition/data) dataset from Kaggle, containing **1,470 employee records** and **35 attributes**. Each record represents an individual employee.

## Model Evaluation

The following table presents the performance of the evaluated classification models on the test set, consisting of 441 records. Models are sorted by F1-score in descending order.

| Model | F1-score | Recall | Precision | Accuracy | Specificity | ROC-AUC | TN / FP / FN / TP |
|---|---:|---:|---:|---:|---:|---:|---:|
| SVM | 0.5529 | 0.6620 | 0.4747 | 0.8277 | 0.8595 | 0.8204 | 318 / 52 / 24 / 47 |
| MLP | 0.5366 | 0.4648 | 0.6346 | 0.8707 | 0.9486 | 0.7949 | 351 / 19 / 38 / 33 |
| Logistic Regression – Tuned | 0.5357 | 0.4225 | 0.7317 | 0.8821 | 0.9703 | 0.8126 | 359 / 11 / 41 / 30 |
| Logistic Regression – Baseline | 0.5357 | 0.4225 | 0.7317 | 0.8821 | 0.9703 | 0.8123 | 359 / 11 / 41 / 30 |
| Soft Voting | 0.5091 | 0.3944 | 0.7179 | 0.8776 | 0.9703 | 0.8151 | 359 / 11 / 43 / 28 |
| Random Forest – Tuned | 0.4868 | 0.5211 | 0.4568 | 0.8231 | 0.8811 | 0.7720 | 326 / 44 / 34 / 37 |
| SVM – Baseline | 0.3871 | 0.2535 | 0.8182 | 0.8707 | 0.9892 | 0.8169 | 366 / 4 / 53 / 18 |
| Stacking | 0.3774 | 0.2817 | 0.5714 | 0.8503 | 0.9595 | 0.8086 | 355 / 15 / 51 / 20 |
| Random Forest + SMOTENC | 0.3680 | 0.3239 | 0.4259 | 0.8209 | 0.9162 | 0.7531 | 339 / 31 / 48 / 23 |
| Random Forest – Baseline | 0.2391 | 0.1549 | 0.5238 | 0.8413 | 0.9730 | 0.7648 | 360 / 10 / 60 / 11 |

> Among the evaluated configurations, **SVM achieved the highest F1-score (0.5529)** and Recall (0.6620), identifying 47 out of 71 actual employee attrition cases.

## Contributors

- **Dmytro Varich**

   [![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?logo=github&logoColor=white)](https://github.com/dmytro-varich) [![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?logo=linkedin&logoColor=white)](https://sk.linkedin.com/in/dvar1ch)
- **Daniil Sputai**

   [![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?logo=github&logoColor=white)](https://github.com/Sputaiok1925) [![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?logo=linkedin&logoColor=white)](https://sk.linkedin.com/in/daniil-sputai-69b447318)

## License

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for more details.
