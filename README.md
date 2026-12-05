Bird Strikes and Aircraft Damage: Height vs. Speed
================
Leul Enquanhone

## 1 Project title and overview

**Team members:** Leul Enquanhone

This project looks at bird and wildlife strikes on commercial planes and
how often they damage the aircraft. It uses the **FAA Wildlife Strike
Database** for the four largest US airlines (American, Delta, Southwest,
and United) from 1990 to 2018, as shared through TidyTuesday:
<https://github.com/rfordatascience/tidytuesday/tree/master/data/2019/2019-07-23>

The original data comes from the FAA: <https://wildlife.faa.gov>

## 2 File organization

- `README.Rmd` and `README.md`: README source and knitted output
- `data/`: dataset and data dictionary
  - `wildlife_impacts.csv`: raw data (56,978 strikes, 19 variables)
  - `wildlife_clean.rds`: cleaned data used in the analysis
  - `README.md`: data dictionary
- `R/clean-data.R`: script that cleans the raw data and creates
  `data/wildlife_clean.rds`
- `proposal/`: project proposal (`proposal.Rmd` and `proposal.pdf`)
- `analysis/`: exploratory plots (`eda.Rmd`, `eda.pdf`) and logistic
  regression models (`model.Rmd`, `model.pdf`)
- `presentation.Rmd` and `presentation.pdf`: presentation source and
  slides
- `presentation.pptx`: PowerPoint version of the slides used for the
  recorded presentation

## 3 Research question

How does the chance of aircraft damage differ across speeds and heights
at impact in the FAA Wildlife Strike data?

**Main finding:** About 7.6% of reported strikes damaged the aircraft.
Strikes at higher speeds were more likely to involve damage. Height was
also linked to damage on its own, but once speed was in the model,
height wasn’t associated with much additional damage. Because height and
speed are strongly correlated (0.79) and the data is observational,
these are associations, not causes.
