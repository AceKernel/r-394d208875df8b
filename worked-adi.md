# Supplemental Tutorial 3 Q1 — ADI capital, leverage and ROE

Use the exercise's weights and dollar amounts. The seminar presents a different risk-weight illustration, so keep each case's inputs together. Dollar values below are millions. [T03A pp. 1–3](CATALOG.md#t03a) · [S02 p. 34](CATALOG.md#s02)

| Exposure | Amount | Weight in T03A | RWA |
|---|---:|---:|---:|
| Exchange Settlement Account | 100 | 0% | 0 |
| Commonwealth bonds | 250 | 0% | 0 |
| CBA NCDs | 250 | 0% | 0 |
| Mortgage at up to 50 LVR | 500 | 20% | 100 |
| Mortgage at 75 LVR | 400 | 35% | 140 |
| Mortgage at 85 LVR | 300 | 40% | 120 |
| Mortgage at 115 LVR | 600 | 70% | 420 |
| Corporate rated A | 100 | 50% | 50 |
| Corporate rated BBB | 150 | 75% | 112.5 |
| Corporate rated B | 500 | 150% | 750 |
| Small and medium enterprise exposure | 500 | 75% | 375 |
| Total | 3,650 | | 2,067.5 |

$$
K=0.105(2067.5)=217.0875,\qquad
\frac{K}{3650}=5.95\%.
$$

The exercise uses a simplified 8% requirement plus a 2.5 percentage-point conservation buffer. The inverse leverage multiple is about 16.8×. The leverage result uses assets as the exposure proxy. Treat the weights above as worked-example inputs, especially the NCD and mortgage treatment. [T03A pp. 1–2](CATALOG.md#t03a) · [S04 pp. 7–9](CATALOG.md#s04)

## ROE with assumed yields and costs

The asset yields are 0, 2.30, 2.85, 4.35, 4.45, 4.74, 5.00, 4.30, 5.30, 7.64 and 10.00 percent in table order. Multiplying balances by rates gives asset interest of \$197.095m, about 5.40% of assets. Deposits are the assumed only liabilities and cost 2.30%. Losses are 25 basis points of assets and other expenses are \$75m.

$$
\mathrm{ROE}=
\frac{197.095-0.0025(3650)-0.023(3650-217.0875)-75}{217.0875}
=15.67\%.
$$

The case ROE is before an unspecified tax charge. The solution rounds net revenue after losses to \$187.97m and deposit expense to \$78.96m. [T03A p. 3](CATALOG.md#t03a)

T03A Q2's alternative B-loan example gives capital per unit of exposure of $0.105\times1.50=15.75\%$. It compares that percentage to a stylised 15% first-loss layer. A specific SPV equity ROE requires its own tranche costs, loss assumptions and fee waterfall. [T03A p. 4](CATALOG.md#t03a)
