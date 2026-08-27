# Credit Risk Analysis
This is a project I did looking at the German Credit dataset, 1000 approved loan applications, to figure out what actually drives default risk for a bank rather than just going off assumptions about who's "risky."

## What this is about
The bank wanted to know if their lending criteria are picking up on real signals or not. So I went looking for what in an applicant's profile actually predicts default, backed by the data rather than a gut feeling. Worth saying upfront, this is only approved loans, there's no data on anyone who got rejected, so it's about risk after approval not the full applicant pool.

## Dataset
German Credit data, 1000 rows. Has loan details (amount, duration, purpose), applicant info (job, housing, employment length) and whether the loan ended up good or bad.

## What I did
Loaded it into pandas and checked it for missing values, which came back at zero, except that was kind of misleading, a few columns were hiding missing data as its own category instead of an actual blank, so isnull() just wasn't catching that.

From there I did a mix of grouping and outlier checks:
- checked credit_amount for outliers using IQR (72 loans flagged, kept all of them after looking at what was actually in there)
- grouped default rate by credit history, housing, loan purpose and a few other applicant factors
- split personal_status_and_sex into two fields, which surfaced a messy category only affecting female applicants, so dropped sex from the analysis

Last part was the model, I ran a logistic regression to check if having a guarantor or co-applicant still mattered once loan amount, job, credit history and duration were controlled for.

## Findings
- Co-applicant loans default at 43.9%, guarantor loans default at 19.2%, even though logically both should reduce risk since someone else is backing the loan
- Co-applicant loans are just bigger on average (£4,350 vs £2,485), and skew more toward furniture purchases, but the risk gap doesn't fully close even once amount is accounted for
- Guarantor loans are concentrated among lower job tiers, only 1.9% are top job tier vs 15.3% for loans with no one else on them, suggesting it's more of a requirement than a general safety net
- Guarantor effect held up in the regression (p = 0.010) after controlling for amount, job, credit history and duration
- Used cars at a high loan amount band had an oddly low default rate (3.1%), tried age and duration as explanations and neither one worked, so that one's just left flagged

## Recommendations
- Keep the current approach to guarantor backed loans, the data supports it
- Review co-applicant approval criteria, especially at higher loan amounts, works out to around £55k more in bad debt than if it performed at the guarantor rate

## Tools
Python (pandas, statsmodels, matplotlib), SQL/SQLite for some of the earlier exploration

## Running it
1. clone the repo
2. `pip install pandas statsmodels matplotlib`
3. open the notebook and run top to bottom