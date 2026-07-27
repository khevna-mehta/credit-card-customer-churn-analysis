# Credit Card Customer Churn — Who Leaves, and What Would I Do About It?

**Tools:** Python, pandas, matplotlib, KaggleHub  
**Dataset:** [Credit Card Customers (Kaggle)](https://www.kaggle.com/datasets/sakshigoyal7/credit-card-customers)  
**Scope:** 10,127 credit-card customers; 1,627 attrited customers; 16.1% overall churn

## Executive summary

The objective was not simply to describe churn, but to identify a segment that is **large enough to matter, risky enough to justify intervention, and addressable through a practical retention programme**.

The strongest signal was declining card engagement. Customers completing **60 or fewer transactions in the previous 12 months** represented 40.0% of the portfolio but 85.5% of all churners. Combining low activity with **at least three inactive months** produced a focused first-pass target:

| Target-segment metric | Result |
|---|---:|
| Customers | 1,962 |
| Share of customer base | 19.4% |
| Historical churn rate | 43.7% |
| Risk versus portfolio average | 2.72× |
| Churned customers captured | 858 |
| Share of all churners captured | 52.7% |

My recommendation is to test a targeted reactivation journey for this segment using a randomised control group, then scale only if the **incremental value of retained customers exceeds the cost of incentives and contact**.

## The business question

A bank is losing credit-card customers and wants to know:

1. Which customer behaviours are most associated with attrition?
2. Which segment should a retention programme prioritise first?
3. What intervention should be tested, and how should success be measured?

This mirrors retention analysis I completed at KA Finsec, recreated here with a public dataset that can be independently reviewed.

## Approach

1. **Validate and clean** — load the dataset through KaggleHub, remove the customer identifier and two target-leakage columns, standardise numeric fields, and check missing values and duplicates.
2. **Segment** — compare churn across engagement, inactivity, service-contact frequency, relationship depth, revolving balance, tenure, and credit limit.
3. **Prioritise** — assess segments using customer volume, churn risk, churner coverage, and addressability rather than ranking on churn rate alone.
4. **Recommend and test** — translate the analysis into a retention hypothesis, controlled experiment, metrics, guardrails, and a scale decision.

## Data-quality checks

- 10,127 customer records
- 1,627 attrited customers
- 0 exact duplicate rows
- 0 duplicate customer IDs
- 0 missing values
- 2 pre-computed Naive Bayes fields removed because they leak information about the churn target

## Key findings

### 1. Low transaction activity is the clearest portfolio-level signal

Customers with **60 or fewer annual transactions** had a 34.4% churn rate, more than twice the 16.1% portfolio average. This group contained 4,047 customers and 1,391 churners, capturing **85.5% of all churners**.

| Transactions in previous 12 months | Customers | Churn rate | Churned customers |
|---|---:|---:|---:|
| Fewer than 40 | 1,802 | 30.1% | 542 |
| 40–60 | 2,245 | 37.8% | 849 |
| 61–80 | 3,530 | 5.8% | 205 |
| 81+ | 2,550 | 1.2% | 31 |

The sharp reduction above 60 transactions suggests that sustained card usage is closely associated with retention. It does **not** prove that increasing transactions alone causes retention, but it provides a practical trigger for early intervention.

![Churn rate by transaction count](charts/churn_by_transactions.png)

### 2. Inactivity and repeated service contacts add useful risk context

Among the large inactivity cohorts, churn was 15.4% at two inactive months, 21.5% at three months, and 29.9% at four months. Customers with at least three inactive months represented 45.3% of the base and 61.9% of all churners.

Churn also rose with service-contact frequency:

| Contacts in previous 12 months | Customers | Churn rate |
|---|---:|---:|
| 1 | 1,499 | 7.2% |
| 2 | 3,227 | 12.5% |
| 3 | 3,380 | 20.1% |
| 4 | 1,392 | 22.6% |
| 5 | 176 | 33.5% |

I would treat contact frequency as a **distress indicator rather than a causal driver**. Customers may be contacting the bank because they are already experiencing service friction, disputes, declined transactions, or an account-closure process. The next analysis should therefore connect contact counts to contact reasons and outcomes.

![Churn rate by months inactive](charts/churn_by_inactivity.png)

### 3. Shallow relationships are associated with weaker retention

Customers holding one or two products had a combined churn rate of 26.9%, compared with approximately 10.5%–12.0% among customers holding four to six products.

| Products held | Churn rate |
|---|---:|
| 1 | 25.6% |
| 2 | 27.8% |
| 3 | 17.4% |
| 4 | 11.8% |
| 5 | 12.0% |
| 6 | 10.5% |

This supports a relationship-depth hypothesis: customers who use the bank for more needs may face higher switching costs and receive more value. However, cross-selling should not be assumed to cause retention. Product recommendations should be relevant, suitable, and measured against customer outcomes rather than product count alone.

![Churn rate by products held](charts/churn_by_products.png)

### 4. Revolving balance is a strong secondary warning signal, but timing matters

Customers with a zero revolving balance had a 36.2% churn rate and accounted for 54.9% of churners. The 1–500 balance band had an 84.1% churn rate, but contained only 126 customers, so it should not be used as a standalone portfolio conclusion.

A low balance may indicate disengagement, but it could also occur shortly before or after account closure. Before operational use, I would confirm that the balance is measured **before** the intervention decision and is not simply a symptom of an already-completed churn event.

### 5. Tenure and credit limit are weak targeting variables on their own

Churn varied only from 14.9% to 17.0% across tenure bands and from 14.0% to 17.6% across credit-limit bands. These variables may help with personalisation or profitability analysis, but they do not create a sufficiently strong risk separation to lead the first retention campaign.

## If I owned this problem

### Priority segment

I would target customers who meet both conditions:

- **60 or fewer transactions in the previous 12 months**
- **At least three inactive months in the previous 12 months**

This segment is a strong first-pass choice because it balances:

- **Size:** 1,962 customers, or 19.4% of the base
- **Risk:** 43.7% historical churn, 2.72 times the portfolio average
- **Coverage:** 52.7% of all churners
- **Addressability:** transaction activity and inactivity can be acted on through product, communications, rewards, and service recovery

I would not target solely on the highest observed churn rate. Very small or late-stage segments may look risky but offer limited incremental value or may already be beyond recovery.

### Intervention hypothesis

**Hypothesis:** A relevant, low-friction reactivation journey will increase sustained card usage and reduce attrition among low-activity, recently inactive customers.

The treatment could combine:

1. A personalised reminder of relevant card benefits or previously used spending categories
2. A time-limited activation challenge, such as completing a small number of qualifying transactions
3. Targeted cashback or merchant rewards, capped to control acquisition and retention cost
4. A service-recovery route for customers with repeated contacts, unresolved complaints, or declined transactions

The treatment should be differentiated by likely cause. A customer who has forgotten the card needs a different intervention from one who has experienced repeated service issues.

### Experiment design

- **Population:** Customers entering the target segment, excluding customers already in closure, collections, fraud-review, or complaint-remediation processes
- **Assignment:** Randomised treatment and control groups; a 50:50 split would be the simplest initial design
- **Primary metric:** Incremental 90-day active retention, defined before launch
- **Secondary metrics:** Transaction frequency, transaction value, six-month retention, product engagement, and customer-response rate
- **Guardrails:** Incentive cost, contribution margin, complaints, opt-outs, delinquency, fraud losses, reward abuse, and short-term activity that disappears immediately after the offer
- **Evaluation:** Intent-to-treat difference between treatment and control, with confidence intervals and pre-agreed success thresholds

### Scale decision

I would scale the programme only when:

```text
Incremental retained-customer value
> incentive cost + communication cost + operating cost + incremental risk cost
```

A high response rate alone would not be enough. The decision should be based on **incremental retention and risk-adjusted unit economics**.

## Data I would request next

1. Monthly or transaction-level history with timestamps, so risk signals can be measured before churn
2. Customer profitability: interchange, fees, interest income, rewards cost, servicing cost, expected credit loss, and estimated lifetime value
3. Contact reasons, complaints, resolution status, declined transactions, and digital-service incidents
4. Previous campaigns, offers, channels, treatment exposure, and customer response
5. Account-closure dates and reason codes, to separate voluntary churn from risk, compliance, or operational closure
6. Product adoption sequence and competitor-switching indicators, where legally and ethically available

## Limitations

- The dataset is a cross-sectional snapshot, so the results show association rather than causation.
- Some behavioural fields may be measured close to the churn event; operational use requires a clearly defined prediction date.
- The analysis identifies segments, not individual churn probabilities.
- The dataset does not include customer profitability, treatment cost, or historical campaign outcomes, so it cannot support a credible financial-benefit forecast on its own.
- A controlled experiment is required before claiming that the proposed intervention reduces churn.

## How to run in Google Colab

1. Open `credit_card_customer_churn_analysis.ipynb` in Google Colab.
2. Select **Runtime → Run all**.
3. The notebook installs its dependencies, loads `BankChurners.csv` through KaggleHub, validates the data, displays the charts, and downloads a ZIP containing the analysis outputs.

The notebook does not require the CSV to be stored in the repository.

## Repository structure

```text
credit-card-customer-churn-analysis/
├── README.md
├── credit_card_customer_churn_analysis.ipynb
├── requirements.txt
├── charts/
│   ├── churn_by_transactions.png
│   ├── churn_by_inactivity.png
│   ├── churn_by_contacts.png
│   ├── churn_by_products.png
│   ├── churn_by_revolving_balance.png
│   ├── churn_by_tenure.png
│   └── churn_by_credit_limit.png
└── tables/
    ├── churn_by_transactions.csv
    ├── churn_by_inactivity.csv
    ├── churn_by_contacts.csv
    ├── churn_by_products.csv
    ├── churn_by_revolving_balance.csv
    ├── churn_by_tenure.csv
    ├── churn_by_credit_limit.csv
    └── recommended_retention_segment.csv
```

## Skills demonstrated

- Converting an open-ended customer problem into a measurable decision
- Data validation and leakage-aware analysis
- Behavioural customer segmentation and prioritisation
- Translating analysis into a product and operations intervention
- Designing a controlled experiment with commercial and risk guardrails
- Communicating findings, limitations, and next steps clearly
