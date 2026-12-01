# 01. Insurance Claim Analysis

Two people buy insurance, but one claims much more than the other. Why? In this project I explore data about 1,340 patients to see which details are linked to the claim amount.

This is an exploratory data analysis (EDA). The long-term goal is to predict the claim amount.

## Files

| File | What it is |
|---|---|
| [Insurance_dataset_EDA.ipynb](Insurance_dataset_EDA.ipynb) | The full analysis, with code, charts and conclusions |
| [data/insurance_data.csv](data/insurance_data.csv) | The dataset |

## Data

1,340 rows. Each row is one patient.

| Column | Meaning |
|---|---|
| `index` | Row number |
| `PatientID` | Patient label (not used in the analysis) |
| `age` | Age in years |
| `gender` | male or female |
| `bmi` | Body Mass Index |
| `bloodpressure` | Blood pressure reading |
| `diabetic` | Yes or No |
| `children` | Number of children |
| `smoker` | Yes or No |
| `region` | northeast, northwest, southeast or southwest |
| `claim` | Insurance claim amount (the target) |

## Questions

1. How are claim amounts spread, and are there very high values?
2. Do smokers claim more than non-smokers?
3. How do age and BMI relate to the claim?
4. Do diabetes, children, gender or region change the claim?
5. Are the input columns strongly related to each other?

## What I found

- **Smoking matters most.** The average claim is 32,050 for smokers and 8,421 for non-smokers.
- **BMI matters mainly for smokers.** The correlation between BMI and claim is 0.81 for smokers and 0.08 for non-smokers.
- **Blood pressure is partly a smoking effect.** The overall correlation is 0.53, but it is 0.32 for non-smokers and 0.40 for smokers.
- **Age, gender and diabetes** show no meaningful effect of their own in this data.
- **Region and number of children** have small effects.

## My first guesses, checked

| Guess | Result |
|---|---|
| Smokers have higher claims | True, and the gap is large |
| Claims rise with age | Not true in this data |
| Claims rise with BMI | True for smokers, hardly for non-smokers |
| Region and gender have little effect | Mostly true |

## Cleaning and new columns

- Filled 5 missing `age` values with the median (38)
- Filled 3 missing `region` values with the most common one (southeast)
- Kept the outliers, because they look like real cases
- Added new columns such as `bmi_category` and `smoker_obese`
- Applied a log transform to `claim`, which reduced skew from 1.52 to about -0.09

## How to run

**On your computer:**

1. Install the tools: `pip install pandas numpy matplotlib seaborn jupyter`
2. Keep `insurance_data.csv` inside the `data` folder.
3. Open the notebook and run all cells.

**On Google Colab:**

1. Upload the notebook.
2. In the Files panel, create a folder named `data` and upload `insurance_data.csv` into it.
3. Run all cells.

## Next steps

- Split the data into train and test sets
- Predict `log_claim` and convert the result back to the claim amount
- Compare linear regression with a tree-based model
- Check where the blood pressure data came from, since its pattern looks unusual
