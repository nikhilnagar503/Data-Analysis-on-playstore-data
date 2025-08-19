# Data Analysis on Play Store Data

## Project Overview
This repository contains a reproducible exploratory data analysis (EDA) and modelling workflow for Google Play Store application data. The goal is to analyze app characteristics (category, rating, installs, price, content rating, size, last updated, etc.), discover patterns, detect data quality issues, produce visualizations, and build simple predictive models (for example: predicting app rating or classifying paid vs free apps) to demonstrate insights that can help developers and product teams.

## Dataset
- Typical source: Kaggle "Google Play Store" dataset or a cleaned export of Play Store metadata (CSV). If a dataset file is not present, download the dataset and save it to the repository's data/ directory as `playstore.csv`.
- Expected columns (may vary by dataset version): App, Category, Rating, Reviews, Size, Installs, Type, Price, Content Rating, Genres, Last Updated, Current Ver, Android Ver.

## Objectives
- Perform thorough EDA to understand distributions, missingness, and relationships.
- Clean and preprocess the dataset (fix datatypes, parse installs/prices, handle missing values, convert sizes and dates).
- Produce clear visualizations for top categories, ratings distribution, installs distribution, price vs rating, reviews vs rating, etc.
- Build baseline models like linear regression or tree-based models to predict rating or installs and evaluate performance.
- Document findings and recommend actionable insights.

## Repository structure
- data/                     - Dataset files (e.g., playstore.csv)
- notebooks/                - Jupyter notebooks for EDA, cleaning, modelling and visualizations
- reports/                  - Exported analysis reports and figures (optional)
- requirements.txt          - Python package dependencies
- README.md                 - This file

If your repo layout is different, update the paths above accordingly.

## Environment & Requirements
Recommended Python version: 3.8+.

Minimum packages (example):
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- plotly (optional, for interactive plots)
- jupyterlab or notebook

Create a virtual environment and install dependencies:

python -m venv venv
source venv/bin/activate  # macOS / Linux
venv\Scripts\activate     # Windows
pip install -r requirements.txt

If requirements.txt is not present, you can install packages manually:

pip install pandas numpy matplotlib seaborn scikit-learn plotly jupyterlab

## How to run
1. Ensure the dataset CSV is in data/playstore.csv. If you named it differently, update the notebook path/filename.
2. Start JupyterLab or Jupyter Notebook:

jupyter lab
# or
jupyter notebook

3. Open the notebooks/ folder and run the EDA notebook (typically named something like `playstore_eda.ipynb` or `01_eda.ipynb`). Execute cells top-to-bottom to reproduce the analysis.

## Recommended notebooks and workflow
- 01_data_overview.ipynb — initial data loading and quick summary of columns and missingness
- 02_data_cleaning.ipynb — data cleaning steps: convert installs to numeric, price to float, parse sizes and dates, handle missing values
- 03_eda_visualization.ipynb — univariate and bivariate visualizations, correlation analysis
- 04_modeling.ipynb — feature engineering and baseline models (regression/classification)
- 05_conclusions.ipynb — summary of results, findings, and next steps

Adjust names if your notebooks differ.

## Key analysis steps (detailed)
1. Data loading and initial inspection
   - Use pandas.read_csv with small samples to inspect dtypes and sample rows.
2. Data cleaning
   - Convert 'Installs' (e.g. "1,000+") to integers (1000).
   - Convert 'Size' (e.g. "19M", "1.2G", "Varies with device") to bytes or MB and handle 'Varies with device'.
   - Convert 'Price' (e.g. "$2.99") to floats.
   - Convert 'Reviews' to numeric.
   - Parse 'Last Updated' to datetime.
   - Handle missing ratings (drop or impute) and decide treatment for apps with very few reviews.
3. Exploratory analysis
   - Top categories by count and average rating.
   - Distribution of ratings and installs.
   - Price vs Rating and Paid vs Free comparisons.
   - Correlation heatmap of numeric features.
4. Feature engineering
   - Create new features like age_in_days from 'Last Updated', log-transformed installs and reviews, text-based features from 'App' or 'Genres' if needed.
5. Modeling
   - Simple baselines: Linear Regression for rating prediction, Random Forest for classification (e.g., Paid vs Free).
   - Use train/test split and cross-validation.
   - Evaluate with MAE / RMSE for regression and accuracy / ROC-AUC for classification.

## Visualizations
- Use seaborn and matplotlib for static plots: boxplots, violin plots, histograms, bar charts, scatter plots with trend lines.
- Use plotly express for interactive visuals.
- Save figures to reports/figures for inclusion in reports or presentations.

## Findings (template)
Replace the placeholders below with your actual findings after running the analysis.
- Most apps belong to categories: XXX, YYY, ZZZ.
- Average rating is X.X with median Y.Y; ratings are skewed towards ...
- Paid apps tend to have higher/lower ratings after controlling for category.
- Significant predictors for rating include: number of reviews, installs (log), category, and price.

## Reproducibility
- Pin package versions in requirements.txt to ensure reproducible runs.
- Use a notebook execution environment (Binder, Colab, or Docker) for easy sharing. Example Binder badge can be added once repository is ready.

## How to contribute
1. Fork the repository
2. Create a branch: git checkout -b feat-add-notebook
3. Make changes and commit: git commit -m "Add data cleaning notebook"
4. Push and open a Pull Request

Please include dataset sources and note any changes you make to raw data.

## License
This project is provided under the MIT License unless another license is specified in the repository. Add a LICENSE file if you want a different license.

## Contact
Maintainer: nikhilnagar503

Questions, suggestions or collaboration ideas are welcome — open an issue or a pull request.