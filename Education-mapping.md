# Education Mapping
 
This page explains how the education answers are grouped into three levels (**Low**, **Medium**, **High**) so they can be compared across countries.
 
## Overview
 
Each country in the Pew Spring 2025 Global Attitudes survey asks about education using its own national categories, stored in separate columns (`d_educ_canada`, `d_educ_france`, `d_educ_skorea`, etc.). These categories are not comparable between countries as they stand, so each country's codes were mapped to a common three-level scale based on the **ISCED 2011** (International Standard Classification of Education) levels.
 
| Level | ISCED levels | Meaning |
|---|---|---|
| **Low** | 0–2 | Less than upper secondary (no schooling, primary, lower secondary) |
| **Medium** | 3–4 | Upper secondary and post-secondary non-tertiary (high school, vocational/apprenticeship qualifications) |
| **High** | 5–8 | Tertiary (short-cycle higher diplomas, bachelor's, master's, doctorate) |
 
For Education mapping.docx (https://github.com/user-attachments/files/34223544/For.Education.mapping.docx)

## Where the mapping lives
 
- **Excel mapping sheet:** lists every country's education codes with the level assigned to each and notes on borderline cases. This is the reference for *why* each code got its level.

(view only link to update with other countries later)
https://1drv.ms/x/c/f2abc80d1b73f7fc/IQCAHqn0DhUFR5r2zwcvYdPMAcAq_CUtvIu7kUwFL8fVRMA?e=BMW2jL

- **`src/education.py`:** the script that applies the mapping. The ranges in its `EDU_MAP` dictionary must match the Excel sheet.

## Special case: vocational training (Germany and Israel)
 
Germany and Israel have an extra column recording whether the respondent completed vocational training 

for Germany, `d_educ_germany_vocational`:
 
| Code | Meaning |
|---|---|
| 1 | Yes |
| 2 | No |
 
In Germany, `d_educ_germany` **code 3** ("Secondary school – short track, apprenticeship") combines two different levels: short-track schooling alone (ISCED 2) and schooling plus an apprenticeship (ISCED 3). The vocational column is used to separate them, **for code 3 only**:
 
| `d_educ_germany` | `d_educ_germany_vocational` | Level |
|---|---|---|
| 3 | 1 (Yes) | **Medium** |
| 3 | 2 (No) | **Low** |
| 3 | No answer given | **Low** |

(add for Israel)
 
 
## Running the script
 
**Input:** the cleaned dataset (`pew_clean_p1_provisional.csv`).
 
```bash
python src/education.py
```
 
**Output:** `pew_with_edu.csv`, which contains all the original columns plus a new column:
 
| Column | Values |
|---|---|
| `edu_level` | `Low`, `Medium`, `High`, or blank (missing) |
 
 