# QTC inverse floater — seminar and Tutorial 10 Q6

Write $L$ for six-month BBSW, $F$ for face value, $y$ for the standard QTC fixed yield and $s$ for the swap fixed rate at the same tenor. Rates below are annual rates. Apply the accrual fraction to compute the cash payment.

The investor buys standard debt at $y$ and receives fixed/pays $L$ on swap notional $mF$. Dividing the annual cash flows by $F$ gives the bespoke coupon $X-mL$ with $X=y+ms$. [S10 pp. 17–20](CATALOG.md#s10) · [T10 pp. 4–5](CATALOG.md#t10)

## Seminar variant, 10 years and \$100m

With $m=2$, $y=5.80\%$ and $s=5.30\%$,

$$
X=5.80\%+2(5.30\%)=16.40\%.
$$

At $L=5.00\%$ the coupon is 6.40% p.a., or \$3.20m for a full half-year on \$100m. An issuer receives fixed and pays BBSW on \$200m for a fixed cost of 5.80%, or \$300m for BBSW + 0.50%. [S10 pp. 17–23](CATALOG.md#s10)

## Tutorial variant, 20 years and \$150m

With $m=3$, $y=6.30\%$ and $s=5.40\%$, $X=22.50\%$. The underlying investor swap is \$450m.

| $L$ | Annual coupon |
|---:|---:|
| 4.00% | 10.50% |
| 5.00% | 7.50% |
| 6.00% | 4.50% |
| 7.00% | 1.50% |
| 7.50% | 0.00% |
| 8.00% | −1.50% |

For the issuer, net cost per dollar of face value with a receive-fixed/pay-floating swap of $kF$ is

$$
(X-mL)-ks+kL = X-ks+(k-m)L.
$$

- **Fixed** choose $k=3$. Receive fixed/pay BBSW on \$450m, with net cost $22.50\%-3(5.40\%)=6.30\%$.
- **Floating** choose $k=4$. Receive fixed/pay BBSW on \$600m, with net cost $L+22.50\%-4(5.40\%)=L+0.90\%$.

The formula falls below zero above 7.50% BBSW. A contractual floor would alter the simple linear replication. High multiplier increases the investor's rate sensitivity. The seminar draws a parallel with Orange County's leveraged rate exposure and the simultaneous hit to price and coupon when rates rose. [T10 pp. 4–6](CATALOG.md#t10) · [S10 pp. 22–23](CATALOG.md#s10)
