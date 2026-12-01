# Movies and Audience Ratings - Daniel Yarritu
BAN 6003 semester project, created from [the professor's Option 1 template](https://github.com/tianhaiz/ban6003-project-option-1-movies-template).

## Current submission — Milestone 3

The [project notebook](notebooks/movies_project_starter.ipynb) contains all three milestones, including the initial regression and its held-out results. The [prepared ABT](outputs/movies_final_abt.csv) has one row per catalog movie. The [data dictionary](outputs/movies_data_dictionary.csv) describes each exported column. The [preliminary ABT](outputs/movies_preliminary_abt.csv) documents the Milestone 2 integration.

## Reproduce
All five supplied raw CSV files are included in `data/`; do not edit them. Open this repository in GitHub Codespaces and wait for setup, or install `requirements.txt` in your Python environment. From the repository root run:

```bash
python -m jupyter nbconvert --execute --to notebook --inplace notebooks/movies_project_starter.ipynb
```

The notebook detects execution from the root or `notebooks/`. `outputs/` contains column profiles, key/value checks, and raw-file SHA-256 hashes. The notebook recreates both ABTs and the data dictionary on each run. DuckDB runs locally on the rating events without credentials. See `data/README.md` for raw-table grain and join guidance.
