# Industrial Quality Classification

## Overview
This project uses Machine Learning to classify industrial product quality based on manufacturing-related features.

The goal is to predict whether a product has good or bad quality using numerical measurements.

## Dataset
The dataset contains 2,000 records and 7 columns.

Features:
- `texture`
- `symmetry`
- `area`
- `edge_density`
- `color_intensity`
- `defect_ratio`

Target variable:
- `quality` (0 = Bad Quality, 1 = Good Quality)

## Data Analysis
The project includes:
- Dataset exploration
- Checking missing values
- Descriptive statistical analysis
- Quality distribution visualization
- Missing value imputation
- Outlier detection and removal

After data cleaning, 1,902 records remained.

## Machine Learning Model
- Random Forest Classifier

## Model Evaluation
The model was evaluated using:
- Accuracy Score
- Precision
- Recall
- F1-score
- Confusion Matrix

## Results

The Random Forest Classifier achieved an accuracy of **88.19%**.

| Metric | Class 0 | Class 1 |
|---|---:|---:|
| Precision | 95% | 86% |
| Recall | 65% | 98% |
| F1-score | 77% | 92% |

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
industrial-quality-classification/
│
├── README.md
├── industrial-quality-classification.ipynb
└── industrial.csv
```

## How to Run
1. Clone this repository.
2. Install the required libraries.
3. Place the dataset file (`industrial.csv`) in the project directory.
4. Open the notebook and run all cells.

Install dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

## Author

**Sara Bayrami**

---

*This project is for educational purposes only.*