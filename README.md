# Will the Customer Accept the Coupon?

A look at what makes a driver say yes to a coupon for a nearby bar or coffee house.

**Full analysis (code, charts and statistics):** [coupon_analysis.ipynb](coupon_analysis.ipynb)

## The question

Imagine a coupon for a nearby business pops up on your phone while you drive. Do you take the detour? This project uses survey data (from the UCI Machine Learning Repository, collected on Amazon Mechanical Turk) where people were shown different driving situations and asked if they would accept the coupon. The goal is to find out what separates the drivers who accept from those who do not.

## The short answer

**Drivers accept coupons for places they already go to.** Habit is the biggest factor by far. The situation (time of day, who is in the car, how long the coupon lasts) matters too, but less.

## Key findings

- **About 57% of all coupons were accepted.** Bar coupons were accepted less often (41%) and coffee house coupons about half the time (50%).
- **Bar coupons:** drivers who go to bars more than once a month accepted about 70% of the time. Everyone else accepted about 30%. Age, passengers and job made little difference once bar habit is taken into account.
- **Coffee house coupons:**
  - Drivers who visit coffee houses more than once a month accepted about 66% of the time. Drivers who never go accepted only about 18%.
  - A coupon good for one day was accepted more often than one that expired in 2 hours (58% vs. 43%).
  - Drivers with no urgent place to be accepted more (58%) than drivers heading to work (44%) or home (36%).
  - Mid-morning (10AM) was the best time (63%). Evening coupons did worst (about 41%).
  - Having friends or a partner in the car raised acceptance compared with driving alone.
- **Things that did not matter much:** weather, gender and whether the driver has children.

![Bar coupon acceptance](images/bar_acceptance.png)

![Coffee coupon acceptance by situation](images/coffee_situation.png)

## Recommendations

1. **Send coupons to people who already visit that kind of place.** That is where acceptance is highest.
2. **Give coffee coupons a longer deadline** (one day rather than 2 hours).
3. **Time coffee coupons for relaxed moments**, such as mid-morning or when the driver has no urgent destination, and avoid the evening commute.
4. **Do not count on bar coupons to win over people who do not go to bars.** A different offer is needed to reach new customers.

## Next steps

- Look at the other coupon types (carry out and cheaper restaurants were accepted 71% to 74% of the time) to see why they work so well.
- Build a simple model that scores how likely a driver is to accept a coupon before it is sent.
- Run a small real-world test of 2-hour vs. 1-day coupons. This survey asks what people say they would do, not what they did.

**Limits:** the data is from an online survey, some groups are small, and these results show links, not proof of cause.

## About the data

12,684 survey responses (12,007 after cleaning: one nearly empty column was dropped, along with duplicate rows and a small number of rows missing a habit answer). Each row is one driving situation. `Y = 1` means the driver accepted the coupon (right away or later) and `Y = 0` means they did not.

## Files

| File | What it is |
| --- | --- |
| `coupon_analysis.ipynb` | The full analysis with code, charts and statistical tests |
| `data/coupons.csv` | The survey data |
| `images/` | Charts used in this README |

## How to run it yourself

```
pip install pandas numpy matplotlib seaborn scipy jupyter
jupyter notebook coupon_analysis.ipynb
```
Run the notebook from the repository folder so it can find `data/coupons.csv`.
