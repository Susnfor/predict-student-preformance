# Predicting Student Performance

A supervised learning project built to predict student final grades based on demographic, behavioural, and study-related features. This repository contains the complete analysis pipeline from data preprocessing through model evaluation.

## Overview

This project applies multiple supervised learning algorithms (Logistic Regression, Decision Trees, k-NN) to predict student academic performance. The implementation demonstrates end-to-end ML workflow best practices including robust preprocessing, feature selection, cross-validation, and comprehensive model evaluation.

**Key components:**
- Data cleaning and categorical encoding
- Exploratory data analysis with correlation analysis and distribution visualization
- Feature selection using chi-squared, ANOVA F-test, mutual information, and tree-based importance
- Multiple classification models with cross-validation
- Performance evaluation using accuracy, precision, recall, F1-score, and confusion matrices

## Dataset

**Source:** [Student Performance and Learning Style](https://www.kaggle.com/datasets/adilshamim8/student-performance-and-learning-style/data) (Kaggle)

The dataset contains 10,000 student records with 15 features including:
- Demographic information (Gender, Age)
- Study habits (Study Hours per Week, Sleep Hours per Night)
- Behavioural factors (Attendance Rate, Participation in Discussions)
- Technology usage (Use of Educational Tech, Online Courses Completed)
- Target variable: Final Grade (A, B, C, D, F)

**Note:** The dataset file (`student_performance_large_dataset.csv`) is not included in this repository. Download it from the Kaggle link above.

## Project Structure

```
.
├── student_performance.ipynb    # Main analysis notebook
├── student_performance.html     # Static HTML export
├── requirements.txt             # Python dependencies
├── LICENSE                      # GPL-3.0
└── student_performance_large_dataset.csv  # Dataset (not tracked)
```

## Installation & Setup

1. Clone the repository:
```bash
git clone https://github.com/Susnfor/predict-student-preformance.git
cd predict-student-preformance
```

2. Create and activate a virtual environment:
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Download the dataset from Kaggle:

**Option Manual Download**
- Visit [Kaggle dataset page](https://www.kaggle.com/datasets/adilshamim8/student-performance-and-learning-style/data)
- Download `student_performance_large_dataset.csv`
- Place it in the project root directory


5. Launch Jupyter Notebook:
```bash
jupyter notebook student_performance.ipynb
```

Alternatively, view the static HTML export by opening `student_performance.html` in your browser.

## Methodology

### 1. Data Preprocessing
- Checked for missing values (none found)
- Removed non-predictive features (Student_ID)
- Encoded categorical variables using label encoding
- Created train/test split (80/20) with random state for reproducibility

### 2. Exploratory Data Analysis
- Distribution analysis of target variable (Final_Grade)
- Correlation heatmap to identify feature relationships
- Categorical variable frequency analysis

### 3. Feature Selection
Compared multiple feature selection methods:
- Chi-squared test
- ANOVA F-test
- Mutual information
- Extra Trees Classifier feature importance

### 4. Model Training & Evaluation
Implemented and compared:
- k-Nearest Neighbors (k-NN)
- Logistic Regression
- Decision Tree Classifier

For each model:
- 5-fold cross-validation on training data
- Training and test set accuracy
- Comprehensive metrics (accuracy, F1, precision, recall)
- Confusion matrix visualization

## Results

The notebook includes detailed performance metrics and visualisations for each model, including:
- Cross-validation scores with standard deviation
- Test set performance metrics
- Confusion matrices showing prediction patterns
- Decision tree visualisation (for tree-based models)

## License

This project is licensed under the GNU General Public License v3.0 - see the [LICENSE](LICENSE) file for details.

