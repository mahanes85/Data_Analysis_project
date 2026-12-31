# 🎬 Box Office Data Analysis

A data analysis project developed with Python to explore movie box office performance, identify revenue patterns, and investigate relationships between features such as genre, original language, audience ratings, and vote counts.

The project covers the main stages of data analysis, from data understanding and cleaning to exploratory data analysis, visualization, and statistical hypothesis testing.

## 📋 Table of Contents

- [Project Features](#-project-features)
- [Data Analysis Workflow](#-data-analysis-workflow)
- [Statistical Tests](#-statistical-tests)
- [Technologies Used](#-technologies-used)
- [Installation and Setup](#-installation-and-setup)
- [How to Run](#-how-to-run)
- [Project Structure](#-project-structure)
- [Main Project Sections](#-main-project-sections)
- [Key Findings](#-key-findings)

## ✨ Project Features

### Data Understanding and Exploration

- 📊 **Dataset Overview:** Inspecting the number of records, columns, and data types.
- 🔎 **Feature Exploration:** Identifying numerical and categorical variables.
- 📋 **Descriptive Statistics:** Examining measures such as mean, median, minimum, maximum, and standard deviation.
- 🧹 **Data Quality Checks:** Identifying missing values, duplicate records, and invalid values.
- 📈 **Outlier Analysis:** Identifying and examining outliers in worldwide revenue without automatically removing high-value observations.

### Data Cleaning and Preprocessing

- 🔄 Converting revenue columns to numeric data types.
- 🔢 Converting movie ratings to numeric values.
- 🎭 Extracting the primary genre from genre information.
- 🌐 Grouping movies by original language into English, Non-English, and Unknown categories.
- ⭐ Creating rating groups for group-based analysis.
- ✅ Retaining records with incomplete descriptive information when the key columns required for an analysis are available.

### Exploratory Data Analysis (EDA)

- 📊 Univariate analysis of numerical and categorical variables.
- 🔗 Bivariate analysis to explore relationships between variables.
- 🧩 Multivariate analysis using comparative visualizations.
- 💰 Exploring worldwide, domestic, and international revenue.
- ⭐ Investigating the relationship between movie ratings, vote counts, and worldwide revenue.
- 🎭 Comparing revenue and ratings across genres.
- 🌍 Exploring movie performance by original language and production country.
- 📅 Analyzing box office trends from 2000 to 2024.

### GroupBy Analysis

- Calculating count, mean, median, minimum, and maximum revenue across different groups.
- Comparing revenue and ratings by release year.
- Examining the performance of primary genres.
- Comparing movies by original language group.
- Analyzing revenue and vote counts across rating groups.
- Exploring movie production countries.

### Data Visualization

- 📉 Histograms to examine numerical variable distributions.
- 📦 Boxplots to explore data spread and outliers.
- 📊 Bar charts to compare categories and groups.
- 🔵 Scatter plots to investigate relationships between variables.
- 🔗 Pairplots to explore relationships among multiple numerical variables.

## 📐 Statistical Tests

Statistical tests were selected according to variable types, the number of groups, and whether observations were independent or paired. The significance level was set to 0.05.

- **Chi-Square Test:** Examining the association between original language group and movie rating group.
- **Levene’s Test:** Testing the equality of movie-rating variances across selected genres.
- **One-Way ANOVA:** Comparing mean movie ratings across six selected primary genres.
- **Mann–Whitney U Test:** Comparing worldwide revenue distributions between English-language and Non-English-language movies.
- **Wilcoxon Signed-Rank Test:** Comparing paired domestic and international revenue values.

## 🛠️ Technologies Used

- **Programming Language:** Python 3
- **Development Environment:** Jupyter Notebook
- **Data Analysis and Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Statistical Analysis:** SciPy

## 📦 Installation and Setup

### Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- The project dataset file

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

### Clone the Repository

```bash
git clone https://github.com/mahanes85/box-office-analysis.git
```

### Navigate to the Project Directory

```bash
cd box-office-analysis
```

## 🚀 How to Run

1. Open the notebook using Jupyter Notebook or JupyterLab.
2. Place the dataset file `enhanced_box_office_data(2000-2024)u.csv` in the location expected by the notebook.
3. Run the notebook cells in order to execute the data understanding, cleaning, preprocessing, analysis, visualization, and statistical testing steps.

## 📁 Project Structure

```text
box-office-analysis/
│
├── box_office_analysis.ipynb
│   └── Data analysis, visualization, and statistical testing
│
├── enhanced_box_office_data(2000-2024)u.csv
│   └── Dataset used in the project
│
└── README.md
    └── Project documentation
```

## 📚 Main Project Sections

1. **Data Understanding:** Exploring the overall dataset structure, number of records and features, variable types, and initial descriptive statistics.
2. **Data Quality:** Checking for missing values, duplicate records, invalid values, and outliers, while assessing the quality of the key columns.
3. **Data Cleaning:** Identifying and handling data quality issues while preserving valid information and avoiding unnecessary record removal.
4. **Data Preprocessing:** Converting data types and creating new features, such as primary genre, language group, and rating group, for further analysis.
5. **GroupBy Analysis:** Grouping movies by release year, genre, original language, rating group, and production country, then calculating statistical measures for each group.
6. **Statistical Analysis:** Using descriptive statistics and visualizations to examine variable distributions and relationships, followed by statistical hypothesis testing.
7. **Conclusion:** Summarizing the analysis results and highlighting observed patterns in box office revenue, genres, original languages, movie ratings, and vote counts.

## 📌 Key Findings

- Worldwide movie revenue has a wide spread and a right-skewed distribution.
- A relatively small number of movies generate very high revenue; therefore, high revenue values are not necessarily data errors.
- Comedy, Drama, and Action are among the most frequent primary genres in the dataset.
- English is the most common original language in the dataset.
- A statistically significant association was observed between original language group and movie rating group.
- Mean movie ratings differ significantly across the selected genres.
- Worldwide revenue distributions differ significantly between English-language and Non-English-language movies.
- A statistically significant paired difference was observed between domestic and international revenue values in the analyzed data.

The findings are based on the available dataset and observed statistical relationships. They do not, by themselves, establish cause-and-effect relationships.
