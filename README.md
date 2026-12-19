# Banking Management System in C++

## Project Description
The Banking Management System is a simple console-based application developed using C++. It helps manage basic banking operations such as creating customers, opening accounts, depositing money, withdrawing money, and transferring funds.

The system also maintains transaction history and displays customer and account information.

## Features
- Create a new customer.
- Create a bank account.
- Deposit money into an account.
- Withdraw money from an account.
- Transfer money between accounts.
- View account information.
- View transaction history.
- Display recent transactions.
- Display all customers.
- Input validation and error handling.
- Save transaction records in a text file.

## Technologies Used
- Programming Language: C++
- Concepts: Object-Oriented Programming (OOP)
- Header Files: iostream, vector, string, fstream, iomanip, ctime, limits, sstream
- Compiler: GCC / Code::Blocks / Visual Studio

## OOP Concepts Used
1. **Classes and Objects:** Customer, Account, Transaction and BankingSystem classes.
2. **Encapsulation:** Banking operations are managed through class methods.
3. **Constructors:** Used to initialize customer, account and transaction details.
4. **Vectors:** Used to store customer, account and transaction records.
5. **File Handling:** Used to save transaction records in transactions.txt.

## Banking Operations

### 1. Create Customer
Registers a new customer with a unique customer ID, name and phone number.

### 2. Create Account
Creates a new bank account linked to an existing customer.

### 3. Deposit Money
Adds money to the selected bank account.

### 4. Withdraw Money
Allows customers to withdraw money if sufficient balance is available.

### 5. Transfer Funds
Transfers money from one account to another account.

### 6. View Account Information
Displays account number, customer details, current balance and transaction history.

### 7. View Recent Transactions
Displays the latest transactions performed in the banking system.

### 8. View All Customers
Displays the details of all registered customers.

## How to Run the Project

1. Download the project files.
2. Open `Banking_System.cpp` in a C++ compiler.
3. Compile the program.
4. Run the executable file.
5. Select an option from the main menu.
6. Enter the required details to perform banking operations.

### Compile Using GCC

```bash
g++ Banking_System.cpp -o Banking_System
```

### Run the Program

```bash
./Banking_System
```

For Windows:

```bash
Banking_System.exe
```

## Project File Structure

```text
Banking-Management-System/
│
├── Banking_System.cpp
├── README.md
└── transactions.txt
```

Note: `transactions.txt` is automatically created when a transaction is recorded.

## Future Enhancements
- Add PIN or password authentication.
- Store customer and account details permanently.
- Add an option to delete or update customer details.
- Generate bank statements.
- Improve security and data validation.

## Author
C++ Programming Project as an Intern

## Purpose
This project is developed for educational purposes to understand C++ programming, Object-Oriented Programming, vectors and file handling.
