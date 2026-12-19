# Customer Shopping Behavior Analysis: Python, SQL and Power BI

## The Problem

A retail company noticed that its customers' buying habits were changing across age groups, product types and payment choices. Management did not know which factors (discounts, reviews, seasons, subscriptions, shipping) really push customers to buy, or what makes them come back.

This project answers one question: **how can the company use its shopping data to understand customers, keep them engaged, and improve marketing and product decisions?**

The data has 3,900 purchases and 18 columns: customer details (age, gender, location, subscription), purchase details (item, category, amount, season, size, color) and shopping behavior (discounts, review rating, shipping type, previous purchases, how often they buy).

## Tools Used

| Tool | Used for |
|---|---|
| Python (pandas, SQLAlchemy) | Cleaning the data and sending it to a database |
| SQL | Asking business questions and getting answers from the data |
| Power BI | Showing the results in an interactive dashboard |
| Jupyter Notebook | Running and explaining the Python steps |

## How I Solved It

**1. Cleaned the data in Python**
- Found 37 empty review ratings and filled each one with the median (the middle value) rating of its product category.
- Renamed the columns to clean lowercase names with underscores.
- Created `age_group`, which splits customers into four equal-sized groups: Young Adult, Adult, Middle-aged and Senior.
- Created `purchase_frequency_days`, which turns words like "Weekly" or "Monthly" into a number of days.
- Removed `promo_code_used` because it was an exact copy of `discount_applied`.

**2. Moved the data into a SQL database**
I connected Python to the database and loaded the cleaned table, so the data could be questioned with SQL.

**3. Answered 10 business questions with SQL**
Revenue by gender, discount users who still spent a lot, top-rated products, shipping types, subscribers vs. non-subscribers, most discounted products, customer groups (New, Returning, Loyal), best sellers per category, repeat buyers and subscriptions, and revenue by age group.

**4. Built a Power BI dashboard**
An interactive dashboard so managers can explore the results without reading code.
![ Power BI Dashborard](Power%20BI%20image.png)

## Key Findings

- **Total sales:** $233,081 from 3,900 purchases, about $59.76 per purchase.
- **Gender:** men made 68% of purchases (2,652) and brought in $157,890, against $75,191 from women. The average spend per purchase is almost the same ($59.54 for men, $60.25 for women), so men bring more revenue because there are more of them, not because they spend more.
- **Subscribers spend the same as non-subscribers.** Only 27% of customers are subscribed (1,053), and their average purchase is $59.49 against $59.87 for non-subscribers. Subscribing does not yet make customers spend more.
- **Discounts do not stop big spending:** 839 of the 1,677 discounted purchases (50%) were still above the average purchase amount.
- **Most customers are loyal:** about 80% (3,116) have made more than 10 previous purchases, 701 are "Returning" and only 83 are "New". Customers who keep buying are not much more likely to subscribe (28% of repeat buyers are subscribed, close to the 27% overall).
- **Express shipping customers spend a little more:** $60.48 per purchase against $58.46 for Standard.
- **Most discounted products:** Hat (50% of purchases), Sneakers (49.7%) and Coat (49.1%).
- **Best rated products:** Gloves (3.86), Sandals (3.84) and Boots (3.82). The top ratings are all very close, so no product stands out strongly.
- **Age:** Young Adults bring in the most revenue ($62,143), but the four age groups are close together (the lowest is $55,763).
- **Categories:** Clothing is the biggest earner at $104,264 (45% of all sales), followed by Accessories ($74,200), Footwear ($36,093) and Outerwear ($18,524).

## Recommendations

- **Make subscriptions worth it:** add real benefits for subscribers, because right now they spend no more than others.
- **Reward loyal customers:** a loyalty program can protect the large group of repeat buyers and encourage the few new customers to stay.
- **Review the discount policy:** about half of purchases for some products are discounted, so check that discounts add sales and do not just reduce profit.
- **Promote strong products:** feature the top-rated and best-selling items in campaigns.
- **Target marketing:** focus on Clothing, young adults and express-shipping customers, and find ways to attract more women, who make up only 32% of purchases.
