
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

    THEREFORE: among all the 6 issues, we remove numofproducts coz its an evident universal issue that needs to be fixed regardless of other demographics. 
    
        1. Germany
        2. Female Customers
        3. Inactive Members
        4. High Net Worth Customers
        5. Middle-Aged Customers

> we know germany is our main issue right now.
    > within germany, we know that females are the main reason for churn.
        > within females, we know that median age of churned females is ~45 years. so its middle-age females churning. 
        > within females, we know that ~30% of inactive churn and ~20% of active churn.
            
            > within females (both active and inactive), balance doesnt really matter coz we have to focus on the whole female demographic. BUT we know that high balance middle-aged females mostly churning.
            > out of inactive and active members, churned ones almost always higher balance compared to stayed ones.

THEREFORE:
1. Whom do we target first?
    > Geography × Gender × IsActiveMember -------> Germany, Female, Inactive Members

    we isolated 1,2,3 together to identify statistics. these two features are left to be investigated:
    4. High Net Worth Customers
    5. Middle-Aged Customers



> how do we investigate them? we make another 3-way table to analyze our potential loss from the target demographic.
2. How much money are we losing from each target demographic?
    > Geography x Gender x Balance --------------> Germany, Female, High Net Worth

    BUT THEN:
    > balance is also involved in another context. active and inactive members. we need to identify if activity and balance are related in any way based on our earlier finding:
        ------> regardless of active/inactive status, customers who churn have higher balance than those who stay.

        so we know that the bank loses high-wealth customers a lot.
        The question it raises is: does making someone Active actually help if they're wealthy?

        If engagement campaigns don't work on wealthy customers, the bank needs a completely different strategy (such as Wealth Management/Senior Citizen support etc).

        This creates Table 3: Geography × IsActiveMember × Balance_Group
        ----> "CAN the bank save wealthy customers through engagement, or is engagement useless for the rich?"

3. What do we need to fix mainly?
    > Geography × IsActiveMember × Balance ------> Germany, Inactive, High Net Worth

---------------------------------------------------------------------------------------------------------

we isolated 4 as well. only Age (Middle-Aged customers) are left.
5. Middle-Aged Customers

> we already know age doesnt really matter. but then from "FA4 Old Age Churn Investigation" we figured out that the danger zones for churn are 40y-60y and $100k-$150k.

so for this alone, we create a 2-way Pivot Table: 
> Age_Group × Balance_Group.

we need to extract concrete numbers to prove our claim and identify our potential upside from rectifying our identified issues.

-----------------------------------------------------------------------------------------------

FINAL 2-WAY (12) PIVOT TABLES:

1. Germany Churn Investigation:
    1. Geography + Age 
    2. Geography + Gender
    3. Geography + IsActiveMember	
    4. Geography + NumOfProducts	
    5. Geography + Balance
    
2. Female Churn Investigation:
    6. Gender + Age
    7. Gender + IsActiveMember
    8. IsActiveMember + Age 
    9. IsActiveMember + Balance
    10. IsActiveMember + NumOfProducts

3. Inactive Member Churn Investigation:
    11. IsActiveMember + Age
    12. IsActiveMember + Balance 
    13. IsActiveMember + NumOfProducts
    
4. Old Age Churn Investigation:
    14. Age + Balance
    
5. Product Fatigue Churn Investigation:
    12. (a) NumOfProducts + Median Balance
    12. (b) NumOfProducts + % of customers with 0 Balance

-----------------------------------
FINAL 3-WAY (3) PIVOT TABLES

6. Final 3-way Pairs:
    1. Geography × Gender × IsActiveMember
    2. Geography x Gender x Balance
    3. Geography × IsActiveMember × Balance

---------------------------------------------------------------------------------------------------

MOST IMPORTANT ONES FROM ASSESSMENT:
    
1. Final 3-way Pairs:
    1. Geography × Gender × IsActiveMember
    2. Geography x Gender x Balance
    3. Geography × IsActiveMember × Balance

2. Final 2-way Pairs:
    1. Age x Balance

------------------------------------------------------------------------------------------------------

FINDINGS:

1. Germany Churn Investigation:
    > unnecessary coz we know priority 1 is germany throughout. priority 2 is france/spain.

2. Female Churn Investigation:
    > unnecessary coz we know priority 1 is females overall. priority 2 is male.

3. Inactive Member Churn Investigation:
    > unnecessary coz we know priority 1 is re-engaging with inactive members below 40y with proper engagement
    and priority 2 is engaging with inactive members above 40y with focused services.

    > if active members churn then we know that the obvious issue is service quality / product misalignment / appeal.
    
4. Old Age Churn Investigation: NECESSARY
    > 0 balance:
        > below 40: 6.8% ----> NATURAL.
        > 40-60: 30% --------------> ABNORMAL.
        > 60 above: 14.4% ----------------> CAN BE IMPROVED.

        > if the balance is 0, they are not using our services at all. we have to reactivate them.
            > reactivate 40-60y category through proper engagement activities/wealth management services.
            > improve inactive members above 60y by offering senior-specific services.

    > $1-100k balance:
        > below 40: 9.2% ------> NATURAL.  
        > 40-60: 39.7% ---------------> ABNORMAL. 
        > 60 above: 30.3% ------------> ABNORMAL.

        > 40y+ customers in general churn a lot. we have to analyze this balance category's needs and restrategize.
        
    > $100k-$150k balance:
        > below 40: 14.2% ------> CAN BE IMPROVED.
        > 40-60: 46.9% ------------------------------> CRITICAL.
        > 60 above: 33.7% ------> ABNORMAL. 

        > 40-60y customers are high-net and churn at 50%. their needs has to be analyzed specifically and restrategize through wealth-management or other queries.
        > 60y+ high-net customers also churn at 33% which is abnormal. analyze and restrategize bank's services.
        
    > $150k+ balance:
        > below 40: 13.7% ------> CAN BE IMPROVED.
        > 40-60: 42.3% ------------------------------> CRITICAL.
        > 60 above: 16.2% ------> CAN BE IMPROVED.

        > 40-60y high-net customers churn at 42% which is critical. analyze their needs and restrategize through wealth management or other queries.
        > below 40 and 60+ high-net customers churn at 13-16% which can be significantly improved through further analaysis and improvement. analyze their queries and needs and personalize the services towards them.

5. Product Fatigue Investigation: NECESSARY

12. (a) NumOfProducts x Median Balance: (median means more than 50% have that)
    (b) NumOfProducts → % of Customers with $0 Balance
    
    > 1 product:
        > stayed median bal :   $1,12,690
        > churned median bal:   $1,10,023 ---> (27.7% churn)
        > 0 balance accounts: 17.8%
        
        > 1 in 4 customers leave the bank. since they hold only one account there is no transferring difficulty and they leave easily.
    
    > 2 product:
        > stayed median bal :   $0
        > churned median bal:   $1,09,006 ---> (7.6% churn)
        > 0 balance accounts: 56.6%

        > half of them are $0 balance accounts.  
        > all non-0 balance 2-product customers are wealthy and they 100% churn.
    
    > 3 product:
        > stayed median bal: $0 
        > churned median bal: 1,06,656 ---> (82.7% churn)
        > 0 balance accounts: 36.8% 

        > stayed-3 product customers are 0 balance accounts only.
        > all non-0 balance 3-product customers are wealthy and they 100% churn. 
        > overselling alienates customers and they get overwhelmed and leave.
    
    > 4 product:
        > stayed median bal: NaN
        > churned median bal: 1,16,808 ---> (100% churn)
        > 0 balance accounts: 23.3%

        > There are NO customers who have 4 products and stayed. all of them are wealthy and churned.
        > 0% retention. every wealthy customer just left.

---------------------------------------------------------------------------------------------

FURTHER ANALYSIS INTO 1 PRODUCT AND 2 PRODUCT CUSTOMERS:

1. 0 BALANCE ANALYSIS:
    > 1 product + 0-Bal: 37.3% churn (High risk: empty, uncommitted, abandoned accounts)
    > 2 product + 0-bal: 3.3% churn (Safe: empty but stable)
    
    > upgrading a 1-prod customer to 2-product reduces churn risk by 91%

2. GERMANY AND 0 BALANCE:
    > Germany has zero 0-bal customers.
    > 1 product + non-0 bal: 42.8% churn (Hemorrhaging wealthy single-account Germans)
    > 2 product + non-0 bal: 12.1% churn (Only 1 in 8 wealthy Germans churn)

    > its main churn is driven by 1-product customers. 
    > #1 PRIORITY is upselling germans to 2-products especially fix the product catalogue+ service to ensure female satisfaction.

3. INACTIVITY AND BALANCE:
    > Inactive + 1-Prod + 0-Bal: 47.1% churn (Worst Cohort)
    > Active + 2-prod + 0-Bal: 2.2 churn (Best Cohort)
    > Active + 2-prod + Funded: 9.9% churn (Safest Funded Tier)

> STRATEGIC RECOMMENDATIONS:
    > 1. Never leave a customer on 1 product. Cross-sell a 2nd product immediately across all regions.
    > 2. Germany must focus its entire marketing budget on moving 1-product customers to 2 products especially fix female-dissatisfaction.
    > 3. Cap retail cross-selling at 2 products (3+ triggers product fatigue and 80%+ churn).

--------------------------------------------------------------------------------------------

3-WAY TABLES ANALYSIS:

1. Geography x Gender x IsActiveMember:
    > Worst Cohort: German + Female + Inactive = 44.6% Churn 
    > Safest Cohort: Spanish + Male + Active = 8.5% Churn

    > Germany branch is broken at a foundational level, but inactive females are the bleeding age since all of them are wealthy.

2. Geography × Gender × Balance_Group:
    > Highest Financial Exposure: German Females in $100k-$150k bracket (43.8% Churn)
    > Second Highest Financial Exposure: Spanish Females with >$150k (36.5% Churn)
    
    > Almost everywhere and every wealth bracket, females churn significantly higher than males. 

3. Geography x IsActiveMember x NumOfProducts:
    > Does making a wealthy customer "Active" actually save them from churning?
        > YES.

        > Germany ($100k-$150k): Inactive Churn is 48.8% whereas Active Churn is 29%
        > France (>$150k): Inactive Churn is 32.3% whereas Active Churn is 15.3%
    
    > Engagement Campaigns WORK. Transitioning them to active status slashes their churn rate by almost half.

> STRATEGIC RECOMMENDATIONS:
    > 1. Launch a highly targeted retention campaign aimed specifically at German Females with $100k-$150k balances. They are the single largest source of capital flight.
    > 2. Re-evaluate the Wealth Management product offerings to ensure they appeal to female demographics, as high-net-worth women are leaving at much higher rates than high-net-worth men.
    > 3. Aggressively push engagement campaigns (app logins, transaction bonuses) to wealthy inactive customers, as the data proves that activity cuts their flight risk in half.


