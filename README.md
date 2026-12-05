<div align="center">

# 🎓 Student Performance Prediction
### Using Machine Learning

**CSE303 — Statistics for Data Science**  
East West University · Fall 2026 · Group 10

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Machine%20Learning-scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Accuracy](https://img.shields.io/badge/Best%20Accuracy-82.31%25-16803C)

</div>

---

## 📖 Project Overview

This academic mini project explores how machine learning can predict students' final academic performance using previous grades, study habits, demographic information, and other student characteristics.

Six classification algorithms and two tuned variants are compared against a majority-class baseline using the same held-out test set. The objective is to identify the strongest observed classifier while considering class imbalance and prediction errors.

## 👥 Team Members

| Name | Student ID |
| :--- | :--- |
| Salman Patowary | 2024-3-60-263 |
| Md. Samun Ali Adib | 2024-3-60-266 |
| Fahmida Farihat Tashfia | 2024-3-60-350 |

**Submitted to:** Rafi Hassan Chowdhury  
Lecturer, Department of Computer Science and Engineering  
East West University

## 📊 Dataset

The project uses the Portuguese-language portion of the [UCI Student Performance dataset](https://archive.ics.uci.edu/dataset/320/student-performance).

| Property | Value |
| :--- | :--- |
| Total observations | 649 |
| Selected input features | 23 |
| Numerical / categorical features | 13 / 10 |
| Target variable | `performance` (derived from `G3`) |
| Missing values / duplicate rows in prepared data | 0 / 0 |
| Training samples | 519 (80%) |
| Testing samples | 130 (20%) |
| Random state | 42 |

### Target Classes

| Performance | Final grade (G3) | Students |
| :--- | :---: | ---: |
| Low | 0–9 | 100 |
| Medium | 10–13 | 355 |
| Good | 14–16 | 148 |
| Excellent | 17–20 | 46 |

The original final grade (`G3`) is excluded from the model inputs. Macro-averaged metrics are used to give each performance category equal weight during evaluation.

## ⚙️ Methodology

```mermaid
flowchart TD
    A[Student Performance Dataset] --> B[Feature Selection and Target Creation]
    B --> C[Exploratory Data Analysis]
    C --> D[Stratified 80:20 Split]
    D --> E[Training Data]
    D --> F[Held-Out Test Data]
    E --> G[Preprocessing and Model Training]
    G --> H[5-Fold CV Tuning for DT and RF]
    G --> I[Baseline and Original Models]
    H --> J[Test Evaluation]
    I --> J
    F --> J
    J --> K[Results and Model Comparison]
```

- **Preprocessing:** median imputation and standardization for numerical features; most-frequent imputation and one-hot encoding for categorical features.
- **Data splitting:** stratified 80:20 train/test split with a fixed random state of 42.
- **Baseline:** majority-class prediction.
- **Hyperparameter tuning:** GridSearchCV with five-fold stratified cross-validation and macro F1 scoring for Decision Tree and Random Forest.
- **Evaluation:** accuracy, macro precision, macro recall, macro F1-score, confusion matrices, macro specificity, and weighted one-vs-rest ROC-AUC.

Preprocessing is fitted within training pipelines to avoid test-set leakage during training and tuning.

## 🏆 Results and Model Comparison

| Model | Accuracy | Macro Precision | Macro Recall | Macro F1 |
| :--- | ---: | ---: | ---: | ---: |
| Majority Class Baseline | 0.546 | 0.137 | 0.250 | 0.177 |
| Logistic Regression | 0.769 | 0.733 | 0.707 | 0.711 |
| K-Nearest Neighbors | 0.692 | 0.712 | 0.606 | 0.644 |
| Decision Tree | 0.708 | 0.660 | 0.682 | 0.670 |
| **Random Forest** | **0.823** | **0.862** | **0.749** | **0.794** |
| Gaussian Naive Bayes | 0.285 | 0.330 | 0.432 | 0.275 |
| Support Vector Machine | 0.785 | 0.830 | 0.696 | 0.745 |
| Tuned Decision Tree | 0.754 | 0.737 | 0.695 | 0.710 |
| Tuned Random Forest | 0.823 | 0.870 | 0.736 | 0.787 |

> **Best observed model: Random Forest** — 82.31% test accuracy and approximately 0.794 macro F1-score. The tuned Random Forest matched its accuracy but had a slightly lower macro F1-score.

All values are taken from the executed project notebook and rounded for presentation. The best-model ranking is based on the observed test results, not an independent external validation set.

## 🛠️ Technologies Used

| Technology | Purpose |
| :--- | :--- |
| Python | Programming language |
| Google Colab / Jupyter | Notebook environment |
| Pandas & NumPy | Data processing and numerical analysis |
| Matplotlib & Seaborn | Data visualization |
| Scikit-learn | Preprocessing, training, tuning and evaluation |

## 📁 Repository Structure

```text
CSE303-Group10-Mini-Project/
├── CSE_303_Project(Group_10).ipynb  # Complete project notebook
├── student-por.csv               # Original dataset
└── README.md                     # Project documentation
```

## 🚀 How to Run

1. Download `CSE_303_Project(Group_10).ipynb` and open it in [Google Colab](https://colab.research.google.com/).
2. Download `student-por.csv` from this repository. The notebook expects a comma-separated CSV named `student-por.csv`. If the downloaded source uses semicolons, convert it to comma-separated CSV first.
3. Upload the CSV to the Colab session or use the notebook's upload prompt.
4. Select **Runtime → Run all** to execute the notebook from start to finish.
5. Review the EDA plots, classification results, and confusion matrices.

For a local Jupyter environment, install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

Keep the CSV in the same working directory as the notebook. The prepared `student_performance.csv` file is generated automatically during execution.

## 🔍 Limitations and Future Work

The dataset covers only two schools and has an imbalanced target distribution. Previous grades are important predictors and may not be available for early intervention. Future work could evaluate the approach using additional schools, independent test data, and models that do not require previous grades.

## 🤝 Team Contributions

All three team members worked collaboratively throughout the project, sharing responsibilities for data preprocessing, exploratory data analysis, model implementation, hyperparameter tuning, performance evaluation, result interpretation, and report preparation. The final project was completed through mutual cooperation and discussion.

## 📚 References

- P. Cortez, [Student Performance Dataset](https://doi.org/10.24432/C5TG7T), UCI Machine Learning Repository, 2014.
- P. Cortez and A. Silva, *Using Data Mining to Predict Secondary School Student Performance*, 2008.
- L. Breiman, [Random Forests](https://doi.org/10.1023/A:1010933404324), *Machine Learning*, 2001.

---

<div align="center">

**Group 10 · CSE303 · East West University**  
Developed collaboratively as an academic mini project.

</div>
