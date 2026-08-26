
OUTLIER ASSESSMENT: 
    > two main outlier possibilities:
        > data corruption: incorrect data like impossible age number (200 year old) or balance (-$5000 dollars). 
            > if the number of such cases is small (e.g., < 0.1%), removing them is the best bet.
        > natural but extreme values: eg: 99 year old customer, or customer with $500k balance. 
            > these values are correct in nature, but since they're rare, they can skew the model. for now we keep them and remove them later if needed.
    
-------------------------------------------------------------------------------------

1. FEATURE AUDIT: what gets kept or skipped?

    1. Geography
    2. Gender
    3. Age
    4. Balance
    5. NumOfProducts
    6. IsActiveMember
    7. Exited
    8. Age_Group		(18-40, 41-60, 60+)
    9. Balance_Group	($0, $1-100k, $100k-150k, $150k+)

    out of these 9: outliers are only logically possible in age and balance.

------------------------------------------------------------------------------------

1. STEP 1: MATHEMATICAL AUDIT                                  
    > Calculate Q1, Q3, IQR, Lower/Upper Bounds for Age & Balance:

        > AGE:
            > Q1: 32.0y | Q3: 44.0y | IQR: 12.0y
            > Statistical Bounds: [14.0y to 62.0y]
            > Outliers: 359 Senior Citizen accounts aged 63y to 92y. 

        > BALANCE:
            > Q1: $0.0 | Q3: $127.6k | IQR: $127.6k
            > Statistical Bounds: [-$191.5k to $319.1k]
            > Finding: Zero balance outliers detected. 100% of customer balances fall within natural mathematical bounds.


-------------------------------------------------------------------------------------

2. BEHAVIOURAL ANALYSIS OF OUTLIERS:
    1. The Senior Citizen Polarization (> 62y):
        > Normal Population (9,641 customers) Churn Rate  : 20.4%
        > Outlier Population (359 customers) Churn Rate: 20.3%
        > Identical churn rate.

-------------------------------------------------------------------------------------

3. MULTIVARIATE INTERACTION OF OUTLIERS:
    > BUT when split by Activity Status:
        - Active Seniors (300 customers): 
            > 5.0% churn (France), 8.9% churn (Spain) -> Super loyal.
        - Inactive Seniors (59 customers): 
            > 82.6% churn (France), 77.3% churn (Germany) -> Extreme flight risk.
    
    > If an elderly customer is active, they almost never leave (5% churn). But if an elderly customer becomes inactive, they are almost guaranteed to leave or close their account (80%+ churn).

--------------------------------------------------------------------------------------

FINAL DECISION:

> Data Integrity Check: ZERO data corruption detected. All ages (18–92y) and balances ($0–$250k) are highly realistic human records.

> Action: KEEP 100% OF OUTLIERS INTACT.

> Rationale: 
    - Dropping the 359 senior outliers would erase the critical predictive signal that "Inactive Seniors have an 80%+ churn rate".

    - Because we will likely use tree-based machine learning algorithms (like XGBoost, Random Forest, or LightGBM), they are naturally immune to outlier scaling and will isolate these seniors into pure decision branches perfectly.
    
     

    
