# Tutorial 6 Q1 — Diversification arithmetic

T06 allocates 60% to A earning 8% and 40% to B earning 6%. Use decimal returns:

$$
E[R_p]=0.6(0.08)+0.4(0.06)=7.2\%.
$$

$$
\sigma_p^2=w_A^2\sigma_A^2+w_B^2\sigma_B^2+
2w_Aw_B\mathrm{Cov}(R_A,R_B).
$$

The covariance can be calculated from paired deviations. T06 writes the population convention with $n$ in the denominator. If the question asks for sample covariance from observations, use $n-1$. Given correlation, use $\mathrm{Cov}=\rho\sigma_A\sigma_B$. [T06 pp. 1–2](CATALOG.md#t06)

For a supplementary check, keep the same weights and set volatilities to 15% and 10% with correlation 0.25:

$$
\sigma_p^2=(0.6)^2(0.15)^2+(0.4)^2(0.10)^2+
2(0.6)(0.4)(0.25)(0.15)(0.10)=0.0115.
$$

Thus $\sigma_p=\sqrt{0.0115}=10.72\%$, below the perfectly positively correlated comparison of 13%. Expected return remains 7.2% with the same expected returns and weights. Correlations can rise in stress, so the variance benefit is conditional on them. [T06 pp. 1–2](CATALOG.md#t06) · [S06 pp. 9–12](CATALOG.md#s06)
