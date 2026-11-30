# Hotel Cancellation and Booking Lead-Time Modeling in R

This academic case study uses two generalized linear models to estimate cancellation risk and explain booking lead time. Analysis uses R with tidyverse, caret, pROC and performance.

## Preparation and workflow

Remove `Booking_ID` and duplicate records, convert categorical predictors to factors, and impute zero average daily rate (ADR) with the mean for the same meal plan, room type and market segment. The presentation describes a stratified 70/30 train/test split using caret's `createDataPartition`.

```mermaid
flowchart LR
    Bookings["Hotel bookings"] --> Prep["Clean, factor-code and impute zero ADR"]
    Prep --> Split["Stratified 70/30 split"]
    Split --> Logit["Binomial logistic GLM"]
    Logit --> AIC["Backward AIC and likelihood-ratio test"]
    AIC --> ROC["Test ROC AUC 0.871"]
    Split --> Kept["Non-canceled bookings"]
    Kept --> Gamma["Gamma GLM with log link on lead time plus one"]
    Gamma --> Test["Test MAE about 38 days"]
```

## Binomial GLM: cancellation

The target is booking status, coded 0 for retained bookings and 1 for canceled bookings. Backward stepwise AIC starts with the full model and a chi-square likelihood-ratio comparison is reported. The slides identify ADR, segment, lead time and cancellation history among retained predictors. They report odds ratios of 0.19 for special requests, 0.09 for offline versus online bookings, 1.01 per ADR unit and 1.44 per additional adult. An extreme coefficient for prior cancellations warrants caution. The deck does not print the full fitted formula or the odds-ratio contrast for special requests.

| Test metric | Reported value |
| --- | ---: |
| ROC AUC | 0.871 |
| Sensitivity | 85.4% |
| Pseudo-R², definition unspecified | 0.33 |

## Gamma GLM: booking lead time

This model uses non-canceled bookings only, with about 1,400 training observations. The response is lead time plus one day, so same-day bookings have a positive response. The link is logarithmic. The deck reports effects of 7.91 for offline and 5.52 for online bookings relative to aviation, 2.75 for room type 5, 0.39 for repeat guests and 0.42 for complimentary bookings. Dispersion is reported as 1.029 and test MAE as about 38 days.

The technical overview includes stepwise AIC in the pipeline. It explicitly specifies backward AIC for the binomial model. The Gamma slides do not show a Gamma-specific selection trace or full final formula. The supplied deck covers these two GLMs and contains no MCA or HCPC cluster profiles.

**Source:** French project presentation, slides 3–6 for preparation, 7–11 for cancellation, and 12–16 for the Gamma model.
