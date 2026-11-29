# Craftique – Artisan & Handmade Goods E-commerce Database

A MySQL-based database management project designed to support an e-commerce platform dedicated to artisan and handmade products. Craftique provides a structured database solution for managing customers, sellers, products, inventory, orders, payments, and shipments.

## Overview

Craftique aims to connect local artisans with a broader customer base by providing the database foundation for an online marketplace focused on unique, handcrafted goods.

The project focuses on designing and implementing a relational database using MySQL. It applies core DBMS concepts, including database normalization, primary and foreign keys, stored procedures, triggers, views, and indexing to maintain data consistency and simplify database operations.

## Project Objectives

- Design a structured relational database for an artisan-focused e-commerce platform.
- Manage customers, sellers, products, orders, payments, and inventory.
- Maintain data integrity through constraints and database triggers.
- Automate repetitive database operations using stored procedures.
- Simplify data retrieval and reporting through SQL views.
- Build a database foundation that can be extended into a complete e-commerce application.

## Database Features

### 1. User and Customer Management
- Store customer information and contact details.
- Manage seller information.
- Maintain customer addresses.
- Support user-related notifications.

### 2. Product and Inventory Management
- Store product details and categories.
- Manage product stock and inventory locations.
- Maintain product discounts and coupons.
- Support product reviews and customer wishlists.

### 3. Cart and Order Management
- Maintain customer cart information.
- Store order details and order status.
- Track shipping and expected delivery dates.
- Associate delivery agents with shipments.

### 4. Payment Management
- Store payment information.
- Associate payments with customers and orders.
- Maintain payment dates and payment modes.

### 5. Database Automation
- Stored procedures for inserting and managing records.
- Triggers for automated inventory updates and business-rule enforcement.
- Views for product performance, customer order history, and sales reporting.

## Database Design

The database was designed using an Entity-Relationship (ER) diagram and converted into a relational schema.

The implementation includes the following tables:

| Table | Purpose |
|---|---|
| `customer` | Stores customer information |
| `seller` | Stores artisan and seller details |
| `product` | Stores product information |
| `category` | Organizes products into categories |
| `address` | Maintains customer addresses |
| `cart` | Stores cart items and quantities |
| `order` | Maintains customer orders |
| `payment` | Stores payment records |
| `inventory` | Tracks product stock |
| `discount` | Manages product discounts |
| `coupon` | Stores coupon information |
| `review` | Maintains product reviews |
| `feedback` | Stores customer feedback |
| `wishlist` | Maintains customers' wishlisted products |
| `shipment` | Tracks shipment information |
| `delivery_Agent` | Stores delivery agent details |
| `notification` | Maintains user notifications |

The database uses primary keys, foreign keys, unique constraints, and relational relationships to support data consistency and reduce redundancy.

## SQL Implementation

### Stored Procedures

Stored procedures were developed to automate repetitive database operations, including:

- Adding new customers.
- Adding sellers and products.
- Updating product stock.
- Generating sales and performance reports.

**Example – AddCustomer Procedure**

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
        First_Name,
        Last_Name,
        Email,
        Phone,
        Age,
        DOB
    )
    VALUES (
        p_FirstName,
        p_LastName,
        p_Email,
        p_Phone,
        p_Age,
        p_DOB
    );
END //

DELIMITER ;
```

### Triggers

Triggers were implemented to enforce business rules and automate database updates.

Key use cases include:

- Updating product inventory after an order is placed.
- Maintaining cart totals when items are added or updated.
- Preventing deletion of products associated with active orders.

### Views

SQL views were created to simplify reporting and data retrieval.

Examples include:

- Product performance based on sales and reviews.
- Customer order history.
- Top-selling products for artisan performance analysis.

**Example – TopSellingProducts View**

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

*Note: The SQL examples are taken from the project report. Actual execution depends on the final database schema and table relationships.*

## Technologies Used

- **MySQL** – Relational database management.
- **phpMyAdmin** – Database administration and SQL execution.
- **XAMPP** – Local server environment.
- **SQL** – Database queries, procedures, triggers, and views.
- **Lucidchart** – ER diagram design.

## Testing and Performance Analysis

The database was tested through different operations and simulated e-commerce scenarios.

Testing included:

- Customer, seller, and product record management.
- Order placement and payment-related operations.
- Inventory updates through triggers.
- Stored procedure execution.
- View creation and data retrieval.
- Data consistency and relational constraint validation.

Performance analysis focused on query execution, bulk insertion, and trigger behavior. Primary-key and foreign-key indexing helped improve data retrieval, while normalization reduced unnecessary data redundancy.

## Project Outcomes

- Designed and implemented a relational database for an artisan e-commerce platform.
- Organized customer, seller, product, order, payment, and shipment information.
- Applied database normalization and relational constraints.
- Automated selected operations using stored procedures and triggers.
- Developed SQL views for reporting and business insights.
- Demonstrated practical applications of DBMS concepts in an e-commerce scenario.

## Limitations

- No customer-facing or administrator frontend was developed.
- The database was not stress-tested under high transaction volumes.
- Real payment gateway integration was not implemented.
- Further validation is required before production deployment.

## Future Improvements

- Develop a frontend for customers, sellers, and administrators.
- Integrate a secure backend application.
- Connect real payment gateways.
- Improve scalability and transaction handling.
- Introduce advanced sales and product analytics.
- Develop a dedicated mobile application.

## Academic Information

- **Project Name:** Craftique – Artisan & Handmade Goods E-commerce Website
- **Course:** Database Management System Lab
- **Department:** Computer Science and Engineering
- **Institution:** Daffodil International University
- **Supervisor:** Md. Shah Jalal, Senior Lecturer, Department of CSE
- **Submission Date:** December 10, 2024

## References

1. [Artisan Entrepreneurship: A Systematic Literature Review and Research Agenda](https://www.researchgate.net/publication/325132814_Artisan_entrepreneurship_a_systematic_literature_review_and_research_agenda)
2. [MySQL Reference Manual](https://dev.mysql.com/doc/)
3. [phpMyAdmin Documentation](https://docs.phpmyadmin.net/)
4. [XAMPP Documentation](https://www.apachefriends.org/docs/)

---

**Craftique – Connecting Creativity, Craftsmanship, and Commerce.**
