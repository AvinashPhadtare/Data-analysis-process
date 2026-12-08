# 02. Titanic Survival Analysis

When the Titanic sank, some passengers survived and many did not. Was it just luck, or did things like gender, ticket class and age make a difference? In this project I explore data about 891 passengers to find out.

This is an exploratory data analysis (EDA). The long-term goal is to predict whether a passenger survived.

## Files

| File | What it is |
|---|---|
| [Titanic_dataset_EDA.ipynb](Titanic_dataset_EDA.ipynb) | The full analysis, with code, charts and conclusions |
| [data/train.csv](data/train.csv) | The dataset |

## Data

891 rows. Each row is one passenger.

| Column | Meaning |
|---|---|
| `PassengerId` | Row number |
| `Survived` | 0 = died, 1 = survived (the target) |
| `Pclass` | Ticket class: 1 (upper), 2 (middle), 3 (lower) |
| `Name` | Passenger name (used only to get the title, like Mr or Mrs) |
| `Sex` | male or female |
| `Age` | Age in years |
| `SibSp` | Number of siblings or spouses on board |
| `Parch` | Number of parents or children on board |
| `Ticket` | Ticket number (dropped) |
| `Fare` | Ticket price paid |
| `Cabin` | Cabin number (77% missing) |
| `Embarked` | Port of boarding: C = Cherbourg, Q = Queenstown, S = Southampton |

## Questions

1. How many passengers survived, and is the data balanced?
2. Did women survive more than men?
3. Did ticket class change the chance of survival?
4. Were children more likely to survive?
5. Did fare and port of boarding make a difference?
6. Did travelling alone or with family make a difference?
7. Are the input columns strongly related to each other?
8. Which columns have missing values, and how should they be filled?

## What I found

- **Gender mattered most.** 74.2% of women survived, against 18.9% of men. This holds inside every class.
- **Class mattered a lot.** Survival was 63.0% in 1st class, 47.3% in 2nd and 24.2% in 3rd.
- **Gender and class together were even stronger.** Women in 1st and 2nd class survived at 97% and 92%. Men in 2nd and 3rd class survived at 16% and 14%.
- **Age matters at the two ends.** Children aged 0 to 12 survived at 57.5% and seniors over 60 at 22.7%. The overall correlation looks weak (-0.08) because the middle ages hide this.
- **Family size matters, but not in a straight line.** Small families (2 to 4 people) survived at 58%, people travelling alone at 30% and large families (5 or more) at only 16%.
- **Fare, cabin and port are mostly the class effect.** Rich passengers paid more, had cabins and boarded more often at Cherbourg.

## My first guesses, checked

| Guess | Result |
|---|---|
| Women survived more than men | True, and the gap is large |
| 1st class survived more than 3rd class | True |
| Children survived more than adults | True for ages 0 to 12, weaker for teenagers |
| Higher fare means higher survival | Partly. It is mostly a class effect |
| Travelling alone means lower survival | Partly. Large families did even worse |
| Port of boarding has little effect | Partly wrong. Southampton 3rd class stayed lower (19% vs 38%) |

## Cleaning and new columns

- Filled 177 missing `Age` values with the median age of the passenger's title (for example, Master is 3.5 and Mr is 30)
- Filled 2 missing `Embarked` values with the most common port (Southampton)
- Replaced `Cabin` (77% missing) with a simple `HasCabin` column
- Took `Title` out of `Name`, then dropped `Name` and `Ticket`
- Added `FamilyGroup`, `AgeGroup` and `Sex_Pclass`
- Applied a log transform to `Fare`, which reduced skew from 4.79 to about 0.39
- Kept all outliers, because they look like real cases (very old passengers and very expensive 1st class tickets)
- Kept 15 passengers with a fare of 0. All are men and 14 of them died. They may be crew or free tickets.

## How to run

**On your computer:**

1. Install the tools: `pip install pandas numpy matplotlib seaborn jupyter`
2. Keep `train.csv` inside the `data` folder.
3. In the notebook, change the file path to `data/train.csv`.
4. Open the notebook and run all cells.

**On Google Colab:**

1. Upload the notebook.
2. Upload `train.csv` in the Files panel. The notebook already looks for it at `/content/train.csv`.
3. Run all cells.

## Next steps

- Predict `Survived` using `Sex`, `Pclass`, `Title`, `AgeGroup`, `FamilyGroup`, `log_fare` and `Embarked`
- Compare logistic regression with a tree-based model
- Use a stratified train and test split, since 62% died and 38% survived
- Add a flag for the filled ages, since about a fifth of `Age` was estimated
