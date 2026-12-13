# Bank Marketing Project

**Evaluating the Effect of Marketing Campaigns on Consumer Purchase Behaviour**

A Jupyter Notebook analysis of the [UCI Bank Marketing dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing). It looks at which customer and campaign characteristics are associated with term deposit subscriptions, and tests whether a simple logistic regression model could help a bank target its calls.

Term project for Business Analytics. Group members: Jewel Gbadeyan, Diana Otieno, Ryan Chung, Valerie Ndeley.

## Research question

Can a bank predict whether a customer will subscribe to a term deposit based on customer characteristics and previous campaign activity, and use those predictions to improve future targeting?

## Files

| File | Description |
| --- | --- |
| `Business_Analytics.ipynb` | The full analysis (code, charts, findings) |
| `Business_Analytics_Final_Report.docx` | Written report that follows the notebook's structure |
| `bank-full.csv` | Dataset (not included; download from UCI, see Setup) |

## Setup

1. Download `bank-full.csv` from the [UCI repository](https://archive.ics.uci.edu/dataset/222/bank+marketing) and place it next to the notebook. The file is semicolon-separated.
2. Install dependencies (developed with Python 3.13):

   ```bash
   pip install pandas matplotlib scikit-learn jupyter
   ```

3. Open and run all cells:

   ```bash
   jupyter notebook Business_Analytics.ipynb
   ```

## Notebook structure

1. **Data preparation**: load the data, check for nulls, duplicates and `unknown` values, label `pdays = -1` records as `no_prior_campaign`, and convert yes/no columns to 1/0.
2. **Subscription patterns**: subscription rates by previous campaign outcome, job, age group, month, number of contacts, contact method, education and account balance, plus group sizes.
3. **Predicting subscriptions**: logistic regression (standardized inputs, 80/20 stratified split, `random_state=42`). Call duration is excluded because it is not known before a call is made.
4. **Sensitivity analysis**: prediction thresholds from 20% to 60% compared against calling everyone, using an illustrative $2 per call.
5. **Findings and recommendations**.

## Key results

- 45,211 records, 17 columns; overall subscription rate is **11.7%**.
- A previous campaign success is the strongest signal (64.7% subscription rate, 1,511 records).
- Model accuracy is **89.3%**, versus 88.3% for always predicting "no". Precision for "yes" is 66.8% and recall is only **17.1%**, so the model should not be used alone to decide whom to call.

Threshold sensitivity on the 9,043 test records (1,058 actual subscribers):

| Threshold | Customers to call | Subscribers reached |
| --- | --- | --- |
| 20% | 990 | 399 |
| 30% | 363 | 220 |
| 40% | 298 | 196 |
| 50% | 271 | 181 |
| 60% | 211 | 151 |
| Call everyone | 9,043 | 1,058 |

## Limitations

- Data comes from one Portuguese bank's telephone campaigns.
- Some fields contain `unknown`, and each row is a contact record, not necessarily a unique customer.
- Results show associations, not causation.
- The $2 call cost is an assumption, and results come from historical test data rather than a live campaign. A real threshold choice needs the bank's actual costs and subscription revenue, tested in a pilot.

## Source

Moro, S., Cortez, P., & Rita, P. (2014). *A data-driven approach to predict the success of bank telemarketing.* Dataset: [UCI Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing).
