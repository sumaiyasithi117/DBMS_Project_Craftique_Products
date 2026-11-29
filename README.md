
# 🧶 Craftique
### 🎨 Artisan & Handmade Goods E-commerce Database

<p align="center">
  <img src="https://img.shields.io/badge/Project-Craftique-9B6A45?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Tool-phpMyAdmin-6C78AF?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Environment-XAMPP-FB7A24?style=for-the-badge" />
</p>

<p align="center">
  <i>Connecting Creativity, Craftsmanship, and Commerce.</i>
</p>

---

## 🌿 Overview

**Craftique** is a database management project designed for an e-commerce platform dedicated to artisan and handmade products.

The project aims to bridge the gap between local artisans and customers by creating a structured database system where handmade products, sellers, customers, orders, payments, and inventory can be efficiently managed.

Built with **MySQL**, Craftique demonstrates practical applications of relational database concepts, including normalization, SQL queries, stored procedures, triggers, views, and indexing.

## 🎯 Project Objectives

- 🛍️ Design a relational database for an artisan-focused e-commerce platform.
- 👥 Manage customer, seller, and product information efficiently.
- 📦 Maintain product inventory, orders, and shipment records.
- 🔐 Ensure data integrity using primary keys, foreign keys, and constraints.
- ⚙️ Automate repetitive database operations using stored procedures and triggers.
- 📊 Simplify reporting and data retrieval through SQL views.
- 🚀 Build a scalable database foundation for future e-commerce development.

## ✨ Key Features

### 👤 Customer & Seller Management
- Store customer information and contact details.
- Manage artisan and seller profiles.
- Maintain customer addresses.
- Support user-related notifications.

### 🛒 Product & Inventory Management
- Organize products by categories.
- Maintain product descriptions and pricing.
- Track available stock and inventory locations.
- Manage discounts and promotional coupons.
- Support product reviews and wishlists.

### 📋 Cart & Order Management
- Maintain customer cart information.
- Store order details and order status.
- Track shipping and expected delivery dates.
- Associate delivery agents with shipments.

### 💳 Payment Management
- Store payment information.
- Associate payments with customers and orders.
- Maintain payment dates and payment methods.

### ⚙️ Database Automation
- Stored procedures for repetitive database operations.
- Triggers for automated inventory updates.
- Views for sales reports and product performance.
- Constraints to maintain data consistency.

## 🗂️ Database Design

The database was designed using an **Entity-Relationship (ER) Diagram** and converted into a relational schema.

### 📌 Database Tables

| Table | Description |
|---|---|
| `customer` | Customer information |
| `seller` | Artisan and seller details |
| `product` | Product information |
| `category` | Product categories |
| `address` | Customer addresses |
| `cart` | Shopping cart records |
| `order` | Customer orders |
| `payment` | Payment records |
| `inventory` | Product stock management |
| `discount` | Product discounts |
| `coupon` | Promotional coupons |
| `review` | Product reviews |
| `feedback` | Customer feedback |
| `wishlist` | Wishlisted products |
| `shipment` | Shipment information |
| `delivery_Agent` | Delivery agent details |
| `notification` | User notifications |

**Database Design Principles:**
- Primary Key (PK)
- Foreign Key (FK)
- Unique Constraints
- Relational Integrity
- Database Normalization

### 🖼️ Entity-Relationship (ER) Diagram
<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/1b09cca9-77d8-44b5-9e28-988cfac4fbc5" />


## 🧠 SQL Implementation

### 1️⃣ Stored Procedures

Stored procedures were developed to automate repetitive database operations.

**Implemented operations:**
- Adding new customers.
- Adding sellers and products.
- Updating product stock.
- Generating sales and performance reports.

**Example: AddCustomer Procedure**

```sql
DELIMITER //

CREATE PROCEDURE AddCustomer(
    IN p_FirstName VARCHAR(50),
    IN p_LastName VARCHAR(50),
    IN p_Email VARCHAR(100),
    IN p_Phone VARCHAR(15),
    IN p_Age INT,
    IN p_DOB DATE
)
BEGIN
    INSERT INTO customer (
        First_Name, Last_Name, Email,
        Phone, Age, DOB
    )
    VALUES (
        p_FirstName, p_LastName, p_Email,
        p_Phone, p_Age, p_DOB
    );
END //

DELIMITER ;
```

### 2️⃣ Triggers

Triggers were implemented to enforce business rules and automate database updates.

**Key use cases:**
- 📦 Updating product inventory after an order is placed.
- 🧮 Maintaining cart totals when items are added or updated.
- 🛡️ Preventing deletion of products associated with active orders.

### 3️⃣ SQL Views

Views were created to simplify data retrieval and generate useful reports.

**Implemented views include:**
- 📊 Product performance based on sales and reviews.
- 👤 Customer order history.
- 🏆 Top-selling products for artisan performance analysis.

**Example: TopSellingProducts View**

```sql
CREATE VIEW TopSellingProducts AS
SELECT
    p.Product_ID,
    p.Product_Name,
    SUM(o.Order_Amount) AS Total_Sales
FROM product p
JOIN `order` o
    ON p.Product_ID = o.Product_ID
GROUP BY
    p.Product_ID,
    p.Product_Name
ORDER BY Total_Sales DESC;
```

> 💡 The SQL examples are taken from the project report. Actual execution depends on the final database schema and table relationships.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| 🐬 MySQL | Relational Database Management |
| 🖥️ phpMyAdmin | Database Administration |
| ⚡ XAMPP | Local Server Environment |
| 💾 SQL | Queries, Procedures, Triggers & Views |
| 📐 Lucidchart | ER Diagram Design |

## 🧪 Testing & Performance Analysis

The database was tested using different operations and simulated e-commerce scenarios.

**Testing included:**
- ✅ Customer, seller, and product record management.
- ✅ Order placement and payment-related operations.
- ✅ Inventory updates through triggers.
- ✅ Stored procedure execution.
- ✅ SQL view creation and data retrieval.
- ✅ Relational constraints and data consistency validation.

**Performance observations:**
- Primary-key and foreign-key indexing helped improve data retrieval.
- Stored procedures simplified repetitive operations.
- Database normalization helped reduce unnecessary data redundancy.

## 🏆 Project Outcomes

Through this project, we successfully demonstrated:

- A structured relational database for an artisan e-commerce platform.
- Efficient organization of customer, seller, product, order, and shipment data.
- Practical implementation of database normalization and relational constraints.
- Automation using stored procedures and triggers.
- Simplified reporting through SQL views.
- Real-world applications of Database Management System concepts.

## ⚠️ Limitations

- No customer-facing or administrator frontend was developed.
- The database was not stress-tested under high transaction volumes.
- Real payment gateway integration was not implemented.
- Additional security and production-level validation are required.

## 🚀 Future Improvements

- 🌐 Develop a complete frontend for customers, sellers, and administrators.
- 🔗 Integrate a secure backend application.
- 💳 Connect real payment gateways.
- 📈 Introduce advanced sales and product analytics.
- 📱 Develop a dedicated mobile application.
- ⚡ Improve database scalability and transaction handling.

## 🎓 Academic Information

| Information | Details |
|---|---|
| **Project Name** | Craftique – Artisan & Handmade Goods E-commerce Website |
| **Course** | Database Management System Lab |
| **Department** | Computer Science and Engineering |
| **Institution** | Daffodil International University |
| **Submission Date** | December 10, 2024 |

## 📚 References

1. [Artisan Entrepreneurship – A Systematic Literature Review](https://www.researchgate.net/publication/325132814_Artisan_entrepreneurship_a_systematic_literature_review_and_research_agenda)
2. [MySQL Reference Manual](https://dev.mysql.com/doc/)
3. [phpMyAdmin Documentation](https://docs.phpmyadmin.net/)
4. [XAMPP Documentation](https://www.apachefriends.org/docs/)

---

<p align="center">
  <b>🧶 Craftique</b>
  <br/>
  <i>Where Every Handmade Product Tells a Story.</i>
  <br/><br/>
  ⭐ Designed with creativity and powered by MySQL.
</p>
