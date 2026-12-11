# CodeAlpha_EDA
**CodeAlpha Data Analytics Internship — Task 2: Exploratory Data Analysis**

EDA of **6,433 NYC yellow and green taxi trips (March 2019)** — notebook: `EDA_NYC_Taxi.ipynb`

## Questions explored
1. What is the structure of the data (variables, types, size)?
2. Are there missing, duplicate or impossible values?
3. When are taxis busiest?
4. How strongly does distance drive the fare?
5. Do card payers tip more than cash payers? (Mann-Whitney U test)
6. How do yellow and green cabs differ?
7. Which trips are outliers?

## Key findings
- Demand peaks at **6–7 PM** and on **Fridays/Saturdays**; 4–5 AM is the quietest time.
- Distance and fare are strongly correlated (**r ≈ 0.92**).
- **Data issue found:** every cash trip has a tip of exactly 0, so cash tips are *not recorded* — tip analysis is only valid for card trips.
- Yellow cabs make ~85% of trips and mostly pick up in Manhattan; ~70% of green-cab pickups are in Brooklyn, Queens and the Bronx.
- ~9% of fares are outliers, and over half of them are airport trips (real rides, kept in the data).
- Small quality problems: ~0.7% missing payment/zone values, 0 km trips, 0-passenger trips and 0-minute trips (flagged, 146 rows).

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy

## How to run
```bash
pip install -r requirements.txt
jupyter notebook EDA_NYC_Taxi.ipynb
```
Charts are saved in `images/`. Dataset source: seaborn sample datasets (`taxis`).
