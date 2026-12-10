# Decision Memo: Hedging EUR 6.3M Receivable

**To:** CFO  
**From:** Niko Bonilla  
**Date:** December 10, 2026  
**Market data as of:** November 20, 2026

**Decision requested:** Approve selling the full EUR 6,300,000 forward, provided the bank's firm quote is at least 1.1073 USD per EUR. If it is lower, use the money-market hedge instead.

## A. Exposure summary

Our Finnish lumber mill customer owes us EUR 6,300,000, due in 182 days. The euro amount is fixed, but the dollar amount we receive is not. At the November 20 spot rate of 1.0990, the receivable is worth $6,923,700. Each one-cent move in EUR/USD changes that value by $63,000.

## B. Hedge outcomes

| Strategy | USD proceeds at unchanged spot | What it means for the decision |
|---|---:|---|
| Unhedged | $6,923,700 | Our full budget stays exposed to the euro. |
| Forward at 1.1705 | $7,374,150 | Fixed, and the highest of the four. |
| Money-market hedge | $6,975,939 | Fixed, but $398,211 below the forward. |
| EUR put, strike 1.0990 | $6,801,480 | A floor with upside, for a $122,220 premium. |

**Unhedged.** Doing nothing is a bet on the euro. It matches the forward only if EUR/USD reaches 1.1705, about 6.5% above spot.

**Forward.** At the scenario rate, it beats staying unhedged by $450,450 at unchanged spot and removes the uncertainty.

**Money-market hedge.** It also locks in our proceeds, at an effective rate of about 1.1073. It requires borrowing about EUR 6,206,032 today, converting it and investing the dollars until the receivable repays the loan.

**Put.** It guarantees at least $6,801,480 after premium. It would beat the forward only if EUR/USD finished above about 1.1899, roughly 8.3% above spot.

A EUR call is not considered for this exposure because it protects a payable, not a receivable.

## C. Sensitivity interpretation

| Ending spot | Unhedged | Forward | Money market | Put |
|---|---:|---:|---:|---:|
| 1.04405 (euro down 5%) | $6,577,515 | $7,374,150 | $6,975,939 | $6,801,480 |
| 1.09900 (unchanged) | $6,923,700 | $7,374,150 | $6,975,939 | $6,801,480 |
| 1.15395 (euro up 5%) | $7,269,885 | $7,374,150 | $6,975,939 | $7,147,665 |

**If the euro depreciates,** the unhedged position takes the full loss: $346,185 for a 5% fall. The forward and money-market hedges do not move. The put stops at its floor, which is $223,965 better than staying unhedged at -5% but $572,670 short of the forward.

**If the euro appreciates,** we gain by staying unhedged, and the put captures part of that gain after its premium. Even at +5%, neither one reaches the forward.

The choice comes down to what we are willing to pay for. The forward gives certainty and gives up any gain above 1.1705. The put keeps that flexibility, but we pay $122,220 whether or not we use it. Across the tested range of -5% to +5%, the flexibility never earns enough to justify choosing the put.

## D. Recommendation

**Hedge the full receivable with a forward, subject to a firm bank quote.** At 1.1705, it locks in $7,374,150 and produces the highest proceeds in all eleven scenarios.

**The quote and parity do not agree.** The 1.1705 figure is the case's scenario forward, not a quote we have obtained from a bank. Covered interest parity, using spot of 1.0990, a USD rate of 4.51% and a EUR rate of 2.995%, implies 1.1073. The gap is 0.0632 USD per EUR (5.71%), or about $398,211 on our receivable.

**What explains it.** The most likely explanation is that the scenario forward is out of date relative to our market inputs. Our model specification started with a placeholder spot of 1.1609, chosen to be consistent with 1.1705. We have since updated spot to 1.0990 and left the forward unchanged. Holding the original placeholder interest rates, the new spot alone would imply a forward of about 1.1081, which accounts for nearly all of the gap. Two smaller limits also apply: our interest rates are one-year government yields rather than matched 182-day borrowing and deposit rates, and none of our figures include bid-ask spreads or fees.

**Whether it changes the recommendation.** It changes the condition, and it could change the instrument. We should not budget $7,374,150 until a bank confirms the rate.

- If the firm quote is at or above 1.1073, take the forward.
- If it is below 1.1073, the money-market hedge locks in more, as long as we can borrow euros and invest dollars at close to the modeled rates.
- At a forward near parity, the case for the put improves: it would beat the forward if EUR/USD finished above about 1.1267, roughly 2.5% above spot. I would still choose a certain amount unless we have a firm view that the euro will rise.

## E. Executive justification

- **Cash-flow stability:** The forward fixes the dollar amount we receive in 182 days, whatever the euro does.
- **Budget certainty:** We can plan around one number. A 5% euro decline would otherwise cost $346,185.
- **Liquidity:** The forward requires no borrowing and no upfront premium, although the bank may count it against our credit line. The money-market hedge uses borrowing capacity.
- **Optionality:** We give up gains above the forward rate. I consider that acceptable because protecting the budget matters more than speculating on the euro.
- **Premium cost:** The put costs $122,220 up front. The forward has no separate premium.

## Next steps

1. Request a firm 182-day forward quote, matched to the expected payment date.
2. Compare it with 1.1073, after confirming our actual euro borrowing and dollar investment rates.
3. Execute the chosen hedge and confirm the payment timing with the customer, since a late payment would leave the hedge mismatched.
