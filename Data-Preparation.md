_"Clean data is like a sharp tool — it makes every cut precise."_
***
## **1. Cleaning the Data**

* Before any modeling, I remove noise and errors so the dataset is trustworthy and consistent.
Typical steps:

* Handle Missing Values: Impute, drop, or flag depending on impact.

* Correct Data Types: Ensure dates are dates, numbers are numeric.

* Remove Duplicates: Drop exact or near-identical records.

* Fix Outliers: Winsorization, transformation, or separate modeling.

Example (R):

dataset <- na.omit(dataset) # simple drop, for illustration
dataset$date <- as.Date(dataset$date, format="%Y-%m-%d")

***

## ****2. Feature Engineering****

I create new variables that capture important actuarial relationships:

* Loss Ratio = Incurred Loss / Earned Premium

* Policy Duration = Policy End Date – Start Date

* Exposure Units = Coverage Amount / Standard Unit Size

* Risk Score = Weighted combination of factors (e.g., for cyber risk)

Example:

In a personal auto model, I created a “Driver Experience” variable based on age minus years licensed to better capture novice driver risk.
****
## 3. Normalization & Encoding

* Many algorithms need data on the same scale or in numeric form.

* Scaling: Min-max or standardization for numerical features.

* Encoding Categorical Data: One-hot encoding or ordinal encoding.

Example (R):

dataset$premium_scaled <- scale(dataset$premium)
***
## 4. Splitting the Data

I split the dataset into training, validation, and test sets to avoid overfitting.

* Training Set: Build the model.

* Validation Set: Tune hyperparameters.

* Test Set: Measure out-of-sample performance.

Example:

For a cyber loss severity model, I used an 80/10/10 split to balance model training with robust performance testing.
***
## 5. Actuarial-Specific Preparation

Certain actuarial projects require domain-specific transformations:

* Loss development triangles for reserving.

* Frequency/severity separation for claims modeling.

* Time-to-event formatting for survival analysis.
***

📌 Next: [Modeling Approach](./Modeling-Approach) → Choosing the right statistical or machine learning model and justifying why.