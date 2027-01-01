# Bank clients: who borrows and who saves?

A Power BI case study on 3,000 clients of a bank, with loans, deposits, income and the kind of relationship.

![Private Bank clients hold 46% of all loans](insights.png)

## What I found

| Question | Answer from the data |
|---|---|
| Who holds the loans? | Private Bank clients, 814 million of 1.77 billion, or **46%** |
| How large are deposits and loans on average? | 672K in deposits and 591K in loans for each client |
| What goes with high deposits? | Checking accounts (correlation **0.84**) and saving accounts (0.75) |
| Does income explain the loans? | Only weakly: 0.33 |
| Do older clients save more? | No. The correlation between age and deposits is -0.01 |

## How it is built

- **Power BI:** the dashboard, in [`Banking powerBI.pbix`](Banking%20powerBI.pbix)
- **Data model:** `banking-clients.csv` as the main table, linked to `gender.csv`, `banking-realtionships.csv` and `investment-advisiors.csv`
- **Report:** `Banking Report.docx`

**Limits:** the data has a risk weighting for each client but no defaults, so it cannot say who fails to pay back.

---

Made by [Aniket Banerjee](https://github.com/Aniket9547). Data Analyst, Kolkata.
