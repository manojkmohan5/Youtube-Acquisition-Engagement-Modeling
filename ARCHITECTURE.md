# YouTube Acquisition Engagement ModelingEngagement Modeling

This document explains how the YouTube Video Analytics project is structured and how data moves through the analysis pipeline.

PDF version: [ARCHITECTURE.pdf](ARCHITECTURE.pdf)

## High-Level Architecture

The project is a data-analysis and reporting workflow built around one main dataset and one main R Markdown analysis file.

```mermaid
flowchart LR
    A["YouTube_Video (Dataset).csv"] --> B["Data Cleaning"]
    B --> C["Feature Engineering"]
    C --> D["Train/Test Split"]
    D --> E["Statistical Models"]
    E --> F["Model Evaluation"]
    F --> G["Final R Markdown Report"]
    F --> H["HTML Web Report"]
    G --> I["Final Report.pdf"]
    H --> J["Web Page.html"]
```

## File Architecture

```mermaid
flowchart TD
    ROOT["Project Root"]
    ROOT --> README["README.md"]
    ROOT --> ARCH["ARCHITECTURE.md"]
    ROOT --> DATA["YouTube_Video (Dataset).csv"]
    ROOT --> RMD["Final R Code.Rmd"]
    ROOT --> PDF["Final Report.pdf"]
    ROOT --> HTML["Web Page.html"]

    DATA --> RMD
    RMD --> PDF
    RMD --> HTML
```

## Analysis Pipeline

The analysis pipeline has six major stages.

### 1. Data Loading

The dataset is loaded from the CSV file.

Main fields include:

- impressions
- click-through rate
- average view percentage
- video duration
- likes
- comments
- shares
- total watch time
- subscribers gained
- traffic source
- content category

### 2. Data Cleaning

The R code prepares the dataset for modeling by:

- converting categorical fields into factors
- checking numeric variables
- preparing high-volume metrics for transformation
- keeping all records instead of removing high-value videos

### 3. Feature Engineering

The project creates new variables that better represent YouTube performance.

```mermaid
flowchart LR
    L["Likes"] --> W["Weighted Engagement"]
    C["Comments"] --> W
    S["Shares"] --> W
    W --> LW["Log Weighted Engagement"]
```

Weighted engagement is calculated as:

```r
weighted_engagement = (1 * likes) + (3 * comments) + (4 * shares)
```

Log-transformed variables include:

- `log_impressions`
- `log_watch_time`
- `log_subscribers`
- `log_weighted_eng`

These transformations reduce the effect of very large values and make regression models more stable.

### 4. Train/Test Split

The data is split into training and testing sets.

```mermaid
pie title Data Split
    "Training Data" : 80
    "Test Data" : 20
```

The training data is used to fit the models. The test data is used to check whether the model generalizes to unseen videos.

### 5. Modeling

The project uses two types of models.

```mermaid
flowchart TD
    A["Engineered Dataset"] --> B["OLS Regression"]
    A --> C["Random Forest"]
    B --> D["Interpretable Coefficients"]
    B --> E["p-values and Confidence Intervals"]
    C --> F["Nonlinear Benchmark"]
    C --> G["Predictive Comparison"]
```

OLS regression is used because it explains relationships clearly. Random Forest is used as a comparison model because YouTube behavior can be nonlinear.

## Research Question Architecture

Each research question maps to a specific model or analytical comparison.

```mermaid
flowchart TD
    RQ1["RQ1: Discovery vs Engagement"]
    RQ2["RQ2: Retention vs CTR"]
    RQ3["RQ3: Watch-Time Drivers"]
    RQ4["RQ4: Engagement Synergy"]

    RQ1 --> M1["log_weighted_eng ~ log_impressions + ctr_percentage"]
    RQ2 --> M2["log_subscribers ~ ctr + avg_view_percentage"]
    RQ3 --> M3["log_watch_time ~ impressions + engagement + duration"]
    RQ4 --> M4["log_subscribers ~ watch_time + weighted_engagement"]
```

## Output Architecture

The project creates two main output types:

```mermaid
flowchart LR
    RMD["Final R Code.Rmd"] --> TABLES["Model Tables"]
    RMD --> FIGS["Visualizations"]
    RMD --> TEXT["Interpretation"]

    TABLES --> PDF["Final Report.pdf"]
    FIGS --> PDF
    TEXT --> PDF

    TABLES --> HTML["Web Page.html"]
    FIGS --> HTML
    TEXT --> HTML
```

## Conceptual Model

The project treats YouTube performance as a funnel.

```mermaid
flowchart LR
    A["Discovery<br/>Impressions + CTR"] --> B["Retention<br/>Avg View %"]
    B --> C["Engagement<br/>Likes + Comments + Shares"]
    C --> D["Watch Time"]
    D --> E["Subscriber Growth"]
```

This funnel is useful because each metric answers a different question:

| Stage | Question |
|---|---|
| Discovery | Did people see or click the video? |
| Retention | Did they keep watching? |
| Engagement | Did they actively respond? |
| Watch Time | How much viewing volume did the video generate? |
| Subscribers | Did the video support channel growth? |

## Current Architecture Strengths

- Clear statistical workflow.
- Separate modeling goals for engagement, watch time, and subscribers.
- Train/test validation instead of only training-set results.
- Interpretable OLS models.
- Nonlinear benchmark through Random Forest.
- Report output available as both PDF and HTML.

## Current Architecture Limitations

- Subscriber growth is difficult to explain with the available features.
- The dataset does not include channel-level history.
- The dataset does not include early-window performance metrics.
- The dataset does not include title, thumbnail, or topic features.
- The analysis is cross-sectional, so it supports association rather than strict causation.

## Recommended Future Architecture

A stronger future version could add more feature layers before modeling.

```mermaid
flowchart TD
    A["Current Video Metrics"] --> D["Feature Store"]
    B["Early 24h / 48h Metrics"] --> D
    C["Channel-Level History"] --> D
    E["Title + Topic Features"] --> D
    F["Upload Timing"] --> D

    D --> G["OLS for Interpretation"]
    D --> H["XGBoost / LightGBM for Prediction"]
    D --> I["Category-Specific Models"]

    G --> J["Explainable Insights"]
    H --> K["Better Subscriber Prediction"]
    I --> L["Content Strategy by Category"]
```

## Summary

The project architecture is intentionally simple and reproducible:

```text
CSV data -> R Markdown analysis -> statistical models -> PDF/HTML report
```

The current structure is strong for an academic analytics project because it combines explanation, validation, and presentation. The next major improvement would be adding richer behavioral and channel-level features to improve subscriber-growth prediction.
