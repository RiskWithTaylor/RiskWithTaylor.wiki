## **Data Understanding & Collection**
_"Good analysis starts with good data — everything else is just noise."_

***
## **1. Identify Data Sources**
Before modeling, I determine where the data will come from and whether it’s reliable.

Common sources I use:

* Public datasets: Kaggle, NAIC Insurance Data, CMS Healthcare Data.

* APIs: FRED (economic data), NOAA (climate), OpenFDA.

* Simulated data: For proprietary actuarial scenarios where real data isn’t public.

* Internal company data: Claims history, policyholder demographics, underwriting data.

Example:

_For a cyber insurance pricing project, I combined historical breach cost data from NetDiligence, threat frequency data from Verizon DBIR, and proprietary claims records._

***

## **2. Profile the Data**
Once collected, I run a data profiling step to understand what I’m working with:

* Shape & Size: Rows, columns, time coverage.

* Variable Types: Numeric, categorical, date/time.

* Basic Stats: Mean, median, standard deviation.

* Missing Data: Percentage and distribution.

* Outliers: Detection and initial handling strategy.

Example:

**R(Programming Language)**

summary(dataset)
sapply(dataset, function(x) sum(is.na(x))/length(x))

***

## **3. Assess Data Quality**
_"A model is only as good as its data"_

I check for:

* Completeness: Are key features missing?

* Consistency: Same units, formats, and naming conventions.

* Accuracy: Do values make sense (e.g., negative premiums = error)?

* Timeliness: Is the data recent enough to reflect current trends?

***

## **4. Contextualize for Actuarial Work**
In actuarial science, **data understanding** means tying every variable to a business meaning:

* Claim Amount → Severity modeling target.

* Policyholder Age → Mortality/morbidity risk factor.

* Location → Catastrophe exposure or rating territory.

* Cybersecurity Controls → Risk scoring for cyber insurance pricing.

***

## **5. Document Everything**

I record:

* Data dictionary: Definitions for each variable.

* Source list: Where the data came from and why it’s trusted.

* Initial insights: Early trends or patterns worth exploring further.

***

📌 Next: [Data Preparation](./Data-Preparation) → Cleaning, transforming, and engineering features to prepare for modeling.
