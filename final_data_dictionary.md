# Final Data Dictionary — `data/processed/cps_ai_clean`

**Dataset Path:** `data/processed/cps_ai_clean/` (Parquet, Snappy-compressed, 14,107,713 rows × 38 columns).

| # | Column | Data Type | Meaning | Source | Transformation |
|---:|---|---|---|---|---|
| 1 | `SOC_CODE` | `string` | 2010 SOC code mapped from `OCC2010` | Census Crosswalk | Left join on `OCC2010` |
| 2 | `OCC2010` | `string` | Harmonized 2010 Census occupation code | IPUMS-CPS | `9999` (NIU) → `NULL`; preserved as string |
| 3 | `YEAR` | `int` | Survey year (`2016–2026`) | IPUMS-CPS | Cast to `int` |
| 4 | `SERIAL` | `int` | Household serial number within sample | IPUMS-CPS | Cast to `int` |
| 5 | `MONTH` | `int` | Survey month (`1–12`) | IPUMS-CPS | Cast to `int` |
| 6 | `HWTFINL` | `double` | Household basic monthly weight | IPUMS-CPS | Cast to `double` |
| 7 | `CPSID` | `string` | Longitudinal household ID | IPUMS-CPS | Preserved as string |
| 8 | `ASECFLAG` | `int` | March Basic Monthly flag (`0` in March, else `NULL`) | IPUMS-CPS | Cast to `int` |
| 9 | `STATEFIP` | `int` | State FIPS code (`01–56`) | IPUMS-CPS | Cast to `int` |
| 10 | `PERNUM` | `int` | Person number within household | IPUMS-CPS | Cast to `int` |
| 11 | `WTFINL` | `double` | Final basic monthly person weight | IPUMS-CPS | Cast to `double` |
| 12 | `CPSIDP` | `string` | Longitudinal person ID | IPUMS-CPS | Preserved as string |
| 13 | `CPSIDV` | `string` | Validated longitudinal person ID | IPUMS-CPS | Preserved as string |
| 14 | `AGE` | `int` | Age in years (`0–85`, top-coded) | IPUMS-CPS | Cast to `int` |
| 15 | `SEX` | `int` | Sex (`1` Male, `2` Female) | IPUMS-CPS | Cast to `int` |
| 16 | `RACE` | `int` | Race (IPUMS harmonized code) | IPUMS-CPS | Cast to `int` |
| 17 | `HISPAN` | `int` | Hispanic origin (IPUMS harmonized code) | IPUMS-CPS | Cast to `int` |
| 18 | `EMPSTAT` | `int` | Employment status (`10/12` Employed, `20-22` Unemployed, `30-36` NILF, `01` Armed Forces, `00` NIU) | IPUMS-CPS | Cast to `int` |
| 19 | `LABFORCE` | `int` | Labor force status (`0` NIU, `1` Not in LF, `2` In LF) | IPUMS-CPS | Cast to `int` |
| 20 | `IND` | `string` | 4-digit Census industry code (`"0"` = NIU) | IPUMS-CPS | Preserved as string |
| 21 | `CLASSWKR` | `int` | Class of worker (`0` NIU, `13–28` categories) | IPUMS-CPS | Cast to `int` |
| 22 | `AHRSWORKT` | `double` | Total hours worked last week | IPUMS-CPS | Cast to `double`; `999` (NIU) → `NULL` |
| 23 | `EDUC` | `int` | Educational attainment recode | IPUMS-CPS | Cast to `int`; `0, 1, 999` → `NULL` |
| 24 | `EARNWT` | `double` | Outgoing Rotation Group (ORG) earnings weight | IPUMS-CPS | Cast to `double` |
| 25 | `HOURWAGE` | `double` | Hourly wage (USD/hr; `NULL` in 2023-09–2026-10) | IPUMS-CPS | Cast to `double`; `999.99` (NIU) → `NULL` |
| 26 | `PAIDHOUR` | `int` | Paid by the hour (`0` NIU, `1` No, `2` Yes) | IPUMS-CPS | Cast to `int` |
| 27 | `EARNWEEK` | `double` | Weekly earnings (USD/wk; top-coded `$2,884.61`; `NULL` in 2023-09–2026-10) | IPUMS-CPS | Cast to `double`; `9999.99` (NIU) → `NULL` |
| 28 | `ELIGORG` | `int` | ORG earnings eligibility flag (`1` Eligible, `0` Not eligible) | IPUMS-CPS | Cast to `int` |
| 29 | `MONTH_DATE` | `date` | First day of survey month (`yyyy-MM-01`) | Engineered | `F.to_date()` from `YEAR` + `MONTH` |
| 30 | `EMPLOYMENT_GROUP` | `string` | Standardized employment status (`Employed`, `Unemployed`, `Armed Forces`, `NIU`, `Not in labor force`) | Engineered | Mapped from `EMPSTAT` |
| 31 | `EARNINGS_OUTLIER` | `string` | IQR outlier flag for `EARNWEEK > 0` (`Outlier` / `Normal`) | Engineered | IQR bounds `[-769.0, 2615.0]` |
| 32 | `HOURS_OUTLIER` | `string` | IQR outlier flag for `AHRSWORKT` (`Outlier` / `Normal`) | Engineered | IQR bounds `[27.5, 47.5]` |
| 33 | `AGE_GROUP` | `string` | Age brackets (`18-24`, `25-34`, `35-44`, `45-54`, `55-64`, `65+`, `Other`) | Engineered | Binned from `AGE` |
| 34 | `YEAR_MONTH` | `string` | Year-month label (`yyyy-MM`) | Engineered | `F.date_format(MONTH_DATE, "yyyy-MM")` |
| 35 | `OCC2010_TITLE` | `string` | Official 2010 Census occupation title | Census Crosswalk | Joined on `OCC2010` |
| 36 | `AIOE_SCORE` | `double` | Standardized AI Occupational Exposure score | AIOE (Felten et al. 2021) | Joined on `SOC_CODE` |
| 37 | `AIOE_MATCH_LEVEL` | `string` | SOC match granularity (`exact_6digit`, `broad_5digit`, `minor_4digit`) | AIOE Crosswalk | Documented join provenance |
| 38 | `AI_EXPOSURE_GROUP` | `string` | 4-tier exposure category (`Low`, `Lower-Middle`, `Upper-Middle`, `High Exposure`) | Engineered | Unique-occupation quartiles (`Q25`, `Q50`, `Q75`) of `AIOE_SCORE` |
