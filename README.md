# 📊 TOPSIS - Multi-Criteria Decision Making Tool

[![PyPI Version](https://img.shields.io/pypi/v/Topsis-Tushargarg-102303674?color=blue&logo=pypi&logoColor=white)](https://pypi.org/project/Topsis-Tushar-102303674/)
[![Python Version](https://img.shields.io/badge/python-3.6%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

> **Technique for Order Preference by Similarity to Ideal Solution (TOPSIS)**

This Python package is a command-line tool developed to implement the **TOPSIS** method. It simplifies complex decision-making processes by ranking alternatives based on multiple conflicting criteria (e.g., price, performance, reliability) using weighted scores.

---

## 🌟 Features

- **Easy to Use:** Run directly from the command line with a single command.
- **Robust Validation:** Automatically handles missing files, non-numeric data, and format mismatches.
- **Flexible:** Supports any number of criteria and alternatives.
- **Clear Output:** Generates a clean CSV file with **TOPSIS Scores** and **Ranks**.

---

## 📦 Installation

You can install the package directly from PyPI using `pip`:

```bash
pip install Topsis-Tushargarg-102303674
``` 
## 🚀 How to Use

Command Syntax

Run the tool using the following syntax in your terminal:

topsis <InputFile> <Weights> <Impacts> <OutputFile>

Parameter,   Description
<InputFile>, The path to the input CSV file containing your data.
<Weights>, "Comma-separated numbers representing the importance of each criterion (e.g., ""1,1,1"")."
<Impacts>, Comma-separated signs (+ or -) indicating if a criterion is beneficial or non-beneficial.
<OutputFile>, The name/path of the CSV file where the results will be saved.

example 
topsis data.csv "0.25,0.25,0.25,0.25" "+,+,-,+" result.csv

## 📂 Input File Format

The input file must be a CSV file adhering to the following rules:

First Column: Name/Identifier of the alternative (e.g., Model Name, Student Name). This is not used in calculations.

Remaining Columns: Numeric values representing the criteria.

Minimum Columns: The file must contain at least 3 columns (1 Identifier + at least 2 Criteria).

sample data.csv :
Model,Price,Storage,Camera,Looks
M1,250,16,12,5
M2,200,16,8,3
M3,300,32,16,4

##📤 Output 
The program generates a new CSV file containing all the original columns plus two new columns:

Topsis Score: The calculated performance score.

Rank: The rank of the alternative (1 being the best).

Sample result.csv:

Model,Price,Storage,Camera,Looks,Topsis Score,Rank
M3,300,32,16,4,0.68,1
M1,250,16,12,5,0.54,2
M2,200,16,8,3,0.41,3

## ⚠️ Error Handling
The tool is designed to fail gracefully with informative error messages for the following scenarios:

❌ File Not Found: If the input file does not exist.

❌ Format Issues: If the input file is not a CSV or has fewer than 3 columns.

❌ Data Validity: If the criteria columns contain non-numeric values.

❌ Argument Mismatch: If the number of weights or impacts does not match the number of criteria.

❌ Invalid Syntax: If impacts are not strictly + or -.

## 👨‍💻 Author
Tushar Garg 
Roll Number: 102303674 T
Thapar Institute of Engineering and Technology