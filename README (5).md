# Tableau Prep cleaning flow

`FINAL-DATAVIZ.tfl` is the selected preparation flow for the original WDI agriculture and CoAHD exports. It includes filtering, pivoting/reshaping, renaming, cleaning, and output steps for two cleaned files.

## How to open and rerun

1. Open the `.tfl` in Tableau Prep Builder.
2. Reconnect the two input nodes to the files in `../../data/raw/`:
   - `Agriculture_Rural_Development_WDI.csv`
   - `CoAHD_Original.csv`
3. Inspect data types, selected indicators, year filter, and PPP unit filtering.
4. Update BOTH output nodes to a local writable folder, preferably `../../data/cleaned/`. One recorded Windows output filename ends in `.csv.csv`—change it to `.csv` before running.
5. Check resulting row counts against the two checked-in cleaned files (4,925 agriculture, 2,191 CoAHD); if versions differ, investigate before replacing committed data.

**Important:** This flow references a previous contributor's local Windows paths. The repository also contains a 976-row matched file in `data/processed/`, but the flow may not recreate that final join/complete-case result by itself. That transformation requires separate validation/documentation before claiming a one-click end-to-end build.

The older draft flow `PROJECT-DATA-VIZ.tfl` was intentionally excluded from the clean repository because it references an unrelated `Income Distribution Database.csv` and has overlapping experimental steps. Keep it privately if you want an archival copy of your development process.
