# Statistics Basics Assignment (DS-AG-005)

Solutions to the **Statistics Basics** assignment (Assignment Code: DS-AG-005) from PW Skills. The assignment covers the core ideas of descriptive and inferential statistics, measures of central tendency, shape of a distribution, covariance and correlation, boxplots and histograms. The practical questions are solved in Python.

## Files in this repository

| File | What it contains |
|------|------------------|
| `DS-AG-005_Statistics_Basics_Assignment.pdf` | Final submission: all questions with answers, Python code, output and graphs |
| `DS-AG-005_practical_code.ipynb` | Jupyter / Google Colab notebook with the code for the practical questions (Q5 to Q9) |

## Questions covered

| No. | Topic | Type |
|-----|-------|------|
| 1 | Descriptive vs inferential statistics, with examples | Theory |
| 2 | Sampling: random vs stratified sampling | Theory |
| 3 | Mean, median, mode and why they matter | Theory |
| 4 | Skewness, kurtosis and what a positive skew implies | Theory |
| 5 | Mean, median and mode of a list in Python | Practical |
| 6 | Covariance and correlation coefficient of two lists | Practical |
| 7 | Boxplot and outlier detection using the IQR rule | Practical |
| 8 | Advertising spend vs daily sales (correlation case study) | Practical |
| 9 | Customer satisfaction survey: summary statistics and histogram | Practical |

## Key results

| Question | Result |
|----------|--------|
| Q5 | Mean = 19.6, Median = 19, Modes = 12, 19 and 24 (the data is multimodal) |
| Q6 | Sample covariance = 275, population covariance = 220, correlation = 0.9959 |
| Q7 | Q1 = 17.25, Q3 = 23.25, IQR = 6, fences = 8.25 and 32.25, outlier = 35 |
| Q8 | Covariance = 84875, correlation = 0.9936 (very strong positive relationship) |
| Q9 | Mean = 7.33, Median = 7, Mode = 7, SD = 1.63, Skewness = -0.35 (approximately symmetric) |

## Tools used

- Python 3
- NumPy
- Matplotlib
- SciPy
- `statistics` module (Python standard library)

## How to run

**Google Colab (easiest)**
1. Open [Google Colab](https://colab.research.google.com) and upload `DS-AG-005_practical_code.ipynb`.
2. Click **Runtime > Run all**.

**Locally**
```bash
pip install numpy matplotlib scipy notebook
jupyter notebook DS-AG-005_practical_code.ipynb
```


- Q5 uses `statistics.multimode()` because the list has three values that appear equally often. `statistics.mode()` would return only the first one.
- Covariance in Q6 is shown both as sample (divides by n-1, the `np.cov` default) and population (divides by n).
- Outliers in Q7 are found with the 1.5 x IQR rule.
