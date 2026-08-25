# Energy Visualization Lab
> A visualization design system for time-series energy data — 12 chart types, one coherent visual language, light and dark.

![python](https://img.shields.io/badge/python-3.11-blue)
![license](https://img.shields.io/badge/license-MIT-green)
![pillar](https://img.shields.io/badge/pillar-Data%20Visualization-purple)
![wave](https://img.shields.io/badge/wave-1-orange)

## TL;DR
- **Problem:** A visualization design system for time-series energy data — 12 chart types, one coherent visual language, light and dark.
- **Gallery data:** deterministic synthetic demand and generation series designed to demonstrate chart choice.
- **Approach:**
  - Baseline: default matplotlib styling
  - Main: shared theme + 12 chart recipes with chart-choice guide
  - Twelve responsive recipes, chart-choice guidance, accessible palette, light/dark themes
- **Result:** complete interactive gallery covering trend, magnitude, mix, ranking, shares, seasonality, capacity, daily profiles, drivers, change attribution, segments and monitoring.
- **Live demo:** `https://divyantpratap.github.io/energy-viz-lab/`

## Gallery contract

- Every chart states the analytical job it performs.
- Bars use honest zero baselines; grids and secondary marks stay quiet.
- Colour is consistent across the gallery and remains legible in dark mode.
- The site is responsive and published as a static GitHub Pages artifact.

## How it works

```mermaid
flowchart LR
  A[Raw data] --> B[Features]
  B --> C[Baseline]
  B --> D[Main model]
  C --> E[Held-out eval]
  D --> E
  E --> F[Figures / App]
```

shared theme + 12 chart recipes with chart-choice guide is compared against default matplotlib styling under an explicit split strategy documented in code. Randomness is seeded.

## Reproduce

```bash
git clone https://github.com/divyantpratap/energy-viz-lab.git
cd energy-viz-lab
make setup
make data    # downloads into data/raw (not committed)
make run     # train + evaluate + figures
make test
```

## Project structure

```
energy-viz-lab/
├── README.md
├── Makefile
├── requirements.txt
├── src/energyviz/
├── scripts/
├── tests/
├── data/sample/
├── assets/
└── notebooks/01_exploration.ipynb
```

## Limitations & next steps

- Gallery values are synthetic and must not be interpreted as real grid statistics.
- Chart.js is loaded from a public CDN.
- Next: add automated contrast checks and downloadable SVG/PNG exports.

## Data & license

- Source: https://www.kaggle.com/datasets/jeanmidev/smart-meters-in-london
- See `data/README.md` for license notes. Raw data is never committed.
- Code: MIT (see `LICENSE`).
