# Game Review Scores vs. EA Stock Performance

**Web scraping pipeline and regression analysis investigating whether video game review scores predict publisher stock returns.**

> **Source Available** — This repository is published for portfolio review and educational reference only. See [LICENSE](LICENSE) for terms.

---

## Overview

Scraped 8,255 video game reviews from GameInformer (1994–2018) and merged them with 24 years of Electronic Arts stock data to test whether critical reception of games predicts stock performance. Polynomial regression achieved R-squared of 0.954 on held-out data — though the dominant predictor is current stock price, not review scores. The honest null finding: **review scores show weak direct predictive power for stock returns** (r = 0.124 for 7-day returns), while binary good/bad classification provides a marginally stronger signal.

## Technical Architecture

### Web Scraping Pipeline
1. **Dynamic Page Loading** — Selenium WebDriver navigates 120+ paginated review pages with randomized delays (6–10s) to respect rate limits
2. **HTML Parsing** — BeautifulSoup extracts review scores, titles, authors, and dates from both current and legacy archive formats
3. **Custom Table Parser** — `HTMLTableParser` class handles legacy GameInformer archive tables with automatic type conversion
4. **Publisher Matching** — Cross-references scraped reviews against Wikipedia game lists for EA, Activision, Take-Two, Ubisoft, and THQ

### Data Integration
- **Reviews**: 7,551 raw reviews → deduplicated → 432 EA-matched records with stock data
- **Stock Data**: Daily prices, volumes, 7-day and 30-day forward returns for 5 publishers
- **Missing Value Imputation**: Publisher-specific long-term averages for absent return periods

### Modeling
| Model | R-squared (Holdout) | Notes |
|---|---|---|
| OLS Linear Regression | 0.972 | Baseline; close price dominates |
| **Polynomial Regression (degree 2)** | **0.954** | Best balance of fit and generalization |
| Lasso / Ridge / ElasticNet | Evaluated | Regularization variants |

### Stack
- **Selenium + BeautifulSoup** — Web scraping and HTML parsing
- **pandas / NumPy** — Data manipulation and merging
- **scikit-learn** — Regression models, polynomial features, cross-validation
- **statsmodels** — OLS regression, statistical diagnostics
- **matplotlib / seaborn** — Visualization

## Key Findings

1. **Stock price autocorrelation dominates** — current close price explains 97% of next-period variance, leaving little room for review signal
2. **Binary classification outperforms continuous scores** — good/bad (score < 6) shows stronger correlation (0.557) than raw scores (0.124)
3. **Heteroskedasticity present** — model residuals vary by price range (tighter at high prices, wider at low)
4. **Temporal compression** — post-2010 stock returns show significantly tighter ranges than historical data, reducing signal-to-noise
5. **Honest null result** — review scores alone are not a viable trading signal for publisher stock

## Project Structure

```
├── gameinformer_scrape-EA only.ipynb   # Final analysis (EA focus)
├── gameinformer_scrape.ipynb           # Multi-publisher MVP
├── HTML table webscraper.ipynb         # Legacy table parsing utility
├── luther.ipynb                        # Web scraping foundations
├── Challenges 5.ipynb                  # Data integration challenge
└── Presentation_luther_clarence.pptx   # Results presentation
```

## Legal Notice

Copyright (c) 2019-2026 Clarence Stephen. All rights reserved.

This repository is **source available**, not open source. Viewing is permitted for educational and portfolio review purposes. Commercial use, redistribution, and derivative works are prohibited without written authorization. See [LICENSE](LICENSE) for full terms.
