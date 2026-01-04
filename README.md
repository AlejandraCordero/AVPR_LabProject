# AVPR Lab Project

## Overview

AVPR Lab Project is a research and experiment repository for audio-visual pattern recognition (AVPR) experiments and analyses. This repository contains a Jupyter Notebook (`AVPR_Lab_Project.ipynb`) with experiments, visualizations, and reproducible steps to run the project.

## Features

- Reproducible experiments in a single Jupyter Notebook
- Clear setup and run instructions
- Placeholders for dataset, results, and model artifacts

## Repository Structure

- `AVPR_Lab_Project.ipynb` - Main notebook with experiments and explanations
- `README.md` - This file
- `requirements.txt` Python package dependencies (if provided)

## Requirements

- Python 3.8 or newer
- Jupyter Notebook or JupyterLab
- Recommended: create a virtual environment and install dependencies

## Installation

1. Create and activate a virtual environment (Windows example):

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

2. Install dependencies (if `requirements.txt` exists):

   ```powershell
   pip install -r requirements.txt
   ```

3. Start Jupyter Notebook / JupyterLab:

   ```powershell
   jupyter notebook AVPR_Lab_Project.ipynb
   ```

## Usage

- Open `AVPR_Lab_Project.ipynb` in Jupyter and run cells in order. The notebook contains instructions and comments to guide execution.
- Place raw data under `data/` and update any filepaths used in the notebook.

## Data

- If your experiments require datasets, add them to a `data/` directory and document their source and licenses here.
- For large datasets, keep only processing scripts in the repo and store raw data externally (e.g., cloud storage) with download scripts.

## Results & Reproducibility

- Save experiment outputs, trained models, and figures to `results/`.
- Record random seeds and environment details in the notebook to improve reproducibility.

### Saving results programmatically 💾

A `results/` folder is included in this repository. For convenience, a helper module `utils/save_results.py` provides small utilities to create the folder and save figures, arrays, dataframes, and models in a consistent way.

Example (in a notebook):

```python
from utils.save_results import ensure_results_dir, save_fig

RESULTS_DIR = ensure_results_dir("results")
# Save the current Matplotlib figure
save_fig(RESULTS_DIR / "example_figure.png")
```

Use these helpers when you want to save figures or outputs automatically instead of relying on inline notebook outputs.

## Contributing

Contributions and improvements are welcome. Please:
1. Open an issue describing the change.
2. Create a branch for your change.
3. Submit a pull request with a clear description of changes.

## License

This project is licensed under the MIT License — see the `LICENSE` file for details.

## Contact

For questions about this project, add an issue or contact the repository owner.
