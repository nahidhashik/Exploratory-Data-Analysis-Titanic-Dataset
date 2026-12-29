# Exploratory Data Analysis — Titanic Dataset

<p align="center"><img src="assets/titanic-banner.svg" alt="Line drawing of the RMS Titanic with the project title" width="100%"></p>

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nahidhashik/Exploratory-Data-Analysis-Titanic-Dataset/blob/main/Exploratory_Data_Analysis_Titanic_Dataset.ipynb)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458?logo=pandas&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-notebook-F9AB00?logo=googlecolab&logoColor=white)

A beginner-friendly exploratory data analysis (EDA) of the classic **Titanic passenger dataset**, done step by step in Google Colab with **pandas**. It walks through the first things a data analyst does with a new dataset: load it, understand its structure, and pull out the rows and columns that matter.

## At a glance

| | |
|---|---|
| **Notebook** | [`Exploratory_Data_Analysis_Titanic_Dataset.ipynb`](Exploratory_Data_Analysis_Titanic_Dataset.ipynb) |
| **Dataset** | Titanic `train.csv` (Kaggle *Titanic — Machine Learning from Disaster*): 891 passengers, 12 columns |
| **Tools** | Python, pandas, NumPy, Matplotlib, Seaborn, Google Colab |
| **Level** | Beginner: pandas fundamentals for EDA |

## Dataset

Each row is one passenger. The columns are:

| Column | Meaning | Column | Meaning |
|---|---|---|---|
| `PassengerId` | Row ID | `Age` | Age in years |
| `Survived` | 0 = No, 1 = Yes | `SibSp` | Siblings / spouses aboard |
| `Pclass` | Ticket class (1, 2, 3) | `Parch` | Parents / children aboard |
| `Name` | Passenger name | `Ticket` | Ticket number |
| `Sex` | male / female | `Fare` | Ticket price |
| `Cabin` | Cabin number | `Embarked` | Port (C, Q, S) |

## What the notebook covers

**1. Setup**
- Import pandas and NumPy for data, Seaborn and Matplotlib for charts
- Mount Google Drive in Colab and read `train.csv` with `pd.read_csv()`
- Quick reference of pandas read/write functions (`read_csv`, `read_excel`, `read_json`, `to_csv`, `to_excel`)

**2. Explore the dataset**

| Command | What it shows |
|---|---|
| `df.head()` / `df.tail()` | First / last 5 rows |
| `df.shape` | Number of rows and columns |
| `df.columns` | Column names |
| `df.info()` | Data types and non-null counts (reveals missing values) |
| `df.describe()` | Statistical summary of numeric columns |
| `df.dtypes`, `df.index` | Column types and the row index |

**3. Select and filter data**

| Technique | Example |
|---|---|
| One column | `df["Age"]` |
| Several columns | `df[["Age", "Name", "Sex", "Pclass"]]` |
| By label | `df.loc[1, "Sex"]`, `df.loc[2:, ["Sex", "Pclass", "Age"]]` |
| By position | `df.iloc[0]`, `df.iloc[0:5, 0:5]` |
| By condition | `df.query("Age > 25")` |
| By several conditions | `df.query("Age > 25 & Sex == 'male'")` |

**4. Handle missing values / data cleaning** — section started, coming next.

## How to run it

1. Download `train.csv` from Kaggle: [Titanic — Machine Learning from Disaster](https://www.kaggle.com/c/titanic/data).
2. Click **Open in Colab** above.
3. Upload `train.csv` to your Google Drive, then change `file_path` in the notebook to where you put it (or upload the file straight into Colab and use `file_path = "train.csv"`).
4. Run the cells from top to bottom.

pandas, NumPy, Seaborn and Matplotlib are already installed in Colab, so no `pip install` is needed there.

## Next steps

- [ ] Handle missing values in `Age`, `Cabin` and `Embarked`
- [ ] Visualise survival by sex, class and age with Seaborn
- [ ] Engineer features (family size, title from name)
- [ ] Train a first survival-prediction model with scikit-learn

---

**Nahid Hasan Ashik** · AI Engineer, SARBS Communication Ltd
[Website](https://www.nahidhasanashik.site) · [GitHub](https://github.com/nahidhashik) · [LinkedIn](https://www.linkedin.com/in/nahid-hasan-ashik) · [Medium](https://medium.com/@nahidhashik)
