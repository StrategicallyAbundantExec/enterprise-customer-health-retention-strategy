# Scoring methodology and data dictionary

Snapshot date: December 10, 2026. All inputs are synthetic.

| Dimension | Weight | Scale |
|---|---:|---|
| Adoption | 30% | 0–100 percentage points |
| CSAT | 25% | 1–5 |
| Engagement | 20% | 1–5 |
| Support health | 15% | 1–5; higher is better |
| Sponsor alignment | 10% | 1–5 |

Health = adoption × 0.30 + 100 × (CSAT × 0.25 + engagement × 0.20 + support × 0.15 + sponsor × 0.10) / 5.

Healthy: 80 or higher; Watch: 60 to below 80; At Risk: below 60. Urgent priority applies to at-risk accounts or watch accounts renewing within 90 days. Other watch accounts receive improvement plans; healthy accounts receive maintenance plans. The 90-day window and weights are illustrative assumptions.

ARR is annual recurring revenue in USD. Renewal date is a synthetic contract expiration date. Days to renewal is calculated relative to the snapshot date. Risk signal is qualitative context. Success-plan targets are proposed days from initiation, not actual completion dates.

Update account inputs and scoring rules to recalculate health and dashboard totals. Qualitative risk notes and success plans require manual review. This model is not calibrated against historical churn; do not interpret exposure as predicted losses. Validate missing data, customer context and thresholds before production use.
