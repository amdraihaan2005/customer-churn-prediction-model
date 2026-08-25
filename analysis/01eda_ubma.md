UNIVARIATE ANALYSIS (ANALYSE ALL INDEPENDENT FEATURES):

1. delete RowNumber, CustomerID, Surname. (NOT RELEVANT)
2. divide data columns into numerical features and categorical features.

3. Target variable - Exited (0 - Stayed or 1 - Churned)

    Numerical - CreditScore, Age, Balance, EstimatedSalary
        1. CreditScore: Roughly normal distribution, centered around ~650. No major skew or outliers.
        2. Age: Right-skewed. Most customers are between 25–45 years old. Some older customers (60+) exist but are rare.
        3. Balance: Bimodal distribution — ~3,500 customers have exactly $0 balance, and the rest are normally distributed around ~$120K. Two distinct customer groups.
        4. EstimatedSalary: Almost perfectly uniform distribution across the full range ($11 to $200K). No pattern at all — every salary bracket has roughly the same number of customers.

    Categorical - Geography, Gender, HasCrCard, IsActiveMember, Exited, NumOfProducts, Tenure
        5. Geography: France dominates (~50%), Germany and Spain each ~25%.
        6. Gender: Roughly equal split (Male ~55%, Female ~45%).
        7. HasCrCard: ~70% have a credit card, ~30% don't.
        8. IsActiveMember: Nearly 50/50 split between active and inactive.
        9. NumOfProducts: Most hold 1 or 2 products. Very few have 3, almost none have 4.
        10. Tenure: Uniformly distributed across 0–10 years. No pattern.

OUTCOME: Exited is imbalanced(80/20). Estd salary and Tenure might be noise. (CONFIRM AFTER CHECKING CORRELATION)

--------------------------------------------------------------------------------------------------------------

BIVARIATE ANALYSIS (FEATURE VS TARGET VARIABLE) - NUMERICAL VS EXITED, CATEGORICAL VS EXITED

    NUMERICAL VS EXITED:
        1. age vs exited - The median age of churned customers (~45) is significantly higher than retained customers (~35). Older customers are much more likely to churn. Age is a strong predictor.
        2. balance vs exited - Customers who churn tend to have higher bank balances. A large portion of retained customers have a $0 balance, meaning people with no money in the bank rarely leave.
        3. credit score vs exited - The boxplots are completely identical. Credit score has zero impact on whether a customer stays or leaves.
                        4. estimated salary vs exited - The boxplots are completely identical. Salary has absolutely no predictive power for customer churn.

> OUTCOME: CreditScore and Estimated Salary are noise. can be deleted.

    CATEGORICAL VS EXITED:
        5. geography vs exited - Customers in Germany have a massively higher churn rate (~32%) compared to France and Spain (~15%). GEOGRAPHY IS A STRONG PREDICTOR.
        6. gender vs exited - Female customers are noticeably more likely to churn than male customers. GENDER IS A STRONG PREDICTOR.
                        7. hascrcard vs exited - The proportion of churn is almost identical whether they have a credit card or not. HAS CRCARD HAS ALMOST ZERO IMPACT.
        8. isactivemember vs exited - Inactive members have a staggeringly high churn rate compared to active members. BEING AN INACTIVE MEMBER IS A VERY STRONG PREDICTOR.
        9. numofproducts vs exited - Customers with 2 products are highly loyal. Customers with 1 product have a high churn rate. Customers with 3 or 4 products almost universally churn. NUMBER OF PRODUCTS IS A CRITICAL PREDICTOR.
        10. tenure vs exited - The ratio of churned to retained customers is exactly the same across every single year. TENURE HAS ZERO IMPACT ON CHURN PREDICTION.

> OUTCOME: HasCrcard and Tenure are noise. can be deleted. CONFIRMED 

-----------------------------------------------------------------------------------------------------------

MULTIVARIATE ANALYSIS (CHECK EVERY FEATURE AGAINST EVERY FEATURE):

> Remaining features: 
Numerical - Age, Balance, NumOfProducts, IsActiveMember, Exited
Categorical - Geography, Gender 

    > CORRELATION HEATMAP: 
        1. All features are independent and do not correlate. We can keep all of them.

        2. geography vs balance - Germany and Balance have a strong positive correlation (0.40), while France has a negative correlation (-0.23). GERMAN CUSTOMERS HOLD SIGNIFICANTLY HIGHER CASH BALANCES.
        
        3. balance vs numofproducts - There is a moderate negative correlation (-0.30). CUSTOMERS WITH MORE PRODUCTS TEND TO HAVE LOWER CASH BALANCES.
        
        4. predictors vs target (exited) - 
            - Age (0.29): AGE IS THE STRONGEST POSITIVE PREDICTOR OF CHURN.
            - Geography_Germany (0.17): BEING IN GERMANY POSITIVELY CORRELATES WITH CHURN.
            - IsActiveMember (-0.16): BEING AN ACTIVE MEMBER NEGATIVELY CORRELATES WITH CHURN (ACTIVE MEMBERS STAY).

        > OUTCOME: The bank's highest cash balance customers are in Germany, which is also the demographic most likely to churn. This is a severe business risk.
    
-------------------------------------------------------------------------------------------------------------

Multi-Feature Interaction Analysis: check combinations of features to find compound risk profiles
        
        INSIGHTS SO FAR:
            1. Age -
                    churned median age: ~45 years
                    retained median age: ~35 years
            
            2. Balance - 
                    churned customers balance: slightly above $100k
                    retained customers balance: slightly below $100k ($0 balance customers rarely leave.)
            
            3. Geography - 
                    germany churn rate: ~32%
                    france/spain churn rate: ~15%
                        > GERMANY CHURN RATE IS DOUBLE FRANCE/SPAIN CHURN RATE. THIS IS HIGH PRIORITY.

            4. Gender - 
                    female churn rate: 25%
                    male churn rate: 16%
                    > FEMALE CUSTOMERS ARE MUCH MORE LIKELY TO CHURN THAN MALES. THIS IS HIGH PRIORITY.
            
            5. IsActiveMember - 
                    active member churn rate: 14%
                    inactive member churn rate: 27%
                    > INACTIVE MEMBERS TEND TO CHURN NEARLY TWICE AS OFTEN AS ACTIVE ONES. THIS IS HIGH PRIORITY.
            
            6. NoOfProducts - 
                    1 product churn rate: ~25% -> concerning churn rate
                    2 products churn rate: ~7% -> very loyal customer base
                    3 products churn rate: ~85% -> critical churn rate
                    4 product churn rate: 100% -> everyone leaves
                    > CUSTOMERS WITH 3-4 PRODUCTS ARE MOST LIKELY EXPERIENCING SOME PRODUCT ISSUE. THIS IS HIGH PRIORITY.
                    > CUSTOMERS WITH 1 PRODUCT NEED TO BE UPGRADED TO 2 PRODUCTS TO INCREASE LOYALTY. THIS IS HIGH PRIORITY.

            
            > THOUGHT PROCESS: 
                    > HIGH PRIORITY TARGET GROUPS:
                        1. Old Age customers
                        2. Germany branch
                        3. Female customers
                        4. Inactive Member customers
                        5. products bundling fatigue 
                    
                    > INSIGHTS OBTAINED IN TOTAL:
                        bva - 1. Old customers churn higher than young customers.
                        bva - 2. High Balance Customers churn higher than low balance. $0 balance customers stay.
                        bva - 3. Germany has double the churn rate of France and Spain.
                        bva - 4. Female customers churn significantly higher than male customers.
                        bva - 5. Inactive customers churn nearly twice as often as active ones.
                        bva - 6. Customers with 3-4 products almost always churn. 2 products customer are very loyal.

                        mva - 7. Germany has highest cash balance customers (they also churn the highest.) -----> correlation 0.40
                        mva - 8. more products customers tend to have lower balance ------> correlation -0.30
                        
                        >>> MAJOR BUSINESS RISK SO FAR: Germany has highest balance customers but they churn the highest. (double the rest).


-----------------------------------------------------------------------------------------
            
> FEATURE PAIRING FOR INVESTIGATION:

                    Features (6): Age, Balance, Geography, Gender, IsActiveMember, NoOfProducts
                    
                    1. INVESTIGATE GERMANY:
                        > Why is Germany churning so much? -> Pair it with other reasonable features to analyze.
                            > PAIR 1: Geography + Age:
                                    Q: Is Germany churning because age group is older OR all age groups in germany churn equally?
                                        A: If germany has a lot of older customers then the problem lies specifically with experience of older customers. If younger age groups also churn equally, then theres a wider problem with regards to german office.

                            > PAIR 2: Geography + Gender:
                                    Q: Is Germany churning driven by female customer base or both genders?
                                        A: If its only female customer base then target demographic is identified. if its both then the german branch office itself has a wider customer support issue.
                            
                            > PAIR 3: Geography + IsActiveMember:
                                    Q: Does Germany have a higher inactive customer base compared to France and Spain? 
                                        A: If Germany has a higher inactive customer base, then the focus should be on marketing/engagement campaigns. If the churning involves active members too, then then something deeper within the german office's infraastructure is the issue.

                            > PAIR 4: Geography + NumOfProducts:
                                    Q: Does Germany churn higher because of overselling products or something else?
                                        A: If overselling is the issue, then this implies that German office has a toxic marketing culture which doesnt benefit the company. 
                            
                            > PAIR 5: Geography + Balance:
                                    > 0.4 correlation. has to be prioritized.
                                    Q: Are rich german customers churning or poor german customers churning?
                                        A: If rich germans are leaving then business loses significant profit. if poor germans are leaving then theres an issue with accessibility/basic service level.

                    2. INVESTIGATE FEMALE CHURN:
                        >  Why are female customers churning so much?
                            > PAIR 1: Gender + Age:
                                    Q: Do older females churn specifically or do females of all ages churn equally?
                                        A: If only older females are leaving, then refocus customer service for old-female segment. If not, then the bank's services are generally less appealing to female customers.

                            > PAIR: Gender + Geography: (ALDREADY DONE IN 1st INVESTIGATION)
                            > PAIR: Gender + Balance: -0.01 correlation in matrix. therefore completely independent, skip.

                            > PAIR 2: Gender + IsActiveMember:
                                    Q: Are inactive females the main reason for high female churn? 
                                        A: If inactive females are the main reason for high female churn, then the focus should be on engagement campaigns. If not, then the general female customer base is dissatisfied with the bank's services. 
                                        
                            > PAIR: Gender + NumOfProducts: the feature's pattern is 85-100% churn rate. since the rate is so high, it is essentially a universal pattern for both genders. therefore, pairing won't yield any new insights. SKIP

                    3. INVESTIGATE INACTIVE MEMBER CHURN:
                        > Why are inactive members churning so much? 
                            > PAIR 1: IsActiveMember + Age:
                                    > corr is 0.09 which is kinda high. inactive rate is 27% therefore there is a specific issue. KEEP
                                    Q: is it old inactive members churning highly or is it all inactive members churning?
                                        A: if its old inactive members churn highly then we should repurpose retention strategies towards them or else we should generalise our repurposing strategy for all age groups.
                            
                            > PAIR 2: IsActiveMember + Balance:
                                    > makes logic sense. if inactive and empty account then dead customer. if inactive and rich account then important customer and we should prioritize.
                                    Q: Is it inactive rich customers or inactive poor customers?
                                        A: if its rich customer then it is a critical business loss for us. if its a poor customer, we dont have to worry much except retaining them through simpler strategies.
                            
                            > PAIR: IsActiveMember + Geography (Already done in 1)
                            > PAIR: IsActiveMember + Gender (Already done in 2)

                            > PAIR 3: IsActiveMember + NumOfProducts:
                                    > corr is 0.01 very low, but the feature(numofproducts) is universal 85-100% churn rate. 
                                    > Q: can being active save a 3-4 product customer or will they churn anyway?
                                        A: if active customer with 3-4 products churns then engagement/service is the issue. if inactive customer with 3-4 products churns then the product bundle/service itself is broken which is a critical issue.
                    
                    4. INVESTIGATE OLD AGE CHURN:
                        > Why are old age people churning so much, is there a specific issue?
                            > PAIR 1: Age + Balance:
                                    Q: Is it rich old people or poor old people churning?
                                        A: If it is rich old people churning, then the bank has to focus heavily on wealth management strategies. if its poor old people churning then the bank's services are not appealing to them.
                            
                            > PAIR: Age + NumOfProducts: (-0.03 correlation. doesnt make sense coz we know numofproducts already has an issue and that fixing it will universally improve performance across all age groups.)
                    
                    5. INVESTIGATE PRODUCT FATIGUE:
                        > How are NoOfProducts spread across customer balances and which one of them churned?
                                  

            > INVESTIGATION COMPILATION (12 PAIRINGS ACROSS 5 CLUSTERS):
                    1. Investigated germany churn:
                        1. Geography + Age
                        2. Geography + Gender
                        3. Geography + IsActiveMember
                        4. Geography + NumOfProducts
                        5. Geography + Balance
                            > nothing skipped
                    
                    2. Investigated female churn:
                        6. Gender + Age
                        7. Gender + IsActiveMember
                                        skipped: > gender + numofproducts (if issue for both genders,have to fix product-bundle regardless)
                                                 > gender + balance (we have to retain high-value customers regardless of their gender) 
                                                 > gender + geography (already done in 1)
                    
                    3. Investigated inactive member churn:
                        8. IsActiveMember + Age
                        9. IsActiveMember + Balance
                        10. IsActiveMember + NumOfProducts
                                        skipped: > isactive + gender (already done in 2)
                                                 > isactive + geography (already done in 1)
                    
                    4. Investigate old age churn:
                        11. Age + Balance
                                        skipped: > age + gender (already done in 2)
                                                 > age + isactivemember (already done in 3)
                                                 > age + geography (already done in 1)
                                                 > age + numofproducts (we have to improve product catalog regardless of specific age group)
                    
                    5. Product fatigue churn:
                        12. NumOfProducts + Balance
                                        skipped: > numofproducts + gender (already done in 2)
                                                 > numofproducts + isactivemember (already done in 3)
                                                 > numofproducts + age (already done in 4)
                                                 > numofproducts + geography (already done in 1)
            
            > INVESTIGATION RESULTS:
                    1. Investigated germany churn:
                        1. Geography + Age: median age of churned (~45y) and retained (~35y) is identical across all 3 countries. age is not a factor.

                        2. Geography + Gender: 
                                > both genders churn comparatively higher in germany although females are the highest flight-risk.
                                > female churn rate is highest at ~40% 
                                > male churn rate is at ~30%

                        3. Geography + IsActiveMember:
                            > both active and inactive members churn higher than other 2 countries. 
                                > inactive churn rate for germany is highest at ~40% 
                                > active churn rate is highest at ~25%.

                        4. Geography + NumOfProducts:
                                > customers with 1 product churn highly in all countries but significantly high in germany at ~40%.
                                > customers with 2 products churn moderately in all countries but significantly high in germany at ~15%.
                                > customers with 3 products churn moderately in all countries but significantly high in germany at ~90%.
                                > customers with 4 products churn 100% everywhere.

                        5. Geography + Balance:
                                > france and spain have a massive chunk of $0 customers. germany's entire customer base is wealthy with average balance $150k.
                                > the 32% churn rate is composed of all high net-worth customers 
                                > majority of the high net-worth female customers churn although large number of males churn aswell at close rates.
                    
                        > FINAL VERDICT: German branch has a massive operational failure on all fronts. they are hemorrhaging high-net worth customers which is a heavy business loss for the bank.
                            > age not a factor. 
                            > female, male churn at close rates.
                            > numofproducts doesnt really matter coz compared to france/spain churn rates are significantly higher in germany.
                            > germany is bleeding high net-worth candidates significantly.
                                        
                    
                    2. Investigated female churn:
                        6. Gender + Age: churn rate and median age is identical for men and women so age is not a factor for churn for females. all age category females are churning. age is not a factor for female churn but can be identified is that median age of churn for females is ~45y. 

                        7. Gender + IsActiveMember: 
                                > both female inactive (~40%) and active (~17%) members churn significantly higher compared to males.

                        > FINAL VERDICT: bank has a core issue retaining female customers throughout all age groups. the product/services fail to appeal to the female demographic.   
                    
                    3. Investigated inactive member churn:
                        8. IsActiveMember + Age: churn rate identical for both young and old customer base. age has no relation to inactive member churn.

                        9. IsActiveMember + Balance: 
                                    > inactive exited member balance: ~110k ||| inactive stayed member balance: ~90k
                                    > active exited member balance:   ~110k ||| active stayed member balance: ~90k
                                > regardless of active/inactive status, customers who churn have higher balance than those who stay. 
                                > this implies that the bank fails to retain high value customers (both active and inactive) which is a CRITICAL issue to examine.

                        10. IsActiveMember + NumOfProducts: 
                                    > inactive 1 product churn rate: ~40% ||| active 1 product churn rate: ~20% 
                                    > inactive 2 product churn rate: ~10% ||| active 2 product churn rate: ~5% 
                                    > inactive 3 product churn rate: ~90% ||| active 3 product churn rate: ~80% 
                                    > inactive 4 product churn rate: 100% ||| active 4 product churn rate: 100%

                        > FINAL VERDICT: 3-4 product customers always churn which means product bundles are the biggest issuea and service needs to be improved significantly. minor issue is 1-product customers service also can be improved to retain them so they become loyal and proceed towards high value products.
                    
                    4. Investigate old age churn:
                        11. Age + Balance:
                                    > young age  (<40y): minority churn.
                                    > old-age (40y+): extremely high churn (40y-70y). 
                                    > bank is hemmorhaging high net-worth middle-age customers with net worth over $100k.
                        
                        > FINAL VERDICT: young age customers don't churn, its the middle-aged customers who churn the most and they are also the richest customers which is a massive business loss for the bank.
                    
                    5. Product fatigue churn:
                        12. NumOfProducts + Balance:
                                    > $0 balance customers make up for most of the 2-product categories. that means, upselling 1-prod customers who maybe have a checking account to opening another savings/investment account almost always works and they upgrade.
                                    > $50k-$200k 1 product customers churn highly. moving them to 2 products doesn't change anything as the churn rate is still high. overselling to rich customers pushes them out rather than help the bank retain and add business value.
                        
                        > FINAL VERDICT: For $0 Balance customers, Upselling products is highly recommended and creates massive loyalty. For High Balance customers, Upselling standard products actively triggers churn. Do not upsell standard retail bundles to wealthy clients; route them to premium Wealth Management instead.
            
---------------------------------------------------------------------------------------------------------------------------------------------


            > FINAL MULTI-FEATURE ANALYSIS FINDINGS:
                1. Germany Churn Investigation: 
                        > German branch has a massive operational failure on all fronts. they are hemorrhaging high-net worth customers which is a heavy business loss for the bank.
                    ACTION: focus on complete restructuring and refocusing of customer services, especially to females as their churn rate is double male churn rate.
                
                2. Female Churn Investigation:
                        > bank has a core isue retaining female customers throughout all age groups. the product/services fail to appeal to the female demographic.
                    ACTION: focus on improving customer service and streamline product catalogue specifically for female customers.
                
                3. Inactive Member Churn Investigation:
                        > The bank fails to retain high value customers (both active and inactive) which is a CRITICAL issue to examine.
                    ACTION: 3-4 product customers always churn which means product bundles are the biggest issuea and service needs to be improved significantly. minor issue is 1-product customers service also can be improved to retain them so they become loyal and proceed towards high value products.
                
                4. Old Age Churn Investigation:
                        > The bank is losing middle-aged customers (40y-70y) and these customers are the richest customer base.
                    ACTION: Focus on retaining middle-aged customers by improving customer service and product offerings, especially for high-net worth clients mainly on wealth-management services or more specific offerings based on market research.
                
                5. Product Fatigue Churn Investigation:
                        > The bank's high-end product bundles (3-4 products) are failing wealthy customers. Adding more products to existing rich clients (upselling) is actively increasing their churn rate.
                    ACTION: For wealthy clients with 3-4 products, STOP upselling standard retail bundles. Instead, transition them to premium Wealth Management services. This preserves their loyalty and increases the bank's revenue per client.

---------------------------------------------------------------------------------------------------------------------------------------------

                    



                    
                    
                            



