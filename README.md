# WORKFORCE 2030: Decoding the Impact of AI Exposure on the U.S. Labor Market

## Project Overview

WORKFORCE 2030 is a Big Data Analytics project that investigates the relationship between Artificial Intelligence (AI) exposure and labor-market patterns in the United States.

As AI technologies continue to evolve, understanding how different occupations may be affected becomes increasingly important. This project combines large-scale employment data with an AI Occupational Exposure index to examine how AI exposure relates to employment, unemployment, earnings, working hours, industries, and occupational trends.

Using Apache Spark and machine learning techniques, the project aims to identify patterns and provide data-driven insights into the changing U.S. labor market.

**Important:** AI exposure does not necessarily imply job replacement. This project examines statistical relationships and patterns; it does not establish that AI directly causes employment changes.

## Project Objectives

- Analyze employment and unemployment trends across different AI exposure levels.
- Identify occupations with relatively high AI exposure.
- Investigate differences in earnings and working hours across exposure groups.
- Examine AI exposure patterns across industries and demographic categories.
- Analyze employment changes over time using year-over-year comparisons.
- Apply clustering to identify groups of occupations with similar characteristics.
- Generate insights that help explain potential labor-market transformations.

## Datasets

The project combines two primary data sources:

### 1. Current Population Survey (CPS)

The Current Population Survey provides U.S. labor-market information, including employment status, occupation, industry, earnings, working hours, and demographic characteristics.

The project uses IPUMS CPS Basic Monthly data covering the intended study period of January 2016 to October 2026.

### 2. AI Occupational Exposure (AIOE)

The AI Occupational Exposure index, developed by Felten, Raj, and Seamans (2021), provides occupation-level scores representing the relationship between occupational tasks and AI capabilities.

The AIOE data is linked to CPS occupational classifications through an occupation crosswalk.

## Technologies and Tools

- **Python** – Data processing and analysis.
- **Apache PySpark** – Distributed data processing and large-scale aggregations.
- **Pandas** – Tabular data handling and output preparation.
- **NumPy** – Numerical operations.
- **Matplotlib / Seaborn** – Data visualization.
- **Scikit-learn** – K-Means clustering, feature scaling, and model evaluation.
- **Jupyter Notebook / Google Colab** – Development and experimentation.
- **Streamlit** – Intended interactive dashboard technology.

## Project Workflow

The project is organized into the following stages:

1. **Data Ingestion and EDA:** Load the datasets, inspect their structure, examine distributions, and identify data-quality issues.
2. **Preprocessing and Data Integration:** Clean and standardize CPS variables, handle missing and special values, prepare occupational classifications, and integrate AIOE exposure scores.
3. **Core Analysis:** Investigate employment, unemployment, occupational exposure, industry patterns, earnings, and working hours.
4. **Advanced Analysis:** Apply Spark window functions, year-over-year comparisons, occupational segmentation, and multi-dimensional analysis.
5. **Clustering:** Apply K-Means to group occupations based on AI exposure, employment, and earnings characteristics.
6. **Dashboard Data Preparation:** Aggregate and export analytical datasets for dashboard development.

## Analytical Questions

The project explores questions including:

- How have employment and unemployment patterns changed over time?
- Which occupations have the highest AI exposure scores?
- How does AI exposure vary across industries?
- How do earnings and working hours compare between exposure groups?
- Which high-exposure occupations show declining employment patterns?
- How do employment trends differ across demographic groups?
- Can occupations be grouped into meaningful clusters based on their characteristics?

## Machine Learning: K-Means Clustering

K-Means clustering is used to identify groups of occupations with similar characteristics.

The clustering process considers:

- AI Occupational Exposure scores.
- Average monthly weighted employment.
- Weighted weekly earnings.

Employment is log-transformed to reduce scale differences, and features are standardized before clustering.

Multiple values of K are evaluated using silhouette scores. Among the tested configurations, **K = 2 achieved the highest silhouette score of 0.5271**.

The resulting clusters represent similarities between occupations, not predictions of job losses or AI-driven replacement.

## Project Structure

```text
WORKFORCE-2030/
│
├── 01_data_ingestion_eda.ipynb
├── 02_preprocessing_linkage.ipynb
├── 03_core_analysis.ipynb
├── 04_advanced_analysis.ipynb
├── 05_clustering.ipynb
├── 06_dashboard_data.ipynb
│
├── data/
│   ├── raw/
│   └── processed/
│
├── outputs/
│
└── README.md
```

*The directory structure above describes the intended organization; actual data and output folders may vary depending on the execution environment.*

## Key Methodological Considerations

- CPS observations are person-month records, not necessarily unique individuals across the entire study period.
- CPS survey weights are used when estimating population-level labor-market measures.
- Earnings analyses are restricted to the applicable earnings-data universe.
- Earnings coverage is more limited than the overall employment data, so some analyses use a shorter study period.
- The AIOE index measures potential occupational exposure rather than actual AI adoption.
- The analysis is observational and should not be interpreted as evidence of causation.

## Expected Outcomes

The project aims to provide a structured view of how AI exposure relates to different dimensions of the U.S. labor market. Through large-scale data analysis and occupational clustering, it seeks to identify patterns, differences, and potential areas of labor-market transformation.

## Team

Developed as part of the Big Data Analytics course at the Arab Academy for Science, Technology & Maritime Transport (
