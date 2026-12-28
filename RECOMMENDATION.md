# Recommendation

**Target the top 20% of customers ranked by predicted uplift, as a controlled pilot.**

## Evidence (held-out customers)
| Targeting | uplift@20% |
|---|---|
| Random | 4.5 points |
| T-learner | 8.0 points (range 5.3 to 11.1) |
| S-learner | 7.8 points (range 4.8 to 10.5) |

The two models are too close to separate. The figures below use the T-learner.

## Expected gain per 100,000 customers
| Item | Value |
|---|---|
| Customers targeted | 20,000 |
| Extra visitors | about 1,609 |
| Net gain | about Rs 17.4 lakh |

## Assumptions (invented, not from the data)
- Rs 1,500 value per extra visitor.
- Rs 200 cost for each targeted customer who visits and uses the offer.

The plan breaks even if an extra visitor is worth about Rs 418, or if the offer costs about Rs 718 per use.

## Risks
- A visit is not a sale or a retained customer, so the value per visitor may be much lower.
- The data tested an email, not a discount. A discount may behave differently.
- The same held-out set was used to pick the model and score it, so the result may be optimistic.

## Next step
Run a pilot with a real discount: target part of the top 20%, keep a random control group, and measure purchases and repeat purchases before scaling up.
