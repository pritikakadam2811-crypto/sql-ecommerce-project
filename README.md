 HarryShop - E-Commerce Database Project (MySQL)



> Project Overview
HarryShop is a relational database project for an e-commerce store that sells coding-themed products like hoodies, mugs, stickers, notebooks, and accessories.

This project demonstrates real-world database concepts such as:
- Database design
- Table relationships
- Primary & Foreign Keys
- SQL queries and data analysis
  

> Technologies Used
- MySQL
- SQL
  



> Database Tables
- Customers
- Products
- Orders
- Order Items
- Payments



 🔗 ER Diagram
![ER Diagram](er_diagram.png)


CUSTOMERS
---------
customer_id (PK)
name
email
city
signup_date
        │
        │ 1-to-many
        ▼
ORDERS
---------
order_id (PK)
customer_id (FK)
order_date
order_status
        │
        │ 1-to-many
        ▼
ORDER_ITEMS
---------
order_item_id (PK)
order_id (FK)
product_id (FK)
quantity
      ▲                 ▲
      │ many-to-1      │ many-to-1
      │                │
PRODUCTS            ORDERS

PRODUCTS
---------
product_id (PK)
product_name
category
price
stock


ORDERS
---------
order_id (PK)
customer_id (FK)
order_date
order_status
        │
        │ 1-to-1 (or 1-to-many optional)
        ▼
PAYMENTS
---------
payment_id (PK)
order_id (FK)
payment_mode
amount
payment_date



```sql
SELECT SUM(amount) AS total_revenue
FROM payments;
