# Climate Challenge Week 0

## Setup Instructions

1. Create virtual environment:
   python -m venv venv

2. Activate it:
   source venv/bin/activate  # Linux/Mac
   venv\Scripts\activate     # Windows

3. Install dependencies:
   pip install -r requirements.txt

## Branching Strategy

| Branch | Purpose | Protection |
|--------|---------|------------|
| main | Production-ready code | CI/CD enabled |
| setup-task | Initial setup and configuration | Development |

## Project Structure

```
climate-challenge-week0/
├── .github/workflows/
│   ├── ci.yml             ← runs pip install + lint on push to main
│   └── unittests.yml      ← runs pytest with coverage on every branch
├── .vscode/settings.json  ← Black formatter, flake8, Jupyter root
├── .gitignore             ← excludes data/, *.csv, venv/, checkpoints
├── requirements.txt       ← pandas, numpy, scipy, matplotlib, seaborn, plotly, streamlit, pytest
├── README.md              ← full setup docs with branching table
├── src/__init__.py
├── notebooks/
│   ├── __init__.py
│   └── README.md          ← naming conventions & commit guidelines
├── tests/
│   ├── __init__.py
│   └── test_utils.py      ← pytest unit tests for utils
├── scripts/
│   ├── __init__.py
│   └── README.md
└── app/
    ├── __init__.py
    ├── main.py            ← Streamlit dashboard (Bonus task)
    └── utils.py           ← data loaders + Plotly chart helpers
```
