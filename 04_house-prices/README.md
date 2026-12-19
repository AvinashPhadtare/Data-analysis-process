# 04. House Prices Analysis

Two houses on the same street can sell for very different prices. What makes the difference? In this project I explore data about 1,460 houses sold in Ames, Iowa between 2006 and 2010 to see which details are linked to the sale price.

This is an exploratory data analysis (EDA). The long-term goal is to predict the sale price of a house.

## Files

| File | What it is |
|---|---|
| [House_Prices_EDA_full.ipynb](House_Prices_EDA_full.ipynb) | The full analysis, with code, charts and conclusions |
| [data/train.csv](data/train.csv) | The dataset |

## Data

1,460 rows. Each row is one house. There are 79 input columns and one target. Here are the main groups:

| Group | Columns | Meaning |
|---|---|---|
| Identifier | `Id` | Row number (not used in the analysis) |
| Lot and location | `LotArea`, `LotFrontage`, `Neighborhood`, `MSZoning`, `LotShape` and others | Size of the plot and where the house is |
| House type and age | `BldgType`, `HouseStyle`, `YearBuilt`, `YearRemodAdd` | Kind of house, year built, year of last remodel |
| Quality and condition | `OverallQual`, `OverallCond`, `ExterQual`, `KitchenQual`, `HeatingQC` | Ratings of the house and its parts |
| Living area and rooms | `GrLivArea`, `1stFlrSF`, `2ndFlrSF`, `FullBath`, `BedroomAbvGr`, `TotRmsAbvGrd` | Size above ground and number of rooms |
| Basement | `TotalBsmtSF`, `BsmtQual`, `BsmtFinType1` and others | Size, quality and finish of the basement |
| Garage | `GarageCars`, `GarageArea`, `GarageType`, `GarageYrBlt` and others | Size and type of the garage |
| Extras | `Fireplaces`, `CentralAir`, `PoolArea`, `WoodDeckSF`, `OpenPorchSF` and others | Extra features |
| Sale details | `MoSold`, `YrSold`, `SaleType`, `SaleCondition` | When and how the house was sold |
| Target | `SalePrice` | Sale price in dollars |

## Questions

1. What does the distribution of `SalePrice` look like?
2. Which number columns are most strongly linked to price?
3. Does the neighbourhood change the price a lot?
4. Do quality ratings change the price?
5. Does the age of the house, or a recent remodel, change the price?
6. Do extras like a garage, a fireplace or central air change the price?
7. Are the input columns strongly related to each other?
8. Which columns have missing values, and which blanks are not really missing?

## What I found

- **Price is skewed.** The average price is $180,921 but the middle (median) is $163,000. A few expensive houses pull the average up, up to $755,000. After a log transform the skew falls from 1.88 to 0.12.
- **Overall quality mattered most.** `OverallQual` has the strongest link to price (0.79). The median price goes from $50,150 for rating 1 to $432,390 for rating 10.
- **Size comes next.** Living area (`GrLivArea`) has a link of 0.71. Garage size (`GarageCars`, 0.64) and basement size (`TotalBsmtSF`, 0.61) follow.
- **Neighbourhood matters a lot.** The median price is $88,000 in MeadowV and $315,000 in NridgHt. The neighbourhood alone explains about 55% of the differences in price.
- **Newer houses sell for more.** Median price is $122,250 for houses built before 1950 and $224,700 for houses built from 2001 on.
- **Extras go with higher prices.** Houses with central air: $168,000 against $98,000 without. With a fireplace: $191,000 against $135,000. With a garage: $167,500 against $100,000.
- **Sale month and year made almost no difference.** The links to price are 0.05 and -0.03.
- **Some columns repeat each other.** `GarageCars` and `GarageArea` (0.88), `GrLivArea` and `TotRmsAbvGrd` (0.83), `TotalBsmtSF` and `1stFlrSF` (0.82).
- **Two large houses look odd.** Houses of 4,676 and 5,642 square feet sold for only $184,750 and $160,000. Both were partial sales, so they need a closer look.

## My first guesses, checked

| Guess | Result |
|---|---|
| Higher overall quality means a higher price | True, and it is the strongest link |
| A bigger living area means a higher price | True, with a few odd exceptions |
| Newer houses sell for more | True |
| Neighbourhood has a large effect | True |
| A garage, a fireplace and central air mean a higher price | True |
| Month and year of sale have little effect | True |

## Cleaning

- Many blank cells are not missing data. In the pool, garage, fireplace and basement columns, a blank means the house has no pool, garage, fireplace or basement. For example, `PoolQC` is blank in exactly the 1,453 houses with a pool area of 0.
- `LotFrontage` is the biggest real gap, with 259 missing values (17.7%).
- `MasVnrArea` has 8 missing values and `Electrical` has 1.

## How to run

**On your computer:**

1. Install the tools: `pip install pandas numpy matplotlib seaborn jupyter`
2. Keep `train.csv` inside the `data` folder.
3. In the notebook, change the file path to `data/train.csv`.
4. Open the notebook and run all cells.

**On Google Colab:**

1. Upload the notebook.
2. Upload `train.csv` in the Files panel. The notebook looks for it at `/content/train.csv`.
3. Run all cells.

## Next steps

- Predict `SalePrice` using `OverallQual`, `GrLivArea`, `Neighborhood`, `GarageCars`, `TotalBsmtSF` and `YearBuilt`
- Use the log of `SalePrice`, since it fixes the skew
- Keep only one column from each pair that repeats, such as `GarageCars` or `GarageArea`
- Compare linear regression with a tree-based model
- Judge the model with the error on the log of the price
