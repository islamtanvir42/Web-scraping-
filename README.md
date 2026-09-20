# Anime Rating Predictive Analysis (Web Scraping)

Final term project for *Introduction to Data Science* (American International University – Bangladesh).

## Overview

This project scrapes MyAnimeList's ["Top Anime by Popularity"](https://myanimelist.net/topanime.php?type=bypopularity) page for the top 50 anime and analyzes the relationship between an anime's popularity rank, release year, and user rating. It then builds a linear regression model to test whether rank and release year can predict rating.

## Method

- **Scraping:** R with the `rvest` package. Titles, release years, and ratings are extracted directly from the page's HTML (`h3.anime_ranking_h3`, `div.information`, `div.js-top-ranking-score-col`).
- **EDA:** Distribution of ratings and release years, rating vs. year correlation, outlier detection via boxplot.
- **Preprocessing:** Derived `Anime_Age_in_Years` feature, min-max normalization, 70/30 train/test split.
- **Modelling:** Linear regression (`Rating ~ Rank + Year + Anime_Age_in_Years`), evaluated with MAE, RMSE, and R².

## Files

- [`anime_rating_analysis.R`](anime_rating_analysis.R) — full R script (scraping, EDA, preprocessing, modelling)
- [`Datascience proj.pdf`](Datascience%20proj.pdf) — full written report with plots and results

## Key Findings

- Ratings for popular anime cluster tightly between 8.0–8.5 (ceiling effect).
- Most top-50 anime were released after 2010.
- Release year has near-zero correlation with rating (r ≈ -0.07); rank has a weak negative correlation (-0.18).
- The linear regression model performed **worse than predicting the mean** (test R² = -0.16), indicating rank and year alone are not sufficient predictors of rating.

## Future Work

Expand the dataset, add features like genre/studio/episode count, try non-linear models (Random Forest, GBM), and incorporate review sentiment analysis.

## Authors

- Rahman, Muizz
- Islam, Tanvir
- Prioty, Munira Haque
- Morgia, Matt Daniel
