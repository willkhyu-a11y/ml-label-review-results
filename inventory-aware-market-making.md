# Inventory-Aware Market Making with Queue Priority

I compared fixed quotes, an inventory gate, and inventory skew in a synthetic replay with queue priority and partial fills. Evaluation used 240 held-out sessions per order-flow regime.

| Order flow | Peak inventory, fixed | Peak inventory, skew | Mean P&L change (ticks) |
| --- | ---: | ---: | ---: |
| Mixed | 18.22 | 6.03 | +19.45 |
| Persistent | 21.91 | 6.49 | −4.14 |

Inventory skew reduced mean peak inventory by 67% and 70%, respectively. The persistent-flow P&L interval crossed zero. These results are from simulated order flow.
