# Dataset Documentation — WORKFORCE 2030

**Study:** IPUMS-CPS Basic Monthly Workforce Data + AI Occupational Exposure (AIOE)  
**Target Period:** January 2016 – October 2026 (129 monthly samples; note that October 2025 is not present in the IPUMS CPS sample list)  
**Research Question:** *How do employment and earnings patterns differ across US occupations and worker groups with different levels of potential AI occupational exposure?*

---

## 1. Primary Survey Dataset: IPUMS-CPS Basic Monthly

- **Source:** IPUMS CPS, University of Minnesota (`https://cps.ipums.org/cps/`)
- **File:** `data/raw/cps_00001.csv.gz` (316.1 MB compressed CSV; 14,107,713 person-month records; 27 variables)
- **Codebook & Metadata:** `data/raw/cps_00001.cbk`, `data/raw/cps_00001.xml` (DDI 2.5 XML), plus syntax files (`cps_00001.do`, `cps_00001.R`, `cps_00001.sas`, `cps_00001.sps`)
- **Sample Type:** Repeated monthly cross-sectional household/person survey (rotating 4-8-4 panel; a person may legitimately appear in up to 8 months across 16 months).
- **Extract Variable Notes:**
  - Total hours worked last week is **`AHRSWORKT`** (not `UHRSWORKT`).
  - Industry classification is **`IND`** (4-digit Census industry code).
  - Occupation classification is **`OCC2010`** (harmonized 4-digit 2010 Census occupation code).
  - Earnings variables (`EARNWEEK`, `HOURWAGE`) are collected only in Outgoing Rotation Group interviews (`ELIGORG == 1`) and are structurally `NULL` in this extract from September 2023 through October 2026.

---

## 2. Occupational Enrichment: AI Occupational Exposure (AIOE)

- **Source:** Felten, E., Raj, M., & Seamans, R. (2021). *"Occupational, Industry, and Geographic Exposure to Artificial Intelligence: A Novel Dataset and Its Potential Uses."* *Strategic Management Journal*, 42(12), 2195–2217. Repository: `AIOE-Data/AIOE`.
- **File:** `data/raw/AIOE_DataAppendix.xlsx` (sheet `Appendix A`; 774 occupations indexed by 6-digit 2010 SOC code).
- **Documentation:** `data/raw/AIOE_README.md`.
- **Definition & Caveat:** AIOE is a standardized score measuring *potential* occupational exposure to AI based on linkages between 10 AI applications and 52 O*NET occupational abilities. It is an **occupational-level** enrichment, not a second person-level survey, and does **not** directly measure AI adoption, automation, job displacement, or causal effects.

---

## 3. Occupation Crosswalk Methodology (`OCC2010` → 2010 SOC → AIOE)

- **Source:** U.S. Census Bureau, `data/raw/2010-occ-codes-with-crosswalk-from-2002-2011.xls` (`2010OccCodeList` sheet).
- **Why a Crosswalk is Required:** IPUMS-CPS `OCC2010` uses 4-digit **2010 Census Occupation Codes** (540 codes), whereas AIOE uses **6-digit 2010 SOC codes** (774 codes).
- **Mapping Rules:**
  1. **Exact 6-digit SOC match** (`exact_6digit`): 387 Census codes map directly to a single 6-digit 2010 SOC code in AIOE.
  2. **Broad 5-digit / Minor 4-digit SOC match** (`broad_5digit`: 124 codes; `minor_4digit`: 24 codes): Census aggregate/wildcard SOC codes ending in `0` or `X` (e.g., `11-2020`, `15-113X`) are mapped to the arithmetic mean of their constituent 6-digit SOC AIOE scores.
  3. **Unmatched (`unmatched`: 5 codes):** Military occupations (`9800–9830`) and `9920` (unemployed with no work experience in last 5+ years), which legitimately have no civilian O*NET/AIOE score.
- **Result:** 535 / 535 (100%) of civilian Census 2010 occupations match cleanly with a strict many-to-one key (`OCC2010`), causing **zero row multiplication**.
