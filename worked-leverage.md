# Tutorial 8 — WACC, covenants and the Ace MBO

## Q6 Relevering and WACC

Use $\beta_L=\beta_U[1+(1-\tau)(D/E)]$. With $\beta_U=1.285$ and $\tau=30\%$:

$$
\beta_L(0)=1.285,\qquad
\beta_L(35\%)=1.285[1+0.7(0.35)]=1.599825\simeq1.60.
$$

With $R_e=R_f+\beta_L\mathrm{MRP}$, this increase raises $R_e$ for a fixed positive market risk premium. If converting given $D/E=0.35$ to WACC weights, $D/(D+E)=0.35/1.35\simeq25.93\%$. Do not use 35% directly as the debt weight. The NextDC seminar reverse check gives $1.25/[1+0.7(0.55)]\simeq0.903$. [T08 pp. 4–5](CATALOG.md#t08) · [S89 p. 32](CATALOG.md#s89)

## Q3 Covenant arithmetic

If cash interest is \$5m and scheduled amortisation \$3m, debt service is \$8m. A borrower with \$9.2m cash flow available for debt service has $\mathrm{DSCR}=9.2/8=1.15\times$, below an illustrative $>1.20\times$ minimum. Distinguish a financial covenant breach (technical default if triggered by terms) from a missed cash payment. Show headroom and cure only when the contract permits it. This example extends the seminar's ratio convention. [T08 pp. 2–5](CATALOG.md#t08) · [S89 pp. 33–34](CATALOG.md#s89)

## Q5 Ace MBO case

The slide uses \$40m senior debt, \$10m subordinated debt, \$8m shareholder PIK loans and \$5m common equity, totalling \$63m. Uses are \$60m equity acquisition, \$1.2m financing fees and \$1.8m transaction costs. The \$5m revolver is a facility, with an assumed average \$2.5m draw, distinct from the \$63m sources total. [S89 pp. 36–37](CATALOG.md#s89)

The separate Ace spreadsheet cited in the tutorial is absent from the supplied attachments. Checked sensitivity using the slide inputs only: if \$40m senior, \$10m subordinated and \$2.5m average drawn revolver all reset with BBSW, another 100 basis points raises annual cash interest by \$0.525m. Contract-specific hedges or floors change this result. PIK accrues to the loan principal and affects the exit equity bridge. Lower EBITDA growth can reduce both exit EV and deleveraging. To calculate the exact equity IRR under a revised scenario, specify annual cash flows, exit EBITDA, exit multiple, terminal debt and equity timing. [T08 p. 4](CATALOG.md#t08) · [S89 pp. 32, 36–37](CATALOG.md#s89)
