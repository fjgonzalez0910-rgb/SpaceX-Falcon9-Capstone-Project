# SpaceX Falcon 9 Capstone Project

## Project Overview

This Data Science Capstone Project analyzes SpaceX Falcon 9 launch data to identify the factors associated with successful first-stage landings and to build machine learning models capable of predicting landing outcomes.

The project covers the complete data science workflow, including data collection, web scraping, data wrangling, exploratory data analysis, SQL analysis, interactive visualization, geospatial analysis, dashboard development, and predictive modeling.

## Project Objectives

The main objectives of this project are:

- Collect Falcon 9 launch data using the SpaceX API and web scraping.
- Clean and prepare the collected data for analysis.
- Explore relationships between launch characteristics and landing success.
- Analyze launch records using SQL.
- Visualize launch sites and geographic characteristics using Folium.
- Build an interactive dashboard using Plotly Dash.
- Develop and evaluate machine learning classification models.
- Identify the best-performing models for predicting Falcon 9 first-stage landing outcomes.

## Methodology

The project follows these major stages:

1. **Data Collection**
   - SpaceX API
   - Wikipedia web scraping

2. **Data Wrangling**
   - Data cleaning
   - Missing-value handling
   - Feature preparation
   - Landing outcome classification

3. **Exploratory Data Analysis**
   - Pandas
   - Matplotlib
   - Seaborn
   - SQL

4. **Interactive Visual Analytics**
   - Folium maps
   - Plotly Dash dashboard
   - Launch-site analysis
   - Payload and mission outcome analysis

5. **Predictive Analysis**
   - Logistic Regression
   - Support Vector Machine (SVM)
   - Decision Tree
   - K-Nearest Neighbors (KNN)

6. **Model Evaluation**
   - Classification accuracy
   - Confusion matrix
   - Comparison of model performance

## Technologies and Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Dash
- Folium
- BeautifulSoup
- SQL / SQLite
- Scikit-learn
- Jupyter Notebook
- GitHub

## Repository Structure

| File | Description |
|------|-------------|
| `jupyter-labs-spacex-data-collection-api.ipynb` | SpaceX API data collection |
| `jupyter-labs-webscraping.ipynb` | Web scraping of Falcon 9 launch records |
| `spacex_web_scraped.csv` | Dataset generated from web scraping |
| `labs-jupyter-spacex-Data wrangling.ipynb` | Data cleaning and preparation |
| `dataset_part_1.csv` | Initial processed dataset |
| `dataset_part_2.csv` | Dataset used for exploratory analysis |
| `edadataviz.ipynb` | Exploratory data analysis and visualization |
| `jupyter-labs-eda-sql-coursera_sqllite.ipynb` | SQL exploratory analysis |
| `dataset_part_3.csv` | Dataset used for interactive visual analytics |
| `lab_jupyter_launch_site_location.ipynb` | Folium geospatial launch-site analysis |
| `spacex-dash-app.py` | Interactive Plotly Dash application |
| `SpaceX_Machine Learning Prediction_Part_5.ipynb` | Machine learning and predictive analysis |
| `SpaceX_Falcon9_Capstone_Presentation_Francisco_Gonzalez.pptx` | Final project presentation |

## Key Findings

- Launch success improved significantly over time, with stronger success rates during the later years represented in the dataset.
- KSC LC-39A accounted for the largest share of successful launches in the dashboard analysis at **41.7%**.
- KSC LC-39A achieved a **76.9% launch success rate** in the site-specific dashboard analysis.
- Payload mass, booster version, launch site, and orbit type showed different patterns in relation to landing outcomes.
- Lower-to-medium payload ranges showed a broader concentration of successful missions.
- Geospatial analysis showed the geographic distribution of SpaceX launch facilities and their relationship with surrounding infrastructure and coastal areas.

## Machine Learning Results

Four classification algorithms were evaluated:

| Model | Test Accuracy |
|------|------:|
| Logistic Regression | **83.33%** |
| Support Vector Machine (SVM) | **83.33%** |
| Decision Tree | **66.67%** |
| K-Nearest Neighbors (KNN) | **83.33%** |

Logistic Regression, SVM, and KNN achieved the highest classification accuracy, resulting in a three-way tie at **83.33%**.

The Logistic Regression confusion matrix correctly classified **15 out of 18 test cases**, consisting of:

- 12 True Positives
- 3 True Negatives
- 3 False Positives
- 0 False Negatives

This indicates that the model successfully identified all actual successful landings in the test dataset, while its primary classification error involved predicting successful landings for three unsuccessful cases.

## Conclusion

The analysis demonstrates how data science techniques can be used to examine Falcon 9 launch operations and predict first-stage landing outcomes.

By combining API data collection, web scraping, SQL analysis, exploratory visualization, geospatial analysis, interactive dashboards, and machine learning, the project provides an end-to-end analytical workflow for understanding the factors associated with Falcon 9 landing success.

The predictive analysis showed that Logistic Regression, SVM, and KNN provided the strongest classification performance among the evaluated models, each achieving **83.33% test accuracy**.

## Author

**Francisco Gonzalez**

Data Science Capstone Project  
IBM Data Science Professional Certificate
