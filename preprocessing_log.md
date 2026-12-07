# Preprocessing Log — WORKFORCE 2030 (Member 1)

All transformations are implemented in PySpark inside `notebooks/02_preprocessing_linkage.ipynb`.

---

## 1. Type Standardization (Task 4.1)
- Raw CSV (`data/raw/cps_00001.csv.gz`) was ingested with `inferSchema=False` (all strings) to prevent accidental truncation or numeric coercion of codes.
- Numeric and weight columns (`YEAR`, `MONTH`, `AGE`, `SEX`, `RACE`, `HISPAN`, `EMPSTAT`, `LABFORCE`, `EDUC`, `PAIDHOUR`, `ELIGORG`, `STATEFIP`, `PERNUM`, `SERIAL`, `ASECFLAG`, `CLASSWKR` → `int`; `EARNWEEK`, `HOURWAGE`, `AHRSWORKT`, `WTFINL`, `HWTFINL`, `EARNWT` → `double`) were explicitly cast.
- Code/ID columns (`OCC2010`, `IND`, `CPSID`, `CPSIDP`, `CPSIDV`) were retained as `string`.

## 2. Date Construction (Task 4.2)
- Created `MONTH_DATE` (`DateType`) from `YEAR` and `MONTH` using `F.to_date(F.concat(YEAR, "-", lpad(MONTH, 2, "0"), "-01"), "yyyy-MM-dd")`.
- Verified `0` null values in `MONTH_DATE`.

## 3. IPUMS Special Codes & Missing Values (Tasks 4.3 & 4.5)
Verified against `data/raw/cps_00001.cbk`:
- `AHRSWORKT == 999` (NIU) → `NULL`.
- `EARNWEEK == 9999.99` (NIU) → `NULL` (missing earnings are never filled with `0`).
- `HOURWAGE == 999.99` (NIU) → `NULL`.
- `OCC2010 == "9999"` (NIU) → `NULL`.
- `EDUC` in `(0, 1, 999)` (NIU / Missing) → `NULL`.
- **Analysis-specific filtering:** Records with missing earnings or occupations are retained in `cps_ai_clean/` and filtered only within earnings-specific or occupation-specific analyses.

## 4. Deduplication (Task 4.4)
- Applied `dropDuplicates()` across all columns (`14,107,713` rows before → `14,107,713` rows after; `0` exact duplicates).
- Did **not** deduplicate on `CPSIDP` alone because CPS is a rotating monthly panel where individuals legitimately appear in multiple months.

## 5. Category Standardization (Task 4.5)
- Created `EMPLOYMENT_GROUP` from verified `EMPSTAT` codes:
  - `10, 12` → `"Employed"`
  - `20, 21, 22` → `"Unemployed"`
  - `1` → `"Armed Forces"`
  - `0` → `"NIU"`
  - `30–36` → `"Not in labor force"`

## 6. IQR Outlier Analysis (Phase 5)
- Computed `approxQuantile(..., [0.25, 0.75], 0.01)` on `EARNWEEK` (`EARNWEEK > 0`) and `AHRSWORKT` (`AHRSWORKT IS NOT NULL`).
- **Decision:** Retained all valid extreme observations and added non-destructive flags `EARNINGS_OUTLIER` and `HOURS_OUTLIER` (`"Outlier"` / `"Normal"`), because CPS `EARNWEEK` is already top-coded at `$2,884.61/week` and `AHRSWORKT` reflects genuine part-time and overtime schedules. Full metrics saved to `outputs/quality_reports/outlier_analysis.csv`.

## 7. Feature Engineering & AIOE Linkage (Phases 6 & 7)
- Engineered `AGE_GROUP` (`18-24`, `25-34`, `35-44`, `45-54`, `55-64`, `65+`, `Other` for `< 18`) and `YEAR_MONTH` (`yyyy-MM`).
- Left-joined `base_clean_df` → `crosswalk_df` (on `OCC2010`) → `aioe_df` (on `SOC_CODE`), verifying `0` row multiplication (`14,107,713 → 14,107,713`).
- Computed `Q25`, `Q50`, `Q75` of `AIOE_SCORE` across **unique occupations** and created 4-tier `AI_EXPOSURE_GROUP` (`Low Exposure`, `Lower-Middle Exposure`, `Upper-Middle Exposure`, `High Exposure`).
