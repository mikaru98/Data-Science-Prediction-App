# Predicting Data Scientist Salaries in the USA Using Machine Learning

## Repository Outline

```text
1. description.md                   - Brief description of this project
2. eda_modeling.ipynb               - Main notebook containing EDA, preprocessing, model training, and model evaluation
3. inference.ipynb                  - Inference notebook for testing predictions on unseen data
4. eda_data.csv                     - Dataset used for EDA and modeling
5. url.txt.txt                      - File containing URLs related to the completed project
6. deployment/                      - Folder containing all files for application deployment
   ├── Dockerfile                   - Docker configuration for containerizing the application
   ├── requirements.txt             - List of required Python libraries
   └── src/
       ├── streamlit_app.py         - Entry point of the Streamlit application
       ├── eda.py                   - Interactive EDA page in the application
       └── prediction.py            - Interactive salary prediction page in the application
```

## Problem Background

The Data Science profession is currently growing rapidly and has become one of the most in-demand career fields. However, salary offers often vary depending on several factors, such as skills, seniority level, company size, location, and industry sector. This variation makes it difficult for both job seekers and companies to determine fair and competitive compensation.

Through this project, a predictive model was built to estimate the average salary of a Data Science position based on the characteristics of the job and the company. The benefits include:

1. **For job seekers**, especially Indonesian diaspora in the United States: This project helps them understand relevant salary standards based on their qualifications, such as proficiency in Python, R, Excel, AWS, and other skills. This can support better salary negotiation and career preparation.
2. **For companies and recruiters in the United States**: This project can be used as a benchmark for offering competitive salaries in the job market.

## Project Output

This project produces two main outputs:

1. **Machine Learning Model** — A Decision Tree model that has been trained and tuned to predict the average annual salary, in thousands of USD, for Data Science positions based on features such as role, seniority, location, company size, industry sector, revenue, and required skills.
2. **Interactive Web Application** — A Streamlit-based application deployed using Docker, consisting of two pages:

   * **EDA Page**: Displays interactive data exploration, including a correlation heatmap between features.
   * **Prediction Page**: Provides an input form where users can enter job details and receive an estimated salary prediction directly.

## Data

* **Data Source**: This dataset contains Data Science job postings collected from Glassdoor and is available on Kaggle.
* **Data Size**: 742 rows × 33 columns
* **Target Variable**: `avg_salary` — average annual salary in thousands of USD, calculated from the average of `min_salary` and `max_salary`
* **Main Features Used in the Model**:

| Column              | Type        | Description                                                                   |
| ------------------- | ----------- | ----------------------------------------------------------------------------- |
| `Rating`            | Numerical   | Company rating on Glassdoor, ranging from 1.0 to 5.0                          |
| `Size`              | Categorical | Company size based on number of employees                                     |
| `Type of ownership` | Categorical | Type of company ownership, such as private, public, etc.                      |
| `Sector`            | Categorical | Company industry sector                                                       |
| `Revenue`           | Categorical | Company annual revenue range                                                  |
| `job_state`         | Categorical | US state where the job is located                                             |
| `seniority`         | Categorical | Seniority level, such as junior, senior, or unspecified                       |
| `job_simp`          | Categorical | Simplified job role category, such as data scientist, analyst, engineer, etc. |
| `age`               | Numerical   | Company age in years                                                          |
| `python_yn`         | Binary      | Whether Python is required                                                    |
| `R_yn`              | Binary      | Whether R is required                                                         |
| `spark`             | Binary      | Whether Spark is required                                                     |
| `aws`               | Binary      | Whether AWS is required                                                       |
| `excel`             | Binary      | Whether Excel is required                                                     |
| `hourly`            | Binary      | Whether the salary is hourly-based                                            |

## Method

Five Supervised Learning regression algorithms were tested and compared using the **Mean Absolute Error (MAE)** metric:

| Model                        | Description                                              |
| ---------------------------- | -------------------------------------------------------- |
| K-Nearest Neighbors (KNN)    | A model based on distance similarity between data points |
| Support Vector Machine (SVM) | A model based on a separating hyperplane                 |
| Decision Tree                | A model based on decision tree structures                |
| Random Forest                | An ensemble of multiple Decision Trees trained together  |
| Gradient Boosting (XGBoost)  | A step-by-step boosting method                           |

**Decision Tree** was selected as the best model because it achieved the lowest **MAE** after the hyperparameter tuning process compared to the other four algorithms. The model was then saved and deployed in the Streamlit application.

## Stacks

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Plotly
* Streamlit
* joblib
* pickle
* Docker

## Reference

- [Dataset - Data Science Jobs (Glassdoor) di Kaggle](https://www.kaggle.com/datasets/picklesueat/data-science-jobs-salaries)
- [Deployment App - Hugging Face Spaces](https://huggingface.co/spaces)
- [Streamlit Documentation](https://docs.streamlit.io)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
