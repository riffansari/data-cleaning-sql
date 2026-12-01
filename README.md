# Data Cleaning -  SQL

A documented SQL script that turns a messy membership table into a clean, analysis-ready dataset, without touching the original data.

> **Dataset:** The dataset comprises records for 2,010 club members across eight attributes: full name, age, marital status, email address, phone number, address, job title and membership date. Membership dates span 2012 to 2022.

---

## 💼 Business Value

Dirty member data quietly breaks reporting. Misspelled categories split one group into two, impossible ages skew averages, dates stored as text can't be filtered by period, and invalid phone numbers fail outreach. This project shows a repeatable way to find and fix those problems before anyone builds a report on them.

- **Original data stays safe.** All changes run on a staging copy (`stg_members_info`), so the source table is never modified.
- **Reliable grouping and filtering.** Consistent names, categories and real `DATE` values make counts and time-based analysis trustworthy.
- **No guesswork.** Where the correct value can't be known, it is marked `NULL` or `Unknown` instead of being invented.
- **Every decision is explained.** Comments in the script record what was found and why each fix was chosen.

---

## 🔧 Issues Found & Fixed

| Column | Problem | Fix |
|---|---|---|
| `full_name` | Mixed case, special characters (e.g. `???`), extra spaces | Trimmed, removed non-letter characters, collapsed spaces, lowercased |
| `martial_status` | Column name misspelled; value `divored` | Renamed to `marital_status`; corrected value to `divorced` |
| `phone` | 5 values with missing digits, not matching `###-###-####` | Set to `NULL` (digits can't be recovered), then shown as `Unknown` |
| `membership_date` | Stored as text | Converted with `STR_TO_DATE`, column changed to `DATE` |
| `membership_date` | Century errors: years 1912–1921 in data otherwise from 2012–2022 | Added 100 years to dates before 2000 |
| `age` | Impossible values (e.g. 522, 277) | Ages above 100 set to `NULL` |
| `marital_status`, `phone`, `job_title` | Blank or missing values | Replaced with `Unknown` |

`email`, `full_address` and `job_title` were reviewed for inconsistent values and none were flagged.

---

## 🧱 Workflow

1. **Explore:** inspect the structure with `DESCRIBE`, count the rows and preview the first 20 records.
2. **Protect the original:** copy `members_info` into the staging table `stg_members_info`.
3. **Standardise text:** clean names, fix the misspelled column and category.
4. **Validate:** check phone format, age range and date range.
5. **Fix data types:** convert `membership_date` from text to `DATE`.
6. **Check duplicates and missing values:** detect duplicates with a window function, then treat gaps column by column.

---

## 🧮 SQL Highlights

**Name standardisation**: one `UPDATE` trims, strips special characters, collapses spaces and lowercases. Each step was previewed with a `SELECT` first.

```sql
UPDATE stg_members_info
SET full_name = LOWER(
    REGEXP_REPLACE(
        REGEXP_REPLACE(TRIM(full_name), '[^A-Za-z ]', ''),
        '\\s+', ' '));
```

**Phone validation**: finds every value that doesn't match the expected pattern.

```sql
SELECT phone
FROM stg_members_info
WHERE phone NOT REGEXP '^[0-9]{3}-[0-9]{3}-[0-9]{4}$';
```

**Date repair**: converts text to dates, then fixes the century error.

```sql
UPDATE stg_members_info
SET membership_date = STR_TO_DATE(membership_date, '%m/%d/%Y');

ALTER TABLE stg_members_info MODIFY COLUMN membership_date DATE;

UPDATE stg_members_info
SET membership_date = DATE_ADD(membership_date, INTERVAL 100 YEAR)
WHERE membership_date < '2000-01-01';
```

**Duplicate check**: numbers identical records so any row with `row_num > 1` is a duplicate.

```sql
WITH duplicate_cte AS (
    SELECT *,
           ROW_NUMBER() OVER (
               PARTITION BY full_name, age, marital_status, email,
                            phone, full_address, job_title, membership_date
               ORDER BY membership_date) AS row_num
    FROM stg_members_info
)
SELECT * FROM duplicate_cte WHERE row_num > 1;
```

---

## 🛠️ Skills Demonstrated

| Category | Skills |
|---|---|
| **SQL** | `REGEXP_REPLACE`, `TRIM`, `LOWER`, `STR_TO_DATE`, `DATE_ADD`, CTEs, `ROW_NUMBER()`, `ALTER TABLE`, `UPDATE` |
| **Data quality** | Profiling with `DISTINCT`, `MIN` and `MAX`, regex validation, outlier detection, duplicate detection, missing-value treatment |
| **Good practice** | Staging table, preview-before-update, documented decisions |

---

## 🚀 Getting Started

**Requirements:** MySQL 8.0 or later (the script uses `REGEXP_REPLACE` and window functions).

1. Load your membership data into a table named `members_info`.
2. Open `Data Cleaning Portfolio Project.sql` in MySQL Workbench or any MySQL client.
3. Run it section by section. Each `SELECT` previews a change before the matching `UPDATE` applies it.
4. The cleaned data ends up in `stg_members_info`.

---

## 📁 Repository Structure

```text
data-cleaning-sql/
├── data-cleaning.sql   # Full cleaning script with comments
├── raw-data.csv        
├── cleaned-data.csv    
└── README.md
```

---

## 🔭 Potential Enhancements

- **Remove duplicates.** The script identifies them but does not delete any.
- **Keep valid name characters.** The current pattern also strips hyphens, apostrophes and accents (e.g. `O'Brien` becomes `obrien`).
- **Handle ages under 18.** The range check covers them, but only ages above 100 are corrected.
- **Log row counts before and after each step** to create an audit trail.

---

## 👤 Author

**Riffansari** · [GitHub](https://github.com/riffansari)

*This project uses sample data for portfolio and learning purposes.*
