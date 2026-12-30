 # Product Analytics Engine | Funnel & Cohort Analysis

A cosmetics store wants to know what happens after a shopper adds a product to the cart. How often does the shopper buy during the same visit? Which shoppers generate the most activity? Would a simpler checkout or a reminder be worth testing?

This project uses **Python, Pandas and SQLite** to answer the first two questions and design experiments for the third. It covers five months of shopping activity, from October 2019 through February 2020.

## Key findings

| Business question | Result from the supplied sample |
| --- | --- |
| How often did a purchase follow a cart addition in the same visit? | **12.54%** of visits with a cart addition, or 4,088 out of 32,598 |
| How often did a visit with a product view complete the full View → Cart → Purchase sequence? | **2.33%** of visits with a view, or 3,299 out of 141,487 |
| Which group generated the most activity? | Shoppers who added to a cart but had no observed purchase accounted for **20.8% of users** and **52.8% of interactions**. |

**Recommended next step.** Check how many of these shoppers returned and bought later. A shopper who finishes an order the next day might have bought without a discount. The sampled visits alone cannot establish how often that happens.

[Sample](#1-from-raw-data-to-shopping-visits) · [Funnel](#2-where-do-shoppers-leave-the-funnel) · [Cohorts](#3-which-shoppers-generate-the-most-activity) · [Pipeline](#4-how-the-data-pipeline-works) · [Run the project](#5-how-to-reproduce-the-results) · [Experiments](#6-what-should-the-product-team-test)

## 1. From raw data to shopping visits

The original dataset is described as approximately **2.5 GB and 20 million or more event records** across five monthly CSV files. The repository includes a smaller sample that can be analyzed without downloading those files.

| Unit | Count in the sample | What it means |
| --- | ---: | --- |
| Events | 676,993 | Individual recorded actions, such as viewing or adding a product |
| Users | 116,703 | Distinct shopper IDs |
| Session IDs | 149,977 | Distinct values of `user_session`, as counted by the original SQL script |
| Visits | 149,988 | Distinct combinations of `user_id` and `user_session` |
| Products | 39,581 | Distinct product IDs |

**Why distinguish a session ID from a visit?** Eleven session IDs each appear under two different user IDs. The ordered funnel keeps these users separate so that one person's cart addition cannot be paired with another person's purchase.

### A simple example

Imagine two shoppers making three visits. The events in each row appear in time order.

| Visit | Shopper | Recorded actions | Did a purchase follow a cart addition in this visit? |
| --- | --- | --- | --- |
| 1 | Asha | View → Cart → Cart → Purchase | Yes |
| 2 | Neha | View → Cart | No |
| 3 | Neha | Purchase | No cart addition in this visit |

Asha added products twice. That counts as **two cart events** but only **one visit with cart activity**.

Two visits included a cart addition and two included a purchase. The counts are equal, yet only one of the two cart visits led to a purchase in the same visit. The conversion rate is **1 ÷ 2 = 50%**.

Neha's visits also show why sampling matters. If only visit 2 were selected, the analysis would classify her as a shopper with cart activity and no observed purchase. Including visit 3 changes her classification to buyer.

## 2. Where do shoppers leave the funnel?

A **funnel** tracks how many visits reach each step in a defined order. [`ordered_funnel.sql`](ordered_funnel.sql) checks event times within each visit. Other actions can occur between steps.

| Stage reached in order | Visits | Conversion from previous stage | Share of visits with a view |
| --- | ---: | ---: | ---: |
| Viewed a product | 141,487 | — | 100% |
| Added to cart after a view | 23,986 | 16.95% | 16.95% |
| Purchased after that cart addition | 3,299 | 13.75% | 2.33% |

Of the 23,986 visits that progressed from a view to a cart addition, **20,687 had no later purchase recorded during that visit**. The logs capture where the recorded sequence stops. They do not reveal why the shopper stopped.

### Why are there two cart conversion rates?

- **13.75%** answers “After a shopper viewed a product and then added to the cart, how often did a purchase follow?” It uses 3,299 ÷ 23,986.
- **12.54%** answers “Across all visits with a cart addition, how often did a purchase follow?” It uses 4,088 ÷ 32,598. This also includes visits without a recorded view before the cart addition.

Both measures require strictly increasing timestamps. The shopper can buy any product during the visit. To study whether a shopper bought the exact item they added, the analysis would also need to match `product_id`.

<details>
<summary><strong>How the original 84.4% gap differs from conversion</strong></summary>

[`sql_analytics.py`](sql_analytics.py) counts distinct session IDs for each action independently. These groups overlap.

| Event type | Event rows | Distinct session IDs |
| --- | ---: | ---: |
| Product view (`view`) | 318,623 | 141,478 |
| Cart addition (`cart`) | 187,633 | 32,595 |
| Cart removal (`remove_from_cart`) | 128,186 | 15,987 |
| Purchase (`purchase`) | 42,551 | 5,091 |

The original calculation was **(32,595 − 5,091) ÷ 32,595 ≈ 84.4%**. It compares the sizes of two groups. It cannot identify which shoppers purchased after adding to their carts.

The ordered query explains the difference by checking all 5,091 visits with purchases.

| What happened in the purchase visit? | Visits |
| --- | ---: |
| At least one purchase followed a cart addition | 4,088 |
| No cart addition was recorded | 978 |
| All purchases occurred before the first cart addition | 23 |
| The last purchase and first cart addition had the same timestamp | 2 |
| **Total** | **5,091** |

Only the first row qualifies for the cart-to-purchase calculation. The two tied visits have no reliable order at the available time resolution. The 42,551 purchase rows also cannot be treated as 42,551 orders because the sample has no order ID.

</details>

## 3. Which shoppers generate the most activity?

A **behavioral cohort** groups users by what they did across all their sampled visits. The scripts apply the following rules from top to bottom and stop at the first match. Each user gets one label.

| Cohort used in the code | Rule | Users | User share | Interactions | Interaction share |
| --- | --- | ---: | ---: | ---: | ---: |
| High-Intent Buyers | At least one purchase | 4,986 | 4.3% | 156,539 | 23.1% |
| Cart Abandoners | At least one cart addition and no purchase | 24,315 | 20.8% | 357,223 | 52.8% |
| Window Shoppers | At least three views, no cart additions and no purchases | 11,479 | 9.8% | 68,551 | 10.1% |
| Bouncers (Low Engagement) | At most two views, no cart additions and no purchases | 75,923 | 65.1% | 94,680 | 14.0% |
| **Total** | **All observed users** | **116,703** | **100%** | **676,993** | **100%** |

An interaction is one recorded view, cart addition, cart removal or purchase. A cart removal contributes to activity but does not change the cohort rule. “Bouncers” is a custom label and does not measure the website's bounce rate.

### What stands out?

The “Cart Abandoners” group generated the most interactions in total. Its members averaged **14.69 interactions each** (357,223 ÷ 24,315), compared with **5.80** across all users. That is **2.53 times the sample average**. Buyers had the highest activity per user, averaging **31.40 interactions**.

The label “Cart Abandoners” means **cart activity with no purchase observed in the sample**. A shopper might have bought in a visit that was never selected. These groups describe observed behavior across the five months. They do not measure monthly retention or prove purchase intent.

**Validation.** The SQL and Pandas implementations agreed on the cohort and interaction count for every one of the 116,703 users. The regenerated Python export also matched the supplied [`user_segments.csv`](user_segments.csv). The user share for each cohort uses the number of distinct users as its denominator.

## 4. How the data pipeline works

| Step | File | What it does |
| --- | --- | --- |
| 1. Sample visits | [`data_pipeline.py`](data_pipeline.py) | Uses Pandas and NumPy to select session IDs separately from each monthly file, then combines their event rows. |
| 2. Load and count | [`sql_analytics.py`](sql_analytics.py) | Loads the sampled CSV into the `events` table in `ecommerce_analytics.db` and counts distinct session IDs by event type. |
| 3. Check event order | [`ordered_funnel.sql`](ordered_funnel.sql) | Finds the first view, the first cart addition after a view and the last purchase within each visit. It also checks cart conversion independently of views. |
| 4. Group users in SQL | [`sql_cohorts.py`](sql_cohorts.py) | Uses common table expressions (CTEs) to calculate user totals, then applies `CASE WHEN` rules to assign cohorts. |
| 5. Cross-check in Python | [`cohort_segmentation.py`](cohort_segmentation.py) | Creates a pivot table with one row per user and one column per action, applies the same rules and writes the user-level CSV. |

<details>
<summary><strong>Sampling method, monthly counts and data quality</strong></summary>

The pipeline loads six columns from one monthly file at a time. It removes missing session IDs from the selection pool, randomly chooses up to 30,000 IDs without replacement and retains every row for those IDs within that file. This keeps actions from the same visit together more reliably than sampling individual events.

| Month | Selected session IDs | Event rows |
| --- | ---: | ---: |
| October 2019 | 30,000 | 140,605 |
| November 2019 | 30,000 | 147,998 |
| December 2019 | 30,000 | 127,679 |
| January 2020 | 30,000 | 130,553 |
| February 2020 | 30,000 | 130,158 |
| **Total** | **150,000 selections** | **676,993** |

Twenty-three IDs appear in two months. Counting each ID once across the full sample gives **149,977 unique session IDs**.

- **Coverage.** Equal monthly targets can overrepresent quieter months. Visits crossing a month boundary may be incomplete. Results describe the sample.
- **Reproducibility.** The sampling script has no fixed random seed. Use the included archive to reproduce the figures above.
- **Memory.** Pandas reads the selected columns for a full month at a time. The script deletes each full monthly DataFrame and calls `gc.collect()` after filtering. It keeps the monthly samples in memory until it combines them.
- **Missing data.** All timestamps, action types, product IDs, user IDs and session IDs are present. The `category_code` field is empty in 98.3% of rows, limiting category comparisons.
- **Repeated rows.** There are 35,312 rows identical to an earlier row across the six exported fields. The analysis keeps them because those fields cannot distinguish repeated actions from duplicated logging. Interaction counts may be sensitive to this choice.

</details>

## 5. How to reproduce the results

Use Python 3 with Pandas and NumPy. The run was checked with Pandas 2.2.3 and NumPy 2.3.5. Python includes the `sqlite3` module. The ordered query uses SQLite window functions.

### Use the included sample

Open a terminal in a fresh copy of the project folder. Run the following commands in order. On Windows, use `py` in place of `python` if needed.

```bash
python -m pip install pandas numpy
python -m zipfile -e stratified_funnel_data.zip .
python sql_analytics.py
python sql_cohorts.py
python cohort_segmentation.py
```

The second command extracts [`stratified_funnel_data.zip`](stratified_funnel_data.zip). The first SQL script creates or replaces the local `events` table, and the final Python script overwrites `user_segments.csv`. Keep a copy of any local edits before rerunning.

To display the time-ordered funnel, run the following command after creating the database. You can also open the database in a SQLite client and run `ordered_funnel.sql` directly.

```bash
python -c "import sqlite3, pandas as pd; db=sqlite3.connect('file:ecommerce_analytics.db?mode=ro', uri=True); print(pd.read_sql_query(open('ordered_funnel.sql', encoding='utf-8').read(), db).to_string(index=False))"
```

### Optional · Generate a new sample

The five original monthly files are separate from the repository. Place `2019-Oct.csv`, `2019-Nov.csv`, `2019-Dec.csv`, `2020-Jan.csv` and `2020-Feb.csv` beside the scripts. Run `python data_pipeline.py` **in place of the ZIP extraction command**, then run the analysis scripts. Expect different counts after resampling.

## 6. What should the product team test?

The dataset contains no checkout-step events, payment errors, discount costs or profit figures. The following experiments require additional tracking.

| Design choice | Simplified guest checkout | Reminder with a discount |
| --- | --- | --- |
| Question | If sign-in or lengthy forms cause delays, would a shorter checkout help? | Does a discount generate enough extra purchases to cover its cost? |
| Eligible users | Shoppers reaching the relevant checkout step | Opted-in shoppers with an active cart, no completed purchase and over two hours of inactivity |
| Control group | Current checkout | Reminder without a discount |
| Test group | Guest checkout with fewer required fields | Identical reminder with 10% off |
| Primary outcome | Percentage of eligible users who complete a purchase | Contribution profit per eligible user after discounts and variable costs |
| Other measures to watch | Payment failures, cancellations and refunds | Purchase rate, order value and unsubscribes |

First, track checkout starts, account prompts, form errors and payment outcomes to identify friction. For either test, randomly assign users, keep their assignment consistent across visits and define the measurement window before launch. The two-hour delay and 10% offer are starting hypotheses. A third group receiving no reminder would help separate the effect of the message from the effect of the discount.

## 7. Planned Power BI dashboard

The proposed dashboard would show the ordered funnel, compare each cohort's user share with its interaction share, and display sample coverage by month. Each conversion measure would show its denominator so readers can distinguish all cart visits from visits that progressed through a view first.

The repository includes the event sample, the user-level export and the analysis code. The Power BI report file is still planned.
