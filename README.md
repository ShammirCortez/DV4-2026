# Where You Live, What You Earn, What You Pay

Data visualization project on household income and rent across Irish counties.

**Team:** Nagasai Chintalapati, Justas Zabitis, Shammir Choudhry

**Questions:** how household income per person differs between counties and how that changed between 2000 and 2024, how it compares with national earnings growth, and whether rent grew faster than income in each county between 2018 and 2024.

## Project files

- `Submission1_Topic_Pitch/` through `Submission5_Message_and_Design_Plan/`: topic pitch, proposal, team charter, audience brief and data audit, and the message and visualization design plan.
- `Submission6_Final_Visualization.ipynb`: Python 3 notebook with the data audit, cleaning, analysis and all eight figures.
  - Part 1 (sections 1-5): income, Figures 1-5.
  - Part 2 (sections 6-7): rent vs income, Figures R1-R3.
  - Section 8: limitations.
- `Submission7_Presentation/`: group presentation.
- `Submission8_AI_Decision_Log/`: AI decision log.
- `Submission10_Contribution_Peer_Evaluation/` and `Submission11_Oral_Defence_Prep/`: contribution and oral-defence materials.
- `data/raw/`: unedited CSO downloads (see below).
- `data/clean/`: prepared datasets written by the notebook.
- `figures/`: the eight exported figures (`fig1`-`fig5` for income, `figR1`-`figR3` for rent).

## Data sources

All tables come from the Central Statistics Office (CSO) Ireland, through PxStat.

| Table | Content | Geography | Period | Raw file(s) |
|---|---|---|---|---|
| RAA02 | Estimates of household income per person | County + State | Annual, 2000-2024 | `RAA02.csv` |
| CIRGDP07 | County incomes and regional GDP | County, region + State | Annual, 2000-2024 | `CIRGDP07.csv` |
| EHQ57 | Average weekly earnings by occupation group and sector | National only | Quarterly, 2018Q1-2026Q1 | `EHQ57.csv` |
| RIQ02 | RTB average monthly rent, by location, property type and bedrooms | County, town, Dublin district, local area | Quarterly, 2007Q4-2025Q4 | `RIQ02.20261122T131141.csv` (four property types), `RIQ02_all_property_types.csv` ("All property types") |

RIQ02 is over the CSO's 1 million row CSV download limit, so it was downloaded in two parts.

## Run the notebook

Use Python 3 with `pandas`, `numpy`, `matplotlib` and Jupyter installed. From the repository root:

```bash
jupyter notebook Submission6_Final_Visualization.ipynb
```

Run all cells, top to bottom, to regenerate the prepared data in `data/clean/` and all eight figures in `figures/`. The notebook uses paths relative to the repository root.

## Data notes

- County income figures are CSO estimates and are shown in current prices.
- EHQ57 earnings are national, so they are compared by growth only, not by level or county. The three occupation groups are not averaged, because no weights are given.
- RIQ02 rents are averages of tenancies registered with the Residential Tenancies Board (RTB), in euro per month per dwelling. A blank value means too few tenancies to publish a figure, so blank rows are removed rather than filled.
- The rent analysis uses only the 26 county rows, all bedrooms, and the RTB's "All property types" average. The four single property types are used only as a robustness check.
- Rent and income are compared by growth (2018 to 2024), because their units differ.
