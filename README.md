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
