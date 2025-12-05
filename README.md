# DataDiger SQL Project

This project contains SQL scripts to create and manage a simple database
named **DataDiger**, which includes four main tables: - **Customers** -
**Orders** - **Products** - **OrderDetails**

The project demonstrates essential SQL operations such as: - Creating
databases and tables\
- Inserting records\
- Updating and deleting data\
- Performing joins\
- Generating reports using aggregate functions

------------------------------------------------------------------------

## 📌 Database Structure

### **1. Customers Table**

Stores customer information. - `CustomerID` (PK) - `Name` - `Email` -
`Address`

### **2. Orders Table**

Stores order-related data. - `OrderID` (PK) - `CustomerID` (FK →
Customers) - `OrderDate` - `TotalAmount`

### **3. Products Table**

Contains product information. - `ProductID` (PK) - `ProductName` -
`Price` - `Stock`

### **4. OrderDetails Table**

Stores detailed order items. - `OrderDetailID` (PK) - `OrderID` (FK →
Orders) - `ProductID` (FK → Products) - `Quantity` - `SubTotal`

------------------------------------------------------------------------

## 📌 Features Demonstrated

### **✔ CRUD Operations**

-   Insert new records\
-   Update fields\
-   Delete unnecessary records

### **✔ Data Retrieval Queries**

-   Filtered search queries\
-   Ordering results\
-   Range-based queries

### **✔ Aggregate Functions**

-   `MAX()`, `MIN()`, `AVG()`
-   `SUM()`, `COUNT()`

### **✔ Reporting Queries**

-   Monthly order filters\
-   Top-selling products\
-   Total revenue reports

------------------------------------------------------------------------

## 📁 Files Included

-   `project_1_.sql` --- Main SQL script for the entire database project

------------------------------------------------------------------------

## 🚀 How to Use

1.  Open MySQL or any SQL client.\
2.  Run the entire SQL file (`project_1_.sql`).\
3.  Database *DataDiger* will be created automatically.\
4.  Execute additional queries for analysis or reporting.

------------------------------------------------------------------------

## Author

**Sujeet Sarvaiya**
