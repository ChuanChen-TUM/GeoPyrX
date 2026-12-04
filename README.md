# GeoPyrX

**A pyramid XAI framework for quantifying the change of local explanations across spatial representations.**

Project page: https://chuanchen-tum.github.io/GeoPyrX/

## Overview

Geospatial analyses often model one area on several spatial representations, such as grid resolutions or zonings, and compare the explanations of black-box models through predictor rankings and dependence curves. These summaries can stay similar while local signed contributions change, a form of the modifiable areal unit problem (MAUP) in model explanations.

GeoPyrX pairs explanations from different spatial representations on a common geographical reference and compares them at three levels:

1. **Global importance.** Do the same predictors lead?
2. **Conditional contribution distributions.** Do comparable predictor values keep their contributions?
3. **Local transitions.** Is the sign and magnitude of a contribution kept at the same place?

A diagnostic package tests whether the detected changes exceed refit variation, whether they depend on the SHAP background, and whether they arise when the inputs or the model change.

## Repository contents

```
docs/
├── index.html      project page (static, no external dependencies)
├── assets/         figures 1 to 7 of the manuscript, S1 Figures 1 and 2
└── .nojekyll       serves the files as they are, without Jekyll
```

The project page is served by GitHub Pages from the `docs/` folder of the `main` branch.

## Local preview

Open `docs/index.html` in a browser, or run:

```
cd docs
python3 -m http.server
```

and visit `http://localhost:8000`.
