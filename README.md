# Abalone-Clustering-and-Fitting

## Project Overview

This project analyses the Abalone dataset using exploratory data analysis, K-means clustering and linear regression. The main objective is to identify size-based groups and predict shucked weight using whole weight.

## Dataset

- Dataset: Abalone
- File name: `abalone.csv`
- Original observations: 4,177
- Cleaned observations: 4,173
- Number of variables: 9
- Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/1/abalone)

## Methodology

- Data cleaning and preprocessing
- Descriptive statistical analysis
- Categorical, relational and statistical visualisation
- Feature standardisation using StandardScaler
- Elbow and silhouette analysis
- K-means clustering and cluster membership prediction
- Linear regression fitting
- Confidence intervals and prediction intervals
- Residual analysis and model evaluation

## Python Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Statsmodels

## Key Results

| Metric | Result |
|---|---:|
| Optimal number of clusters | 2 |
| Silhouette score | 0.5497 |
| Cluster 1 observations | 1,886 |
| Cluster 2 observations | 2,287 |
| Pearson correlation (whole and shucked weight) | 0.9694 |
| Training R² | 0.9400 |
| Testing R² | 0.9381 |
| RMSE | 0.0541 |
| MAE | 0.0358 |
| Prediction interval coverage | 93.77% |

## Visualisations

- Abalone category distribution
- Length and whole weight scatter plot
- Pearson correlation heatmap
- Elbow and silhouette plots
- K-means clusters and predicted memberships
- Linear regression with prediction uncertainties
- Residual diagnostic plot

## How to Run

1. Download the Jupyter notebook.
2. Open the notebook in Google Colab.
3. Run all code cells.
4. Upload the `abalone.csv` dataset when prompted.
5. Review the generated graphs, statistics and predictions.
6. Download the generated output ZIP file.

## Limitations

The clustering identifies size-based groups rather than confirmed biological populations. Regression results are influenced by the part–whole relationship between whole and shucked weight. Residual analysis indicates heteroscedasticity, which may affect prediction interval reliability for larger specimens.

## Conclusion

The analysis identified two size-based clusters and demonstrated strong linear predictive performance for shucked weight. The findings support exploratory segmentation and tissue-weight estimation, although further validation is required before practical application.
