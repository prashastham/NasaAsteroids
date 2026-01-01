# NEO Hazard Lab — “Asteroid Risk” mini data-science pipeline

A small, self-contained project that:
- fetches real data from NASA’s NeoWs (Near-Earth Object Web Service),
- builds a tabular dataset,
- trains a classifier to predict whether an asteroid is labeled “potentially hazardous”,
- provides a tiny UI to explore predictions,
- logs everything to `app.log`.

## Quickstart

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate

pip install -e ".[ds,test,lint]"
```

1) Fetch data (cached into `data/raw/`)

```bash
python -m my_project.fetch --pages 3 --api-key DEMO_KEY
```

2) Build dataset + train model

```bash
python -m my_project.train --test-size 0.2 --seed 42
```

3) Run UI

```bash
python -m my_project.ui
```

## What students should implement (good Git issues)

- Add 2 more engineered features (e.g., log-transform, earth-only close approaches)
- Add a second model (e.g., RandomForest) and compare results
- Add a saved confusion-matrix figure under `reports/`
- Add one more test (e.g., “dataset has no negative diameters”, “model predicts probabilities in [0,1]”)

## Notes

- `DEMO_KEY` is fine for small experiments but has low rate limits; students can generate their own API keys on NASA Open APIs.
