# Bank Marketing Call Prioritizer

Elizabeth Cordova – Competency 2

This project predicts which bank customers are more likely to sign up for a term deposit, so the marketing team knows who to call first. It is only meant to help prioritize calls, not to decide who can open an account.

## Dataset

Moro, S., Rita, P., & Cortez, P. (2014). Bank Marketing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306. Licensed under CC BY 4.0.

## How to run it

1. `py -m venv .venv`
2. `.venv\Scripts\python -m pip install -r requirements.txt`
3. Open `CordovaComp2.ipynb`, pick the `.venv` kernel, and click **Run All**.

You need internet because the data downloads automatically. I used random_state=42, so you'll get the same results.

## What I did

- Removed **duration**, because the bank wouldn't know how long a call lasts before making it.
- Split the data 80/20, keeping the same 11.7% "yes" rate in both sets.
- Scaled the 6 numeric fields and one-hot encoded the 9 categorical fields.
- Trained **Logistic Regression** and **Random Forest**.
- Tested different thresholds on the training data, then checked the final choice on the test data.

## Fields that could raise concerns

Age, marital status, job, and education could lead to unfair treatment. Balance, loans, and default are private financial information. I kept them for this class project, but a real bank should check its laws and policies before using them.

## Results (default threshold 0.5)

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic Regression | 0.893 | 0.663 | 0.179 | 0.282 |
| Random Forest | 0.894 | 0.622 | 0.233 | 0.339 |

Both look about 89% accurate, but they only find about 1 in 5 subscribers. Accuracy looks good because most customers say no.

## Why the errors matter more than accuracy

- **False positive (called but said no):** The bank wastes time and money, and the customer gets an unwanted call.
- **False negative (missed subscriber):** The bank loses a new account, and the customer misses something they wanted.

A model that says "no" to everyone would be 88% accurate but find zero subscribers. That's why I didn't pick a model by accuracy.

## Threshold tradeoff

- **Higher threshold:** shorter call list, more calls work out, but we miss more subscribers.
- **Lower threshold:** finds more subscribers, but more calls don't work out.

## My recommendation

**Random Forest with a threshold of 0.3.** On the test data:

- Found **474 of 1,058** subscribers (45%), almost twice as many as the default threshold
- About **45%** of calls lead to a sign-up, compared to 11.7% if the bank called at random
- Accuracy dropped a little (87.2%), but finding subscribers matters more here

If the bank wants to find even more subscribers and can handle more calls, a threshold of 0.2 would work too.

## AI Assistance
I used Claude to help outline the project and assist with code troubleshooting.I used Claude to ask questions about the results I was seeing to better understand the outputs. I also used claude to help draft my README section to make sure I was capturing all required summaries. 