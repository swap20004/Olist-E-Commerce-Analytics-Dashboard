# Olist-E-Commerce-Analytics-Dashboard
This project focuses on analyzing e-commerce order, payment, delivery, and customer review data to understand sales performance, shipping impact on ratings, and regional order patterns. The dashboard was built using Microsoft Excel and Power BI/Tableau to transform raw e-commerce data into meaningful insights through interactive visualizations.


## Dataset Used

https://drive.google.com/drive/folders/1A6Vn-whch5IxExS9DVCxPhPA4TCI3laz?usp=sharing


## Questions(KPI)

* Total Orders
* Total Revenue
* Avg Ratings
* Avg Days
* Relationship Between Shipping Days vs Review Score
* Weekday vs Weekend Payment Statistics
* No. of Orders with Review Score 5 and Payment Type
* Avg No. of Delivery Days for Pet Shop vs Others
* Avg Price and Payment for Sao Paulo vs Others


## Dashboard Interaction

https://github.com/swap20004/Olist-E-Commerce-Analytics-Dashboard/blob/main/Screenshot%202026-12-04%20165041.png


## Process

* Used an Olist e-commerce dataset containing order details, payment types and values, delivery timelines, customer states, order statuses, and review scores.
* Performed data cleaning and preprocessing using Microsoft Excel.
* Handled missing values, standardized date/shipping duration fields, and grouped delivery windows for analysis.
* Structured the dataset for visualization and created calculated measures for KPIs such as Total Revenue, Avg Ratings, Avg Days, and weekday/weekend payment         shares.
* Imported the cleaned dataset into Power BI / Tableau.
* Created multiple visualizations covering KPI cards, shipping-to-rating trends, payment splits, 5-star order counts by payment method, delivery days, and regional   price/payment comparisons.
* Added interactive filters (Month, customer_state, order_status, and Reset) to allow dynamic exploration of e-commerce data.


## Dashboard

<img width="1413" height="802" alt="Screenshot 2026-12-04 165041" src="https://github.com/user-attachments/assets/6f13aeac-8114-4dcb-ba07-de47d7686ab8" />


## Project Insights

* The platform records 96K total orders and 16.01M in total revenue, with an average rating of 4.1 and an average delivery time of 13 days.
* Longer shipping times negatively impact ratings: average ratings stay high at 4.5 (0–3 days), 4.4 (4–7 days), and 4.3 (8–15 days), before dropping to 3.6 for       deliveries taking 15+ days.
* Weekday payments account for 11.91M (77.21%) of payment volume compared to 3.51M (22.79%) on weekends, while credit_card leads 5-star orders by a wide margin at    44K (ahead of boleto at 11K, voucher at 2K, and debit_card at 1K).
* Average delivery days sit at 11 days for pet_shop, 12 days for market_place, and 13 days each for audio and eletronicos.
* Sao Paulo has a lower average price (109) and average payment value (136) compared to other regions (128 average price and 165 average payment value).


  ## Final Conclusion

  The Olist E-Commerce Analytics Dashboard provides valuable insights into order volume, revenue generation, payment preferences, and delivery performance. By        visualizing e-commerce data through interactive dashboards, businesses can shorten shipping times to protect review scores, optimize payment experiences, and       tailor regional pricing strategies.
