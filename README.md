# StackOverflow Developer Survey Analysis

A comprehensive data science project analyzing the StackOverflow Developer Survey to understand developer demographics, career paths, and compensation factors.

## Motivation

This project was developed as part of the Udacity Data Scientist elective program. The goal is to analyze the annual StackOverflow Developer Survey 2025 to answer key business questions about developer demographics, compensation drivers, and career trajectories. The analysis aims to provide actionable insights for understanding what factors influence developer salaries and to build predictive models for compensation estimation.

## Libraries Used

The project uses the following Python libraries:

| Library | Purpose |
|---------|---------|
| **pandas** | Data manipulation and analysis |
| **numpy** | Numerical computing |
| **matplotlib** | Data visualization |
| **seaborn** | Statistical data visualization |
| **scikit-learn** | Machine learning models and preprocessing |
| **xgboost** | Gradient boosting models |

## Files in the Repository

| File | Description |
|------|-------------|
| `project.ipynb` | Main Jupyter notebook containing the complete CRISP-DM analysis workflow (EDA, data cleaning, modeling, evaluation) |
| `results.csv` | [StackOverflow Developer Survey dataset (49,191 rows × 172 columns)](https://github.com/StackExchange/Survey/blob/main/packages/archive/2025/results.csv) |
| `requirements.txt` | Python dependencies required to run the project |
| `README.md` | This file |

### Visualizations

The `visualizations/` directory contains all generated plots:

- `demographics.png` - Developer demographic distributions (age, education, employment, etc.)
- `compensation_analysis.png` - Compensation analysis by various factors
- `compensation_distribution_BoxPlot.png` - Box plot of compensation distribution
- `correlation_analysis.png` - Correlation heatmap of features
- `model_evaluation_linear.png` - Linear regression model evaluation plots
- `models_comparison.png` - Comparison of multiple ML algorithms
- `feature_importance.png` - Feature importance from the best model

## Analysis Summary

### Key Findings

1. **Demographics**: The majority of developers are in the 25-44 age range, hold Bachelor's or Master's degrees, and work in full-time employment.

2. **Compensation**: Median developer compensation varies significantly by:
   - Work Experience (strongest predictor)
   - Age group
   - Education level
   - Organization size

3. **Model Performance**: Five models were compared using 10-fold cross-validation:

| Model | RMSE | R² Score |
|-------|------|----------|
| Gradient Boosting | 50,039 | 0.2286 |
| Ridge Regression | 50,675 | 0.2089 |
| Linear Regression | 50,676 | 0.2089 |
| XGBoost | 51,130 | 0.1946 |
| Random Forest | 53,413 | 0.1211 |

4. **Best Model**: Gradient Boosting achieved the best performance with R² = 0.2286, explaining approximately 23% of the variance in compensation.

5. **Most Important Feature**: **Work Experience** is by far the most important predictor of developer compensation, followed by organization size.

6. **Prediction Example**: A developer with 5 years of experience, age 41 (35-44), Master's degree, working at a small company (<20 employees) has a predicted salary of approximately **$60,343/year**.

### Interpretation

An R² score of ~0.23 is reasonable for real-world compensation data, which is inherently noisy and depends on many unobserved factors (location, specific skills, company prestige, negotiation ability, etc.). This explains more variance than many salary prediction models in similar domains.

## How to Run

1. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. If XGBoost is not installed:
   ```bash
   pip install xgboost
   ```

3. Open and run the notebook:
   ```bash
   jupyter notebook project.ipynb
   ```

## Acknowledgments

- **StackOverflow** for publishing the annual Developer Survey dataset
- **Udacity** for providing the Data Scientist elective curriculum
- **scikit-learn** for the machine learning tools
- **XGBoost** for the gradient boosting implementation