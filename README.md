# Data Analysis Process

A spreadsheet with a thousand rows doesn't tell you much by just looking at it. This repo is where I practise getting answers out of such data, one project at a time.

Each project has its own folder with the notebook, the data and a short README.

## Projects
 
| No. | Project | Question | Main finding |
|---|---|---|---|
| 01 | [Insurance Claim Analysis](01_insurance-claim/) | What affects a person's insurance claim amount? | Smokers claim about 3.8 times more than non-smokers on average |
| 02 | [Titanic Survival Analysis](02_titanic-survival/) | Which passengers were more likely to survive? | Women survived about 3.9 times more than men (74.2% vs 18.9%), in every class |
| 03 | [Telco Customer Churn Analysis](03_telco-churn/) | Which customers are more likely to leave the company? | Month-to-month customers churn at 42.7%, against 2.8% on a two year contract |
| 04 | [House Prices Analysis](04_house-prices/) | What makes one house sell for more than another? | Overall quality has the strongest link to price (0.79). The median price goes from $50,150 for rating 1 to $432,390 for rating 10 |
## The process I follow

| Step | What I do | Example from the insurance project |
|---|---|---|
| 1. Ask questions | Decide what I want to find out | Do smokers claim more? |
| 2. Gather | Load the data | Read `insurance_data.csv` with Pandas |
| 3. Assess | Look for problems | Found 5 missing ages and 3 missing regions |
| 4. Clean | Fix those problems | Filled missing ages with the median, 38 |
| 5. Explore | Study one column, then two, then many | Compared claim amounts of smokers and non-smokers |
| 6. Conclude | Write down the answers | Smoking has the strongest link to the claim amount |

While exploring, I also create new columns and check the results again. For example, grouping BMI into categories showed that obese smokers claim far more than others.

## Folder structure

Every project follows the same layout. New projects get the next number.

```
data-analysis-process/
├── README.md
├── 01_project-name/
│   ├── README.md
│   ├── analysis.ipynb
│   └── data/
│       └── dataset.csv
├── 02_project-name/
│   └── ...
└── n_project-name/
    └── ...
```

## Tools

Python, Pandas, NumPy, Matplotlib and Seaborn.

## Run it on your computer

You need Python installed.

```bash
git clone https://github.com/AvinashPhadtare/data-analysis-process.git
cd data-analysis-process
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook
```

Then open a project folder and run its notebook.

## About me

I'm Avinash, an AI and Machine Learning diploma student from India, working towards becoming an AI Engineer.

---

<div align="center">

Made by [Avinash Phadtare](https://github.com/AvinashPhadtare)

</div>
