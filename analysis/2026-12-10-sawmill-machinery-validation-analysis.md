# Stage 5 Validation Analysis: Sawmill-Machinery Hedge

## 1. Prompt

The exact prompt used for the November 27 run was not saved. The raw output below is from that run.

## 2. Raw output

[Full LLM output](stage5-raw-llm-output.md)

## 3. Comparison table

All figures are in USD. Difference = LLM minus workbook. S_T is in USD per EUR.

| Strategy | S_T | LLM | Workbook | Difference | Diagnosis |
|---|---:|---:|---:|---:|---|
| Forward | 1.04405 | 7,374,150.00 | 7,374,150.00 | 0.00 | Match; no error. |
| Forward | 1.09900 | 7,374,150.00 | 7,374,150.00 | 0.00 | Match; no error. |
| Forward | 1.15395 | 7,374,150.00 | 7,374,150.00 | 0.00 | Match; no error. |
| Money market | 1.04405 | 6,975,938.80 | 6,975,938.80 | 0.00 | Match; no error. |
| Money market | 1.09900 | 6,975,938.80 | 6,975,938.80 | 0.00 | Match; no error. |
| Money market | 1.15395 | 6,975,938.80 | 6,975,938.80 | 0.00 | Match; no error. |
| Put | 1.04405 | 6,801,480.00 | 6,801,480.00 | 0.00 | Match; no error. |
| Put | 1.09900 | 6,801,480.00 | 6,801,480.00 | 0.00 | Match; no error. |
| Put | 1.15395 | 7,147,665.00 | 7,147,665.00 | 0.00 | Match; no error. |
| Call (payable variant, net payoff) | 1.04405 | Not computed | -186,480.00 | n/a | LLM omission; spec was unclear on the call's role. |
| Call (payable variant, net payoff) | 1.09900 | Not computed | -186,480.00 | n/a | LLM omission; spec was unclear on the call's role. |
| Call (payable variant, net payoff) | 1.15395 | Not computed | 159,705.00 | n/a | LLM omission; spec was unclear on the call's role. |
| Unhedged | 1.04405 | 6,577,515.00 | 6,577,515.00 | 0.00 | Match; no error. |
| Unhedged | 1.09900 | 6,923,700.00 | 6,923,700.00 | 0.00 | Match; no error. |
| Unhedged | 1.15395 | 7,269,885.00 | 7,269,885.00 | 0.00 | Match; no error. |

## 4. Hand verification

Recomputed step by step outside Excel, with AI assistance.

Inputs: FC_AMT = EUR 6,300,000; S0_in = 1.0990; F0_in = 1.1705; R_USD = 0.0451; R_FC = 0.02995; T_DAYS = 182; K_PUT = 1.0990; PREM_PUT = 0.0194.

| Outcome | Formula | My arithmetic | My result | Workbook | Match? |
|---|---|---|---:|---:|---|
| Forward proceeds | FC_AMT × F0_in | 6,300,000 × 1.1705 | 7,374,150.00 | 7,374,150.00 | Yes |
| MM step 1: borrow EUR | FC_AMT / (1 + R_FC × T_DAYS / 360) | 6,300,000 / (1 + 0.02995 × 182 / 360) = 6,300,000 / 1.01514139 | EUR 6,206,032.06 | EUR 6,206,032.06 | Yes |
| MM step 2: convert to USD | Borrowed_EUR × S0_in | 6,206,032.06 × 1.0990 | 6,820,429.23 | 6,820,429.23 | Yes |
| MM step 3: invest USD | USD_Today × (1 + R_USD × T_DAYS / 360) | 6,820,429.23 × (1 + 0.0451 × 182 / 360) = 6,820,429.23 × 1.02280056 | 6,975,938.80 | 6,975,938.80 | Yes |
| Put at S_T = 1.04405 | FC_AMT × MAX(S_T, K_PUT) − FC_AMT × PREM_PUT | MAX(1.04405, 1.0990) = 1.0990; 6,923,700 − 122,220 | 6,801,480.00 | 6,801,480.00 | Yes |

## 5. Spec retrospective

**What the LLM got wrong or had to guess.** Its figures for the forward, money-market hedge, put and unhedged position matched my workbook. The gaps were elsewhere. It did not calculate the call payoff, even though my spec lists `CALL_NET` as an output. It also had to work out that the Stage 4 inputs replaced my placeholders, and that my expected results no longer applied. Finally, it had to decide for itself what a failed parity check meant for the recommendation.

**Which gaps in my spec caused it.**

- **The call's role was unclear.** My problem statement lists four strategies without the call, and I describe the call as a payable variant. Later sections still require its payoff. A reader could reasonably treat it as optional.
- **Placeholder results were written as expectations.** My spec gives expected proceeds, a parity result and a winner pattern based on a spot of 1.1609. At 1.0990, the forward wins every scenario and the money-market hedge is $398,211 below it. Those statements became stale as soon as the market data changed.
- **There was no rule for a parity failure.** I said the forward and money-market proceeds should agree within 0.05%, but not what to do if they did not.
- **There was no decision rule.** The spec labels the strategy with the highest proceeds as the winner. It does not say how to weigh certainty, an unverified quote, borrowing capacity or premium cost.

**What version 2 of the spec would say.**

1. Calculate `CALL_NET` at every `S_T` and report it separately, excluded from the receivable ranking.
2. Stage 4 market data overrides all placeholders. Expected values based on placeholders are regression tests only.
3. If parity fails, keep the inputs unchanged, report the gap as a rate and in USD, explain likely causes and require a firm bank quote before execution.
4. Recommend based on budget certainty first. Choose the forward if the firm quote is at least the money-market effective rate; otherwise use the money-market hedge.
