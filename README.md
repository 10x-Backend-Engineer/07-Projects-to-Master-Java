# 🚀 7 Java Projects to Master Java

### 💻 From Beginner to Intermediate | Full Portfolio Series

<p align="center">
  <img src="https://img.shields.io/badge/Java-Projects-orange?style=for-the-badge&logo=java" />
  <img src="https://img.shields.io/badge/Level-Beginner_to_Intermediate-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Focus-OOP%20%7C%20Backend%20%7C%20Logic-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Projects-7-success?style=for-the-badge" />
</p>

> **Credit:** Natasha • AI (@the.natasha.ai) on Instagram

## 🎯 About This Repository

This repository is a **complete Java roadmap through real projects**.
You don’t just learn theory — you **build real applications**.

---

## 🧠 Skills You Will Master

- ✔ OOP (Object-Oriented Programming)
- ✔ Collections & Data Structures
- ✔ File Handling & Persistence
- ✔ Exception Handling
- ✔ Networking (Sockets)
- ✔ Algorithms & Logic

---

## 📂 Projects Overview

| # | Project                      | Difficulty | Concepts     |
| - | ---------------------------- | ---------- | ------------ |
| 1 | 🎓 Student Management System | 🟢 Easy    | CRUD, OOP    |
| 2 | 📚 Library System            | 🟢 Easy    | File I/O     |
| 3 | 🧾 Invoice Generator         | 🟡 Medium  | Calculations |
| 4 | 🏦 Banking App               | 🟡 Medium  | Exceptions   |
| 5 | 🍽 Restaurant System         | 🟡 Medium  | Enums        |
| 6 | 💬 Chat App                  | 🔴 Hard    | Sockets      |
| 7 | 🎬 Movie Recommender         | 🔴 Hard    | Algorithms   |

---

# 📌 1. Student Management System

### 🎯 Goal

Learn OOP + CRUD operations

### 📁 Folder Structure

```
student-management-system/
├── src/
│   ├── Main.java
│   ├── models/
│   │   └── Student.java
│   ├── services/
│   │   └── StudentService.java
│   └── utils/
│       └── Validator.java
└── README.md
```

### 🔑 Key Concepts
- Object-Oriented Programming (OOP)
- ArrayList & Collections Framework
- CRUD Operations (Create, Read, Update, Delete)
- Input/Output handling

### 📚 Useful Resources
- [Java Classes and Objects](https://docs.oracle.com/javase/tutorial/java/javaOO/classes.html)
- [Java ArrayList](https://www.w3schools.com/java/java_arraylist.asp)

### ✅ Features to Implement
- Add, View, Update, and Delete students
- Search by ID or Name

---

# 📌 2. Library Book Borrowing System

### 🎯 Goal

Work with file storage or database

### 📁 Folder Structure

```
library-system/
├── src/
│   ├── Main.java
│   ├── models/
│   │   ├── Book.java
│   │   └── User.java
│   ├── repository/
│   │   └── FileStorage.java
│   └── services/
│       └── LibraryService.java
└── data/
    ├── books.txt
    └── users.txt
```

### 🔑 Key Concepts
- File I/O (BufferedReader/Writer)
- JDBC (Optional for DB connection)
- Date and Time API
- Data Persistence

### 📚 Useful Resources
- [Java File Handling](https://docs.oracle.com/javase/tutorial/essential/io/)
- [Java JDBC Basics](https://docs.oracle.com/javase/tutorial/jdbc/)

### ✅ Features to Implement
- Register Users
- Borrow and Return Books
- Track Due Dates
- Save data to file/DB

---

# 📌 3. Billing / Invoice Generator

### 🎯 Goal

Practice calculations & formatting

### 📁 Folder Structure

```
billing-generator/
├── src/
│   ├── Main.java
│   ├── models/
│   │   ├── Invoice.java
│   │   └── LineItem.java
│   ├── services/
│   │   └── CalculatorService.java
│   └── utils/
│       └── Formatter.java
└── output/
    └── invoice.txt
```

### 🔑 Key Concepts
- Loops (For/While)
- BigDecimal (for accurate money calculations)
- String Formatting
- Console Output

###  Useful Resources
- [Java Number Formatting](https://docs.oracle.com/javase/tutorial/java/data/numberformat.html)
- [Java BigDecimal](https://docs.oracle.com/javase/8/docs/api/java/math/BigDecimal.html)

### ✅ Features to Implement
- Add items to invoice
- Calculate Subtotal, Tax, and Total
- Generate formatted text output
- Save invoice to file

---

# 📌 4. Banking Application

### 🎯 Goal

Handle transactions & validations

### 📁 Folder Structure

```
banking-app/
├── src/
│   ├── Main.java
│   ├── models/
│   │   ├── Account.java
│   │   └── Transaction.java
│   ├── services/
│   │   └── BankService.java
│   └── utils/
│       └── Validation.java
└── README.md
```

### 🔑 Key Concepts
- Encapsulation (private fields)
- Exception Handling (Insufficient Funds)
- ArrayList for Transaction History
- Validation Logic

### 📚 Useful Resources
- [Java Exception Handling](https://docs.oracle.com/javase/tutorial/essential/exceptions/)
- [Java Encapsulation](https://www.w3schools.com/java/java_encapsulation.asp)

### ✅ Features to Implement
- Create Account with PIN/Validation
- Deposit and Withdraw money
- View Transaction History
- Check Balance

---

# 📌 5. Restaurant Ordering System

### 🎯 Goal

Manage menus and orders

### 📁 Folder Structure

```
restaurant-system/
├── src/
│   ├── Main.java
│   ├── models/
│   │   ├── MenuItem.java
│   │   └── Order.java
│   ├── services/
│   │   ├── MenuManager.java
│   │   └── OrderManager.java
│   └── enums/
│       └── Category.java
└── data/
    └── menu.json
```

###  Key Concepts
- Enumerations
- HashMaps (Menu storage)
- Complex Object Relationships
- State Management

### 📚 Useful Resources
- [Java Enums](https://docs.oracle.com/javase/tutorial/java/javaOO/enum.html)
- [Java HashMap](https://www.w3schools.com/java/java_hashmap.asp)

### ✅ Features to Implement
- Display categorized menu
- Take orders
- Calculate total with tax
- Generate receipt

---

# 📌 6. Chat Application (Sockets)

### 🎯 Goal

Learn networking & real-time systems

### 📁 Folder Structure

```
chat-app/
├── src/
│   ├── server/
│   │   ├── ChatServer.java
│   │   └── ClientHandler.java
│   ├── client/
│   │   └── ChatClient.java
│   └── utils/
│       └── Constants.java
└── README.md
```

### 🔑 Key Concepts
- Socket Programming
- Multi-threading
- Input/Output Streams
- Network Protocols

### 📚 Useful Resources
- [Java Socket Programming](https://docs.oracle.com/javase/tutorial/networking/sockets/)
- [Java Concurrency](https://docs.oracle.com/javase/tutorial/essential/concurrency/)

### ✅ Features to Implement
- Server to accept multiple clients
- Send/Receive messages
- Broadcast messages to all
- Graceful disconnect

---

# 📌 7. Movie Recommendation System

### 🎯 Goal

Build recommendation logic

### 📁 Folder Structure

```
movie-recommender/
├── src/
│   ├── Main.java
│   ├── models/
│   │   ├── Movie.java
│   │   └── User.java
│   ├── services/
│   │   ├── RecommendationEngine.java
│   │   └── MovieDatabase.java
│   └── utils/
│       └── SortingUtils.java
└── data/
    └── movies.csv
```

### 🔑 Key Concepts
- Sorting Algorithms (Collections.sort, Comparator)
- Filtering Data
- Algorithmic Logic (Scoring/Matching)
- Data Structures (List, Map)

### 📚 Useful Resources
- [Java Sorting](https://docs.oracle.com/javase/tutorial/collections/interfaces/collection.html)
- [Java Comparator Interface](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html)

### ✅ Features to Implement
- Store movie database (Title, Genre, Rating)
- Filter by Genre or Rating
- Recommend movies based on logic (e.g., "Top Rated")
- Sort results dynamically


---

## 🛠️ General Resources

### Development Tools
- **IDE:** IntelliJ IDEA (Recommended), Eclipse, VS Code
- **Build Tool:** Maven or Gradle
- **Version Control:** Git

### Practice Platforms
- [HackerRank Java](https://www.hackerrank.com/domains/java)
- [LeetCode](https://leetcode.com/)

---

## 📝 How to Use This Guide

- 1.  **Start Simple:** Begin with Project 1 or 2 to get comfortable with classes and file I/O.
- 2.  **Build Step-by-Step:** Don't try to code everything at once. Implement one feature (e.g., "Add Student") before moving to the next.
- 3.  **Refactor:** Once it works, try to improve the code structure (e.g., move logic to a Service class).
- 4.  **Expand:** Add a GUI (Swing/JavaFX) or a Database (MySQL) to make the project professional!

---

> 💻 Build. Learn. Repeat. 🚀

**Happy Coding! 💻**
---
