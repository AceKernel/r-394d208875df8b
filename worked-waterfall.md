# Tutorial 7 Q3 — Whole-fund waterfall

The supplied case has \$1m called initially and one \$2.25m realisation after five years. It uses an 8% compounded LP preference, 100% GP catch-up, and 20% carry. The provided solution allocates the exit proceeds on the stated \$1m called-capital base. [T07 pp. 2–3](CATALOG.md#t07)

| Step | Calculation | LP | GP |
|---|---|---:|---:|
| Return called capital | Pay from gross proceeds first | \$1,000,000.00 | — |
| Pay preference | $H=1000000[(1.08)^5-1]$ | \$469,328.08 | — |
| 100% catch-up | $C=0.20(H+C)$ | — | \$117,332.02 |
| Split residual | $2250000-1000000-H-C=663339.90$ | \$530,671.92 | \$132,667.98 |
| Total distribution | Aggregate by investor | \$2,000,000.00 | \$250,000.00 |

The realised net-of-carry multiple on called capital is $2000000/1000000=2.00\times$ and the gross multiple is $2.25\times$. Any unpaid preference/catch-up limits the amount in subsequent tiers. The 2% management-fee clause implies \$20,000 per year on the stated commitment. The suggested allocation does not show a separate incremental fee cash flow beyond the stated call. If a variant adds separately funded fees, track the timing and paid-in base before recomputing the net LP metric. [T07 pp. 2–3](CATALOG.md#t07) · [S07 pp. 50–52](CATALOG.md#s07)
