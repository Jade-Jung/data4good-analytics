# Data4Good | Police Call Priority Analytics

**2026 Data4Good Analytics Competition · The Fourcasters · UT San Antonio**  
Team project | Decision support · Model evaluation · Data storytelling  
[Analytics portfolio](https://jordan-jung-analytics.flashymotor33.chatgpt.site/)

## Overview

Can historical police call data help dispatch supervisors identify recorded priority assignments that warrant review? Our team developed and evaluated a seven-class classification model using competition data from Tempe, Arizona. The goal was to balance performance across common and rare classes and assess whether the predictions could support human review—not automate dispatch decisions.

## My role — Business interpretation and performance evaluation

My assigned workstream in the team presentation focused on translating model performance into a decision-support recommendation:

- Interpret class-level recall, precision and the limitations of balanced accuracy in an operational context
- Communicate the trade-offs between leaderboard performance and model reliability to a nontechnical audience
- Explain a proposed human-in-the-loop evaluation, with monitoring metrics, review procedures and criteria for pausing the pilot
- Coordinate poster content and narration as part of the team's presentation workstream

These were my assigned presentation responsibilities. Model development and reported results are collective team work.

## Data and methodology

| Item | Scope |
|---|---|
| Labeled data | 386,456 call records, 2022–2024 |
| Competition test set | 134,462 records, 2025 |
| Target | Seven historically recorded priority classes |
| Primary metric | Balanced accuracy (average recall across classes) |
| Validation | Fit on earlier records; hold out 2024 |
| Model | XGBoost and CatBoost ensemble; targeted rare-class refinement |

**Why balanced accuracy?** One class accounted for 66.7% of the labeled records. A model predicting only that class would achieve 66.7% ordinary accuracy but just 14.3% balanced accuracy. Balanced accuracy gives each class equal weight and makes minority-class failures visible.

The team used a temporally separated holdout, compared ensemble variants and examined the effect of additional history-based features. Candidate models were evaluated on class-level performance as well as the aggregate competition metric.

## Model performance

These are team-reported results from the final December 23 approach.

| Model / evaluation | Balanced accuracy |
|---|---:|
| Dec. 16 reference blend — 2024 holdout | 90.83% |
| Revised base ensemble — 2024 holdout | 91.04% |
| Selected history-based model — 2024 holdout | **91.20%** |
| Selected model — Kaggle public leaderboard | **90.87%** |

The model improved rare-class recall but achieved only 2.56% precision for that class on the holdout. The team deliberately selected a lower-scoring leaderboard model rather than relying on features whose availability at the decision point was uncertain.

## Business insight and recommendation

The strongest leaderboard score is not necessarily the most useful operational model. A balanced-accuracy gain can hide additional false positives, and historical labels do not establish true urgency. We recommend supervisor review and a controlled shadow-mode evaluation rather than automated priority changes.

Proposed measures for evaluation include class-level errors, false alerts, missing information and variation across groups. Before any pilot, staff would need to confirm that features are available at intake, establish acceptable performance limits and independently assess outcomes. No operational deployment or improvement in response time or safety has been demonstrated.

## Limitations and attribution

The holdout was reused during model selection; small reported improvements are not conclusive. The selected model's real-time feature availability and batch-dependent calibration also need further validation. The results are competition-reported, not independently reproduced here.

This is a collaborative project by The Fourcasters. The summary is based on the team's December 23 methodology memo, December 26 revised poster and presentation materials. It does not include the private repository, teammate source code, raw data, predictions or original report files.
