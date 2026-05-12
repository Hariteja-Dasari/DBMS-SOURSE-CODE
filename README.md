# Online Mobile Shopping Database System

A simple DBMS mini project developed using **MySQL** for managing an online mobile shopping platform.
This project demonstrates database design, table relationships, SQL queries, and data management operations.

---

## 📌 Project Description

The **Online Mobile Shopping Database System** helps manage:

* Users
* Mobile products
* Shopping cart
* Orders
* Order details
* Admin management

The project is designed for learning and practicing **DBMS concepts** such as:

* Relational databases
* Primary & Foreign Keys
* SQL Queries
* Joins
* Aggregate Functions
* Subqueries

---

# 🛠 Technologies Used

* MySQL
* SQL
* DBMS Concepts

---

# 📂 Database Name

```sql
OnlineMobileShopping
```

---

# 🗄 Tables Included

## 1. Users

Stores customer details.

| Column   | Description      |
| -------- | ---------------- |
| user_id  | Unique user ID   |
| name     | Customer name    |
| email    | User email       |
| password | User password    |
| phone    | Phone number     |
| address  | Customer address |

---

## 2. Mobiles

Stores mobile product details.

| Column    | Description      |
| --------- | ---------------- |
| mobile_id | Unique mobile ID |
| name      | Mobile name      |
| brand     | Brand name       |
| price     | Mobile price     |
| stock     | Available stock  |

---

## 3. Cart

Stores cart information.

| Column    | Description      |
| --------- | ---------------- |
| cart_id   | Cart ID          |
| user_id   | User reference   |
| mobile_id | Mobile reference |
| quantity  | Quantity added   |

---

## 4. Orders

Stores order details.

| Column       | Description    |
| ------------ | -------------- |
| order_id     | Order ID       |
| user_id      | User reference |
| order_date   | Order date     |
| total_amount | Total bill     |
| status       | Order status   |

---

## 5. Order_Details

Stores ordered product details.

| Column          | Description      |
| --------------- | ---------------- |
| order_detail_id | Detail ID        |
| order_id        | Order reference  |
| mobile_id       | Mobile reference |
| quantity        | Ordered quantity |
| price           | Product price    |

---

## 6. Admin

Stores administrator details.

| Column   | Description    |
| -------- | -------------- |
| admin_id | Admin ID       |
| name     | Admin name     |
| email    | Admin email    |
| password | Admin password |

---

# 🔑 SQL Features Used

* CREATE DATABASE
* CREATE TABLE
* PRIMARY KEY
* FOREIGN KEY
* INSERT
* SELECT
* JOIN
* GROUP BY
* SUM()
* COUNT()
* UPDATE
* DELETE
* SUBQUERIES

---

# 📊 Sample Queries

## View All Mobiles

```sql
SELECT * FROM Mobiles;
```

## View Low Stock Mobiles

```sql
SELECT * FROM Mobiles WHERE stock < 10;
```

## Total Sales Amount

```sql
SELECT SUM(total_amount) AS Total_Sales FROM Orders;
```

## Best Selling Mobile

```sql
SELECT mobile_id, SUM(quantity) AS Total_Sold
FROM Order_Details
GROUP BY mobile_id
ORDER BY Total_Sold DESC LIMIT 1;
```

---

# 🚀 How to Run

1. Install MySQL.
2. Open MySQL Workbench or command line.
3. Copy the SQL script.
4. Execute the script.
5. Database and tables will be created automatically.

---

# 📈 Advantages

* Easy to manage mobile products
* Efficient order tracking
* Organized customer data
* Demonstrates real-world DBMS implementation
* Useful for academic mini projects

---

# 🔮 Future Enhancements

* Online payment integration
* User authentication encryption
* Product reviews and ratings
* Delivery tracking system
* Search and filter functionality

---

# 👨‍💻 Contributors

* M.Pavithra Pranavi
* G.Sruthi
* CH.Pranitha
* D.Hariteja

---

# 📚 Learning Outcomes

This project helps understand:

* Database normalization
* Table relationships
* SQL query execution
* Data consistency
* Relational database management systems

