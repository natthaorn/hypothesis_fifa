<img width="1434" height="731" alt="soccer-pitch" src="https://github.com/user-attachments/assets/d1d2c4dc-d002-47c6-82a6-77ec02a4aef3" />

# Women's vs. Men's International Soccer Goals — Hypothesis Test

A statistical analysis testing whether more goals are scored in women's international soccer matches than in men's.

## Question

> Are more goals scored in women's international soccer matches than men's?

## Hypotheses

- **H0**: The mean number of goals scored in women's international soccer matches is the same as men's.
- **HA**: The mean number of goals scored in women's international soccer matches is greater than men's.

Significance level: **10%** (α = 0.10)

## Scope

To control for the sport changing over time and performance varying by competition, the analysis is restricted to official **FIFA World Cup** matches (excluding qualifiers) played **after 2002-01-01**.

## Data

| File | Description | Rows | Columns |
|---|---|---|---|
| `men_results.csv` | Results of every official men's international match since the 19th century | 44,353 | `date`, `home_team`, `away_team`, `home_score`, `away_score`, `tournament` |
| `women_results.csv` | Results of every official women's international match since the 19th century | 4,884 | `date`, `home_team`, `away_team`, `home_score`, `away_score`, `tournament` |

## Method

1. **Filter** both datasets to `tournament == "FIFA World Cup"` and `date > 2002-01-01`.
2. **Compute total goals per match** (`home_score + away_score`) for each group.
3. **Check distribution shape** with histograms of home/away scores — both are right-skewed, so a parametric test (t-test) is not appropriate.
4. **Run a one-sided Mann-Whitney U test** (Wilcoxon-Mann-Whitney, via `pingouin.mwu`) comparing total goals in women's matches vs. men's matches, with `alternative="greater"`.
5. **Compare the p-value to α = 0.10** to decide whether to reject H0.

## Result

| Metric | Value |
|---|---|
| U-statistic | 43,273.0 |
| p-value | 0.0051 |
| Rank-biserial correlation | -0.1269 |
| CLES | 0.5635 |

Since p-value (0.0051) ≤ 0.10, **we reject the null hypothesis**.

## Conclusion

At the 10% significance level, there is statistically significant evidence that more goals are scored in women's international FIFA World Cup matches than in men's, over the period analyzed (2002 onward).

## Files in This Project

- `notebook.ipynb` — full analysis: data loading, filtering, distribution checks, and hypothesis test
- `men_results.csv` — raw men's international match results
- `women_results.csv` — raw women's international match results
- `soccer-pitch.jpg` — cover image used in the notebook

## Requirements

- Python 3
- `pandas`
- `matplotlib`
- `seaborn`
- `pingouin`

## Usage

```bash
pip install pandas matplotlib seaborn pingouin
jupyter notebook notebook.ipynb
```
