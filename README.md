# Data Science Workflow: Data Cleaning and Exploratory Data Analysis

## Project Objective

The objective of this project is to demonstrate the complete data science workflow by loading a dataset, inspecting its structure, cleaning the data, performing exploratory data analysis (EDA), and exporting the cleaned dataset. This project was completed as part of a Data Science Internship module.

## Dataset Source

- **Dataset:** Iris Dataset
- **Source:** Kaggle Open Dataset
- **Description:** The Iris dataset contains measurements of iris flowers, including sepal length, sepal width, petal length, petal width, and species classification. It is widely used for learning data analysis and machine learning techniques.

## Repository Structure

```
ds-workflow-intro/
│
├── README.md
├── .gitignore
│
├── data/
│   ├── raw_dataset.csv
│   └── cleaned_dataset.csv
│
├── notebooks/
│   └── eda_and_cleaning.ipynb
│
└── docs/
    └── summary_report.pdf
```

## Technologies Used

- Python 3
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Project Workflow

1. Loaded the Iris dataset using Pandas.
2. Inspected the dataset structure and summary statistics.
3. Checked for missing values and duplicate records.
4. Verified data types and cleaned the dataset.
5. Performed Exploratory Data Analysis (EDA).
6. Created visualizations including histograms, boxplots, pairplots, and a correlation heatmap.
7. Exported the cleaned dataset as a new CSV file.

## How to Run the Project

1. Clone this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

3. Open the notebook located in the `notebooks` folder.

4. Run all cells sequentially.

## Key Insights

- The Iris dataset contains 150 observations and 5 columns.
- No missing values were found.
- Duplicate records were checked and removed if present.
- Petal length and petal width showed a strong positive correlation.
- The dataset is clean and suitable for machine learning applications.
