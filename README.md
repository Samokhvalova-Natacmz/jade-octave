# jade-octave

![CI](https://img.shields.io/github/actions/workflow/status/Samokhvalova-Natacmz/jade-octave/ci.yml?branch=main&label=CI) ![Python](https://img.shields.io/badge/python-3.10+-blue) ![Jupyter](https://img.shields.io/badge/jupyter-notebook-F37626) ![License](https://img.shields.io/github/license/Samokhvalova-Natacmz/jade-octave?color=blue)

jade-octave is a reproducible data analysis pipeline for time-series datasets. It loads CSV files from a directory, cleans data (dedup, null handling, type coercion), computes summary statistics (count, mean, std, min, max), and generates Matplotlib/Seaborn visualizations (time-series plot, distribution histogram). Includes a Jupyter notebook for interactive analysis.

## Features

- CLI entry point: `python scripts/run_analysis.py --data data/ --output results/`
- Seaborn distribution histogram with KDE overlay
- Cached intermediate results for reproducible analysis
- Plotly for optional interactive charts
- Matplotlib time-series plot with configurable figsize and DPI
- Jupyter notebook for interactive exploratory analysis

## Prerequisites

- Python 3.10 or higher
- Jupyter Notebook or JupyterLab
- pip for installing dependencies

## Installation

```bash
git clone https://github.com/Samokhvalova-Natacmz/jade-octave.git
cd jade-octave
pip install -r requirements.txt
jupyter notebook
```

## Usage

```bash
# Run the full analysis pipeline
python scripts/run_analysis.py --data data/raw/ --output results/
# => Loading data from data/raw/...
# => Loaded 10000 rows
# => Stats: count=10000, mean=42.5, std=15.3, min=0.0, max=100.0
# => Plots saved to results/

# Or open the interactive notebook
jupyter notebook notebooks/analysis.ipynb

# View generated plots
ls results/*.png
# results/timeseries.png  results/distribution.png
```

## Project Structure

```
jade-octave/
├── scripts/run_analysis.py
├── notebooks/analysis.ipynb
├── data/  results/
├── requirements.txt
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
# Verify the pipeline runs end-to-end
python scripts/run_analysis.py --data data/ --output results/

# Or run the notebook
jupyter notebook notebooks/analysis.ipynb
```

## FAQ

**Is this production-ready?**
Yes, jade-octave includes tests, CI/CD, and documentation. However, you should review the code and adapt it to your specific needs before deploying.

**Can I use this in my project?**
Yes, jade-octave is licensed under the Apache-2.0. See the [LICENSE](LICENSE) file for details.

**How do I report a bug?**
Please [open an issue](https://github.com/Samokhvalova-Natacmz/jade-octave/issues/new?template=bug_report.md) using the bug report template.

**How do I request a feature?**
Please [open an issue](https://github.com/Samokhvalova-Natacmz/jade-octave/issues/new?template=feature_request.md) using the feature request template.

**How can I contribute?**
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the Apache-2.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 ella park.
