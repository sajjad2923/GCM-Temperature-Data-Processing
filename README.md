# GCM Temperature Data Processing for Historical Runs and SSP Scenarios

This project processes **CMIP6** and **CMIP5** temperature data for both **historical model runs** and **future SSP scenarios**. The scripts extract, convert, and calculate time series data of maximum and minimum temperatures at specific latitudes and longitudes, generate average temperature values, and save the processed data in **Excel** and **text files**.

---

## Features

- **Extract maximum (`tasmax`) and minimum (`tasmin`) temperature data** from CMIP6/CMIP5 **.nc** files.
- **Convert temperature units** from Kelvin to **Celsius**.
- **Filter data** for historical periods (e.g., 1979–2010) and future scenarios (e.g., 2026–2100).
- **Calculate time series** for specific latitude and longitude coordinates.
- **Save processed data** to Excel files and text files.
- **Calculate average temperature** across coordinates for each model run.

---

## Directory Structure

- `scripts/`: Contains Python scripts for processing temperature data.
  - `process_temperature_future_ssp.py`: Processes CMIP6/CMIP5 temperature data for **SSP** scenario (future).
  - `process_temperature_historical.py`: Processes **historical model run** data from CMIP6/CMIP5 models.
  
- `data/`: Placeholder directory for your input NetCDF data files (not part of the repository).
  
- `output/`: The directory where the processed output data (Excel and text files) will be stored.

- `coordinate_timeseries.xlsx`: Excel file summarizing time series data for each coordinate.
  
- `coordinate_timeseries_txt/`: Directory containing individual text files with the average time series data for each station.

---

## How to Use

### Prerequisites

Ensure you have **Python 3.x** and the required libraries installed:

```bash
pip install xarray pandas numpy
