# SQL Case Studies: Danny’s Diner & Pizza Runner

Two SQL case studies that turn raw transaction data into business answers, written in MySQL.

| Case study | Focus | Tables |
|---|---|---|
| 🍜 Danny’s Diner | Customer spending, visits and loyalty points | `sales`, `menu`, `members` |
| 🍕 Pizza Runner | Orders, delivery performance, ingredients and profit | `runners`, `customer_orders`, `runner_orders`, `pizza_names`, `pizza_recipes`, `pizza_toppings` |

## 📁 Project Structure

```
.
├── README.md
├── dannys-diner/
│   ├── images/
│   ├── Schema.sql
│   ├── Data.sql
│   └── Solutions.sql
└── pizza-runner/
    ├── images/
    ├── Schema.sql
    ├── Data.sql
    └── Solutions.sql
```

## ▶️ How to Run

You need MySQL 8.0 or later (the solutions use CTEs and window functions).

For each case study, run the files in this order:

1. `Schema.sql` creates the database and tables.
2. `Data.sql` loads the sample data.
3. `Solutions.sql` answers the questions.

Run all three in the same session. If you open a new one, first select the database with `USE dannys_diner;` or `USE pizza_runner;`.

Note that the Pizza Runner schema drops and recreates the `pizza_runner` database.

## 🍜 Case Study 1: Danny’s Diner

**Questions covered**

- Total spend and number of visit days per customer
- First item bought, and the most popular items overall and per customer
- Purchases just before and after becoming a member
- Loyalty points, including the first-week membership bonus

**Key insights**

- Customer A spent the most ($76), followed by B ($74) and C ($36).
- Ramen was the most popular item, with 8 of 15 purchases.

## 🍕 Case Study 2: Pizza Runner

**Questions covered**

- **Pizza metrics:** order volumes, pizza types, customisations, and demand by hour and weekday
- **Runner and customer experience:** sign-ups, pickup time, distance, speed and success rate
- **Ingredient optimisation:** standard recipes, common extras and exclusions, ingredient totals
- **Pricing and ratings:** revenue, runner costs, profit and a new `runner_ratings` table

**Data cleaning**

The views `customer_orders_clean` and `runner_orders_clean` convert blank and `'null'` strings to real `NULL` values and strip units from distance and duration.

**Key insights**

- 14 pizzas were ordered across 10 orders, and 12 were delivered.
- Meatlovers was the most popular pizza (9 of the 12 delivered).
- 8 of 10 orders were delivered, a 20% cancellation rate.
- Average delivery duration was 23 minutes.
- Success rates were 100% for runner 1, 75% for runner 2 and 50% for runner 3.
- Revenue was $138 and runner pay $43.56, leaving $94.44 (no charge for extras).

## 🛠 Skills Demonstrated

- Joins, aggregations and `CASE` expressions
- CTEs, subqueries and views
- Window and ranking functions (`ROW_NUMBER`, `DENSE_RANK`)
- Date and time functions
- String functions (`FIND_IN_SET`, `GROUP_CONCAT`, `REPLACE`)
- Data cleaning and schema design
- Business KPI calculation

## 🙏 Credits

Case studies from Danny Ma’s [8 Week SQL Challenge](https://8weeksqlchallenge.com).
