# Byte DB — E-Commerce Database

> **Completed:** Second Semester, Second Year (Spring 2024)  
> **Status:** Archived time capsule — untouched, just pure nostalgia.

Our first encounter with databases. Learning what tables, primary keys, and foreign keys actually mean, translating a reference ERD into our own schema, and building it all in **Microsoft Access** — queries, relationships, the whole thing — while figuring it out as we went.

Writing this README years later just to look back on those early college days and give this little piece of history a proper home.

---

## Course Context — Database Fundamentals

This project supported our **Database** course in the second semester of second year. The goal was to take a real-world domain, design a relational schema from scratch, and implement it as a working database.

We started from a reference e-commerce ERD, adapted it to our own design, iterated through multiple versions, and delivered a fully relational **Microsoft Access** database with tables, relationships, and sample data.

---

## About the Project

**Byte DB** is a relational database design for an e-commerce platform — covering users, products, categories, shopping carts, orders, payments, shipping, reviews, suppliers, and promotions.

The project went through three major ERD iterations:

1. **Reference ERD** — the textbook schema we used as a starting point (~20 tables covering users, products, orders, payments, and reviews)
2. **Adapted ERD** — our own restructured version, adding suppliers, simplifying some relationships, and tailoring it to our Access implementation
3. **Final ERD** — the polished, color-coded version grouping tables by domain (users, products, orders, payments, shipping, promotions)

No SQL Server, no code — just **Microsoft Access 2016+**, draw.io diagrams, and a lot of learning.

---

## What's Inside

### Database Schema (Final — 18 Tables)

| Domain | Tables | Key Fields |
|---|---|---|
| **Users** | `Site_User`, `user_address`, `Address` | Name, Gender, Email, Phone, Password, is_Admin |
| **Products** | `Product`, `Product_Category`, `Product_Item` | Name, Image, Description, Price, SKU, Quantity_in_stock |
| **Cart** | `Cart`, `Cart_Item` | User_Id, Cart_Id, UniqueID, Quantity |
| **Orders** | `Order`, `Order_Items`, `Order_status`, `Shiping_Method` | Order_date, Order_Total, Shipping_Status |
| **Payments** | `User_Payment_Method`, `Payment_Type` | Provider, account_number, expiry_date, is_default |
| **Reviews** | `User_Review` | Rating_Value, Comment |
| **Promotions** | `Promotion`, `Promotion_Category` | discount_rate, start_date, end_date |

### Project Archive

| File | Description |
|---|---|
| `final product say msa NEW.accdb` | Final Microsoft Access database (latest version) |
| `final product say msa 3-6.accdb` | Earlier iteration of the database |
| `the_final_product_say_msa.drawio` | ERD source file (editable in draw.io) |
| `erd_ecommerce_database.png` | Reference ERD — the textbook schema we started from |
| `WhatsApp Image 2024-04-22...jpg` | Team's adapted ERD (mid-progress snapshot) |
| `WhatsApp Image 2024-05-01...jpg` | Final color-coded ERD |
| `Byte system request.docx` | Project requirements document |
| `Byte.pptx` | Final presentation deck |

---

## A Note on the Files

You'll find charming relics everywhere in this repo — filenames like `final product say msa NEW.accdb` and `final product say msa 3-6.accdb`, ERD screenshots sent over WhatsApp, and a draw.io diagram that went through countless revisions.

None of it is meant to be renamed or polished away. It's a snapshot of our second year, second semester — our first real database, wrestling with Access relationships right before deadlines, and having a great time doing it.

---

## The Team

- **Abdelrahman Gamal**
- **Marvi Atef**
- **Marwan Mohamed**
- **Menna Ramadan**
- **Mohamed Haggag** *(Leader)*
- **Shahd Mostafa**

---

*Second semester, second year, 2024 — First database, Access relationships, and great vibes.* 🗄️
