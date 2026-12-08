# Formula rehearsal for the closed-book final

The exam notice says there is no formula sheet. This reference groups formulas to practise from memory. [N26 p. 1](CATALOG.md#n26)

| Calculation | Formula | Worked route |
|---|---|---|
| ADI risk weighting and capital | $\mathrm{RWA}=\sum_i A_iw_i$, $K_{\rm req}=c\,\mathrm{RWA}$. Add only the applicable capital buffers. | [T03A Q1](worked-adi.md) · [S02 pp. 33–35](CATALOG.md#s02) |
| Bank leverage and profitability | $K/E_{\rm exposure}$ for a specified leverage measure, $\mathrm{NII}=I_{\rm asset}-I_{\rm liability}$, $\mathrm{ROE}=(\mathrm{NII}-\mathrm{losses}-\mathrm{expenses})/K$ for the stylised before-tax example. Use average interest-earning assets for NIM when inputs specify it. | [T03A Q1](worked-adi.md) · [S03 pp. 15–17](CATALOG.md#s03) |
| Liquidity stress and mortgage LVR | $\mathrm{LCR}=\mathrm{HQLA}/\mathrm{Net\ cash\ outflows}_{30d}$, $\mathrm{LVR}=\mathrm{Loan\ balance}/\mathrm{Collateral\ value}$. | [Stability](topic-02.md) · [S02 p. 35](CATALOG.md#s02) · [S03 pp. 18–20](CATALOG.md#s03) |
| Deposit/wholesale comparison | $\mathrm{spread\ (bp)}=10^4(r_{\rm product}-r_{\rm benchmark})$ using decimal rates. Discount security proceeds depend on face value, yield convention and term. | [T04 Q3](worked-funding.md) · [S04 p. 24](CATALOG.md#s04) |
| Retirement income | $\mathrm{Withdrawal}=mB$. Apply the case pension taper above its asset threshold, floor at zero and add the two income streams. | [Topic 5 example](worked-super.md) · [S05 pp. 6–11](CATALOG.md#s05) |
| Diversification | $E[R_p]=\sum_i w_i E[R_i]$, $\sigma_p^2=w_A^2\sigma_A^2+w_B^2\sigma_B^2+2w_Aw_B\rho_{AB}\sigma_A\sigma_B$. Take the square root for volatility. | [T06 Q1](worked-portfolio.md) · [T06 pp. 1–2](CATALOG.md#t06) |
| Fund waterfall | $H=C_0((1+h)^n-1)$ and $X=[c/(1-c)]H$ for full GP catch-up with enough proceeds. TVPI = (distributions + residual value) / paid-in capital. | [T07 Q3](worked-waterfall.md) · [S07 pp. 50–52](CATALOG.md#s07) |
| LBO equity return | $\mathrm{EV_{exit}}=m_{\rm exit}\mathrm{EBITDA_{exit}}$, $\mathrm{Equity_{exit}}=\mathrm{EV_{exit}}-\mathrm{Net\ debt_{exit}}$, $\mathrm{MOIC}=P_{\rm exit}/I_0$. For one exit and no intervening flows, $\mathrm{IRR}=\mathrm{MOIC}^{1/n}-1$. | [Swoop](worked-lbo.md) · [S07 pp. 40–45](CATALOG.md#s07) |
| WACC and beta | $\mathrm{WACC}=R_eE/(D+E)+R_d(1-\tau)D/(D+E)$, $\beta_L=\beta_U[1+(1-\tau)D/E]$, $R_e=R_f+\beta_L\mathrm{MRP}$. | [T08 Q6](worked-leverage.md) · [S89 p. 32](CATALOG.md#s89) |
| Covenant tests | $\mathrm{ICR}=\mathrm{EBITDA}/I$, leverage $=D_s/\mathrm{EBITDA}$, $\mathrm{DSCR}=(\mathrm{EBITDA}-\Delta WC-\mathrm{Capex}-\mathrm{Cash\ tax})/(I+\mathrm{Scheduled\ amortisation})$ under the case definitions. | [Debt covenants](topic-08.md) · [T08 pp. 2–5](CATALOG.md#t08) |
| Debt market comparison | Local-currency credit spread $=y_{\rm bond}-y_{\rm gov}$ for similar maturity. Offshore all-in proceeds and cash flows must be compared in the same currency after hedge costs. | [Spreads](worked-bonds.md) · [T08 pp. 2–4](CATALOG.md#t08) |
| QTC inverse floater | If coupon $X-mL$, match fixed yield $y$ and swap fixed leg $s$ at the given tenor. Then $X=y+ms$. Issuer receives fixed and pays floating on $mF$ for fixed, $(m+1)F$ for floating. | [QTC seminar and T10 Q6](worked-qtc.md) · [S10 pp. 17–23](CATALOG.md#s10) |

## Quantities to label

Write dollars versus dollars in millions, annual coupon rate versus periodic payment, numerator and denominator for ratios, years for compounding, and the risk owner when interpreting a sign. Check that tranche allocations sum to proceeds, funding sources sum to uses, and the inverse floater replicated cost ties back to the standard bond or swap margin.
