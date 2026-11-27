# 🎬 Movie Rating Analysis

## 📌 Project Overview

Movie Rating Analysis is a Python-based data analysis project that explores the IMDb movie dataset to understand movie ratings, revenue patterns, movie releases, and director contributions.

The project uses Exploratory Data Analysis (EDA) techniques to clean, analyze, and visualize movie-related data. It helps identify rating distributions, highest-rated movies, revenue trends, and relationships between different movie attributes.

## 🎯 Project Objectives

- Analyze movie ratings and identify rating patterns.
- Identify the highest-rated and highest-revenue movies.
- Explore movie releases across different years.
- Analyze revenue and runtime distributions.
- Identify directors with the highest number of movies.
- Understand relationships between numerical movie attributes through visualizations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Jupyter Notebook | Development environment |

## 📂 Project Structure

```text
Movie-Rating-Analysis/
│
├── Movie Rating Analysis.ipynb
├── IMDB-Movie-Data.csv
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd Movie-Rating-Analysis
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Project

Open `Movie Rating Analysis.ipynb` and execute the cells to perform the analysis.

## 🔍 Project Workflow

### 1. Import Libraries
Imported Pandas, NumPy, Matplotlib, Seaborn, and Warnings for data analysis and visualization.

### 2. Dataset Loading
Loaded the IMDb movie dataset using Pandas.

### 3. Data Cleaning
- Checked dataset information and data types.
- Identified missing values.
- Replaced missing revenue and metascore values with their respective column means.
- Removed duplicate records.

### 4. Data Filtering
Filtered movies based on:
- Rating greater than 8.
- Movies released from 2015 onwards.
- Revenue greater than 200 million.
- Runtime greater than 150 minutes.

### 5. Data Sorting
Identified:
- Top 10 highest-rated movies.
- Top 10 highest-revenue movies.
- Top 10 most popular movies based on votes.

### 6. Data Grouping
Performed grouping operations to analyze:
- Average movie rating by year.
- Average revenue by year.
- Average runtime by year.
- Top 10 directors based on movie count.

### 7. Statistical Analysis
Calculated the following statistical measures for movie ratings:
- Minimum
- Maximum
- Mean
- Median
- Mode
- Variance
- Standard Deviation

## 📊 Data Visualizations

Created six visualizations to understand movie-related patterns:

1. **Rating Distribution:** Histogram showing the distribution of movie ratings.
2. **Movies Released Per Year:** Count plot showing the number of movies released each year.
3. **Top 10 Directors:** Horizontal bar chart showing directors with the highest movie counts.
4. **Rating vs Revenue:** Scatter plot showing the relationship between movie ratings and revenue.
5. **Revenue Distribution:** Histogram showing the distribution of movie revenue.
6. **Correlation Heatmap:** Displays correlations between numerical movie attributes.

## 📈 Key Outcomes

- Analyzed movie rating distributions and statistical measures.
- Identified top-rated, highest-revenue, and most-voted movies.
- Explored yearly movie release, rating, revenue, and runtime patterns.
- Examined director contributions.
- Visualized relationships between movie ratings, revenue, and other numerical attributes.

## 🚀 Future Enhancements

- Develop an interactive dashboard using Streamlit.
- Add genre-wise movie analysis.
- Build a movie recommendation system.
- Explore additional movie datasets for deeper analysis.

## 👩‍💻 Author

**Hema Latha Maddipatla**

- GitHub: https://github.com/Hemalathamaddipatla22
- LinkedIn: https://www.linkedin.com/in/maddipatla-hema-latha-b69865297/

---

⭐ If you find this project useful, feel free to explore the repository!
