# JDBC Simple CRUD Project (Java + MySQL + Swing)

A simple **Java Desktop Application** using **JDBC, MySQL, and Swing GUI** that demonstrates **CRUD operations** (Create, Read, Update, Delete) on a MySQL database.

---

## 🚀 Features
- ✅ Connects Java application to **MySQL database** using **JDBC Driver**.
- ✅ GUI built with **Java Swing**.
- ✅ **Add Records** – insert user details into database.
- ✅ **View Records** – display all users in a JTable.
- ✅ **Update Records** – edit and update existing user details.
- ✅ **Delete Records** – remove records by selecting a row.

---

## 🛠️ Tech Stack
- **Language:** Java (Core)
- **GUI:** Swing
- **Database:** MySQL
- **Database Connectivity:** JDBC

---

## 📂 Database Setup
Create a MySQL database and table:

```sql
CREATE DATABASE testdb;

USE testdb;

CREATE TABLE register (
    S_ID INT AUTO_INCREMENT PRIMARY KEY,
    Name VARCHAR(50),
    LastName VARCHAR(50),
    Address VARCHAR(100),
    PhoneNumber VARCHAR(20),
    Password VARCHAR(50),
    Email VARCHAR(100)
);
