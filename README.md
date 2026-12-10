# Exoplanet Transit Classifier

> Can we tell real planets from false positives using only a star's light curve?
> An end-to-end data science pipeline on NASA TESS data: download, clean, detect transits
> with Box Least Squares, engineer physics-based features, classify with LightGBM,
> validated without letting the same star leak between train and test.

**Status: work in progress.** This README is updated as each stage is built.
Results below will only be filled in with numbers from real data.

## Why this matters

The TESS space telescope monitors the brightness of hundreds of thousands of stars.
When a planet passes in front of its star, the light dips by a tiny, periodic amount
(a *transit*). Many look-alike signals are not planets: eclipsing binary stars,
blended light from a nearby star, instrumental systematics and stellar variability.
Astronomers vet these signals by hand. This project builds a model that **ranks detected
signals by how likely they are to be real planets**, to help prioritize follow-up.

## Data

| Source | What it provides |
|---|---|
| [NASA Exoplanet Archive: TESS Objects of Interest (TOI)](https://exoplanetarchive.ipac.caltech.edu/) | Labels: confirmed/known planets (positive) vs false positives/false alarms (negative) |
| [MAST](https://archive.stsci.edu/missions-and-data/tess) via [`lightkurve`](https://lightkurve.github.io/lightkurve/) | TESS SPOC light curves (PDCSAP flux) for each star |

Unresolved planet candidates are kept out of training and only scored at the end.

## Approach

1. **Labels:** download the TOI table and build a clean label set.
2. **Light curves:** download and cache curves; remove outliers, normalize, detrend (flatten).
3. **Detection:** run Box Least Squares (BLS) to recover period, epoch, depth and duration.
4. **Features:** computed from the light curve itself (not copied from the catalog), e.g.
   SNR, odd/even depth difference, secondary eclipse depth, transit shape, implied radius.
5. **Models:** an SNR-only baseline vs logistic regression vs LightGBM.
6. **Validation:** `StratifiedGroupKFold` grouped by star, plus a held-out test set used once.
   Main metric: PR-AUC (classes are imbalanced).
7. **Interpretation:** SHAP, feature ablation and error analysis.
8. **App:** an interactive Streamlit demo.

## Roadmap

- [ ] Project setup: repository, virtual environment, dependencies
- [ ] Download and explore the TOI table
- [ ] Download, clean and cache light curves
- [ ] BLS detection and period-recovery rate
- [ ] SNR baseline (first reference number)
- [ ] Anti-false-positive features
- [ ] Model comparison with star-grouped cross-validation
- [ ] SHAP, ablation, error analysis, final test
- [ ] Streamlit app
- [ ] Final write-up: results, limitations, next steps

## Results

_Coming soon. Numbers will come only from real TESS data._

| Model | PR-AUC | ROC-AUC | Recall @ 90% precision |
|---|---|---|---|
| SNR baseline |  |  |  |
| Logistic regression |  |  |  |
| LightGBM |  |  |  |

## Project structure

```
exoplanet-transit-classifier/
    data/raw/           downloaded data (not committed)
    data/processed/     cleaned tables and features (not committed)
    notebooks/          exploration and analysis
    exoplanet/          reusable Python code (the pipeline)
    tests/              automated tests
    reports/figures/    plots used in this README
    docs/               project diary and notes
    requirements.txt
    README.md
```

## How to run

```
git clone https://github.com/mariaclarads/exoplanet-transit-classifier.git
cd exoplanet-transit-classifier
python -m venv .venv
# Windows: .venv\Scripts\activate    |    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

_Pipeline commands will be added as each stage is built._

## Tech stack

Python, lightkurve, astropy, astroquery, pandas, NumPy, SciPy, scikit-learn,
LightGBM, SHAP, matplotlib, Streamlit

## Acknowledgements

This project uses data from the TESS mission, funded by NASA's Science Mission Directorate,
obtained from the Mikulski Archive for Space Telescopes (MAST), and from the NASA Exoplanet
Archive, operated by Caltech under contract with NASA.

## License

[MIT](LICENSE)
