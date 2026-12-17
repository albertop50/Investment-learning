# Investing and Financial Data Engineering
## Your self-contained, 24-week study workbook

**Plan-validation meeting:** Friday, December 4, 2026  
**Week 1 begins:** Friday, December 11, 2026  
**Week 24 ends:** Thursday, May 27, 2027

Below is an **original, self-contained introductory workbook**. It contains the explanations, definitions, formulas, examples, exercises, and answer checks you need for this first stage. **You do not need to open the citations to complete the lessons.** They document the sources behind the material.

This is not an entire finance degree or an exhaustive tax manual. It is the complete foundational teaching package for the scope we agreed on: becoming informed investors while building trustworthy portfolio-data systems.

## What makes this trustworthy—and what does not

The material draws on:

- **MIT’s finance teaching:** time value of money, valuation, portfolio theory, and risk.
- **SEC guidance:** financial statements and public-company data.
- **FINRA guidance:** bonds, diversification, accounts, and investor risks.
- **CFA Institute:** investment-performance measurement and interpretation.
- **William Sharpe’s research:** the arithmetic of active versus passive management.
- **IRS guidance:** selected U.S. tax concepts and cross-border warnings.
- **Official software documentation:** data engineering and reporting behavior.

However, **no document should be treated as infallible merely because it cites respected institutions**. We will distinguish:

1. **Definitions and accounting identities:** relatively stable.
2. **Models:** useful simplifications with assumptions.
3. **Empirical claims:** dependent on data and circumstances.
4. **Tax and brokerage rules:** jurisdiction-specific and subject to change.

The examples below are fictional and educational. They are not return forecasts or recommendations to buy particular assets.

---

# How to use this workbook

Do **not** read the whole document in one sitting.

Each week:

1. Read that week’s lesson in two or three short sessions.
2. Complete the exercise independently.
3. Explain it to each other without reading the text.
4. Compare your answer with the answer check.
5. Record one uncertainty.

### Your weekly meeting

- **5 minutes:** check-in and choose one objective.
- **10 minutes:** explain last week’s concept from memory.
- **20 minutes:** work through the current example.
- **10 minutes:** challenge assumptions.
- **5 minutes:** choose the next small action.

### Your weekly note

Write six short items:

- What does this mean?
- Why does it matter?
- What is one example?
- What can go wrong?
- What do I still not understand?
- What did I change my mind about?

### ADHD-friendly rule

**A completed small exercise is more valuable than an unfinished ambitious project.**

December 25 and January 1 are deliberately light weeks. A short recording can replace a live meeting.

---

# December 4: validate the project, not your investing ability

Before the 24 weeks begin, agree on these rules:

- Separate accounts.
- Separate money.
- Separate tax responsibilities.
- Shared learning and code.
- No pressure to make matching investments.
- No shared brokerage credentials.
- No leverage, options, short selling, or automatic trade execution in this project.
- No trades during study meetings.
- No judging learning by short-term profit.
- No publishing personal financial data.

Each person should privately identify:

- Essential monthly expenses.
- Debts.
- Emergency savings.
- Existing investments.
- Upcoming large expenses.
- Country or countries of tax responsibility.

**Output:** a one-page project charter.

---

# PART I — FINANCIAL FOUNDATIONS

## Week 1 — December 11–17
# Your financial position comes before your portfolio

## 1. The essential definitions

**Asset:** something you own with economic value. Cash, investments, and a home can be assets.

**Liability:** an amount or obligation you owe. Credit-card balances, mortgages, and personal loans are liabilities.

**Net worth:**

\[
\text{Net worth}=\text{Assets}-\text{Liabilities}
\]

Net worth is a snapshot. It does not tell you whether you can pay next month’s bills.

**Cash flow:** money entering and leaving during a period.

**Liquidity:** the ability to obtain spendable money promptly without an unacceptable loss.

A valuable apartment may increase your net worth but provide little immediate liquidity.

**Emergency fund:** money reserved for unexpected necessary expenses or income interruption.

**Time horizon:** when money must be available for a goal.

**Risk capacity:** the financial ability to absorb losses.

**Risk tolerance:** your emotional willingness to experience losses.

These are different. You may feel comfortable taking risks while being financially unable to withstand them.

## 2. The central lesson

Investing money that you will need soon can force you to sell during a decline.

The problem is not merely that stocks fluctuate. The problem is that **your expenses have deadlines while market recoveries do not**.

An emergency fund should emphasize accessibility and preservation, usually in the currency of the expenses it protects. Its appropriate size depends on income stability, dependents, insurance, and other resources—not one universal number.

The CFPB identifies emergency savings as a dedicated reserve for unplanned expenses and emphasizes that the amount depends on the person’s circumstances. [Source: CFPB](https://www.consumerfinance.gov/an-essential-guide-to-building-an-emergency-fund/)

## 3. Worked example

Suppose someone has:

- Cash: MXN 100,000.
- Investments: MXN 80,000.
- Debt: MXN 40,000.

Net worth is:

\[
100{,}000+80{,}000-40{,}000=140{,}000
\]

But suppose essential expenses are MXN 25,000 monthly.

If the person reserves four months of expenses:

\[
4\times25{,}000=100{,}000
\]

The entire cash balance is assigned to that reserve. It is not automatically available for stock purchases.

Four months is an illustration, not a personalized recommendation.

## 4. Exercise

Calculate for a hypothetical person:

- Cash: 60,000.
- Investments: 90,000.
- Debt: 30,000.
- Essential monthly expenses: 20,000.

Find:

1. Net worth.
2. Months of expenses covered by cash.
3. Whether all cash should automatically be considered investable.

**Answer check:** net worth is 120,000; cash covers three months; no—the cash may serve necessary reserves or upcoming obligations.

**Teach-back:** “Why can someone have positive net worth but still be financially vulnerable?”

**Deliverable:** your private financial snapshot.

---

## Week 2 — December 18–24
# Compounding, discounting, and inflation

## 1. Definitions

**Principal:** the starting amount invested or borrowed.

**Interest:** compensation paid for the use of money.

**Simple interest:** interest calculated only on the original principal.

**Compound growth:** growth applied to the accumulated balance, including previous growth.

**Present value—PV:** today’s equivalent of a future cash flow under a stated discount rate.

**Future value—FV:** what an amount becomes under stated growth assumptions.

**Discount rate:** the rate used to translate future cash flows into present value. It should reflect relevant timing and risk assumptions.

**Nominal return:** return measured in currency units before inflation adjustment.

**Real return:** return measured in purchasing-power terms.

## 2. Formulas

For one initial amount and a constant return:

\[
FV=PV(1+r)^n
\]

\[
PV=\frac{FV}{(1+r)^n}
\]

Here:

- \(r\) is the return per period.
- \(n\) is the number of matching periods.

Do not combine a monthly rate with a number of years.

For inflation:

\[
r_{\text{real}}=\frac{1+r_{\text{nominal}}}{1+\pi}-1
\]

where \(\pi\) is inflation over the same period.

## 3. Worked examples

An initial 10,000 grows at a hypothetical 5% annually for two years:

\[
10{,}000(1.05)^2=11{,}025
\]

A payment of 11,025 in two years has a present value of 10,000 at that same 5% discount rate.

If nominal return is 8% and inflation is 4%:

\[
\frac{1.08}{1.04}-1\approx3.85\%
\]

The purchasing-power gain is approximately 3.85%, not 8%.

## 4. Regular contributions

For equal contributions \(C\) made at the end of each period:

\[
FV=C\frac{(1+r)^n-1}{r}
\]

This assumes a constant return. Actual investment returns vary.

Contributing 1,000 at the end of each year for three years at a hypothetical 5% produces:

\[
1{,}000(1.05^2+1.05+1)=3{,}152.50
\]

If \(r=0\), the result is simply \(C\times n\).

## 5. Important limitations

- Stocks do not pay a fixed compound growth rate.
- Fees reduce the amount that compounds.
- Inflation affects future spending requirements.
- Paying expensive debt avoids contractual interest; stock returns are uncertain.
- A higher discount rate reduces the present value of the same future cash flow.

These principles are central to MIT’s treatment of cash-flow valuation. [Source: MIT present-value materials](https://ocw.mit.edu/courses/15-401-finance-theory-i-fall-2008/pages/video-lectures-and-slides/present-value-relations/)

## Exercise

What is the present value of 12,100 received in two years at 10%?

**Answer:** \(12{,}100/1.1^2=10{,}000\).

**Teach-back:** “Why is money promised in the future not automatically worth the same amount today?”

**Deliverable:** a spreadsheet separating assumptions from calculations.

---

## Week 3 — December 25–31
# What you actually own
### Light/asynchronous week

## 1. Stocks

A **stock** represents an ownership interest in a company.

Common shareholders generally receive a residual claim: creditors and other senior claims come before them.

A stock’s return can come from:

- Changes in its price.
- Dividends or other distributions.

Neither is guaranteed.

A good product, famous company, or growing industry does not automatically make a stock a good investment at every price.

## 2. Bonds

A **bond** is a debt claim. Its terms may specify interest payments, repayment, maturity, and other rights.

Bondholders are creditors, not owners merely because they hold the bond.

## 3. Funds

A **fund** pools investor money to hold assets according to an objective.

A fund can own stocks, bonds, or other investments. “Fund” does not mean “low risk.”

An **ETF** is a fund whose shares trade on an exchange.

A conventional open-end **mutual fund** generally transacts at its calculated net asset value under its dealing rules, rather than trading continuously like an ETF.

## 4. Indexes

An **index** is a defined measurement of a collection of securities.

The S&P 500 is an index. A fund tracking it is a separate legal and operational product.

**Market capitalization:**

\[
\text{Share price}\times\text{Shares outstanding}
\]

A market-capitalization-weighted index gives larger companies larger weights.

## 5. NAV and expenses

**Net asset value—NAV per share:**

\[
\frac{\text{Fund assets}-\text{Fund liabilities}}{\text{Fund shares}}
\]

An ETF’s market price can differ from NAV.

**Expense ratio:** ongoing fund operating expenses relative to fund assets. These costs affect fund value; they are not necessarily shown as a separate debit in your brokerage account.

## 6. Dividends are not free money

If a company distributes cash, that cash leaves the company. All else equal, the stock’s value adjusts for the distribution.

A 5% dividend yield is not a guaranteed 5% total return.

## Exercise

A stock begins at 100, ends at 96, and pays a dividend of 3. Ignoring fees and taxes:

\[
\text{Total return}=\frac{96-100+3}{100}=-1\%
\]

**Answer:** the investor lost 1% despite receiving a dividend.

**Teach-back:** “Why is an ETF a structure, not a promise of diversification or safety?”

**Deliverable:** five cards explaining stock, bond, fund, ETF, and index.

---

## Week 4 — January 1–7
# Brokers, execution, costs, and leverage
### Light/asynchronous week

## 1. Definitions

**Broker:** an intermediary providing access to securities transactions.

**Exchange:** an organized trading venue.

**Custody:** safekeeping and administration of assets.

**Clearing and settlement:** processes that determine obligations and complete the transfer of securities and money.

**Bid:** a quoted price at which someone is willing to buy.

**Ask:** a quoted price at which someone is willing to sell.

**Spread:** ask minus bid.

**Market order:** seeks execution at available prices; the final price is not guaranteed.

**Limit order:** specifies a maximum purchase price or minimum sale price. It may not execute.

**Slippage:** difference between an assumed or reference execution price and the actual execution price.

## 2. Worked execution example

A stock shows:

- Bid: 99.90.
- Ask: 100.10.

An immediate small purchase may occur at 100.10. An immediate sale may occur at 99.90.

The 0.20 difference is an economic cost even if the broker charges no commission.

Quotes can change, and larger orders may execute across several prices.

## 3. Cash versus margin

A **cash account** requires purchases to be fully paid under the applicable settlement rules.

A **margin account** may allow borrowing against collateral.

Suppose you invest:

- Your money: 1,000.
- Borrowed money: 1,000.
- Total position: 2,000.

If the position falls 25%, its value becomes 1,500. The debt is still 1,000 before interest.

Your equity is now 500: a **50% loss**.

Leverage magnifies losses and may cause forced selling. Some leveraged positions can lose more than the initial capital.

## 4. Costs to recognize

- Commissions.
- Spreads.
- FX conversion costs.
- Fund expenses.
- Account or advisory fees.
- Taxes.
- Interest on borrowing.

Brokerage mechanics and margin risks are covered in FINRA’s account guidance. [Source: FINRA](https://www.finra.org/investors/investing/investment-accounts/brokerage-accounts)

## Exercise

You set a buy limit at 100. The lowest available ask remains 101. Does the order have to execute?

**Answer:** no.

**Teach-back:** “Why does zero commission not mean zero cost?”

**Deliverable:** an account checklist showing costs, permissions, statements, and security settings.

---

## Week 5 — January 8–14
# Bonds and interest rates

## 1. Definitions

**Face value:** stated principal amount.

**Coupon:** contractual interest payment.

**Maturity:** scheduled principal repayment date.

**Yield to maturity—YTM:** the discount rate equating a bond’s current price with its promised cash flows.

**Current yield:** annual coupon divided by current price. It does not capture all components of return.

**Credit risk:** risk of missed or reduced payments.

**Reinvestment risk:** uncertainty about the rate earned when reinvesting payments.

**Duration:** a measure related to cash-flow timing. Modified duration estimates sensitivity to yield changes.

**Yield curve:** yields across maturities for instruments of comparable credit characteristics.

## 2. Bond pricing

For an annual coupon bond:

\[
P=\sum_{t=1}^{n}\frac{C}{(1+y)^t}+\frac{F}{(1+y)^n}
\]

- \(P\): price.
- \(C\): annual coupon.
- \(F\): face value.
- \(y\): yield.
- \(n\): years to maturity.

## 3. Worked example

A two-year bond pays 50 annually and repays 1,000 at maturity.

At a 5% yield:

\[
P=\frac{50}{1.05}+\frac{1{,}050}{1.05^2}=1{,}000
\]

At a 6% yield:

\[
P=\frac{50}{1.06}+\frac{1{,}050}{1.06^2}\approx981.67
\]

**Higher required yield → lower price**, with the promised payments unchanged.

## 4. Duration approximation

\[
\frac{\Delta P}{P}\approx-D_{\text{modified}}\Delta y
\]

If modified duration is five and yields increase by 0.01—one percentage point—the approximate price change is −5%.

This is an approximation. Convexity, credit changes, and embedded options can matter.

## 5. Important distinctions

- Holding a bond to maturity does not eliminate default or inflation risk.
- A bond fund generally has no single maturity date matching your spending need.
- A government security can have low default risk but substantial price sensitivity.
- YTM is not an unconditional realized-return promise.

[Source: FINRA bond explanations](https://www.finra.org/investors/investing/investment-products/bonds)

## Exercise

A bond with face value 1,000 pays 40 annually and trades at 800. What is current yield?

**Answer:** \(40/800=5\%\). This is not necessarily its YTM.

**Teach-back:** “Why can a high-quality bond fund fall when interest rates rise?”

**Deliverable:** a comparison of short-maturity debt, long-maturity debt, and bond funds.

---

## Week 6 — January 15–21
# Diversification and portfolio mathematics

## 1. Definitions

**Portfolio:** a collection of investments and cash.

**Weight:** an investment’s share of portfolio value.

**Expected return:** a probability-weighted estimate, not a promise.

**Variance:** average squared deviation from a mean under a specified calculation.

**Standard deviation:** square root of variance; often used to describe volatility.

**Covariance:** how two return series vary together.

**Correlation:** standardized covariance, typically between −1 and +1.

**Systematic risk:** broad market risk.

**Company-specific risk:** risk tied to an individual business.

## 2. Portfolio expected return

\[
E[R_p]=\sum_i w_iE[R_i]
\]

A hypothetical portfolio with 60% in an asset expected to return 8% and 40% in one expected to return 3% has:

\[
0.6(8\%)+0.4(3\%)=6\%
\]

The assumptions are uncertain. Calculating the weighted average does not make them accurate.

## 3. Why diversification can reduce volatility

For two assets:

\[
\sigma_p^2=w_A^2\sigma_A^2+w_B^2\sigma_B^2
+2w_Aw_B\sigma_A\sigma_B\rho
\]

Two equally weighted assets each have 20% volatility.

- If correlation is +1, portfolio volatility is 20%.
- If correlation is 0:

\[
\sigma_p=\sqrt{0.5^2(0.2^2)+0.5^2(0.2^2)}
\approx14.14\%
\]

This is the mathematical benefit of imperfectly correlated exposures.

## 4. Limitations

- Historical correlations change.
- Diversified equities can fall together.
- Owning several funds may duplicate the same holdings.
- Diversification does not guarantee a positive return.
- A portfolio can be diversified by ticker but concentrated by economic exposure.

These principles underpin mean–variance portfolio analysis. [Sources: MIT portfolio theory](https://ocw.mit.edu/courses/15-401-finance-theory-i-fall-2008/pages/video-lectures-and-slides/portfolio-theory/), [FINRA diversification](https://www.finra.org/investors/investing/investing-basics/asset-allocation-diversification)

## Exercise

You invest equally in two funds. Each holds 40% in the same sector. What is your combined exposure to that sector?

**Answer:** 40%, not 20%.

**Teach-back:** “How can different tickers conceal the same risk?”

**Deliverable:** a portfolio exposure map.

---

## Week 7 — January 22–28
# Investment policy and rebalancing

## 1. Definitions

**Investment Policy Statement—IPS:** written rules connecting goals, constraints, allocation, and decision-making.

**Strategic allocation:** the longer-term allocation intended to support your goals.

**Rebalancing:** moving a portfolio back toward its intended allocation.

**Allocation drift:** changes in weights caused by market movements or cash flows.

**Turnover:** trading activity relative to portfolio size under a stated convention.

**Dollar-cost averaging:** investing fixed amounts at regular intervals. It builds discipline but does not guarantee profit or better results than investing an existing lump sum immediately.

## 2. Why a policy matters

A policy makes important decisions before you are frightened or excited.

It should state:

- What the money is for.
- When it is needed.
- Contribution plans.
- Desired allocation and rationale.
- Liquidity needs.
- Rebalancing approach.
- Conditions for changing the plan.
- Prohibited activities.

## 3. Worked rebalancing example

A hypothetical portfolio targets 60% stocks and 40% bonds.

After market changes:

- Stocks: 7,000.
- Bonds: 3,000.

Actual weights are 70/30.

With no new contribution, returning to 60/40 requires moving 1,000 from stocks to bonds, ignoring costs and taxes.

Alternatively, adding approximately 1,666.67 to bonds gives:

\[
\frac{7{,}000}{11{,}666.67}\approx60\%
\]

Contributions can sometimes reduce the need to sell.

## 4. Rebalancing is not prediction

Rebalancing is a risk-control process. It does not mean you know which asset will outperform next.

A calendar review or threshold rule can reduce impulsive trading. The exact rule should account for taxes, fees, and portfolio size.

[Source: FINRA rebalancing guidance](https://www.finra.org/investors/investing/investing-basics/asset-allocation-diversification)

## Exercise

A 50/50 target becomes 55/45. Must you rebalance immediately?

**Answer:** not necessarily. Follow your predefined policy and consider costs and taxes.

**Teach-back:** “What would justify changing my investment policy—and what would not?”

**Deliverable:** two separate one-page policies.

---

## Week 8 — January 29–February 4
# Understanding losses and risk measures

## 1. Definitions

**Drawdown:** decline from a previous peak.

\[
DD_t=\frac{V_t}{\max_{s\le t}V_s}-1
\]

For performance analysis, use a return-based or cash-flow-adjusted value series so deposits do not distort the peak.

**Maximum drawdown:** most severe drawdown in the observed period.

**Recovery time:** time required to regain the previous peak.

**Sequence-of-returns risk:** risk caused by the ordering of returns when contributions or withdrawals occur.

**Beta:** sensitivity to a chosen market’s returns, commonly estimated as covariance with the market divided by market variance.

**Sharpe ratio:** average excess return divided by return volatility over a consistent measurement period.

\[
S=\frac{E[R_p-R_f]}{\sigma_p}
\]

It does not fully describe tail losses, liquidity, or model uncertainty.

## 2. Loss recovery

After losing fraction \(L\), the gain needed to recover is:

\[
\frac{L}{1-L}
\]

| Loss | Required recovery |
|---:|---:|
| 10% | 11.11% |
| 20% | 25% |
| 50% | 100% |

## 3. Sequence example

Start with 100 and withdraw 10 at the end of each year.

**Path A:** +20%, then −20%

- Year 1: 120 − 10 = 110.
- Year 2: 88 − 10 = 78.

**Path B:** −20%, then +20%

- Year 1: 80 − 10 = 70.
- Year 2: 84 − 10 = 74.

Same returns, different order, different outcome.

## 4. CAPM: a model, not a law

The Capital Asset Pricing Model proposes:

\[
E[R_i]=R_f+\beta_i(E[R_m]-R_f)
\]

It links expected return to market risk under restrictive assumptions.

Its teaching value is that not every risk is automatically rewarded. Its output is not a reliable promise of future returns.

## Exercise

A portfolio falls from 120 to 90. What is its drawdown, and what gain returns it to 120?

**Answer:** −25%; recovery requires 33.33%.

**Teach-back:** “Why can a portfolio with an attractive average return still be unsuitable?”

**Deliverable:** revised policy and a review of Weeks 1–7.

---

# PART II — BUSINESS ANALYSIS AND INVESTMENT EVIDENCE

For Weeks 9–12, use the fictional company **Example Manufacturing**. These simplified figures are teaching inputs, not an audited statement set.

All financial-statement amounts are **millions of currency units**, except per-share figures.

---

## Week 9 — February 5–11
# Reading an income statement

## 1. Definitions

**Revenue:** income recognized from ordinary business activity.

**Cost of goods sold—COGS:** cost associated with goods sold.

**Gross profit:** revenue minus COGS.

**Operating expenses:** expenses associated with running the business.

**Operating income/EBIT:** earnings before interest and taxes.

**Depreciation:** allocation of the cost of a tangible long-lived asset over its accounting life.

**Net income:** earnings after applicable expenses, interest, and taxes.

**EPS:** earnings attributable to common shareholders divided by the relevant weighted-average share count.

## 2. Example Manufacturing

| Item | Amount |
|---|---:|
| Revenue | 1,000 |
| COGS | 600 |
| Gross profit | 400 |
| Operating expenses, including depreciation | 200 |
| Operating income | 200 |
| Interest expense | 40 |
| Income before tax | 160 |
| Tax expense | 40 |
| Net income | 120 |

Assume 10 million weighted-average common shares and no preferred dividends:

\[
EPS=120/10=12
\]

## 3. Margins

\[
\text{Gross margin}=400/1{,}000=40\%
\]

\[
\text{Operating margin}=200/1{,}000=20\%
\]

\[
\text{Net margin}=120/1{,}000=12\%
\]

Margins describe how much of revenue remains at different stages. They should be interpreted relative to industry, business model, and accounting choices.

## 4. The important limitation

Revenue is not necessarily cash collected.

A company can recognize a sale while the customer still owes payment. Likewise, some expenses do not involve an immediate cash payment.

The income statement measures performance over a period; it does not show all cash movement.

[Source: SEC financial-statement guide](https://www.sec.gov/investor/pubs/begfinstmtguide.htm)

## Exercise

If operating expenses rise to 230 while revenue and COGS stay unchanged, what is operating income and margin?

**Answer:** operating income is 170; operating margin is 17%.

**Teach-back:** “Why can revenue growth fail to create profit growth?”

**Deliverable:** explain this fictional business’s income statement without jargon.

---

## Week 10 — February 12–18
# Balance sheets and cash-flow statements

## 1. The balance-sheet identity

\[
\text{Assets}=\text{Liabilities}+\text{Equity}
\]

For Example Manufacturing:

- Assets: 1,000.
- Liabilities: 400.
- Equity: 600.

## 2. Definitions

**Current assets:** assets expected to be converted or consumed within the relevant short-term operating classification.

**Current liabilities:** obligations falling within the corresponding short-term classification.

**Working capital:**

\[
\text{Current assets}-\text{Current liabilities}
\]

**Receivable:** money owed by customers.

**Inventory:** goods or inputs held for production or sale.

**Operating cash flow—CFO:** cash generated or used by operations.

**Investing cash flow:** cash flows from activities such as acquiring or selling long-lived assets and investments.

**Financing cash flow:** cash flows involving lenders and owners, such as debt issuance, repayment, and distributions.

## 3. Why profit and cash differ

Suppose:

- Net income: 120.
- Depreciation: 40.
- No other net operating adjustments.

Then simplified CFO is:

\[
120+40=160
\]

Depreciation reduced accounting profit but did not itself spend cash during the period.

If customers pay later, receivables may rise and cash flow can be lower than this simplified figure.

## 4. Capital expenditure and free cash flow

Assume capital expenditure is 60.

A common free-cash-flow definition is:

\[
FCF=CFO-Capex=160-60=100
\]

This is a convention, not a universal accounting line item.

It is not automatically all safely distributable cash: debt obligations, acquisitions, future reinvestment, and liquidity needs still matter.

## Exercise

Current assets are 300 and current liabilities are 150. What is working capital?

If receivables rise by 30, with other factors unchanged, what generally happens to CFO?

**Answer:** working capital is 150; CFO is lower by 30 relative to the otherwise identical case.

**Teach-back:** “Why is a profitable company not necessarily generating enough cash?”

**Deliverable:** a diagram connecting income, balance-sheet changes, and cash flow.

---

## Week 11 — February 19–25
# Ratios: useful summaries, dangerous shortcuts

## 1. P/E

If Example Manufacturing trades at 180 per share and EPS is 12:

\[
P/E=180/12=15
\]

This means price is 15 times the specified earnings measure.

It does **not** mean you are guaranteed to recover your investment in 15 years.

Specify whether EPS is:

- Trailing.
- Forecast.
- Basic.
- Diluted.
- Adjusted or reported.

## 2. ROE

\[
ROE=\frac{\text{Net income}}{\text{Average equity}}
\]

With net income 120 and average equity 600:

\[
ROE=20\%
\]

ROE can rise because profitability improves—or because equity shrinks or leverage increases.

## 3. ROIC

A common simplified version is:

\[
ROIC=\frac{NOPAT}{\text{Average invested capital}}
\]

**NOPAT:** net operating profit after an assumed operating tax charge.

If EBIT is 200 and the illustrative tax rate is 25%:

\[
NOPAT=200(1-0.25)=150
\]

If average invested capital is 800:

\[
ROIC=18.75\%
\]

Definitions of invested capital and adjustments must be stated.

## 4. Leverage and coverage

If interest-bearing debt is 300 and equity is 600:

\[
Debt/Equity=0.5
\]

If EBIT is 200 and interest expense is 40:

\[
\text{Interest coverage}=200/40=5
\]

“Debt” sometimes means interest-bearing debt and sometimes total liabilities in simplified references. Your data dictionary must specify which.

## 5. Market and enterprise value

With 10 million shares at 180:

\[
\text{Market capitalization}=1{,}800
\]

A simplified enterprise-value calculation:

\[
EV=\text{Market cap}+\text{Debt}-\text{Excess cash}
\]

If debt is 300 and excess cash is 100:

\[
EV=2{,}000
\]

More complete calculations may include preferred equity, noncontrolling interests, and other adjustments.

## Exercise

A company reports negative EPS. Is a negative P/E a useful “cheapness score”?

**Answer:** generally not. Negative earnings require a different analysis.

**Teach-back:** “Which denominator or accounting choice could make this ratio misleading?”

**Deliverable:** a metric dictionary with formulas, dates, units, and limitations.

---

## Week 12 — February 26–March 4
# Valuation is a set of assumptions

## 1. Price versus value

**Price:** the amount at which a transaction occurs or is quoted.

**Value:** an estimate of economic benefits under assumptions.

Two reasonable analysts can produce different values because they disagree about growth, risk, margins, or reinvestment.

## 2. Discounted cash flow

\[
V_0=\sum_{t=1}^{N}\frac{CF_t}{(1+r)^t}
+\frac{TV_N}{(1+r)^N}
\]

**Terminal value:** estimated value after the explicit forecast period.

Cash flows and discount rates must match:

- Cash flows to equity → equity required return.
- Cash flows to all capital providers → an appropriate overall capital discount rate.
- Nominal cash flows → nominal discount rate.
- Real cash flows → real discount rate.
- Currency assumptions must be consistent.

## 3. A simplified perpetuity model

For cash flow next period \(CF_1\), constant growth \(g\), and discount rate \(r>g\):

\[
V_0=\frac{CF_1}{r-g}
\]

Suppose next year’s cash flow is 100 and growth is 3%.

| Discount rate | Estimated value |
|---:|---:|
| 8% | 2,000 |
| 10% | 1,428.57 |
| 12% | 1,111.11 |

A small change in assumptions creates a large change in value.

This does not mean any of these estimates is correct.

## 4. Multiples

Comparing P/E or EV relative to operating metrics can help, but firms must be sufficiently comparable.

Differences in:

- Growth.
- Leverage.
- Accounting.
- Profitability.
- Cyclicality.
- Capital expenditure.

can justify different multiples.

## 5. Margin of safety

A **margin of safety** is a cushion between price and estimated value.

It is not protection against a badly specified valuation. If your value estimate is wrong, a large apparent discount may be imaginary.

## Exercise

Using the perpetuity formula, what is value if next-year cash flow is 90, growth is 2%, and the required return is 10%?

**Answer:** \(90/(0.10-0.02)=1{,}125\).

**Teach-back:** “Which assumptions explain most of our valuation?”

**Deliverable:** favorable, central, and unfavorable cases—not a precise target-price proclamation.

---

## Week 13 — March 5–11
# Market efficiency, active investing, and behavior

## 1. Market efficiency

Market efficiency concerns how information is incorporated into prices.

It does not mean:

- Prices are always correct.
- Bubbles cannot occur.
- Nobody can outperform.
- Research is useless.

It does mean that widely known information is not automatically a source of easy excess returns.

## 2. Active and passive investing

**Passive investing:** seeking a defined market exposure without repeatedly trying to select mispriced securities.

**Active investing:** choosing exposures that differ from a relevant market or benchmark.

**Excess return:** return above a specified benchmark.

**Alpha:** performance beyond what a specified risk model explains. It depends on the model and should not be confused with raw outperformance.

## 3. Sharpe’s arithmetic

Within a consistently defined market:

- The aggregate active and passive dollars together hold the market.
- Before costs, the average active dollar must collectively match the market return when passive holdings represent that market.
- If active management costs more, the average active dollar earns less after those costs.

This is not a claim that every active investor underperforms. It is an aggregate arithmetic result under the stated definitions.

**Practical lesson:** use a relevant, feasible passive benchmark and account for costs.

[Source: William F. Sharpe, “The Arithmetic of Active Management,” Financial Analysts Journal, 1991](https://web.stanford.edu/~wfsharpe/art/active/active.htm)

## 4. Behavioral errors

- **Confirmation bias:** searching for support rather than disconfirmation.
- **Recency bias:** treating recent events as unusually representative.
- **Overconfidence:** underestimating uncertainty or overestimating skill.
- **Anchoring:** relying too heavily on an initial number.
- **Loss aversion:** reacting more strongly to losses than similar gains.
- **Disposition effect:** tendencies such as selling winners too quickly while clinging to losers.
- **Herding:** following others without sufficient independent analysis.

## 5. Your countermeasures

- Write the reason before acting.
- Identify evidence that would change your view.
- Analyze independently before discussing.
- Use a cooling-off period for unplanned purchases.
- Do not treat the purchase price as proof of value.
- Do not use confidential employer or client information.

## Exercise

“I bought at 100, so I will sell only when it returns to 100.”

What is the problem?

**Answer:** the purchase price may be an anchor. The relevant questions are current prospects, alternatives, taxes, and portfolio needs—not whether the market restores your original price.

**Deliverable:** an investment argument and its strongest reasonable counterargument.

---

## Week 14 — March 12–18
# Measuring investment performance correctly

## 1. Basic total return

For one share held over a period, without additional purchases:

\[
R=\frac{P_1-P_0+D}{P_0}
\]

This simplified version assumes distributions are handled consistently and excludes fees and taxes unless explicitly included.

## 2. Arithmetic versus geometric return

Arithmetic average:

\[
\bar R=\frac{R_1+\cdots+R_n}{n}
\]

Compounded return:

\[
R_{\text{total}}=\prod_{t=1}^{n}(1+R_t)-1
\]

For +50% and −50%:

- Arithmetic average: 0%.
- Compounded result: \(1.5\times0.5-1=-25\%\).

## 3. Time-weighted return

Divide performance into subperiods around external cash flows, then link the returns.

Example:

1. Start with 100.
2. Grow to 110: +10%.
3. Deposit 100: balance becomes 210.
4. Fall to 189: −10%.

\[
TWR=1.10\times0.90-1=-1\%
\]

## 4. Money-weighted return

Money-weighted return reflects cash-flow amounts and timing.

For the example, with equally spaced annual periods, solve:

\[
-100-\frac{100}{1+r}+\frac{189}{(1+r)^2}=0
\]

The resulting rate differs from TWR because more money was exposed during the losing period.

For irregular dates, XIRR is a common implementation. Some cash-flow patterns can create ambiguous or problematic solutions.

## 5. Currency

For a USD investment measured in MXN:

\[
1+R_{\text{MXN}}
=(1+R_{\text{USD}})
\frac{FX_1}{FX_0}
\]

where FX is **MXN per USD**.

If the investment gains 10% and USD falls 10% against MXN:

\[
1.10\times0.90-1=-1\%
\]

## 6. Measurement, attribution, appraisal

- **Measurement:** what return or risk occurred?
- **Attribution:** what contributed to it?
- **Appraisal:** what does it imply about the investment process?

A benchmark should be appropriate and selected in advance, not chosen after seeing results. [Source: CFA Institute](https://www.cfainstitute.org/en/membership/professional-development/refresher-readings/portfolio-performance-evaluation)

## Exercise

Your account increases from 10,000 to 15,000 entirely because you deposited 5,000. What is investment return?

**Answer:** 0%, assuming no investment changes, fees, or other events.

**Deliverable:** a transparent performance worksheet.

---

## Week 15 — March 19–25
# Taxes and account structures: common concepts, separate rules

This lesson teaches the concepts. It is **not a complete personalized tax determination**.

## 1. Definitions

**Cost basis:** the amount recognized under applicable rules for determining gain or loss.

**Tax lot:** an identifiable acquisition.

**Realized gain/loss:** gain or loss recognized on a disposal or another relevant event.

**Unrealized gain/loss:** change in value before realization.

**Withholding:** tax collected at source; not necessarily final liability.

**Tax credit:** an amount potentially offsetting tax, subject to eligibility and limits.

**Tax-advantaged account:** an account with special tax treatment and restrictions.

An account is a container. Stocks and funds are investments held inside it.

## 2. U.S. branch

For U.S. taxable investing, generally:

- Holding more than one year produces long-term classification.
- Holding one year or less produces short-term classification.
- Net short-term gains generally face ordinary-income rates.
- Long-term treatment can be preferential, but depends on income and asset type.

California generally does not offer the federal preferential capital-gains rates.

**Qualified dividends** may receive favorable federal treatment if requirements are satisfied. Not every dividend qualifies.

**Wash-sale rules** can disallow a current loss deduction when substantially identical securities are acquired within the relevant period around a loss sale. A simplified description is 30 days before through 30 days after, but account interactions and other details matter.

[Sources: IRS capital-gains guidance](https://www.irs.gov/taxtopics/tc409), [IRS Publication 550](https://www.irs.gov/publications/p550)

### Retirement structures

- **401(k):** employer-sponsored retirement plan.
- **Traditional IRA:** retirement account with tax treatment depending on eligibility and contribution circumstances.
- **Roth IRA:** after-tax contributions with qualified distributions potentially tax-free.

Eligibility, contribution limits, withdrawals, and employer matching require current account-specific review.

## 3. Mexico branch

Mexico has a specific regime commonly associated with a 10% definitive tax on qualifying exchange-traded share gains. **It does not automatically apply to every investment, fund, dividend, or transaction route.**

You must distinguish:

- Share-sale gains.
- Dividends.
- Interest.
- Domestic and foreign-source income.
- Foreign withholding.
- MXN reporting and conversion rules.
- Applicable loss and basis rules.

Do not reuse a U.S. tax-lot method automatically for Mexican tax reporting.

**AFORE** and **PPR** arrangements have retirement-specific purposes and rules; they are not identical to U.S. IRAs.

## 4. Cross-border warnings

- A U.S. tax person generally uses W-9 rather than W-8BEN.
- Some non-U.S. funds can create PFIC obligations for U.S. taxpayers. [IRS PFIC instructions](https://www.irs.gov/instructions/i8621)
- Certain nonresident noncitizens holding U.S.-situated assets may create U.S. estate-return obligations. The IRS describes a $60,000 filing threshold in the relevant circumstances; that is not an automatic tax bill or a universal personal exemption. [IRS estate guidance](https://www.irs.gov/individuals/international-taxpayers/some-nonresidents-with-us-assets-must-file-estate-tax-returns)

## Exercise

A dividend is 100 gross and foreign withholding is 10. How should you record it?

**Answer:** gross dividend 100, withholding 10, net cash 90. Do not record only 90 and assume all tax obligations are settled.

**Deliverable:** separate country-specific record inventories and professional-review questions.

---

## Week 16 — March 26–April 1
# Backtesting and why attractive results fail

## 1. Definitions

**Hypothesis:** a claim specified so it can be tested.

**Backtest:** historical simulation of a rule.

**Look-ahead bias:** using information unavailable at the simulated decision time.

**Survivorship bias:** excluding investments that disappeared or failed.

**Overfitting:** selecting a model that captures historical noise rather than a durable relationship.

**Training data:** data used to estimate a model.

**Validation data:** data used to select among approaches.

**Test data:** held-back data used for final evaluation.

**Multiple testing:** trying many hypotheses, which increases the chance of finding apparently impressive results by luck.

## 2. A simple multiple-testing illustration

Suppose 20 independent tests each have a 5% false-positive probability.

The chance of at least one false positive is:

\[
1-0.95^{20}\approx64\%
\]

Real strategy tests are often correlated, so this exact percentage may not apply. The lesson is that **trying many things and reporting only the winner is misleading**.

## 3. Look-ahead example

A company’s December quarter is filed in February.

A January simulation cannot use that filing merely because the numbers describe December.

A later restatement also cannot silently replace what investors originally knew.

## 4. Execution timing

A strategy calculates a signal using today’s final closing price.

It cannot generally assume it bought at that same close after observing the final price.

Specify the next feasible execution opportunity and costs.

## 5. Honest testing protocol

1. Define the rule first.
2. Record every experiment.
3. Use chronological splits.
4. Fit preprocessing only on training data.
5. Keep the final test untouched.
6. Include costs and realistic execution.
7. Check survival and publication-time biases.
8. Compare against a simple baseline.
9. Evaluate uncertainty and unfavorable periods.
10. Paper-test operational behavior.

## Exercise

A strategy tests only companies currently in the S&P 500 across the previous 20 years. What is a major problem?

**Answer:** survivorship and historical-membership bias. The present list excludes some former constituents and includes firms that were not members throughout the period.

**Teach-back:** “What would make our backtest untrustworthy even if the code has no bugs?”

**Deliverable:** one written research protocol, with no claim of an investment edge.

---

# PART III — ENGINEERING MATERIAL

This phase is not a general programming course—you are already data engineers. It teaches the **financial meaning and engineering controls** required for this project.

## The system you are building

**Shared code and research data**

→ two private portfolio-processing paths

→ independently reconciled reports

→ optional public demonstration using synthetic data only.

The chosen stack:

- Python and pandas.
- PostgreSQL.
- pytest.
- Git.
- Restricted Google Sheets reports.
- Optional Tableau Public synthetic demonstration.
- Airflow after the underlying scripts work.

---

## Week 17 — April 2–8
# Data contracts, provenance, and repository design

## Definitions

**Data contract:** explicit agreement about fields, types, units, keys, and meaning.

**Provenance:** where a record came from.

**Lineage:** transformations connecting source records to outputs.

**Reproducibility:** ability to regenerate a result from identified code, data, and settings.

**Synthetic fixture:** fictional data with known expected outcomes.

**Pull request:** proposed changes reviewed before merging.

## The central lesson

A field named `amount` is insufficient.

You must know:

- Which currency?
- Gross or net?
- Before or after fees?
- Positive from whose perspective?
- Trade date or settlement date?
- Original or corrected record?

## Minimum event contract

Each financial event should carry:

- Private account identifier.
- Source event identifier, if supplied.
- Event type.
- Instrument identifier, where applicable.
- Trade and settlement dates where relevant.
- Quantity.
- Unit price.
- Gross amount.
- Fees.
- Withholding.
- Currency.
- Source-file identity.
- Ingestion timestamp.

Do not force every event to have a quantity: cash interest and deposits are not stock trades.

## Repository rules

- Code and original learning notes may be shared.
- Real statements remain outside Git.
- Synthetic examples support debugging.
- Credentials are never committed.
- Changes to financial calculations require review.
- Record why a calculation convention was chosen.

GitHub documents the branch, commit, review, and merge workflow; the financial review criteria are your additional project requirements. [Source: GitHub documentation](https://docs.github.com/en/get-started/start-your-journey/hello-world)

## Exercise

One file reports dividends as gross 100 and withholding 10. Another reports net cash 90 only.

Can both safely become identical records without additional information?

**Answer:** no. The second record lacks the gross/withholding breakdown. Preserve the limitation rather than inventing values.

**Deliverable:** contracts and synthetic fixtures for both accounts.

---

## Week 18 — April 9–15
# Reliable ingestion

## Definitions

**Normalization:** converting different source formats into a consistent representation.

**Idempotency:** repeated processing does not create unintended additional effects.

**Deduplication:** identifying and preventing duplicate records.

**Schema drift:** a source changes its fields or structure.

**Quarantine:** isolating records that fail validation.

**Immutable raw input:** preserving the original source rather than overwriting it during transformation.

## A reliable import process

1. Preserve the source file privately.
2. Record a checksum and file identity.
3. Parse using explicit format assumptions.
4. Validate types, dates, currencies, and required values.
5. Map source event types to your canonical types.
6. Reject or quarantine unsupported records.
7. Load valid records transactionally.
8. Reconcile totals.
9. Record the result.

## Worked transaction

Buy 10 shares at 100 with a fee of 2.

- Quantity change: +10.
- Purchase consideration: 1,000.
- Fee: 2.
- Total cash movement: −1,002.

Do not bury the fee by pretending the market price was 100.20 unless that is a separately documented cost-basis convention.

## Duplicate handling

A filename is not enough. A broker may regenerate the same statement under a different filename.

Conversely, a corrected statement may reuse a filename.

Use event identifiers and documented correction handling where possible. Do not automatically delete rows merely because several fields match; genuinely repeated trades can look identical.

## Exercise

The same buy is imported twice. What should happen?

**Answer:** the second import should not create 20 shares or a second fee. The import log should show the duplicate or previously processed event.

**Deliverable:** two importer paths and validation reports.

[Technical basis: pandas input, selection, joining, and time-series operations](https://pandas.pydata.org/docs/getting_started/intro_tutorials/index.html)

---

## Week 19 — April 16–22
# PostgreSQL and private financial ledgers

## Definitions

**Primary key:** identifies a row.

**Foreign key:** enforces a relationship to another table.

**Constraint:** a database-enforced rule.

**Transaction:** changes committed together or rolled back.

**Migration:** controlled schema change.

**Least privilege:** access limited to what a process needs.

**Ledger:** organized record of financial events from which balances can be derived.

## Suggested logical tables

- Instruments.
- Accounts.
- Transactions.
- Cash events.
- Corporate actions.
- Prices.
- FX rates.
- Statement imports.
- Reconciliation results.

Use stable identifiers. Tickers can change and may be reused.

## Money and precision

Binary floating-point cannot exactly represent every decimal fraction.

For ledger amounts, use decimal-compatible storage and explicit precision/rounding rules.

Do not round all quantities to integers: fractional shares exist.

Do not sum amounts across currencies without conversion:

\[
100\ \text{USD}+100\ \text{MXN}
\]

is not meaningfully “200 money.”

## Privacy

Prefer separate private databases or sufficiently restricted roles for each portfolio.

A column filter in a dashboard is not an access-control boundary.

Keep:

- Your private portfolio data.
- Your friend’s private portfolio data.
- Shared public research data.
- Airflow metadata.

logically and permission-wise distinct.

## Exercise

A reporting role needs holdings and prices. Should it have permission to alter transaction history?

**Answer:** no. Read-only access is sufficient.

**Deliverable:** database design, constraints, and access tests.

[Technical basis: PostgreSQL transactions, keys, joins, and views](https://www.postgresql.org/docs/current/tutorial.html)

---

## Week 20 — April 23–29
# Prices, corporate actions, and historical truth

## Definitions

**OHLCV:** open, high, low, close, and volume for a period.

**Adjusted price:** historical price transformed according to a provider’s methodology.

**Split:** a change in shares per existing share, with a corresponding per-share adjustment.

**Ex-dividend date:** date from which a purchaser generally does not receive the declared upcoming distribution, under applicable market rules.

**Observation date:** period or time the data describes.

**Availability timestamp:** when information became available.

**Retrieval timestamp:** when your system obtained it.

**Restatement:** later revision of previously reported financial information.

## Split example

Before a two-for-one split:

- 10 shares.
- Price 100.
- Value 1,000.

After, ignoring market movement:

- 20 shares.
- Price 50.
- Value 1,000.

The split does not create a 100% return.

## Dividend double counting

Two valid approaches can exist:

1. Use unadjusted prices and explicitly model distributions.
2. Use an appropriately constructed total-return series.

Do not use dividend-adjusted returns and then add the same dividend again.

## SEC data

Financial facts must retain:

- Filing identifier.
- Reporting period.
- Units.
- Original availability.
- Version or amendment information.

The SEC’s frames API uses last-filed facts that fit calendar periods. That makes it useful for some comparisons but not automatically safe for point-in-time testing. [Source: SEC API documentation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces)

## Missing data

A missing price is not zero.

A carried-forward price can be used in some valuation conventions, but it must be flagged as stale and is not necessarily an executable price.

## Exercise

Your historical data shows a price halving on a split date. Should the system report a 50% loss?

**Answer:** not if the share count doubled correspondingly. Corporate-action handling must preserve economic value.

**Deliverable:** a validated dataset containing a split, dividend, FX change, and filing-timestamp example.

---

## Week 21 — April 30–May 6
# Reconciliation and calculation tests

## Definitions

**Position:** quantity held.

**Market value:** quantity multiplied by a selected valuation price, with currency handling.

**Reconciliation:** comparison of independently derived records and explanation of differences.

**Tolerance:** an explicit permitted numerical difference.

**Unit test:** test of a small function or calculation.

**Integration test:** test of interacting components.

**Regression test:** check that previously correct behavior remains correct.

## A complete miniature portfolio example

Start with cash of 2,000.

Buy 10 shares at 100 and pay a fee of 2:

\[
Cash=2{,}000-1{,}000-2=998
\]

Receive a gross dividend of 20 with withholding of 2:

\[
Cash=998+20-2=1{,}016
\]

Shares later trade at 110:

\[
Market\ value=10\times110=1{,}100
\]

Total portfolio value:

\[
1{,}016+1{,}100=2{,}116
\]

With no external flows after the initial deposit:

\[
Return=2{,}116/2{,}000-1=5.8\%
\]

This is after the recorded fee and withholding, but not necessarily after final personal tax liability.

The economic gain decomposes into:

- Price gain: 100.
- Gross dividend: 20.
- Fee: −2.
- Withholding: −2.
- Total: 116.

## Required tests

- Deposits do not create return.
- Withdrawals do not create loss.
- Reimports do not duplicate events.
- Splits preserve value.
- Dividends are counted once.
- Fees reduce net results.
- Missing prices produce warnings.
- Currency direction is correct.
- Private account data stays separated.
- Unexplained reconciliation differences block a final report.

## Exercise

Why is “the broker says 2,116 and our system says 2,116” necessary but not always sufficient?

**Answer:** both totals could match while individual components are wrong or offsetting. Reconcile cash, quantities, events, and totals.

**Deliverable:** reproducible tests and a reconciliation report.

[Technical basis: pytest assertions and fixtures](https://docs.pytest.org/en/stable/getting-started.html)

---

## Week 22 — May 7–13
# Reporting without misleading yourselves

## Definitions

**As-of date:** the date or timestamp represented.

**Freshness:** how current the source data is.

**Benchmark:** an appropriate reference selected in advance.

**Attribution:** explanation of contributors to results.

**Disclosure:** information needed to interpret a result correctly.

**False precision:** showing detail that exceeds the reliability of the data or assumptions.

## Your private report should answer

1. What do I own?
2. What is its current measured value?
3. How much did I contribute?
4. What return occurred?
5. What risks or concentrations exist?
6. What fees and distributions occurred?
7. Which data is missing or stale?
8. Does the report reconcile?

## Visualization rules

- Label currency on every monetary chart.
- Separate contributions from investment gains.
- State whether returns include distributions.
- State the time period.
- Show drawdowns, not only cumulative growth.
- Avoid comparing portfolios with different objectives as if they were a contest.
- Do not smooth away important losses.
- Use sensible axes and explain indexed charts.

## Example

A chart shows portfolio value growing from 10,000 to 20,000.

If 9,000 came from contributions, the chart does not demonstrate 100% investment performance.

Show a contribution series and a properly calculated return series.

## Privacy

Published Tableau Public workbooks and their data are public. Hiding a workbook from your profile is not privacy protection.

Use real data only in appropriately private/local environments. Publish synthetic demonstrations.

[Source: Tableau’s own privacy and publishing guidance](https://help.tableau.com/current/pro/desktop/en-us/publish_workbooks_tableaupublic.htm)

## Exercise

Should you publish an anonymized real account with names removed but exact transaction history intact?

**Answer:** not automatically. Transaction patterns, balances, and metadata can still expose private information. Synthetic data is the safer demonstration choice.

**Deliverable:** two private reports and an optional synthetic public example.

---

## Week 23 — May 14–20
# Airflow and operational reliability

## Definitions

**DAG:** directed acyclic graph of tasks and dependencies.

**Task:** one unit of work.

**Scheduler:** component deciding when work should run.

**Retry:** another attempt following failure.

**Backfill:** processing historical intervals.

**Data interval:** period a run is intended to process.

**Observability:** information allowing you to understand system behavior.

**Secret:** credential or sensitive authentication material.

## Workflow structure

For each portfolio:

1. Identify new source files.
2. Parse.
3. Validate.
4. Load safely.
5. Reconcile.
6. Calculate.
7. Generate report.
8. Publish only if required checks pass.

Shared prices and FX can be prepared in a separate shared workflow.

## Design rules

- Keep financial logic in tested Python modules.
- Keep DAG definitions thin.
- A retry must not duplicate transactions.
- Do not use the current clock indiscriminately when processing historical periods.
- Record source version, run identifier, and calculation version.
- Never log tokens or statement contents unnecessarily.
- Do not expose local Airflow or PostgreSQL services publicly.
- A laptop that is off cannot reliably run scheduled jobs; distinguish a local lab from an always-on service.

## Important boundary

Airflow orchestrates your reporting project. It does not make the investment decisions and does not place orders.

Official Airflow documentation describes DAGs, task dependencies, data intervals, and execution components. [Source: Airflow](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html)

## Exercise

The load task succeeds, but report generation fails. On retry, should the system load all transactions again as new events?

**Answer:** no. Idempotency and run-state handling must prevent duplication.

**Deliverable:** working local workflows with visible failure handling.

---

## Week 24 — May 21–27
# Final assessment and prediction literacy

## 1. What you should now have

- Two personal investment policies.
- Two independently controlled accounts.
- One shared codebase.
- Two private data-processing paths.
- Tested calculations.
- Reconciled reports.
- A clear limitations register.

A profitable strategy is not required.

## 2. Prediction definitions

**Feature:** information available when a prediction is made.

**Target:** what you are trying to estimate.

**Forecast horizon:** how far ahead the target lies.

**Baseline:** a simple comparison method.

**Regression:** estimating a numerical outcome.

**Classification:** estimating a category or class probability.

**Regularization:** constraining a model to reduce instability or overfitting.

**Nonstationarity:** the statistical behavior of the data changes over time.

**Calibration:** whether predicted probabilities or uncertainty estimates match observed frequencies appropriately.

**Shadow mode:** generating predictions without allowing them to control real investments.

## 3. Three different activities

### Planning simulation

“What could happen under these assumptions?”

This is not a forecast.

### Risk forecasting

“How variable might returns be over the next month?”

Potentially useful, but uncertain.

### Return forecasting

“What return might this investment deliver?”

Usually much harder than a beginner expects.

## 4. A sensible first research question

> “Can a simple model forecast next-month volatility more accurately than a trailing-volatility baseline?”

Potential later tools:

- pandas and NumPy.
- statsmodels.
- scikit-learn.
- PostgreSQL for features and results.
- Airflow for repeatable evaluation.

No initial need for GPUs or deep learning.

## 5. Evaluation example

Suppose actual volatility is 20%.

- Baseline forecast: 18%.
- Model forecast: 19%.

Absolute errors:

- Baseline: 2 percentage points.
- Model: 1 percentage point.

The model did better on that observation. **One observation establishes almost nothing about durable usefulness.**

Evaluate many genuinely out-of-sample periods, uncertainty, stability, and whether improvements change decisions meaningfully.

## 6. When predictions affect trading

A forecast is not yet a strategy. You also need:

- A position rule.
- Portfolio constraints.
- Trading costs.
- Execution timing.
- Tax considerations.
- Failure handling.
- A reason the forecast should improve outcomes.

A 60% win rate can still lose money:

- 60% chance of gaining 1.
- 40% chance of losing 2.

\[
E[P\&L]=0.6(1)+0.4(-2)=-0.2
\]

before costs.

The statistical-learning concepts supporting this later stage are covered in *An Introduction to Statistical Learning*, including its Python edition. [Source: authors’ resource](https://www.statlearning.com/)

## Final exercise

Each person explains, without notes:

1. Why their allocation fits their goals.
2. How their portfolio return is calculated.
3. How currency affects interpretation.
4. What data could make the report wrong.
5. Why an attractive backtest may fail.
6. What would cause them not to use a prediction.

**Deliverable:** final demonstration and a modest next-quarter research plan.

---

# Your project’s operating rules

## Account choices

You do not need a common broker to complete this workbook.

A reasonable starting arrangement remains:

- You: evaluate your existing GBM setup.
- Your friend: evaluate an appropriate U.S. brokerage and existing retirement benefits.
- Both: consider IBKR later if its overall features justify it.

Do not select a broker solely because it has an API. Eligibility, costs, tax records, funding, support, and usability come first.

## Shared work versus private data

**Shared:**

- Code.
- Definitions.
- Synthetic fixtures.
- Research methods.
- Public-source data where licensing permits.
- Review and testing.

**Private unless explicitly agreed otherwise:**

- Balances.
- Statements.
- Tax documents.
- Credentials.
- Personal financial goals.
- Actual allocation decisions.

## Repository

Proposed name: `investment-learning-lab`.

Proposed local root:

`/Users/alberto/Downloads/Python Scripts/investment-learning-lab`

No files, repository, accounts, or calendar events have been created in this response.

---

# Final quality standard

A “trusted source of truth” in this project should mean **traceable and testable**, not “never questioned.”

For every important result, you should be able to answer:

- What does this number mean?
- Where did the inputs come from?
- Which version was used?
- What formula was applied?
- What assumptions were made?
- What has been independently checked?
- What remains uncertain?

**Your outcome after 24 weeks should be better judgment, a sustainable investing process, and reliable financial-data systems. Those are valuable even if your best investment decision is to keep your portfolio simple and never build an active-trading strategy.**
