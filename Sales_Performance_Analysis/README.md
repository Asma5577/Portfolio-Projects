# Sales Performance Analysis

## An ELT process has been perform on an e-commerce dataset to provide answers of some business questions.

## Project Summary

Over 1000+ sales records have been analysed using Python and Power BI to evaluate business performance and identify important revenue drivers. An interactive dashboard has been developed to represent KPIs, sales growth, best-selling products, most valuable customers, regional performance, and so on.

## Business Questions

The purpose of this analysis is to get answers to the following questions. The findings will help the stakeholders to make appropriate decisions for their business.

KPIs:
_ Expected Total Revenue
_ Total Revenue
_ Percentage of Returned Products
_ Repeat Purchase Rate
_ Average Order Value

- Which categorical products are sold the most?
- What percentage of total revenue does each product category contribute?
- Identify the 5 best-selling products or sort items in descending order.
- Make a chart of regions based on total customers so that we can identify where we have to invest more in advertising.
- Identify sales for each month
- List the traffic_source in asending/desending order so that the marketing team can focus more on necessary marketing strategies.
- Find out the most valuable customers to send new arrival information, advertise, and loyalty gifts.
- Find out the customers who order the least, so that the company can send a special offer such as a discount, coupon, or free shipping.

  
## Project Architecture
<img width="420" height="84" alt="image" src="https://github.com/user-attachments/assets/dbc4411a-9e21-4360-8c67-6f39b4a7fe2d" />


## Dataset
It’s a small dataset that contains sales records of an e-commerce store. The dataset is a single CSV file with over 1000 rows and 15 columns. It contains blank cells, null values, inconsistent data, and blank spaces. To better understand, Exploratory Data Analysis(EDA) has been performed. 

## Exploratory Data Analysis (EDA)
In this stage, only the dataset has been explored and inspected deeply to figure out where the cleaning should be performed. No cleaning or transformation has been performed here. 
Through the EDA, the following information about the dataset has been identified that will help us to conduct data cleaning and transformation. Details of the EDA are here.
**Findings:**
- Most of the columns in this dataset are of object type. “Quantity, unit_price, discount_pct, and shipping_fee” should be float type. Due to the dollar ($) sign and percentage (%) sign, they become object type.
- The customer_id, quantity, and shipping_fee columns contains null values.
- The dataset has 8 duplicate values. It has been removed in this stage.
customer_id, quantity, and shipping_fee columns contain null values.
- Inconsistent data has been noticed. Need to rename these to match the most common one. For example, east should be East. 

## Load
The dataset is imported into Power Query to perform necessary cleaning and transformation.


## Cleaning & Transformation 

- Some rows contain values with blank spaces; those are removed by using the TRIM () function.
- After loading a dataset, the first task will be checking the data types and fixing them to the right data types.
    -The index column was a string type. Here, it was converted into whole numbers.
    - The Order_date column was converted from string type to date type
      - The Product_quantity was converted  into a whole number(integer) from a string
    - Unit_price was converted to decimal from string
    - Shipping_fee was converted to an integer from a string

- In Traffic_source: The same values are written in different ways. So, the inconsistent data are modified to make them consistent.  For instance, Paid_search to Paid Search, social to Social, etc. 
- New Columns for order day, month, and week are created from the order_date column to represent sales trends.
- Total_price has been calculated in a new row to identify the revenue.
**Unit Price * (1 - (discount_pct / 100)) * quantity **

## Notes: 
Customer_id column has some empty values, which means someone placed the order, but we didn’t get the customer information. So, orders are placed from guest accounts.
Quantity column has some null values, but the customer completed the order, and the products were delivered. So, it is not appropriate to perform any calculation to populate these cells. As the order is valid, we can consider that they placed an order of 1 unit.
Shipping_fees column has some null values. It is populated it with 0.


## Visualization
The findings are represented as a dashboard using Power BI. 


## Limitation
- The dataset only has records of orders, which means only the orders table. We don’t have any detailed information about products and customers. So, it is not possible to conduct data modeling.
- In the dataset,  a column named payment_method contains the type of payment method used, but we didn’t get any information about what percentage each method charges.
- In the order_status column, some values represent that the order is either in the shipping or processing stage. So, we cannot be sure whether the order will be completed or returned. To consider this situation, we assume the order is in these stage are not making revenue at this moment.


## Recommendation

- The products sold from all categories are not varied hugely, but the highest-selling category is Beauty and the lowest are Sports and Electronics. So, new strategies can be applied to the Sports and Electronics categories to improve sales.
- Among all the products, revenue from running shoes is the highest, but the rest of the products are making moderate revenue.
- During the whole year, the minimum orders have been placed in May, August, and September, and on Thursdays and Saturdays, making the least revenue.
- All the advertising sources are performing almost equally. If the company wants to invest more in advertising or campaigning, it can pay similar attention to every platform.
- From the visual diagram, the company can pick a number of customers who spend the least on purchases and offer special prices, coupons, free shipping, and so on to encourage buying more stuff.

## Dashboard
<img width="608" height="338" alt="image" src="https://github.com/user-attachments/assets/1ab07eeb-3df6-4a2c-a82b-d77e4b10b7d9" />


