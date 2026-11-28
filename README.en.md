# 2021 Cosmic-Ray R&E — Forbush Decrease

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24619061.svg)](https://doi.org/10.5281/zenodo.24619061)

[한국어 README](README.md)

A Python tool that reproducibly runs the 2021 Gyeonggibuk Science High School R&E project, *"A weather-correction algorithm for detecting cosmic-ray Forbush decreases."* It brings together the steps that used to be spread across C++/ROOT macros — reading the data, computing daily flux, fitting a linear-regression correction and flagging Forbush decreases (FDs) — into a single command. No external packages and no ROOT installation are needed.

## What the analysis does

1. Reads COREA detector data and aggregates, per day, the event count (the "flux" used in the study) and the CH2/CH3 energy deposits and their ratio.
2. Joins Korea Meteorological Administration and on-campus weather-station data by date and fits a multiple linear regression on the chosen weather variables.
3. Uses the mean weather over the observation period as the reference and computes `corrected flux = observed flux + prediction(mean weather) - prediction(that day's weather)`.
4. Searches the corrected flux for FD candidates that meet all of the 2021 R&E criteria:
   - a drop of at least 2% from the baseline, defined as the mean of the 7 consecutive observation days before the event
   - a minimum within 1–7 days after the reference day
   - recovery to at least 96% of the baseline within 5–12 days after the minimum
   - a positive linear recovery trend from the minimum to the recovery day, with R² >= 0.9198

Date ranges with missing data are excluded from the candidates so that detector downtime is not mistaken for a physical event.

## Quick start

Run from the repository root with Python 3.10 or later. It works without installation:

```powershell
$env:PYTHONPATH = "src"
python -m cosmicray_rne `
  --detector "C:\path\to\RawData" `
  --weather "C:\path\to\RawWeatherData" `
  --output-dir output
```

On macOS or Linux (bash):

```bash
PYTHONPATH=src python -m cosmicray_rne \
  --detector /path/to/RawData \
  --weather /path/to/RawWeatherData \
  --output-dir output
```

Or install it in editable mode and use the command:

```powershell
python -m pip install -e .
cosmicray-rne --detector "C:\path\to\RawData" --weather "C:\path\to\RawWeatherData"
```

The default regressors are `temperature humidity`. To include sunspot number as well:

```powershell
python -m cosmicray_rne --detector RawData --weather RawWeatherData `
  --features temperature humidity sunspots --output-dir output
```

On days when the detector ran for only part of the day, the event count is low for instrumental reasons. `--min-coverage-hours 20` drops every day whose first-to-last event span is shorter than 20 hours and treats it as a missing date, so no FD candidate can span it. The default of 0 keeps every day, as in the 2021 analysis. Dropped dates are listed under `partial_days_dropped` in `summary.json`.

Add `--skip-correction` to skip the weather correction and look for candidates in the raw flux. Every FD criterion can be changed explicitly with `--baseline-days`, `--minimum-drop`, `--min-decline-days`, `--max-decline-days`, `--min-recovery-days`, `--max-recovery-days`, `--recovered-fraction` and `--minimum-recovery-r-squared`.

## Input formats

The detector input can be a single file or a whole folder tree; the two formats below are detected automatically.

- **Processed COREA data**: 9 whitespace- or comma-separated columns, `id year month day hour minute second ch2 ch3` — the format of the original `RawData` files such as `2020-6-13_Lv1_temp.txt`, where the time and the CH2/CH3 values are already on one line.
- **Raw COREA Level-1 data**: one event is 102 rows of 5 integers. The time is recovered from indices 1 and 2, and the CH2/CH3 ADC values at indices 7–101 are summed.

The default energy deposit is `max(0, 1024 - ADC)`. Use `--pedestal 100` to reproduce the pedestal of 100 used in the older Level-1 processing code.

Weather input can also be a file or a folder:

- a simple 6-column format: `year month day temperature humidity sunspots`
- the R&E 16-column daily format: `year month day solar_flux sunspots ... temperature humidity`
- KMA Open MET Data Portal (기상자료개방포털) ASOS daily CSV, as downloaded: the `일시` (date), `평균기온(°C)` (mean temperature), `평균 상대습도(%)` (mean relative humidity) and `평균 현지기압(hPa)` (mean station pressure) columns are read. CP949 (EUC-KR) and UTF-8 (with or without BOM) are detected automatically.
- CSV/TSV with a header: `date` or `year,month,day`, plus whichever of `temperature`, `humidity`, `pressure`, `sunspots`, `solar_flux`, `geomagnetic_ap`, `geomagnetic_sum` are needed

Dates may be written as `2021-06-13`, `2021-6-13`, `2021/6/13` or `2021.06.13`. Multiple values for the same date are averaged per variable. The number of malformed records is written to `summary.json` so data quality can be checked.

## Study criteria and scope of this implementation

The defaults — a 2% drop, 96% recovery, a recovery-line R² of 0.9198 and the drop and recovery windows — are taken directly from the FD criteria in the final 2021 R&E presentation. The presentation did not fix the baseline window numerically, so this implementation defines the baseline as the mean of the 7 consecutive observation days before the event start. Change this assumption with `--baseline-days`.

The final study could not determine the coefficient D used to test for exponential recovery because the sample was too small. The detector therefore tests only the linear recovery condition, for which the study fixed numerical values. The output lists automatically detected candidates; confirming an actual FD requires cross-checking against solar-wind and geomagnetic data and other stations.

To handle the original observation folders, which exceed 2 GB, files are read sequentially and only per-day statistics are kept, rather than loading every event into memory.

## Outputs

The following files are written to `--output-dir`:

- `daily_observations.csv`: daily flux, energy deposits, observation time range, weather values and corrected flux
- `weather_correction_model.json`: regression coefficients, R², sample size and the mean-weather reference (when the weather correction is applied)
- `forbush_candidates.csv`: FD candidates that passed the criteria, with drop and recovery metrics
- `summary.json`: input and output counts and the list of generated files

## Tests

Only the standard-library `unittest` is used:

```powershell
$env:PYTHONPATH = "src"
python -m unittest discover -s tests -v
```

## License

The code is released under the [MIT License](LICENSE). Detector and weather raw data are not included in this repository.

## Citation

To cite this repository, use GitHub's "Cite this repository" button or [`CITATION.cff`](CITATION.cff). The research participants are 가환의, 박상현 (Sanghyeon Park), 이지훈 and 허세환, listed in Korean alphabetical order. Zenodo DOI (all versions): [10.5281/zenodo.24619061](https://doi.org/10.5281/zenodo.24619061).
