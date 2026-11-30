# Hotel Cancellation Modeling and Segmentation in R

## Overview

This academic case study covers three analyses in R for hotel booking data. The analyses address cancellation classification, generalized linear modeling, and segmentation.

## Conceptual analysis workflow

```mermaid
flowchart LR
    Data["Hotel booking data"] --> Logit["Logistic regression"]
    Logit --> AUC["Reported ROC AUC of 0.87"]
    Data --> Gamma["Gamma GLM"]
    Gamma --> AIC["Stepwise AIC model selection"]
    Data --> MCA["Multiple correspondence analysis"]
    MCA --> HCPC["Hierarchical clustering on principal components"]
```

## Methods and reported result

- Logistic regression modeled cancellation as a binary outcome and achieved a reported ROC AUC of 0.87.
- A separate Gamma generalized linear model used stepwise selection based on Akaike information criterion (AIC).
- Multiple correspondence analysis (MCA) produced coordinates from categorical variables for hierarchical clustering on principal components (HCPC).

The Gamma response variable, evaluation split, and cluster profiles are undocumented here.
