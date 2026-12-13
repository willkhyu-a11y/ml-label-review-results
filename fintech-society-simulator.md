# FinTech Society Trading Simulator

My contribution was the execution-engine design for a team simulator using virtual funds across venues. The design covers market and limit orders, partial fills, cancellations, fees, and available and reserved balances.

## Worked design example

| Step | Available USDT | Reserved USDT | Base units held |
| --- | ---: | ---: | ---: |
| Start | 300.000 | 0.000 | 0 |
| Place a two-unit limit buy | 99.800 | 200.200 | 0 |
| Fill one unit at 99 USDT plus a 0.099 USDT fee | 100.801 | 100.100 | 1 |
| Cancel the remainder | 200.901 | 0.000 | 1 |

The example checks the balance accounting in the design specification. Running simulator results are unverified.
