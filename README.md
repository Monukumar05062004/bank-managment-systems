git clone https://github.com/your-username/Bank_Management_System.git
    ```

2.  **Database Configuration:**
    *   Open MySQL Workbench.
    *   Create a database: `CREATE DATABASE bankmanagementsystem;`.
    *   Run the provided SQL scripts to create `login`, `signup`, and `bank` tables.
    *   Update the credentials in `Conn.java`:
        ```java
        c = DriverManager.getConnection("jdbc:mysql:///bankmanagementsystem", "YOUR_USERNAME", "YOUR_PASSWORD");
        ```

3.  **Add Libraries:**
    *   Ensure the `mysql-connector-java.jar` is added to your project's build path.
    *   Include the `jcalendar.jar` for the `JDateChooser` component.

4.  **Run the Application:**
    *   Execute `Login.java` to start the application# ATM Management System

A robust, desktop-based **Bank Management System** designed to simulate real-world ATM operations. This application provides a secure and interactive interface for users to manage their bank accounts, perform financial transactions, and maintain personal records using **Java Swing** and **JDBC**.

---

## 🚀 Features

*   **User Authentication:** Secure Login system validating Card Number and PIN against a database.
*   **New User Registration:** Multi-step Signup process to collect personal, professional, and account details.
*   **Dynamic Transactions:**
    *   **Deposit:** Add funds to the account.
    *   **Withdrawal (Credit):** Deduct funds with real-time balance updates.
    *   **Fast Cash:** Quick withdrawal options for pre-defined amounts (Rs 100, 500, 1000, etc.).
*   **Balance Enquiry:** Real-time calculation of account balance based on transaction history.
*   **Mini Statement:** View recent transaction logs (Deposit/Withdrawal) with timestamps.
*   **Pin Change:** Securely update the account PIN.

---

## 🛠️ Tech Stack

*   **Frontend:** Java Swing, AWT (Abstract Window Toolkit).
*   **Backend:** Java.
*   **Database:** MySQL.
*   **Connectivity:** JDBC (Java Database Connectivity).
*   **Other Tools:** `JDateChooser` (for date of birth selection).

---

## 🏗️ System Architecture

The project follows a modular architecture where the GUI components interact with a centralized database through a dedicated connection class.

*   **Login.java:** The entry point for existing users.
*   **SignupOne.java:** Handles primary user registration.
*   **Conn.java:** Manages the MySQL database connection using JDBC.
*   **Transaction.java:** The main dashboard after a successful login.
*   **BalanceEnquiry.java:** Logic to aggregate all credits and debits to show the current balance.

---

## 📋 Database Schema

The system utilizes a MySQL database named `bankmanagementsystem` with the following key tables:

1.  **login:** Stores `card_no` and `Pin_no` for authentication.
2.  **signup:** Contains personal user details like Name, Father's Name, Email, and City.
3.  **bank:** Records every transaction with `pinNo`, `date`, `type` (Deposit/Withdrawal), and `amount`.

---

## ⚙️ Installation & Setup

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/Bank_Management_System.git
    ```

2.  **Database Configuration:**
    *   Open MySQL Workbench.
    *   Create a database: `CREATE DATABASE bankmanagementsystem;`.
    *   Run the provided SQL scripts to create `login`, `signup`, and `bank` tables.
    *   Update the credentials in `Conn.java`:
        ```java
        c = DriverManager.getConnection("jdbc:mysql:///bankmanagementsystem", "YOUR_USERNAME", "YOUR_PASSWORD");
        ```

3.  **Add Libraries:**
    *   Ensure the `mysql-connector-java.jar` is added to your project's build path.
    *   Include the `jcalendar.jar` for the `JDateChooser` component.

4.  **Run the Application:**
    *   Execute `Login.java` to start the application.

---

## 📷 Screenshots

| Login Page | Main Dashboard |
| :--- | :--- |
| ![Login](icons/logo.jpg) |# ATM Management System

A robust, desktop-based **Bank Management System** designed to simulate real-world ATM operations. This application provides a secure and interactive interface for users to manage their bank accounts, perform financial transactions, and maintain personal records using **Java Swing** and **JDBC**.

---

## 🚀 Features

*   **User Authentication:** Secure Login system validating Card Number and PIN against a database.
*   **New User Registration:** Multi-step Signup process to collect personal, professional, and account details.
*   **Dynamic Transactions:**
    *   **Deposit:** Add funds to the account.
    *   **Withdrawal (Credit):** Deduct funds with real-time balance updates.
    *   **Fast Cash:** Quick withdrawal options for pre-defined amounts (Rs 100, 500, 1000, etc.).
*   **Balance Enquiry:** Real-time calculation of account balance based on transaction history.
*   **Mini Statement:** View recent transaction logs (Deposit/Withdrawal) with timestamps.
*   **Pin Change:** Securely update the account PIN.

---

## 🛠️ Tech Stack

*   **Frontend:** Java Swing, AWT (Abstract Window Toolkit).
*   **Backend:** Java.
*   **Database:** MySQL.
*   **Connectivity:** JDBC (Java Database Connectivity).
*   **Other Tools:** `JDateChooser` (for date of birth selection).

---

## 🏗️ System Architecture

The project follows a modular architecture where the GUI components interact with a centralized database through a dedicated connection class.

*   **Login.java:** The entry point for existing users.
*   **SignupOne.java:** Handles primary user registration.
*   **Conn.java:** Manages the MySQL database connection using JDBC.
*   **Transaction.java:** The main dashboard after a successful login.
*   **BalanceEnquiry.java:** Logic to aggregate all credits and debits to show the current balance.

---

## 📋 Database Schema

The system utilizes a MySQL database named `bankmanagementsystem` with the following key tables:

1.  **login:** Stores `card_no` and `Pin_no` for authentication.
2.  **signup:** Contains personal user details like Name, Father's Name, Email, and City.
3.  **bank:** Records every transaction with `pinNo`, `date`, `type` (Deposit/Withdrawal), and `amount`.

---

## ⚙️ Installation & Setup

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/Bank_Management_System.git
    ```

2.  **Database Configuration:**
    *   Open MySQL Workbench.
    *   Create a database: `CREATE DATABASE bankmanagementsystem;`.
    *   Run the provided SQL scripts to create `login`, `signup`, and `bank` tables.
    *   Update the credentials in `Conn.java`:
        ```java
        c = DriverManager.getConnection("jdbc:mysql:///bankmanagementsystem", "YOUR_USERNAME", "YOUR_PASSWORD");
        ```

3.  **Add Libraries:**
    *   Ensure the `mysql-connector-java.jar` is added to your project's build path.
    *   Include the `jcalendar.jar` for the `JDateChooser` component.

4.  **Run the Application:**
    *   Execute `Login.java` to start the application.

---

## 📷 Screenshots

| Login Page | Main Dashboard |
| :--- | :--- |
| ![Login](icons/logo.jpg) | ![ATM UI](icons/atm.jpg) |

---

## 💡 Future Enhancements

*   Implementation of PDF statement generation.
*   Encryption# ATM Management System

A robust, desktop-based **Bank Management System** designed to simulate real-world ATM operations. This application provides a secure and interactive interface for users to manage their bank accounts, perform financial transactions, and maintain personal records using **Java Swing** and **JDBC**.

---

## 🚀 Features

*   **User Authentication:** Secure Login system validating Card Number and PIN against a database.
*   **New User Registration:** Multi-step Signup process to collect personal, professional, and account details.
*   **Dynamic Transactions:**
    *   **Deposit:** Add funds to the account.
    *   **Withdrawal (Credit):** Deduct funds with real-time balance updates.
    *   **Fast Cash:** Quick withdrawal options for pre-defined amounts (Rs 100, 500, 1000, etc.).
*   **Balance Enquiry:** Real-time calculation of account balance based on transaction history.
*   **Mini Statement:** View recent transaction logs (Deposit/Withdrawal) with timestamps.
*   **Pin Change:** Securely update the account PIN.

---

## 🛠️ Tech Stack

*   **Frontend:** Java Swing, AWT (Abstract Window Toolkit).
*   **Backend:** Java.
*   **Database:** MySQL.
*   **Connectivity:** JDBC (Java Database Connectivity).
*   **Other Tools:** `JDateChooser` (for date of birth selection).

---

## 🏗️ System Architecture

The project follows a modular architecture where the GUI components interact with a centralized database through a dedicated connection class.

*   **Login.java:** The entry point for existing users.
*   **SignupOne.java:** Handles primary user registration.
*   **Conn.java:** Manages the MySQL database connection using JDBC.
*   **Transaction.java:** The main dashboard after a successful login.
*   **BalanceEnquiry.java:** Logic to aggregate all credits and debits to show the current balance.

---

## 📋 Database Schema

The system utilizes a MySQL database named `bankmanagementsystem` with the following key tables:

1.  **login:** Stores `card_no` and `Pin_no` for authentication.
2.  **signup:** Contains personal user details like Name, Father's Name, Email, and City.
3.  **bank:** Records every transaction with `pinNo`, `date`, `type` (Deposit/Withdrawal), and `amount`.

---

## ⚙️ Installation & Setup

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/Bank_Management_System.git
    ```

2.  **Database Configuration:**
    *   Open MySQL Workbench.
    *   Create a database: `CREATE DATABASE bankmanagementsystem;`.
    *   Run the provided SQL scripts to create `login`, `signup`, and `bank` tables.
    *   Update the credentials in `Conn.java`:
        ```java
        c = DriverManager.getConnection("jdbc:mysql:///bankmanagementsystem", "YOUR_USERNAME", "YOUR_PASSWORD");
        ```

3.  **Add Libraries:**
    *   Ensure the `mysql-connector-java.jar` is added to your project's build path.
    *   Include the `jcalendar.jar` for the `JDateChooser` component.

4.  **Run the Application:**
    *   Execute `Login.java` to start the application.

---

## 📷 Screenshots

| Login Page | Main Dashboard |
| :--- | :--- |
| ![Login](icons/logo.jpg) | ![ATM UI](icons/atm.jpg) |

---

## 💡 Future Enhancements

*   Implementation of PDF statement generation.
*   Encryption for PIN storage in the database.
*   Integration of a mobile OTP-based secondary authentication.

---

## 👤 Author

**Monu Kumar**# ATM Management System

A robust, desktop-based **Bank Management System** designed to simulate real-world ATM operations. This application provides a secure and interactive interface for users to manage their bank accounts, perform financial transactions, and maintain personal records using **Java Swing** and **JDBC**.

---

## 🚀 Features

*   **User Authentication:** Secure Login system validating Card Number and PIN against a database.
*   **New User Registration:** Multi-step Signup process to collect personal, professional, and account details.
*   **Dynamic Transactions:**
    *   **Deposit:** Add funds to the account.
    *   **Withdrawal (Credit):** Deduct funds with real-time balance updates.
    *   **Fast Cash:** Quick withdrawal options for pre-defined amounts (Rs 100, 500, 1000, etc.).
*   **Balance Enquiry:** Real-time calculation of account balance based on transaction history.
*   **Mini Statement:** View recent transaction logs (Deposit/Withdrawal) with timestamps.
*   **Pin Change:** Securely update the account PIN.

---

## 🛠️ Tech Stack

*   **Frontend:** Java Swing, AWT (Abstract Window Toolkit).
*   **Backend:** Java.
*   **Database:** MySQL.
*   **Connectivity:** JDBC (Java Database Connectivity).
*   **Other Tools:** `JDateChooser` (for date of birth selection).

---

## 🏗️ System Architecture

The project follows a modular architecture where the GUI components interact with a centralized database through a dedicated connection class.

*   **Login.java:** The entry point for existing users.
*   **SignupOne.java:** Handles primary user registration.
*   **Conn.java:** Manages the MySQL database connection using JDBC.
*   **Transaction.java:** The main dashboard after a successful login.
*   **BalanceEnquiry.java:** Logic to aggregate all credits and debits to show the current balance.

---

## 📋 Database Schema

The system utilizes a MySQL database named `bankmanagementsystem` with the following key tables:

1.  **login:** Stores `card_no` and `Pin_no` for authentication.
2.  **signup:** Contains personal user details like Name, Father's Name, Email, and City.
3.  **bank:** Records every transaction with `pinNo`, `date`, `type` (Deposit/Withdrawal), and `amount`.

---

## ⚙️ Installation & Setup

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/Bank_Management_System.git
    ```

2.  **Database Configuration:**
    *   Open MySQL Workbench.
    *   Create a database: `CREATE DATABASE bankmanagementsystem;`.
    *   Run the provided SQL scripts to create `login`, `signup`, and `bank` tables.
    *   Update the credentials in `Conn.java`:
        ```java
        c = DriverManager.getConnection("jdbc:mysql:///bankmanagementsystem", "YOUR_USERNAME", "YOUR_PASSWORD");
        ```

3.  **Add Libraries:**
    *   Ensure the `mysql-connector-java.jar` is added to your project's build path.
    *   Include the `jcalendar.jar` for the `JDateChooser` component.

4.  **Run the Application:**
    *   Execute `Login.java` to start the application.

---

## 📷 Screenshots

| Login Page | Main Dashboard |
| :--- | :--- |
| ![Login](icons/logo.jpg) | ![ATM UI](icons/atm.jpg) |

---

## 💡 Future Enhancements

*   Implementation of PDF statement generation.
*   Encryption for PIN storage in the database.
*   Integration of a mobile OTP-based secondary authentication.

---

## 👤 Author

**Monu Kumar**
*   Computer Science and Engineering Graduate# ATM Management System

A robust, desktop-based **Bank Management System** designed to simulate real-world ATM operations. This application provides a secure and interactive interface for users to manage their bank accounts, perform financial transactions, and maintain personal records using **Java Swing** and **JDBC**.

---

## 🚀 Features

*   **User Authentication:** Secure Login system validating Card Number and PIN against a database.
*   **New User Registration:** Multi-step Signup process to collect personal, professional, and account details.
*   **Dynamic Transactions:**
    *   **Deposit:** Add funds to the account.
    *   **Withdrawal (Credit):** Deduct funds with real-time balance updates.
    *   **Fast Cash:** Quick withdrawal options for pre-defined amounts (Rs 100, 500, 1000, etc.).
*   **Balance Enquiry:** Real-time calculation of account balance based on transaction history.
*   **Mini Statement:** View recent transaction logs (Deposit/Withdrawal) with timestamps.
*   **Pin Change:** Securely update the account PIN.

---

## 🛠️ Tech Stack

*   **Frontend:** Java Swing, AWT (Abstract Window Toolkit).
*   **Backend:** Java.
*   **Database:** MySQL.
*   **Connectivity:** JDBC (Java Database Connectivity).
*   **Other Tools:** `JDateChooser` (for date of birth selection).

---

## 🏗️ System Architecture

The project follows a modular architecture where the GUI components interact with a centralized database through a dedicated connection class.

*   **Login.java:** The entry point for existing users.
*   **SignupOne.java:** Handles primary user registration.
*   **Conn.java:** Manages the MySQL database connection using JDBC.
*   **Transaction.java:** The main dashboard after a successful login.
*   **BalanceEnquiry.java:** Logic to aggregate all credits and debits to show the current balance.

---

## 📋 Database Schema

The system utilizes a MySQL database named `bankmanagementsystem` with the following key tables:

1.  **login:** Stores `card_no` and `Pin_no` for authentication.
2.  **signup:** Contains personal user details like Name, Father's Name, Email, and City.
3.  **bank:** Records every transaction with `pinNo`, `date`, `type` (Deposit/Withdrawal), and `amount`.

---

## ⚙️ Installation & Setup

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/Bank_Management_System.git
    ```

2.  **Database Configuration:**
    *   Open MySQL Workbench.
    *   Create a database: `CREATE DATABASE bankmanagementsystem;`.
    *   Run the provided SQL scripts to create `login`, `signup`, and `bank` tables.
    *   Update the credentials in `Conn.java`:
        ```java
        c = DriverManager.getConnection("jdbc:mysql:///bankmanagementsystem", "YOUR_USERNAME", "YOUR_PASSWORD");
        ```

3.  **Add Libraries:**
    *   Ensure the `mysql-connector-java.jar` is added to your project's build path.
    *   Include the `jcalendar.jar` for the `JDateChooser` component.

4.  **Run the Application:**
    *   Execute `Login.java` to start the application.

---

## 📷 Screenshots

| Login Page | Main Dashboard |
| :--- | :--- |
| ![Login](icons/logo.jpg) | ![ATM UI](icons/atm.jpg) |

---

## 💡 Future Enhancements

*   Implementation of PDF statement generation.
*   Encryption for PIN storage in the database.
*   Integration of a mobile OTP-based secondary authentication.

---

## 👤 Author

**Monu Kumar**
*   Computer Science and Engineering Graduate
*   Java Developer | Spring Boot Enthusiast
