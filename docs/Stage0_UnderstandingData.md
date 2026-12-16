# STAGE 0: Understanding the SPARKOV fraud detection dataset

1. Missing Values in the Dataset:
    - Training = 0
    - Testing = 0

2. Duplicates in the Dataset:
    - Training = 0
    - Testing = 0

3. Temporal Range:
    - Training Data: Jan 2019 to June 2020 (1296675 entries)
    - Testing Data: June 2020 to Dec 2020 (555719 entries)
    This is a temporal split, meaning it's a time series forecasting scenario. Helpful here to use historical data to make predictions for future transactions.

4. Overall Fraud Rate:
    - 0.579%

5. Monthly Fraud Rate:

         fraud_rate_pct   count
month                          
2019-01        0.963351   52525
2019-02        1.036779   49866
2019-03        0.696373   70939
2019-04        0.552308   68078
2019-05        0.562510   72532
2019-06        0.411322   86064
2019-07        0.382235   86596
2019-08        0.437276   87359
2019-09        0.591632   70652
2019-10        0.660287   68758
2019-11        0.550972   70421
2019-12        0.419680  141060
2020-01        0.657063   52202
2020-02        0.703061   47791
2020-03        0.609472   72850
2020-04        0.451474   66892
2020-05        0.708876   74343
2020-06        0.578385   57747

What does this mean? 
- No use for fraud rate as a feature, as it varies over time as the model will learn period-specific features that won't be useful, and will end up generalising for the test set (a form of temporal leakage)
- PR-AUC, Precision varies monthly so additionally reporting performance by month is important.
- It is important to split the data accordingly as fraud rate is high initially so random splitting will end up not being accurate and making the validation metrics look good. "Time-aware" split is necessary.

6. Cardholder Overlap:

Train unique cards: 983
Test unique cards: 924
Overlap: 908
Test cards seen in train: 98.27%

What does this mean?
- Cards in the testing data have history as there is a major overlap with the training data.
- 1.73% of cards are not present in the training data, need to account for this with some sort of fallback values in preprocessing
- Point-in-time feature or expanding window computation like number of transactions by this card in the past 7 days (before current transaction) or time since this card's last transaction or this card's avg amoutn in the past 30 days.

TAKEAWAY! Start with transaction level features for baseline model and then add historical point-in-time features.