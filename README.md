# FADA Lab

This repository contains Python programs and datasets for the Fundamentals of Artificial Intelligence and Data Analytics (FADA) Lab.

## Experiments

### Experiment 1: Student Marks Processing Using CSV and JSON

**Program:** `EXPERIMENT_NO-1.py`

- Reads student marks from a CSV file using Python's `csv` module.
- Reads college and subject details from a JSON file.
- Calculates each student's total marks and grade.
- Combines student records and supplementary details into a JSON output file.
- Displays a formatted student marks report.

**Input files:** `students.csv`, `supplementary.json`  
**Output file:** `combined_results.json`

### Experiment 2: Retail Sales Data Analysis Using Pandas and NumPy

**Program:** `EXPERIMENT_NO-2.py`

- Loads and displays a retail sales dataset.
- Inspects dataset information and missing values.
- Removes duplicate records and fills missing quantity values using the median.
- Converts columns to appropriate numeric data types.
- Filters sales of 10,000 or more and sorts records by sales.
- Groups records by category and calculates aggregate sales statistics.
- Compares NumPy vectorised calculations with a Python loop.

**Input file:** `retail_sales.csv`

### Experiment 3: Student Performance Statistical Analysis

**Program:** `EXPERIMENT_NO-3.py`

- Loads student study-hour and marks data.
- Calculates mean, median, mode, variance and standard deviation.
- Calculates the probability of passing.
- Calculates conditional probability for students studying more than four hours.
- Finds the correlation between study hours and marks.

**Input file:** `student_performance.csv`

## Repository Structure

```text
FADA-LAB/
├── README.md
├── EXPERIMENT_NO-1.py
├── EXPERIMENT_NO-2.py
├── EXPERIMENT_NO-3.py
├── students.csv
├── supplementary.json
├── combined_results.json
├── retail_sales.csv
└── student_performance.csv
```

## Requirements

- Python 3
- pandas
- NumPy

Install the required Python libraries:

```bash
python -m pip install pandas numpy
```

## How to Run

Run the commands from the repository directory.

**Experiment 1**

```bash
python EXPERIMENT_NO-1.py
```

**Experiment 2**

```bash
python EXPERIMENT_NO-2.py
```

**Experiment 3**

```bash
python EXPERIMENT_NO-3.py
```

The programs use files stored in the same directory as the Python scripts. Each script can create its sample input dataset if the corresponding input file does not exist.

## Academic Details

- **Subject:** FADA Lab
- **Academic Year:** 2026–2027
- **Prepared by:** N. Kshitij
- **College:** Malla Reddy Technical Campus
