
# 🏀 Sports Scores Data Analyzer

A NumPy-based data analysis project that explores a sports performance dataset using descriptive statistics and boolean masking techniques.



## 📌 Problem

The goal of this project is to analyze a sports scores dataset and extract meaningful insights from match performance. The analysis focuses on scoring trends, team performance, winning matches, and identifying the highest and lowest scoring games using NumPy.



## 🛠️ Approach

The project was built entirely with **Python** and **NumPy**.

The following steps were performed:

- Loaded the CSV dataset using `np.genfromtxt()`.
- Displayed the dataset's column names and total number of matches.
- Calculated summary statistics:
  - Mean score
  - Maximum score
  - Minimum score
  - Standard deviation
- Used boolean masks to answer analytical questions:
  - Number of matches won
  - Matches with more than 100 points
  - Matches scoring above the average
- Calculated:
  - Total points scored
  - Total assists
- Used `argmax()` and `argmin()` to identify:
  - Highest-scoring match
  - Lowest-scoring match
- Used `np.where()` to label every match as **WIN** or **LOSS**.



## 📊 Results

The analysis provided the following insights:

- Calculated the average points scored per match.
- Identified the highest and lowest scoring matches.
- Determined which matches scored above 100 points.
- Found all matches with scores above the season average.
- Counted the total number of wins.
- Calculated the team's total points scored and total assists.
- Generated WIN/LOSS labels for every match.



## 🧰 Technologies Used

- Python
- NumPy
- CSV Dataset



## 📚 Concepts Practiced

- Structured NumPy arrays
- Loading CSV files
- Descriptive statistics
- Boolean masking
- `argmax()` and `argmin()`
- `np.where()`
- Data analysis fundamentals



## 🚀 How to Run

1. Clone the repository.

```bash
git clone <repository-link>
```

2. Open the project folder.
3. Install NumPy (if not already installed).

```bash
pip install numpy
```

4. Run the Python file.

```bash
python main.py
```



## 📁 Project Structure

```
Sports-Scores-Data-Analyzer/
│
├── sports_scores.csv
├── main.py
├── README.md
└── screenshots (optional)
```



## 🎯 Learning Outcome

This project demonstrates how NumPy can be used to efficiently analyze structured datasets without relying on external data analysis libraries. It strengthens core skills in numerical computing, filtering data with boolean masks, and extracting meaningful insights from real-world datasets.
