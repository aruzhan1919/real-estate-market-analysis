# Housing listings in the St Petersburg region

How do asking prices and listing durations vary across localities?

## Data and approach

The [analysis](real_estate_analysis.ipynb) works with tab-separated housing listings. It examines missing values, plots price and property relationships, and filters listing durations within each locality using 1.5 times the interquartile range.

## Results

A saved intermediate table contains 21,636 rows. The locality summaries describe advertised properties. Listing duration alone cannot establish a completed sale or an investment return.

## Run locally

**Data required.** The tracked `real_estate_data_.csv` is only two bytes. To rerun, supply the original tab-separated file under that exact name in a local working copy. Confirm it includes `locality_name`, `last_price`, `total_area` and `days_exposition` before running all cells. Without it, inspect the saved outputs.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab 'real_estate_analysis.ipynb'
```
