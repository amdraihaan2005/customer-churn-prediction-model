
phase 1:
1. uni, bi, multivariate analysis
2. multi-feature interaction analysis

phase 2:
1. statistical aggregation
2. outlier assessment


why statistical aggregation? 
    > to identify exact statistical values of our investigation and findings from phase 1.


1. pivot tables:
    > this only works when the crossed feature values (male/female, france/germany/spain) are categorical or discrete in nature. not continuous and have large number of values.

    our features so far:
        1. Age                 - CONTINUOUS  (75 values - 18y to 92y)
        2. Balance             - CONTINUOUS  (random balances - $0 to $200)

        3. Geography           - CATEGORICAL (3 values - France, Germany, Spain)
        4. Gender              - CATEGORICAL (2 values - Male, Female)
        5. IsActiveMember      - CATEGORICAL (2 values - 0, 1)
        6. NumOfProducts       - CATEGORICAL (4 values - 1, 2, 3, 4)

    > to use age and balance, we need to bin the values into categories:
        > age: (min-40), (40-60), (60+)
        > balance: ($0), ($1-$100k), ($100k-$150k), ($150k+)

---------------------------------------

PAIRINGS:
    1. Germany Churn Investigation:
        1. Geography + Age -------> BIN AGE
        2. Geography + Gender
        3. Geography + IsActiveMember	
        4. Geography + NumOfProducts	
        5. Geography + Balance	-----------> BIN BALANCE
    
    2. Female Churn Investigation:
        6. Gender + Age ------------> BIN AGE
        7. Gender + IsActiveMember

    3. Inactive Member Churn Investigation:
        8. IsActiveMember + Age ---------> BIN AGE
        9. IsActiveMember + Balance ------> BIN BALANCE (USE MEDIAN COMPARISON INSTEAD - grouped aggregation)
        10. IsActiveMember + NumOfProducts
    
    4. Old Age Churn Investigation:
        11. Age + Balance -------> BIN BOTH AGE & BALANCE 
    
    5. Product Fatigue Churn Investigation:
        12. NumOfProducts + Balance ---------> BIN BALANCE (1 grouped aggregation for median balance, 1 calculation for % of $0 balance customers and other balance categories)

---------------------------------------------

BUILDING COMPOUND RISK PROFILES:

Pairings help us find numerical statistics for 2-way numbers and give us the churn percentage.
> 3-way tables help us build more compound risk profiles and identify critical areas of interest to prioritize first.

our features so far:
        1. Age                 - CONTINUOUS  
        2. Balance             - CONTINUOUS  

        3. Geography           - CATEGORICAL 
        4. Gender              - CATEGORICAL 
        5. IsActiveMember      - CATEGORICAL 
        6. NumOfProducts       - CATEGORICAL 

> all possible combinations are unnecessary and redundant. we only need to get 3-feature combinations such that we get complex target profiles from them.
    > REDUNDANT AND INEFFICIENT FEATURES NOT TO CONSIDER:
        > NumOfProducts: we know that 3-4 products have a high churn rate so that feature is already pinpointed as a 
                        flaw and is supposed to be fixed.
        >



TOP RISK FACTORS SO FAR FROM INVESTIGATION:
    1. Germany
    2. Female
    3. Inactive
    4. Age (40y-60y) -------------> already conclusive. age is not a reason for any of the churn driving. 
    5. NumOfProducts (3-4)  ------> already conclusive. has to be fixed regardless.
    6. Balance ($100k-$150k)


> The bank needs specific business recommendations to these identified risks:
        1. Whom do we target first?
            > Geography × Gender × IsActiveMember -------> Germany, Female, Inactive Members

        2. How much money are we losing?
            > Geography x Gender x Balance --------------> Germany, Female, High Net Worth

        3. What do we need to fix mainly?
            > Geography × IsActiveMember × Balance ------> Germany, Inactive, High Net Worth


--------------------------------------------

Final 3-way Pairs:
    1. Geography × Gender × IsActiveMember
    2. Geography x Gender x Balance
    3. Geography × IsActiveMember × Balance


    





