# Where does the uncertainty in climate projections come from?

Group 4 (Alyssa Plascencia, Amanda Cutler, Lana Weidgenant, Tracy Anyona Obirika) · Introduction to Climate Modeling, Fall 2026

We rebuild IPCC AR6 Figure 1.15 from CMIP6 output and add East Africa's March to May long rains.

## Files

| File | What it is |
|---|---|
| `fig115_presentation_final.ipynb` | Final notebook: question, physics, data pipeline, results, limitations, conclusions, AI use, contributions, sources |
| `fig115_changes_tas_all_clean.csv` | Temperature changes for every model, scenario, run, region and period (47 models) |
| `fig115_changes_pr_all_clean.csv` | Rainfall changes, same layout (47 models) |
| `Fig115_Presentation_Slides.pdf` | Slides from our Dec 10 presentation |

## How to run

1. Open the notebook on the LEAP Hub.
2. Keep both CSV files in the same folder as the notebook.
3. Run the `regionmask` install cell once, then restart the kernel.
4. Run all cells in order.

The notebook reads CMIP6 data from the Pangeo cloud catalog for the one-run demo in Part 2, so it needs internet access. The full data download (every model, scenario and run) takes hours, so it was run separately and saved in the two CSV files.
