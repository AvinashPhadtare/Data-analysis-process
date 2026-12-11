# 03. Telco Customer Churn Analysis

A telecom company loses some customers every month. Who are they, and what do they have in common? In this project I explore data about 7,043 customers to see which details are linked to leaving the company (churn).

This is an exploratory data analysis (EDA). The long-term goal is to predict which customers will churn.

## Files

| File | What it is |
|---|---|
| [Telco_EDA_full.ipynb](Telco_EDA_full.ipynb) | The full analysis, with code, charts and conclusions |
| [data/telco_data.csv](data/telco_data.csv) | The dataset |

## Data

7,043 rows. Each row is one customer.

| Column | Meaning |
|---|---|
| `customerID` | Unique customer code (not used in the analysis) |
| `gender` | Female or Male |
| `SeniorCitizen` | 1 = senior citizen, 0 = not |
| `Partner` | Has a partner: Yes or No |
| `Dependents` | Has dependents, such as children: Yes or No |
| `tenure` | Months the customer has stayed with the company |
| `PhoneService` | Has phone service: Yes or No |
| `MultipleLines` | Has more than one phone line |
| `InternetService` | DSL, Fiber optic or No |
| `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport` | Extra protection services |
| `StreamingTV`, `StreamingMovies` | Streaming services |
| `Contract` | Month-to-month, One year or Two year |
| `PaperlessBilling` | Gets bills online: Yes or No |
| `PaymentMethod` | Electronic check, Mailed check, Bank transfer (automatic) or Credit card (automatic) |
| `MonthlyCharges` | Amount charged every month |
| `TotalCharges` | Total amount charged so far |
| `Churn` | Yes = the customer left (the target) |

## Questions

1. How many customers churned, and is the data balanced?
2. Does the contract type change the chance of churn?
3. Do new customers leave more?
4. Do monthly charges and payment method make a difference?
5. Do the internet type and extra services (security, backup, tech support) make a difference?
6. Do gender, age group, partner and dependents make a difference?
7. Are the input columns strongly related to each other?
8. Which columns have missing or wrongly stored values?

## What I found

- **Contract mattered most.** Month-to-month customers churned at 42.7%, one year at 11.3% and two year at only 2.8%.
- **The first year is the danger zone.** Churn was 47.4% in the first 12 months and only 9.5% after 49 months.
- **Fibre optic customers left more.** Churn was 41.9% for fibre and 19.0% for DSL. Fibre customers on a month-to-month contract churned at 54.6%.
- **Support helps.** Customers without online security or tech support churned at about 42%, against about 15% for those with them.
- **Payment method stood out.** Electronic check users churned at 45.3%, against 15% to 19% for the other methods.
- **Higher monthly charges are not the real reason.** The overall link (0.19) comes from fibre being expensive. Inside each internet type, higher charges go with less churn.
- **Gender made no difference.** Churn was 26.9% for women and 26.2% for men.

## My first guesses, checked

| Guess | Result |
|---|---|
| Month-to-month customers churn more | True, and the gap is large |
| New customers churn more | True, mostly on month-to-month contracts |
| Higher monthly charges mean more churn | Not on its own. It is mostly the fibre effect |
| Fibre customers churn more than DSL | True, in every contract type |
| No tech support or security means more churn | True |
| Gender has little effect | True |

## Cleaning and new columns

- Changed `TotalCharges` from text to numbers
- Filled 11 missing `TotalCharges` values with 0. These customers have a tenure of 0, so they have not been billed yet.
- Kept 22 repeated rows, because each one has a different `customerID`
- Kept all values, because there were no outliers by the IQR rule
- Added new columns such as `tenure_group`, `has_support`, `auto_pay`, `n_addons` and `fiber_monthly`
- Tested a log transform on `TotalCharges`, but it did not help clearly, so it is optional

## How to run

**On your computer:**

1. Install the tools: `pip install pandas numpy matplotlib seaborn jupyter`
2. Keep `telco_data.csv` inside the `data` folder.
3. In the notebook, change the file path to `data/telco_data.csv`.
4. Open the notebook and run all cells.

**On Google Colab:**

1. Upload the notebook.
2. Upload `telco_data.csv` in the Files panel. The notebook already looks for it at `/content/telco_data.csv`.
3. Run all cells.

## Next steps

- Predict `Churn` using `Contract`, `tenure`, `InternetService`, `MonthlyCharges`, `has_support`, `PaymentMethod` and `fiber_monthly`
- Drop `TotalCharges`, because it mostly repeats `tenure`
- Compare logistic regression with a tree-based model
- Use a stratified train and test split, since 73% stayed and 27% churned
- Judge the model with precision and recall, not only accuracy
