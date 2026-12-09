# 🎬 Box Office Revenue Prediction: Pre-Release Forecasting with Risk Ranges

**End-to-end data analytics and machine learning project that predicts a movie's worldwide and domestic box office revenue from pre-release details, and attaches an honest error range to every forecast, so cinema chains and distributors can plan screen and print allocation.**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data%20wrangling-150458?logo=pandas)
![scikit-learn](https://img.shields.io/badge/scikit--learn-linear%20regression-F7931E?logo=scikitlearn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-visualisation-11557C)
![Status](https://img.shields.io/badge/status-complete-2ea44f)

**Keywords:** box office prediction · revenue forecasting · predictive modelling · linear regression · feature engineering · exploratory data analysis (EDA) · data cleaning · model evaluation · error analysis · prediction intervals · business analytics · Python · pandas · scikit-learn

---

## 📌 Business problem

A cinema chain (in the style of **BookMyShow** or **PVR**) or a film distributor has to allocate screens and order prints **before** anyone knows how a film will perform. Over-allocate and screens sit empty; under-allocate and a hit sells out while revenue walks away.

This project answers three questions a planning team actually asks:

1. **How much will this film earn?** Using only details known before release.
2. **Is the estimate better than guessing the average?** If not, it is not worth using.
3. **How wrong could it be?** A single number hides the risk, so every estimate comes with an honest range.

## 🏆 Key results

| | 🌍 Worldwide model (Part A) | 🇺🇸 Domestic model, US + Canada (Part B) |
|---|---|---|
| Films analysed (after cleaning) | 2,957 | 2,939 |
| Features | budget, summer, holiday, sequel | + R rating |
| Baseline error (always guess the average) | $95.95M | $41.07M |
| **Model error (MAE on unseen films)** | **$64.39M (−33%)** | **$29.66M (−28%)** |
| **R²** | **0.51** | **0.40** |
| Earnings per extra $1M of budget | +$2.68M | +$0.96M |
| Sequel effect | +$45.3M | +$34.6M |
| R-rating effect | not modelled | **−$12.9M** |

**Headline:** four or five facts known before release cut forecast error by roughly a third, but the error grows sharply with budget, and breakout hits like *Finding Nemo* and *The Hangover* stay invisible to any pre-release model.

## 📊 Selected visuals

| Earnings are heavily skewed | Release timing matters |
|---|---|
| ![Distribution](images/01_earnings_distribution.png) | ![Seasonality](images/03_seasonality.png) |
| **The model beats the baseline by a third** | **Error grows with budget** |
| ![Model comparison](images/04_model_comparison.png) | ![Error by band](images/06_error_by_budget_band.png) |

## 💡 Insights

1. **Budget is the backbone.** Correlation of 0.66 with worldwide earnings; on its own it delivers most of the gain over the baseline.
2. **Franchise and timing are the levers.** Sequels earn a median **3.25×** their budget against **1.76×** for originals. June, July and November are the strongest release months.
3. **An R rating costs about $12.9M at home**, at the same budget, timing and sequel status, consistent with a smaller eligible audience.
4. **Uncertainty scales with ambition.** The typical miss for $60M+ films is **4× (worldwide)** and **3.3× (domestic)** the miss for films under $20M.
5. **The range is a "likely" range, not a guarantee.** The ± typical-miss band contains the real result for about **2 films in 3**; roughly 1 in 6 overshoots and 1 in 6 undershoots.
6. **Domestic vs worldwide:** each extra $1M of budget returns about $1M at home but $2.7M worldwide, so much of a big film's upside is earned abroad.

## ✅ Recommendations

- **Use the estimate to set a starting allocation tier** (low / medium / high), always shown with its range.
- **Build a re-allocation checkpoint after opening weekend**, since about one film in three lands outside its range.
- **Give $60M+ releases the widest buffers**: they carry the largest absolute risk.
- **Do not read the coefficients as spending advice.** They are correlations; a bigger budget does not *cause* a bigger gross.

## 🔬 Approach

```
Raw data (3,201 films)
   │  audit missing values, $0 grosses, micro-budgets, date errors
   ▼
Clean data (2,957 worldwide / 2,939 domestic)
   │  engineer pre-release features: budget, summer, holiday, sequel, R rating
   ▼
EDA  ── skew, budget vs earnings, seasonality, sequel multiples
   ▼
70/30 train/test split (seed 42)  +  "predict the average" baseline
   ▼
Linear regression: budget-only → multi-feature → log-log variant
   ▼
Evaluation on unseen films: MAE, median error, R², error by budget band
   ▼
Estimator function: point estimate + budget-band range + coverage check
   ▼
Part B: repeat the pipeline for the domestic market with the R-rating feature
```

## 🧰 Skills demonstrated

| Area | What this project shows |
|---|---|
| **Data analysis** | Data-quality audit with a logged cleaning funnel; handling missing values, unreported $0 grosses, micro-budget outliers and corrupted dates; exploratory analysis of skewed financial data |
| **Business analysis** | Framing a business problem as measurable questions; translating coefficients into plain-language drivers; segment-level risk analysis; actionable recommendations and limitations for planners |
| **Data science / ML** | Feature engineering from text (regex sequel detection) and dates; baseline benchmarking; train/test validation; multiple linear regression; log transformation; MAE, median error and R²; empirical interval coverage |
| **Engineering practice** | Reproducible runs (fixed seed), a reusable estimator function, a documented repository, pinned dependency ranges |

## ⚠️ Limitations

- Historical, mostly Hollywood data; dollars are **not inflation-adjusted**. Indian-market dynamics (language, regional releases, star power) are not represented.
- Only four (worldwide) or five (domestic) pre-release features: no cast, genre, marketing spend, screen count, competition or reviews. That is why R² stays between 0.40 and 0.51.
- Linear and additive: a sequel adds the same $M to a $10M film as to a $200M one.
- Ranges are band-level average misses measured on the test films, not formal prediction intervals.
- Data-quality note: 10 classic films have release years shifted by a century in the source (e.g. 1946 → 2046). Only the release month is used, so results are unaffected.

## 🚀 Next steps

- Add the signals a ticketing platform actually holds: pre-sales and booking velocity, trailer views, genre, cast star power.
- Benchmark gradient-boosted trees and **quantile regression** for calibrated prediction intervals.
- Inflation-adjust money values and validate on a **time-based split** (train on older films, test on newer ones).

## 📁 Repository structure

```
box-office-revenue-prediction/
├── Box_Office_Revenue_Prediction.ipynb   # full case study: Part A worldwide, Part B domestic
├── data/
│   ├── movies.csv                        # worldwide dataset (3,201 films)
│   └── movies_project.csv                # domestic dataset with US_Gross and MPAA_Rating
├── images/                               # charts exported by the notebook
├── requirements.txt
└── README.md
```

## ▶️ How to run

```bash
git clone https://github.com/<your-username>/box-office-revenue-prediction.git
cd box-office-revenue-prediction
pip install -r requirements.txt
jupyter notebook Box_Office_Revenue_Prediction.ipynb
```

Run the notebook from the repository root so the relative `data/` path resolves. Or open it in **Google Colab** and upload the `data/` folder. All randomness is fixed (`random_state=42`), so every run reproduces the numbers above. If `data/movies_project.csv` is missing, the notebook tries to fetch a public copy instead; keeping the file in `data/` is more reliable.

## 📚 Data

A public dataset of ~3,200 films with production budget, release date, domestic (US + Canada) and worldwide gross and MPAA rating. BookMyShow and PVR are the business setting only; no data from any cinema chain or distributor is used.

## 🧾 Project background

Part A (the worldwide earnings model) originated from my certified project *"Think Like BookMyShow: Build a box office estimator that predicts a movie's earnings"*. Part B (the domestic market model with the R-rating feature) and the combined case study are extensions I added.

---

*If you found this useful, feel free to ⭐ the repo or reach out on [LinkedIn](www.linkedin.com/in/sarang2mahajan) or drop a mail at sarangm.work@gmail.com.*
