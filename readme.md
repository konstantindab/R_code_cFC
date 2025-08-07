# Data Structure Documentation

This repository organizes experimental mouse data for calcium imaging and behavior analysis in a clear, reproducible folder structure. Below is an overview of how the data is stored and how to interpret file locations.

---

## 1. Habituation Data

**Location:**  
`data/habituation/`

**Files:**  
Each mouse has a separate CSV file named according to its unique identifier.

**Mouse IDs:**  
- m01, m02, ..., m14 (standard IDs)
- mA1, mG1 (additional IDs, if applicable)

**Example File Path:**  
```
data/habituation/m01.csv
data/habituation/m14.csv
data/habituation/mA1.csv
```

**File Contents:**  
Each CSV contains columns such as:
- `unit_id`: Cell/ROI identifier
- `frame`: Frame number
- `C`, `S`: Calcium and spiking signals
- `time`: Recording timestamp (ms)
- `Buffer Index`
- `Freezing`: Freezing percentage or binary value
- Others (may be present, but only relevant columns are usually selected)

---

## 2. Tracking Data

**Location:**  
`data/tracking/`

**Subdirectories:**
- `ctxA/` for Context A data
- `ctxB/` for Context B data

**Days:**
- `day2/`
- `day3/`

**Mouse Files:**  
Each mouse has a CSV file in each context/day folder.

**Example File Path:**
```
data/tracking/ctxA/day2/m01.csv
data/tracking/ctxA/day3/m14.csv
data/tracking/ctxB/day2/m04.csv
data/tracking/ctxB/day3/mG1.csv
```

**File Contents:**  
Tracking files follow a similar structure to habituation files:
- `unit_id`, `frame`, `C`, `S`, `time`, `Buffer Index`, `Freezing`, etc.

---

## 3. General Notes

- **File Naming:**  
  All mouse files use their identifier as the filename (`m01.csv`, ...).
- **Consistency:**  
  All CSVs have the same column structure, allowing easy aggregation and analysis.
- **Missing Files:**  
  Some mice may not have data for certain contexts or days if excluded or missing.

---

## 4. Example Directory Tree

```
data/
├── habituation/
│   ├── m01.csv
│   ├── m02.csv
│   └── m14.csv
└── tracking/
    ├── ctxA/
    │   ├── day2/
    │   │   ├── m01.csv
    │   │   └── m14.csv
    │   └── day3/
    │       ├── m01.csv
    │       └── m14.csv
    └── ctxB/
        ├── day2/
        │   ├── m01.csv
        │   └── m14.csv
        └── day3/
            ├── m01.csv
            └── m14.csv
```

---

## 5. Data Usage

- Use the habituation data for initial baseline and adaptation analysis (day 1).
- Use the tracking data to compare responses in different contexts (`A` or `B`) and test days (`2` or `3`).
- Aggregation scripts typically loop through these files by mouse, context, and day.

---

## 6. Adding New Data

- To add a new mouse, place its CSV in all relevant folders, following the naming convention.
- Ensure columns match those listed above for compatibility.

---

For further details or data dictionary, see the analysis scripts or contact the repository maintainer.