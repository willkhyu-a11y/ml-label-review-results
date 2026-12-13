# Which labels should you review first?

I compared four ways to choose labels for review on CIFAR-10N and CIFAR-100N. The main comparison was between spreading reviews across classes and ranking examples by how suspicious their labels appeared across the whole dataset.

## Results at 500 reviews

The table shows the accuracy difference between class coverage and the global suspicion ranking, measured in percentage points.

| Dataset | Overall accuracy | Accuracy on the hardest classes |
| --- | ---: | ---: |
| CIFAR-10N | +0.06 | +0.38 |
| CIFAR-100N | +0.14 | +0.30 |

![Labels corrected and accuracy gains for four strategies at budgets of 250, 500, and 1,000 reviews](ICML-coverage-results.png)

In this benchmark, spreading reviews across classes helped the hardest classes more than it helped overall accuracy. The chart also shows why it helps to track both the number of labels corrected and how those corrections affect the model.


## Kaggle — Grocery sales forecasting

I built a model to forecast 16 days of sales across 54 grocery stores using historical sales and promotions. My Kaggle score improved from **0.41765 to 0.41055** (lower is better). The score measures forecast accuracy on the competition data. The effect on food waste and stockouts would need a separate store pilot.

## Optiver × Explaining Markets — Earnings reaction prediction

I built a predictor to test whether information from earnings reports and calls could help explain how stocks react to earnings announcements. I trained on earlier announcements and replayed later events against a benchmark based on earnings surprises alone.

In a historical smoke test, the predictor returned distinct outputs on three events: **0.512 for ACN, 0.468 for AYI, and 0.478 for MKC**. These outputs verified that the model wasn't returning the same fallback value for every event. They are model predictions, so they do not measure live accuracy or competition rank.


## Inventory-Aware Market Making with Queue Priority

I compared fixed quotes, pausing the side that would increase inventory, and shifting quotes to encourage trades that reduce inventory. The synthetic replay models volume ahead of each quote, partial fills, and loss of queue priority when a quote is repriced. I evaluated the policies on 240 held-out sessions per order-flow regime.

| Order flow | Mean peak inventory, fixed → skew | Mean P&L change vs. fixed (ticks) |
| --- | ---: | ---: |
| Mixed | 18.22 → 6.03 (−67%) | +19.45 |
| Persistent | 21.91 → 6.49 (−70%) | −4.14 |

Skew reduced peak inventory in both regimes. In persistent flow, the approximate 95% confidence interval for the P&L difference was −22.14 to +13.87 ticks. These results come from synthetic order flow.

## FinTech Society Trading Simulator

I designed the simulated execution engine for a team project where strategies trade with virtual funds across multiple venues. My design covers order submission and cancellation, partial fills across price levels, trading fees, and how each fill updates available and reserved balances.

In a worked example, a two-unit limit buy reserves 200.20 USDT. One unit fills at 99 USDT plus a fee. Cancelling the remaining unit releases its reserve and leaves a balance of 200.901 USDT plus the one unit bought. This example checks the accounting in the design specification.
