# 🚀 Machine Learning Journey with MATLAB

**Data Analysis and Preprocessing, step by step**

![MATLAB](https://img.shields.io/badge/MATLAB-R2019b%2B-orange)
![Module](https://img.shields.io/badge/Module-4.1-blue)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)

This repository documents my hands-on journey through **Machine Learning with MATLAB**, from fundamental concepts to advanced modeling.

> **Garbage In, Garbage Out (GIGO):** a model can only be as good as the data it learns from.

The goal of this series is to turn raw data into clean, structured and meaningful input for machine learning.

## 📑 Table of Contents

- [Module 4.1: Reading Data from a File](#-module-41-reading-data-from-a-file)
- [Dataset](#-dataset)
- [Getting Started](#-getting-started)
- [Code](#-code)
- [Key Functions](#-key-functions)
- [Output](#-output)
- [Series Roadmap](#️-series-roadmap)

## 📂 Module 4.1: Reading Data from a File

This is the first step of **Module 4: Data Analysis and Preprocessing**. An external Excel file is imported into MATLAB, its columns are renamed for clarity, and the basic structure of the data is inspected.

**Workflow:** `Dataset.xlsx` → `readtable` → rename columns → preview → check dimensions and missing values

## 📊 Dataset

| Column | Description |
|---|---|
| `Pressure` | Pressure measurement |
| `Humidity` | Humidity measurement |
| `Temperature` | Temperature measurement |
| `Weather` | Weather information |
| `Density` | Density measurement |

## ⚙️ Getting Started

1. Clone or download this repository.
2. Copy the code below into a script named `data_reading.m`.
3. Keep `Dataset.xlsx` in the same folder.
4. Run the script in MATLAB (R2019b or newer).

## 🛠️ Code

```matlab
clc; clear; close all;

% Read the Excel file into a table
filename  = 'Dataset.xlsx';
dataLines = readtable(filename);

% Rename the columns (order must match the file)
dataLines.Properties.VariableNames = ...
    {'Pressure', 'Humidity', 'Temperature', 'Weather', 'Density'};

disp('Reading process completed successfully.');

% Preview the first 10 rows (no semicolon, so the table is printed)
head(dataLines, 10)

% Dataset dimensions
[rowCount, columnCount] = size(dataLines);
fprintf('Our data consists of %d rows and %d columns.\n', rowCount, columnCount);

% Quick quality check
summary(dataLines)
missingCount = sum(ismissing(dataLines))   % missing values per column
```

## 🔍 Key Functions

| Function | Purpose |
|---|---|
| `readtable` | Imports file data as a table |
| `head` | Shows the first rows |
| `size` | Returns the number of rows and columns |
| `summary` | Summarizes each variable |
| `ismissing` | Locates missing values |

## 🖥️ Output

The script prints a 10-row preview, a column summary and the missing value counts, along with these messages:

```text
Reading process completed successfully.
Our data consists of 100 rows and 5 columns.
```

## 🗺️ Series Roadmap

1. **Data reading** (this page)
2. Missing data diagnostics
3. Regression algorithms
4. Evaluation metrics for regression
5. Classification algorithms
6. Classification model evaluation
7. Ensemble learning methods
8. Unsupervised learning algorithms
9. Reinforcement learning algorithms
10. Problems with the model
