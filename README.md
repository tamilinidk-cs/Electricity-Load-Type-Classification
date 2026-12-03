# Electricity Load Type Classification Using Machine Learning

## Project Overview
This project develops a machine learning classification model to predict the electricity load type of a power system based on historical electricity consumption data.

The model classifies electricity consumption into three categories:
- Light_Load
- Medium_Load
- Maximum_Load

## Objectives
- Perform data preprocessing and cleaning.
- Conduct Exploratory Data Analysis (EDA).
- Apply feature engineering to extract useful time-based features.
- Train and compare multiple machine learning classification algorithms.
- Evaluate the final model using classification metrics.

## Dataset
The dataset contains electricity consumption and power-system measurements, including:
- Usage_kWh
- Lagging and Leading Reactive Power
- CO2
- Power Factor
- NSM (Number of Seconds from Midnight)
- Load_Type

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Models
The following models were evaluated:
- Decision Tree
- Balanced Decision Tree
- Random Forest
- Balanced Random Forest
- Gradient Boosting
- Tuned Random Forest

The tuned Random Forest model was selected based on validation performance.

## Data Splitting
The dataset was divided chronologically:
- Training data: January to November 2018
- Testing data: December 2018

A separate chronological validation split was used for model comparison and tuning.

## Final Test Results

| Metric | Result |
|---|---:|
| Accuracy | 95.50% |
| Macro Precision | 95% |
| Macro Recall | 95% |
| Macro F1-score | 95% |

## Visualizations
The notebook includes:
- Exploratory data analysis
- Confusion matrix heatmap
- Feature importance graph
- Actual vs Predicted Load Type Distribution
- Model performance comparison

## How to Run
1. Download or clone this repository.
2. Keep the notebook and `load_data.csv` in the same folder.
3. Open the notebook using Jupyter Notebook.
4. Install the required Python libraries if they are not already installed.
5. Run the notebook cells in order.

## Conclusion
The tuned Random Forest classifier achieved 95.50% accuracy on the unseen December 2018 test data. The project demonstrates data preprocessing, feature engineering, model comparison, hyperparameter tuning, and evaluation of a multi-class classification problem.
