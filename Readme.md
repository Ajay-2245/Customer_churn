CustomerID                       0       
Churn                            0
Tenure                         264
PreferredLoginDevice             0
CityTier                         0
WarehouseToHome                251
PreferredPaymentMode             0
Gender                           0
HourSpendOnApp                 255
NumberOfDeviceRegistered         0                       Columns and their null value count.
PreferedOrderCat                 0                       Only one continuous feature is present
SatisfactionScore                0                       (cashback)
MaritalStatus                    0                       rest are cat + discrete numerics
NumberOfAddress                  0
Complain                         0
OrderAmountHikeFromlastYear    265
CouponUsed                     256
OrderCount                     258
DaySinceLastOrder              307
CashbackAmount                   0

**Handling null values** :

All the discrete numeric features are right skewed therefore imputed the null values with median.


**Categorical variables encoding**:

All the categorical variables were nominal and there were not much categories within each variable, therefore used OHE. If the feature has lot of categories then OHE creates dimensionality problem, we can then use label encoding/frequency encoding.


**Univariate Analysis** : 

1. Preferred login device (phone (71%), computer (29%))

2. City Tier (Tier1 >3500, Tier2 < 250, Tier3 > 1500)

3. Gender (Male > 3000, Female > 2000)

4. Satisfaction Score (Most customers gave a satisfaction score of 3/5 (>1600), around 3400 customers gave satisfaction score of <=3/5)

5. Marital Status (around 3000 customers on the ecomm platform are married)


**bivariate analysis** :

1. Discrete feature correlation (used spearman rank correlation)

2. Categorical features vs churn rate :

                -- Male churn rate is greater than female (17%, 15%)
                -- Mobile phone churn rate is highest among all other preferred order category.
                -- Tier 3 cities have highest churn rate.

3. Conducted chi2 test of independence for categorical features.

**Handling imbalance dataset**

1. Did train test split first and then applied oversampling techniques on train dataset.

## Oversampling methods used:

1. SMOTENC (SMOTENC is a variant of SMOTE that deals with categorical features also, finds mode among k nearest neighbors)

2. CBO

    -- Used Kprototypes algo (handles clustering problem when categorical featres are present)
    -- k is chosen using elbow method.
    -- clustering was done on whole dataset not only on minority class.
    -- Applied SMOTENC on the clusters (SMOTENC generates samples only in those clusters in which there are comparatively very less minority classes)
    -- while clustering (using kprototypes) only categorical features are selected in the categorical parameter.
    --while using SMOTENC categorical + discrete numeric features are considered as categorical

SMOTENC requires atleast two different classes in a cluster to generate samples, so clustering is done on whole dataset.













## **K-Prototypes Algorithm**
 
                            check out kprototypes loss function for better clarity
**Purpose:**

    -- Clustering algorithm for mixed data types (numerical + categorical).

    -- Hybrid of K-Means (for numeric) and K-Modes (for categorical).

**Advantages**

    -- Handles mixed-type data directly (no one-hot encoding needed).

    -- Fast and scalable like K-Means.

    -- Easy to interpret (cluster centroids = numeric means + categorical modes).

    -- Adjustable trade-off between numeric and categorical influence (γ).

**Disadvantages :**

    -- Must pre-specify K (number of clusters).

    -- Sensitive to initialization and scaling of numeric features.

    -- Choosing γ is non-trivial.

    -- Struggles with non-spherical or uneven-density clusters.

    -- Can be dominated by categorical variables with many levels.

**When It Fails**

    -- Poorly chosen γ → imbalance between numeric and categorical parts.

    -- High-cardinality categorical features → matching distance loses meaning.

    -- Strongly imbalanced clusters or outliers.

    -- Features not standardized → numeric distance overwhelms categorical part.

## SMOTE-NC (Synthetic Minority Over-sampling Technique for Nominal and Continuous)

**Purpose:**

    -- To oversample minority class in mixed (numeric + categorical) datasets.

    -- Extends SMOTE to handle categorical variables.

**How It Works**

    -- For each minority sample, find its k nearest neighbors (using a distance metric that mixes numeric + categorical).

    -- Randomly select a neighbor and synthesize a new sample:

    -- Numeric features: linear interpolation between sample and neighbor.

    -- Categorical features: assign most frequent category (mode) among neighbors.

    -- Repeat until desired oversampling ratio is achieved.



**Advantages**

    -- Handles both numeric and categorical features.

    -- Generates more realistic synthetic data than random oversampling.

    -- Reduces model bias toward majority class.

    -- Can improve recall and F1-score for minority class.

**Disadvantages**

    -- Can create ambiguous or unrealistic samples if classes overlap.

    -- Doesn’t handle small minority clusters well.

    -- Sensitive to k-neighbors and imbalanced categorical distributions.

    -- May increase overfitting if applied before train-test split.

**When It Fails**

    -- Minority class is too small or highly scattered (no meaningful neighbors).

    -- Categorical variables dominate or have too many unique levels.

    -- Applied globally when classes are multi-modal → synthetic samples fall in wrong regions.

    -- Datasets with noisy or mislabeled minority samples → amplifies noise.