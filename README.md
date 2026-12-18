# Fare audit • which receipts deserve a second look?

Rank completed trips by absolute difference between fare and the expected fare for similar mileage, hour, weekday and taxi colour. Exclude tips, tolls and total paid from predictors. The fixed review budget is 12 receipts.

A JFK to JFK record lists 1.8 miles and a $69.06 fare against a $10.90 estimate. Ask for the original meter record and tariff code. A flat fare or incorrect mileage could explain the gap. Never use the estimate to accuse a driver or issue a refund.

[Review queue](fares/review.csv) · [SQL audit](fares/audit.csv). A lower prediction error does not establish anomaly detection accuracy. Collect confirmed discrepancies per 12 reviews and compare with random sampling before expanding.

Use Python 3.12 in a fresh virtual environment. Run from the repository root. Network access is needed on first run. Rebuilding overwrites generated reports. Save edited reviews separately.

```bash
python -m pip install -r requirements.txt
python run.py
python checks.py
python render.py
```

[Taxi source](https://github.com/mwaskom/seaborn-data/blob/master/taxis.csv)

The taxi sample has 6,433 rows. Keep positive fares and distances with durations above zero and at most three hours. Train on 5,013 trips completed before 25 March 2019 and evaluate on 1,369 later pickups. Distance is recorded after the trip, so these are retrospective audits. Compare with median fare or time by taxi colour and rounded mileage, capped at 20 miles for grouping.

A seeded 80-tree random forest uses a minimum of six observations per leaf. SQL reconciles predictions by six-hour shift. Positive gaps mean actual exceeded estimate. These single temporal splits need rolling validation before rollout. Review decisions are human annotations, never automatic overrides.

Open dashboard.html locally. Export decisions before closing the tab. Historical public data only. See scores.csv for mean absolute errors in USD.
