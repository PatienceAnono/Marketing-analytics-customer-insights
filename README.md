# 📞 Campaign Targeting Model: Who Should the Bank Call?

![Python](https://img.shields.io/badge/Python-272D78?style=flat-square&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-272D78?style=flat-square&logo=scikitlearn&logoColor=white)
![Gradient Boosting](https://img.shields.io/badge/Gradient_Boosting-3386C7?style=flat-square)
![Marketing Analytics](https://img.shields.io/badge/Marketing_Analytics-2EC4B6?style=flat-square)

**41,188 telemarketing calls. Only 1 in 9 ended in a sale. A propensity model that ranks customers before each campaign finds 74% of all subscribers by calling just the top 30%, cutting calls per sale from 8.9 to 3.6.**

---

## 📌 Business Problem

A Portuguese bank sells term deposits through phone campaigns. Most calls end without a sale, so call centre time is the biggest cost. The marketing team wants to know:

1. Which customers are most likely to subscribe, so they can be called first.
2. How many calls, and how much effort, smarter targeting would save.
3. What campaign practices (channel, timing, call frequency) help or hurt conversion.

---

## 📁 Data

| Item | Detail |
|:--|:--|
| Source | UCI Machine Learning Repository, Bank Marketing dataset (`bank-additional-full.csv`) |
| Period | May 2008 to November 2010 |
| Calls | 41,188 |
| Subscriptions | 4,640 (11.3%) |
| Features | Customer profile (age, job, marital status, education, loans), contact details, campaign history and economic indicators |
| Target | Did the customer subscribe to a term deposit? |

---

## 🧠 Approach

1. **Conversion analysis:** subscription rate by previous outcome, contact type, month, age, job and number of calls.
2. **Leakage check:** call duration was removed, because it is only known after the call ends and cannot be used to decide who to call.
3. **Modelling:** Logistic Regression and Gradient Boosting on a stratified 75/25 train/test split, scored with ROC AUC.
4. **Validation:** 5-fold stratified cross-validation.
5. **Business impact:** a gains table that shows what share of subscribers each calling list would reach, and the calls needed per sale.

---

## 📊 Key Findings

### Who subscribes

| Segment | Conversion rate | Calls |
|:--|--:|--:|
| Subscribed in a previous campaign | **65.1%** | 1,373 |
| Declined in a previous campaign | 14.2% | 4,252 |
| Never contacted before | 8.8% | 35,563 |
| Mobile phone | 14.7% | 26,144 |
| Landline | 5.2% | 15,044 |
| Students | 31.4% | 875 |
| Retired | 25.2% | 1,720 |
| Aged 25 and under | 20.9% | 1,666 |
| Aged over 60 | 45.5% | 910 |

### Calling the same customer again and again stops working

| Calls in this campaign | Conversion rate | Calls |
|:--|--:|--:|
| 1 | **13.0%** | 17,642 |
| 2 | 11.5% | 10,570 |
| 3 | 10.7% | 5,341 |
| 4 to 5 | 8.7% | 4,250 |
| 6 or more | 5.5% | 3,385 |

### Timing

May was the busiest month and the worst one: 13,769 calls at **6.4%** conversion. March (50.5%), December (48.9%), September (44.9%) and October (43.9%) converted far better on much smaller call volumes.

### Model performance (test set)

| Model | ROC AUC |
|:--|--:|
| **Gradient Boosting** | **0.814** |
| Logistic Regression | 0.805 |

5-fold cross-validated ROC AUC: **0.805**, with very little variation between folds (plus or minus 0.006).

### What targeting buys the bank

| Customers called (ranked by model score) | Share of all subscribers found | Conversion rate | Calls per sale |
|:--|--:|--:|--:|
| Top 10% | 47.3% | 53.4% | **1.9** |
| Top 20% | 66.5% | 37.4% | 2.7 |
| **Top 30%** | **74.0%** | 27.8% | **3.6** |
| Top 50% | 84.2% | 19.0% | 5.3 |
| Everyone (today) | 100% | 11.3% | 8.9 |

Calling the top 30% finds three quarters of subscribers with less than a third of the calls. The same call centre could make about two and a half times as many sales per hour.

---

## 💡 Recommendations

1. **Score every customer before each campaign** and call the top 30% first.
2. **Call previous subscribers first.** At 65% conversion they are the best leads the bank has.
3. **Use mobile numbers** where available. Cellular contacts convert nearly three times better than landlines.
4. **Cap calls at three per customer per campaign.** After that, conversion drops sharply and the time is better spent on new leads.
5. **Spread campaigns across the year** instead of concentrating them in May.
6. **Build offers for students and retirees,** the two most responsive groups.

---

## ⚠️ Limitations

- The data covers 2008 to 2010, a period of financial crisis, so response rates may differ today.
- Economic indicators such as the Euribor rate are the same for everyone on a given date, so part of the model's power comes from timing rather than the individual customer.
- The model ranks customers. The exact cost saving depends on the bank's real cost per call and the value of each deposit.

---

## 📂 Repository Contents

| File | Description |
|:--|:--|
| [`campaign_targeting_model.ipynb`](campaign_targeting_model.ipynb) | Conversion analysis, modelling, gains table and recommendations |
| `bank-additional-full.csv` | Dataset (semicolon separated) |

---

## 🛠️ Tools

- **Python (Pandas, NumPy, Matplotlib, Seaborn)**
- **Scikit-learn** for Logistic Regression, Gradient Boosting and cross-validation
- **Jupyter Notebook**

---

<sub>Dataset: Moro, S., Rita, P. and Cortez, P. (2014), Bank Marketing, UCI Machine Learning Repository. Part of Patience Anono's analytics portfolio. See more at [padataanalytics.com](https://www.padataanalytics.com) and [github.com/PatienceAnono](https://github.com/PatienceAnono).</sub>
