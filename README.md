# IPL Score Predictor

A machine learning project that predicts the final score of an IPL batting innings based on the current match state. Five regression models are compared to find the best performer.

## Overview

Given mid-match information — current score, wickets fallen, overs completed, and last-5-over stats — the model predicts what the batting team will finish with. This can be used to estimate match outcomes in real time.

## Dataset

`updated_deliveries_final.csv` — Ball-by-ball IPL delivery data (260,920 rows × 18 columns) covering matches from 2008 onwards. Only the 10 consistent franchises are retained after cleaning.

Key columns used:
- `batting_team`, `bowling_team`
- `over`, `total_runs`, `is_wicket`
- `runs_last_5`, `wickets_last_5`
- `total` (target — final innings score)

## Models Compared

| Model | Test Accuracy |
|---|---|
| Decision Tree | 23.75% |
| Linear Regression | 33.30% |
| Lasso Regression | 32.40% |
| Neural Network (MLP) | 44.38% |
| **Random Forest** | **52.63%** |

Random Forest achieved the best performance and is used for final predictions.

## Setup

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook IPL_Score_Predictor.ipynb
```

## How to Use

Run all cells in order. The `predict_score()` function at the end accepts:

```python
predict_score(
    batting_team='Mumbai Indians',
    bowling_team='Chennai Super Kings',
    runs=105,
    wickets=3,
    overs=12,
    runs_last_5=42,
    wickets_last_5=1
)
```

Returns the predicted final score as an integer.

## License

MIT, see [LICENSE](LICENSE).
