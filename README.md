# facebook-performance-dashboard-excel
Excel dashboard analyzing interaction rates across 500 Facebook posts.
# Facebook Post Performance Dashboard | Excel

This project analyzes 500 Facebook posts from a cosmetics brand to compare interaction rates across post formats and examine how organic and promoted photos performed in the sample.

## Key findings

| Metric | Result |
| --- | ---: |
| Posts analyzed | 500 |
| Average interaction rate by reach | 2.41% |
| Posts meeting the 3% threshold | 176 of 500 (35.20%) |
| Highest average rate by format | Photo (2.61%, 426 posts) |
| Average rate for organic photos | 2.70% (306 posts) |
| Average rate for promoted photos | 2.37% (119 posts) |

Photos met the 3% threshold most often, with 171 of 426 posts (40.14%). Among photos, the organic group averaged 0.33 percentage points higher than the promoted group. One photo with a missing promotion code is classified as Unknown and excluded from this comparison. The promotion comparison is descriptive and does not establish a causal effect.

## Method

- Calculated each post's interaction rate by dividing total interactions (likes, comments and shares) by post reach.
- Averaged the individual post rates so that each post contributed equally to the mean.
- Used a configurable 3% threshold for the share of posts meeting target. The threshold is an analytical choice for this project.
- Mapped the source promotion codes to Organic, Promoted and Unknown with a lookup table and error handling.
- Cross-checked the formula summaries against a PivotTable. The dashboard chart can be filtered by promotion status, while the top KPIs summarize the full dataset.

## Dataset

Moro, S., Rita, P., & Vala, B. (2016). [Facebook Metrics](https://doi.org/10.24432/C5QK55). UCI Machine Learning Repository. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The source covers a sample of posts from one brand in 2014. This workbook adds derived metrics, a promotion lookup, summaries and visualizations to the source data.
