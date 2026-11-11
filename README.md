# Where You Live, What You Earn

Data visualization project on household income across Irish counties.

## Project files

- `Submission1_Topic_Pitch/` through `Submission5_Message_and_Design_Plan/`: project planning, audience and data audit, and visualization design.
- `Submission6_Final_Visualization.ipynb`: Python 3 notebook for data audit, cleaning, analysis, and five charts.
- `Submission7_Presentation/` through `Submission8_AI_Decision_Log/`: presentation materials and AI decision log.
- `Submission10_Contribution_Peer_Evaluation/` and `Submission11_Oral_Defence_Prep/`: contribution and oral-defence materials.
- `data/raw/`: source CSO CSV files.
- `data/clean/`: prepared datasets written by the notebook.
- `figures/`: five exported visualizations.

## Run the notebook

Use Python 3 with `pandas`, `numpy`, `matplotlib`, and Jupyter installed. From the repository root:

```bash
jupyter notebook Submission6_Final_Visualization.ipynb
```

Run all cells to regenerate the prepared data and figures. The notebook uses paths relative to the repository root.

## Data notes

The source tables are published by the Central Statistics Office (CSO) Ireland through PxStat. County income figures are estimates and are shown in current prices. EHQ57 earnings are national and are compared by growth, not by income level or county.
