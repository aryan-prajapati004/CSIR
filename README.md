# CSIR Trajectory Modeling and Sensor Fusion

A research repository for trajectory prediction and navigation analysis using classical filtering and deep learning.

This project combines:
- Multi-sensor alignment and resampling
- Feature engineering and preprocessing
- Comparative trajectory modeling (Kalman + recurrent/attention/state-space models)
- Visual diagnostics and leaderboard-style evaluation

## Project Highlights

- Comparative notebook for 9 trajectory methods, including Mamba SSM:
  - Kalman Filter
  - RNN, LSTM, GRU
  - BiRNN, BiLSTM
  - Transformer
  - Temporal Fusion Transformer (simplified)
  - Mamba (pure PyTorch implementation)
- End-to-end workflow from raw sensor data to RMSE comparison and plots.
- Multiple aligned dataset exports (nearest, linear interpolation, 10 Hz grid).

Main experiment notebook:
- [final_aligned/Trajectory_Comparison_9_Models_Mamba.ipynb](final_aligned/Trajectory_Comparison_9_Models_Mamba.ipynb)

## Repository Layout

- [data](data): raw and processed datasets
- [data/processed](data/processed): aligned and preprocessed exports
- [final_aligned](final_aligned): final model comparison notebooks
- [Modelling](Modelling): model development notebooks and reports
- [EDA](EDA): exploratory analysis notebooks and reports
- [docs](docs): additional documentation and reports
- [simulator](simulator): simulation/visual interface assets
- [daily_diary](daily_diary): structured daily work notes

Core scripts:
- [data_aligner.py](data_aligner.py): sensor timestamp alignment and resampling pipeline
- [preprocess.py](preprocess.py): feature engineering and fused preprocessing
- [generate_new_notebook.py](generate_new_notebook.py): notebook utility script

## Quick Start

### 1) Create and activate a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2) Install dependencies

```bash
pip install -r requirements.txt
```

Recommended extras used by scripts/notebooks in many environments:

```bash
pip install scipy openpyxl jupyter
```

Optional (for Mamba package path):

```bash
pip install mamba-ssm --no-build-isolation
```

If Mamba extension build fails on your machine, the notebook includes a fallback path and can still run with pure PyTorch logic.

## Typical Workflow

### A) Align and resample raw data

```bash
python data_aligner.py
```

Expected outputs in [data/processed](data/processed):
- Alice1_aligned_nearest.csv
- Alice1_aligned_linear.csv
- Alice1_resampled_10hz.csv
- Alice2_aligned_nearest.csv
- Alice2_aligned_linear.csv
- Alice2_resampled_10hz.csv

### B) Preprocess engineered features

```bash
python preprocess.py
```

Expected outputs in [data/processed](data/processed):
- v1_preprocessed.csv
- s1_preprocessed.csv
- fused_preprocessed.csv

### C) Run trajectory model comparison notebook

Open and run:
- [final_aligned/Trajectory_Comparison_9_Models_Mamba.ipynb](final_aligned/Trajectory_Comparison_9_Models_Mamba.ipynb)

The notebook trains/evaluates models and saves trajectory/loss/RMSE plots.

## Notes on Reproducibility

- Some notebooks were initially authored for Colab and may contain absolute paths. Update dataset paths to local workspace paths before running.
- GPU is optional; all key workflows can run on CPU (with longer training time).
- Keep input file names consistent with expected script paths under [data](data).

## Documentation

- EDA summary examples:
  - [EDA/Day1_EDA_Report.md](EDA/Day1_EDA_Report.md)
  - [EDA/EDA_Report_AliceData1.md](EDA/EDA_Report_AliceData1.md)
- Modeling summary:
  - [Modelling/modelling_report.md](Modelling/modelling_report.md)
- Daily logs:
  - [daily_diary/README.md](daily_diary/README.md)

## License

No license file is currently included. Add a LICENSE file before open-source distribution.
