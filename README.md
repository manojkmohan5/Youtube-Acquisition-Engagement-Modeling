# YouTube Acquisition Engagement Modelingagement Modeling

## Project Overview

This project analyzes video-level YouTube performance data to understand what actually drives channel performance. Instead of looking only at views or subscribers, the project follows the full viewer journey:

1. A viewer sees a video impression.
2. The viewer may click the video.
3. The viewer may continue watching or leave early.
4. The viewer may interact through likes, comments, or shares.
5. The viewer may become a subscriber.

The goal is to identify which parts of this journey are most useful for explaining YouTube growth. In simple terms, this project asks:

> Do YouTube videos grow because they get discovered, because viewers stay engaged, or because viewers actively interact with the content?

The analysis uses R, R Markdown, statistical modeling, and visual reporting to study relationships among impressions, click-through rate, retention, engagement, watch time, and subscribers gained.

## Why This Project Matters

YouTube creators and channel managers often focus on surface-level metrics such as views, impressions, or CTR. Those metrics are useful, but they do not always explain long-term growth.

This project separates YouTube performance into three bigger ideas:

- **Discovery:** How many people get exposed to the video?
- **Content depth:** Do viewers actually keep watching?
- **Active engagement:** Do viewers like, comment, or share?

By modeling these signals separately, the project shows where YouTube growth is measurable and where the current dataset needs richer features.

## Dataset

The dataset is stored in:

```text
YouTube_Video (Dataset).csv
```

It contains approximately 30,000 YouTube video records. Each row represents one video and includes performance metrics such as:

- upload date
- video duration
- average view duration
- average view percentage
- subscribers gained
- traffic source
- click-through rate
- impressions
- likes
- comments
- shares
- total watch time
- content category

## Research Questions

The project is organized around four research questions:

1. **Discovery vs engagement:** Do impressions and click-through rate predict active engagement?
2. **Retention vs CTR:** Is audience retention more useful than click-through rate for subscriber growth?
3. **Watch-time drivers:** Which factors best explain total watch time?
4. **Engagement synergy:** Does active engagement explain subscriber growth beyond watch time?

## Methods Used

The analysis uses a combination of data preprocessing, feature engineering, statistical modeling, and visualization.

Main techniques include:

- Log-10 transformation for high-volume metrics.
- Z-score standardization for comparing regression coefficients.
- 80/20 train-test split for model validation.
- OLS regression for interpretable statistical analysis.
- Random Forest model comparison for nonlinear prediction.
- Weighted engagement feature engineering.

The weighted engagement score is calculated as:

```r
weighted_engagement = (1 * likes) + (3 * comments) + (4 * shares)
```

This gives more weight to higher-effort actions. A like is treated as a low-effort signal, a comment as a stronger active signal, and a share as the strongest endorsement signal.

## Main Findings

- **Watch time is the strongest modeled outcome.** Impressions and video duration explain a meaningful share of watch-time behavior.
- **Discovery does not guarantee engagement.** More impressions and higher CTR do not automatically lead to stronger active engagement.
- **Subscriber growth is difficult to predict with the available features.** Watch time and weighted engagement alone do not strongly explain subscriber gains in the current dataset.
- **More context is needed for subscriber prediction.** Early engagement, channel-level history, upload timing, audience segments, and content metadata would likely improve future models.

## Project Files

| File | Description |
|---|---|
| `README.md` | Main GitHub project explanation. |
| `ARCHITECTURE.md` | Project architecture, workflow, and diagrams. |
| `ARCHITECTURE.pdf` | PDF version of the architecture document with rendered diagrams. |
| `YouTube_Video (Dataset).csv` | Main dataset used for the analysis. |
| `Final R Code.Rmd` | Main R Markdown file containing preprocessing, modeling, tables, and report text. |
| `Final Report.pdf` | Final written project report. |
| `Web Page.html` | Standalone HTML report with tables and visual presentation. |

## How the Project Works

At a high level, the project follows this workflow:

```text
Dataset -> Data Cleaning -> Feature Engineering -> Modeling -> Evaluation -> Report/HTML Output
```

For a deeper technical explanation, see:

[ARCHITECTURE.md](ARCHITECTURE.md)

For a shareable PDF version, see:

[ARCHITECTURE.pdf](ARCHITECTURE.pdf)

## How to Run the R Markdown Analysis

Open R or RStudio in the project folder and run:

```r
rmarkdown::render("Final R Code.Rmd")
```

This renders the R Markdown analysis and reproduces the statistical workflow.

## How to View the HTML Report

Open the HTML file in a browser:

```text
Web Page.html
```

The HTML page includes:

- project overview
- dataset summary
- research questions
- regression result tables
- visual analysis panels
- final interpretation

## R Packages Used

The project uses these R packages:

- `dplyr`
- `ggplot2`
- `gridExtra`
- `knitr`
- `scales`
- `car`
- `randomForest`

The R Markdown file checks for missing packages and installs them if needed.

## Repository Structure

```text
.
├── README.md
├── ARCHITECTURE.md
├── ARCHITECTURE.pdf
├── Final R Code.Rmd
├── Final Report.pdf
├── Web Page.html
└── YouTube_Video (Dataset).csv
```

## Future Improvements

Future versions of this project could improve subscriber-growth prediction by adding:

- first 24-hour and first 48-hour video metrics
- channel-level historical performance
- upload day and upload time
- thumbnail/title features
- audience demographics
- video topic embeddings
- category-specific models
- boosted tree models such as XGBoost or LightGBM

## Summary

This project shows that YouTube performance is not one single metric. Discovery, retention, engagement, watch time, and subscriber growth behave differently. The strongest measurable result is that watch time is closely tied to exposure and duration, while subscriber growth requires richer data than the current dataset provides.

The project is useful for anyone interested in YouTube analytics, creator strategy, statistical modeling, or data storytelling with R.
