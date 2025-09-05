# CS202 Lab 4 : Analyzing `git diff` Algorithms

## Introduction
This lab explores how `git diff` works internally by comparing two algorithms: **Myers** and **Histogram**.  
Three large Python repositories were analyzed to study differences in their outputs and understand how each algorithm detects code changes.

---

## Tools Used
- **SEART** → To search GitHub repositories  
- **PyDriller** → For commit-level data extraction  
- **Git** → To compute diffs using Myers & Histogram  
- **Pandas** → For data preprocessing  
- **Matplotlib** → For visualization  

---

## Methodology
1. Selected three Python repositories using SEART:
   - [binux/pyspider](https://github.com/binux/pyspider)
   - [Byaidu/PDFMathTranslate](https://github.com/Byaidu/PDFMathTranslate)
   - [Dao-AILab/flash-attention](https://github.com/Dao-AILab/flash-attention)
2. Used **PyDriller** to traverse commit histories and extract modified files.
3. Collected diffs for each file using **Myers** and **Histogram** algorithms.
4. Compared diffs, marked discrepancies, and saved results to **`commit_data.csv`**.

---

## Results
| Metric                    | Value    |
|--------------------------|---------|
| Total changes analyzed   | **10,023** |
| Discrepancies found      | **243**   |
| Percentage discrepancies | **2.42%** |

**Mismatch by file type:**
- **Source Code** → 128  
- **Test Code** → 39  
- **README** → 18  
- **LICENSE** → 2  

> **Result:** Most mismatches occurred in source and test files, while text-based files showed minimal differences.

---

## Conclusion
- **Myers**: Greedy, produces segmented diffs, struggles with moved lines.  
- **Histogram**: Context-aware, groups related changes, more readable.  
- **Overall:** Histogram performs slightly better when readability and context are important.
