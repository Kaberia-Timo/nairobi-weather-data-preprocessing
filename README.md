# Nairobi Weather Data Preprocessing

**CCD 7202 — Big Data Analytics | MSc Data Science**

A reproducible Python data-ingestion and preprocessing mini-project using daily weather observations from Nairobi's Dagoretti weather station, Kenya.

## Objective

Extract an openly available dataset, load it into a pandas DataFrame, assess its quality, apply justified preprocessing rules, validate the output, and export a cleaned CSV suitable for further analysis.

## Data source

- **Provider:** NOAA National Centers for Environmental Information (NCEI)
- **Dataset:** Global Surface Summary of the Day (GSOD)
- **Station:** Nairobi Dagoretti, Kenya (63741099999)
- **Period:** January–December 2019
- **Format:** CSV

[NOAA GSOD documentation and data access](https://www.ncei.noaa.gov/access/search/datasets/global-summary-of-the-day/) · [AWS Open Data registry](https://registry.opendata.aws/noaa-gsod/) · [Download source CSV](https://noaa-gsod-pds.s3.amazonaws.com/2019/63741099999.csv)

GSOD consolidates weather observations across thousands of stations worldwide. Its historical scale, recurring observations, diverse fields, quality challenges and analytical applications demonstrate the five Vs of Big Data. This project processes a manageable single-station, single-year subset rather than the entire archive.

## Pipeline

```text
NOAA GSOD → HTTP download → raw CSV → pandas DataFrame
    → data profiling → missing-value treatment → type correction
    → metric unit conversion → validation → processed CSV
```

### Preprocessing

1. **Missing-value treatment:** Replace field-specific sentinel codes with NaN; treat station pressure with zero contributing observations and precipitation with flag I (no reported precipitation data) as unavailable. Retain genuine zeros and quality flags. No imputation is performed.
2. **Data type correction:** Parse DATE into datetime and preserve FRSHTT as a six-character weather-indicator string, including leading zeros.
3. **Measurement standardisation:** Convert Fahrenheit to Celsius, knots to km/h, miles to km, and inches to mm. Rename converted fields to indicate their units.
4. **Validation:** Check row count, station-date uniqueness, dates, weather indicator format and the selected missing-value rules.

## Results

The executed Colab workflow produced these results:

| Metric | Result |
|---|---:|
| Raw file size | 82,029 bytes |
| Input rows × columns | 360 × 28 |
| Output rows × columns | 360 × 28 |
| Unavailable measurement cells converted to NaN | 1,606 |
| Duplicate station-date records | 0 |
| Days represented / expected | 360 / 365 |
| Temporal completeness | 98.63% |
| Processed CSV size | 72,041 bytes |
| Programmed validation checks | All passed |

### Effect of missing-value treatment

| Variable | Mean before | Mean after | Missing values after |
|---|---:|---:|---:|
| Sea-level pressure (mb) | 7954.23 | 1018.93 | 278 |
| Station pressure (mb) | 959.56 | 822.79 | 278 |
| Visibility (miles) | 236.32 | 18.16 | 80 |
| Maximum sustained wind (knots) | 48.82 | 7.47 | 15 |
| Wind gust | 999.90 | Unknown | 360 |
| Precipitation (inches) | 6.48 | 0.26 | 235 |
| Snow depth | 999.90 | Unknown | 360 |

The corrected means use the available observations in their original units prior to conversion. Incomplete precipitation coverage means the data cannot establish a reliable annual rainfall total. Five observation dates are absent; wind gust and snow depth are entirely unavailable, not confirmed to be zero.

## Reproduce in Google Colab

The project uses Python 3, pandas and requests, with Google Colab for interactive execution.

1. [Open the executed notebook in Google Colab](https://colab.research.google.com/github/Kaberia-Timo/nairobi-weather-data-preprocessing/blob/main/CCD7202_Nairobi_Weather_Analysis.ipynb), or download the notebook and upload it to Colab.
2. Run the cells in order, starting with the source download. Internet access is required.
3. Review the profiling and before/after outputs and validation checks.
4. Download the generated `nairobi_weather_processed.csv` from the runtime.

When reading the exported CSV in pandas, preserve categorical identifiers and dates:

```python
import pandas as pd

df = pd.read_csv(
    "nairobi_weather_processed.csv",
    dtype={"STATION": "string", "FRSHTT": "string"},
    parse_dates=["DATE"]
)
```

## Repository files

- `README.md` — dataset, method, observed results and reproduction instructions.
- [`CCD7202_Nairobi_Weather_Analysis.ipynb`](CCD7202_Nairobi_Weather_Analysis.ipynb) — executed Colab notebook with code, explanations and outputs.
- [`nairobi_weather_processed.csv`](nairobi_weather_processed.csv) — validated processed dataset (360 rows, 28 columns).

The notebook and processed CSV are provided as verified project artifacts; the personalised academic report is kept private.

## Attribution

Weather observations are sourced from NOAA NCEI GSOD. The processed dataset is derived from the source and is not an unmodified NOAA product. This is an independent academic mini-project; it is not endorsed by NOAA.
