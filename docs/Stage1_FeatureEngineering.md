# Stage 1: Feature Engineering

1. Dropped columns that are not useful for generalisation such as 'first', 'last', 'gender', 'street', 'city', 'state', 'zip', 'job', 'trans_num', 'unix_time'
- Columns left:
Unnamed: 0
trans_date_trans_time
cc_num
merchant
category
amt
lat
long
city_pop
dob
merch_lat
merch_long
is_fraud

Number of columns remaining after dropping = 13

2. Features created using existing features:
- log_amt: compresses long-tail amount distribution to prevent the outliers from overshadowing all the other values instead of retaining extremely large values
- hour: extracted from trans_date_trans_time, hourly fraud rate is informational
- dayofweek: weekend vs weekday transaction patterns
- age: age of the cardholder, uses transaction time - dob, to see which age group is more commonly committing fraud
- distance: found using the Haversine distance between the cardholder and merchant
- category encoded: unique integer assigned to every category, to see merchant category risk

3. Sanity Checks:
- 0 missing values in features
- 14 categories encoded
- reasonable age range
- reasonable distance

4. Lastly outputs were saved in .parquet files
