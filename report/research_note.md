# NVDA vs. DUK

Raymond Chung · Oregon Quant Group · 12/1/2026

## Summary
My question covered "Same market, opposite risk profiles", with assets NVDA and DUK. NVDA is a technology company, while DUK is an utilities company for gas and electricity. After comparing and researching each asset's return and risk, data 
quality, volatility, drive, and 200 day rule, NVDA has shown to be the more profitiable, while riskier asset. DUK on the other hand is a more safe choice, but makes far less compared with NVDA.  

## 1. Returns and Risk
![Cumulative returns](../figures/week1_returns.png)

| Asset | Annualized Return | Annualized Volatility| Maximum Drawdown|
|---|---|---|---|
| NVDA | 0.729772 |  0.498938 | -0.663351 |
| DUK | 0.095516 | 0.204144 | -0.373719 |

<br>**NVDA/DUK Best vs Worse day**
| Asset | Date | Return | What happened |
|---|---|---|---|
| NVDA | 2016-11-11 | +29.8% | After the market closed on 11/10/2016, NVDA's Q3 Fiscal Year 2017 earnings showed a quarterly revenue of $2.00 billion (a 54% year-over-year increase), that far exceeded Wall Street's expectations of around $1.69 billion. And adjusted earnings per share surged 104% to $0.94, from rough estimates of $0.57 per share. |
| NVDA | 2018-11-16 | -18.8% | NVDA reported earnings on 11/15 after the close and gave weak Q4 guidance, which was lower than what analysts anticipated. Additionally, known as the "crypto hangover", where a bunch of crypto miners bought up massive quantities of NVDA products, and when crypto prices collapsed in 2018, demand from the miners disappeared. These miners then flooded the secondhand market with cheap, used GPUs that left NVDA's supply chain with severe overinventory. |
| DUK | 2020-03-17 | +12.3% | During the initial shock of the COVID-19 pandemic market crash, a combination of unprecedented central bank and fiscal policy interventions (the Federal Reserve's emergency credit lines and the White House's $1 trillion stimulus proposal  stabilized frozen credit markets and reversed the nationwide panic-selling from the previous day) and flight to safety (sell riskier assets and buy safer options), leading many to buy DUK. |
| DUK | 2020-03-12 | -11.5% | Due to the declaration of the global pandemic COVID-19, DUK fell with the broad market selloff. |
<!-- | | | | | -->

<br> **Which asset is actually riskier, and does taking on that extra risk result in a higher return?**

NVDA is the riskier asset and taking on that extra risk did result in a higher return for this case. It's annualized volatility was 49.9% compared to DUK's 20.4%, and it's maximum drawdown reached -66.3% compared DUK's -37.4%. Additionally, NVDA's best day returned +29.8%, but it's worst day was also -18.8%, while as DUK had closer numbers of +12.3% on it's best day, and -11.5% on it.s worst day. However this risk did in fact pay off as NVDA's annualized return was 73.0%, where as DUK's is 9.55%, so $1 grew to a final value of $236.20 for NVDA versus, DUK's $2.48. Therefore, although NVDA is the riskier asset, that extra risk resulted in a higher return. Though this doesn't necessarily mean higher risk always pays out.

## 2. Data Quality
**Visualizing Raw Close, Close, Adj Close and Adj Close/ Close for each asset.**
![NVDA closes](../figures/week2_NVDA_rawclose.png)
![NVDA adj close / close](../figures/week2_NVDA_adjclose.png)
![DUK closes](../figures/week2_DUK_rawclose.png)
![DUK adj close / close](../figures/week2_DUK_adjclose.png)

**Calculating the median daily dollar volume which asset is more liquid?** NVDA is!
| Asset | Median Daily Dollar Volume |
|---|---|
| NVDA | $5,008,844,256 |
| DUK | $276,781,174 |

<br> **Checking Defects**
| Defect | Asset | What you found | How your code fixed it |
|---|---|---|---|
| Missing days | NVDA, DUK | None. Both have max gap of 4 days (holiday weekends), small edge case would be missing weekdays and figuring out how to account for holidays that fell on weekdays in the past 10 years  | No fix needed |
| Zero-volume days | NVDA, DUK  | None. 0 days with 0 zero-volume days | No fix needed |
| Impossible prices | NVDA, DUK  | None. In both assets, there are 0 missing values, 0 zero/negative values, 0 values where the High < Low, and 0 values where the Close was outside the High/Low (> or <) | No fix needed |
| Ticker changes | NVDA, DUK  | None. Neither NVDA or DUK has ever changed their ticker | No fix needed |

<br> **Document defect list and if it needed any fixing.**

No defects were found in either NVDA or DUK, therefore my code didn't need to fix any defects. I checked both datasets for four defect types: missing days, zero-volume days, impossible prices, and ticker days. For missing days, there was a maximum gap of 4 days, which represent a holiday weekend, so no missing days were accounted for. For zero-volume days, there were 0 days with zero-volume. For impossible prices, I tested missing values, zero/negative values, high below low or close being outside of high or low. In both, there were 0's throughout. For ticker changes, a quick Google search showed that NVDA nor DUK has ever changed their ticker, and looking at the graph shows as there are no abnormal gaps or jumps. Because no defects were found, no repair code was needed.

## 3. Volatility
**Visualing the 21-day rolling annualized volatility for both assets. The three highest spikes are marked**
![Rolling Volatility](../figures/week3_21day_rolling_volatility.png)

**The real-world events that caused the three highest spikes for both assets.**
| Asset | Spike date | Event |
|---|---|---|
| NVDA | 2020-04-06  | The declaration of the COVID-19 pandemic. |
| NVDA | 2016-12-01 |  NVDA entered December 2016 as one of the best-performing large-cap stocks in the entire market with their third-quarter earnings report. The company reported revenue up 54% year over year to $2.00 billion, with adjusted EPS up 104%, against analyst expectations of $1.69 billion in revenue. Thus the stock reacted massively. Additionally, in the background, earnings jump came during the week of the U.S. presidential election. |
| NVDA | 2018-11-20 | NVDA reported earnings on 11/15 after the close and gave weak Q4 guidance, which was lower than what analysts anticipated. Additionally, known as the "crypto hangover", where a bunch of crypto miners bought up massive quantities of NVDA products, and when crypto prices collapsed in 2018, demand from the miners disappeared. These miners then flooded the secondhand market with cheap, used GPUs that left NVDA's supply chain with severe overinventory. |
| DUK | 2020-04-09 | The declaration of the COVID-19 pandemic and the Federal Reserve announced an unexpected $2.3 trillion economic stimulus. |
| DUK | 2022-10-25 | The company decided to put it's commercial renewables business up for sale, where Wall Street analysts estimated the deal to exceed $5 billion |
| DUK | 2020-09-30 | NextEra Energy (NEE) had made a $60 billion-plus takeover approach to acquire DUK. Reports noted that Duke Energy had initially rejected the acquisition offer, NextEra remained interested in pursuing the deal. This push-and-pull event fueled heavy options trading volume and spiked volatility throughout the session |

<br> **Test for volatility clustering by plotting the autocorrelation of absolute returns (proving that "big days follow big days")**
![Autocorrelation](../figures/week3_autocorrelation.png)

**Does market panic hit both assets simultaneously, or do they experience isolated crises?**

Market panic hits both assets in a mix, where they both experience simultaneous panic and also isolated crises. In terms of simultaneous panic, the declartion of the COIVD-19 pandemic resulted in both NVDA's and DUK's highest volality spike, signaling that world crisis effects everyone, thus affecting both assets. Examples where they experience isolated crises, was when NVDA faced the "crypto hangover" on 2018-11-20, while as DUK faced a takeover from NEE on 2020-09-30 that created a push-and-pull event of takeover and rejection that spiked their volatility.

## 4. What Drives Them
**Sharpe and Sortino Ratio**
| Asset | Sharpe Ratio | Sortino Ratio |
|---|---|---|
| NVDA | 1.303512 | 2.004926 |
| DUK | 0.443334 | 0.632574 |
| SPY |0.743037|  1.041862 |

**Visualized Regression**
![Regression](../figures/week4_regression.png)

**Visualized Rolling Beta**

![Rolling Beta](../figures/week4_252rollingbeta.png)


**Table with Sharpe, Sortino, Beta, Alpha (annual), Alpha t-stat, and R² for NVDA, DUK, and SPY**
| Asset | NVDA | DUK | SPY |
|---|---|---|---|
| Sharpe | 1.30	| 0.44 | 0.74 |
| Sortino | 2.00 | 0.63	| 1.04 |
| Beta | 1.81 | 0.47 | 1.00 |
| Alpha (annual) | 0.41	| 0.03 | 0.00 | 
| Alpha t-stat | 3.41 | 0.47 | NaN |
| R² | 0.43	| 0.17 | 1.00 |

**Once adjusted for risk, which asset is the better deal? How much of each one is just the market, and is there any real alpha left?**

NVDA has a larger Sharpe compared to DUK (1.30 vs 0.44, SPY: 0.74), so NVDA beats the market per unit of risk while DUK trails it. The rankings match Week 1 as NVDA has a higher return of 72.98% a year compared to DUK's 9.55%, subtracting the T-bill rate barely changes anything. NVDA has a beta of 1.81 and R² of 0.43, meaning it amplifies the market, but also moves on it's own (movement driven by factors other than SPY). DUK on the other hand, has a beta of 0.47 and R² of 0.17, meaning it moves about half as strongly as the market and its moves are mostly not market related. NVDA has an annual alpha of 41% and t-stat of 3.41, so because it is greater than 2, there is evidence of alpha. This means that NVDA earned about 41 percentage points a year more than its market exposure would predict. Although DUK has an annual alpha of 3%, it has a t-stat of 0.47, which is under 2, therefore there is no evidence of alpha. In the visual graph above, both assets shifted in opposite directions around the time periods of 2020-2022 (indicating the period of COVID-19), but never crossed, so when exposed crisis, both assets shifted.

In conclusion, NVDA is the better deal as it has a larger Sharpe than both DUK and SPY, and it also has an alpha, while DUK has none.

## 5. A Systematic Rule
**Building the moving average**
![NVDA Moving Average](../figures/week5_NVDA_movingavg.png)

**The scorecard of both assets**
| NVDA rule | NVDA buy & hold | DUK rule | DUK buy & hold |
|---|---|---|---|
| Sharpe | 1.39	| 1.22 | 0.08 | 0.41
| Max drawdown | -0.42 | -0.66 | -0.33 | -0.37 |
| Total return | 127.19	| 113.93 | 0.25 | 1.22 |
| Trades | 27.00 | 1.00	| 88.00 | 1.00 |

**200-day rule vs. Buy and hold**
![Rule vs Buy and hold](../figures/week5_200day.png)

**Is it just luck?**
![Luck?](../figures/week5_luck.png)

**Is 200 special? Look at other windows**
![NVDA Moving Average](../figures/week5_windowtest.png)

**After applying costs and the random data check, did the 200-day rule actually survive on either asset?**
				
NVDA: Before costs, the rule beat buy and hold on both Sharpe and max drawdown (1.39 vs 1.22 and -0.42 vs -0.66). Looking at costs, it took about 240 bp for the edge to vanish, and that's probably above a realistic cost for NVDA. Since the real Sharpe beat 94% of shuffles, luck still can't be ruled out. After looking at nearby windows, 200 was special as it had the highest Sharpe and the greatest return. Nearby windows of 150, 250, and 300 had similar Sharpes, and anything of 100 and below lost to buy and hold. In conclusion the 200-day rule actually survived for NVDA, however luck cannot be ruled out here.

DUK: Before costs, the rule lost to buy and hold on Sharpe but wins on max drawdown (0.08 vs 0.41 and -0.33 vs -0.37). There was no edge even before the costs, so after costs that's even worse. At 20 bp the total return turns negative Since the real Sharpe beats 16% of shuffles, there's no evidence that the rule does anything. Looking at nearby windows, 150, 250, and 300 all beat the Sharpe at 200 days, but in general all nearby windows all had lower Sharpes then buy and hold. So the window 200 wasn't that special. In conclusion, the 200-day rule did not survive for DUK.

## 6. Verdict

**How the assets differ:** 
NVDA is the asset to go for greater returns, but that comes with risk. DUK is the less risker asset but makes far less.​ By using a 21-day rolling annualized volatility, NVDA fluctuates more and has greater values than DUK, so it can be seemed as a more risker asset.​ In regards to beta and the market, NVDA is an amplified market beta (Beta > 1.0), it moves more than the market in both directions. DUK is a defensive market beta (Beta < 1.0), it moves more mildly with the market. ​Lastly, the 200-Day Rule works well with NVDA as it beats buying and holding. This same rule does not work well with DUK as it loses to buying and holding.​

**What evidence would change my mind about their tradability:** I would further my research and look into the comparison of returns from divdends each asset provides and how it looks in the long run. Although NVDA has the far greater return, that comes with risk, so if a safer path was taken through DUK with the addition of dividends, how would that look?  
