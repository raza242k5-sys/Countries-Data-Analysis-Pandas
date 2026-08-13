# 🌍 Countries Data Analysis using Pandas

A beginner-friendly **Data Analysis project using Python and Pandas** to explore and analyze country-level data.

This project uses a country dataset containing information such as **population, capital city, region, continent, political leader, democratic score, and full country name**. The analysis answers practical questions using Pandas filtering, sorting, string operations, counting, and data exploration techniques.

---

## 📌 Project Overview

The goal of this project is to practice fundamental **Data Analysis with Pandas** by extracting useful information and insights from a structured country dataset.

The project demonstrates how Pandas can be used to:

* Filter data based on conditions
* Sort records based on numerical values
* Find highest and lowest values
* Select specific columns
* Count values
* Find unique values
* Analyze categorical data
* Search for specific text within columns
* Handle missing values
* Combine multiple Pandas operations

---

## ❓ Questions Answered

The following questions are answered in the Jupyter Notebook:

1. Which country has the highest population?
2. What is the capital of the country with the highest population?
3. Which country has the least population?
4. What is the capital of the country with the least population?
5. What are the top 5 countries with the highest democratic score?
6. How many total regions are there?
7. How many countries lie in the Eastern Europe region?
8. Who is the political leader of the 2nd highest populated country?
9. How many countries have unknown political leaders?
10. How many countries have **"Republic"** in their full name?
11. Which country in the African region has the highest population?

---

## 🛠️ Technologies Used

* 🐍 **Python**
* 🐼 **Pandas**
* 📓 **Jupyter Notebook**

---

## 📊 Dataset

The project uses the `countries.csv` dataset for data exploration and analysis.

The dataset contains country-level information such as:

* Country
* Full Country Name
* Capital City
* Currency
* Region
* Continent
* Demonym
* Latitude
* Longitude
* Population
* Political Leader
* Democratic Score
* And other country-related attributes

---

## 📂 Project Structure

```text
Countries-Data-Analysis-Pandas/
│
├── Countries-Data-Analysis-Pandas.ipynb
├── countries.csv
└── README.md
```

### Files Description

| File                                   | Description                                                     |
| -------------------------------------- | --------------------------------------------------------------- |
| `Countries-Data-Analysis-Pandas.ipynb` | Jupyter Notebook containing the complete analysis and solutions |
| `countries.csv`                        | Dataset used for the analysis                                   |
| `README.md`                            | Project documentation                                           |

---

## 🔎 Pandas Concepts Practiced

### 🔹 DataFrame Filtering

```python
df[df["continent"] == "Africa"]
```

Used to filter rows based on a specific condition.

### 🔹 Sorting Data

```python
df.sort_values("population", ascending=False)
```

Used to arrange countries based on population from highest to lowest.

### 🔹 Selecting Top Records

```python
df.head(5)
```

Used to retrieve the first five records after sorting.

### 🔹 Finding Unique Values

```python
df["region"].unique()
```

Used to identify the unique regions available in the dataset.

### 🔹 Counting Values

```python
df["political_leader"].value_counts()
```

Used to count the frequency of values in a column.

### 🔹 String Filtering

```python
df["country_long"].str.contains(
    "Republic",
    case=False,
    na=False
)
```

Used to find countries whose full name contains the word **"Republic"**.

### 🔹 Boolean Indexing

```python
df[df["continent"] == "Africa"]
```

Used to select rows that satisfy a particular condition.

### 🔹 Missing Value Handling

```python
na=False
```

Used with string operations to safely handle missing values.

---

## 🎯 Learning Objectives

Through this project, I practiced how to:

* Load and work with CSV datasets using Pandas
* Explore the structure of a dataset
* Filter rows based on conditions
* Sort data based on numerical columns
* Identify maximum and minimum values
* Work with categorical data
* Handle missing values
* Perform string-based filtering
* Select specific DataFrame columns
* Count and analyze values
* Convert real-world questions into Pandas queries

---

## 📈 Skills Demonstrated

**Python • Pandas • Data Exploration • Data Filtering • Sorting • Boolean Indexing • String Operations • Value Counting • Unique Value Analysis • Missing Value Handling • DataFrame Selection**

---

## 👨‍💻 About the Author

### 👨‍💻 Raza Ur Rahman

* 🎓 Computer Engineering Student
* 🐍 Python & Pandas Learner
* 💡 Interested in Data Analytics, Machine Learning & AI
* 🚀 Passionate about building practical, real-world projects

**GitHub:** [raza242k5-sys](https://github.com/raza242k5-sys)

**LinkedIn:** [Raza Ur Rahman](https://linkedin.com/in/razarahman242k5)

---

⭐ If you find this project useful, feel free to **star the repository!**
