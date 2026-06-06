MoneyMonitor

Personal Expense Management System

Project Overview

MoneyMonitor is a simple Personal Expense Management System developed using Python and SQLite. The application helps users record, manage, and monitor their daily expenses efficiently through a console-based interface.

Features

- Add Expense Records
- View All Expenses
- Search Expense by ID
- Delete Expense Records
- Calculate Total Expenses
- Store Data Using SQLite Database

Technologies Used

- Python 3
- SQLite Database

Database Structure

Table Name: "expenses"

Field Name| Data Type
expense_id| INTEGER
date| TEXT
category| TEXT
amount| REAL
description| TEXT

Project Structure

MoneyMonitor/
│
├── moneymonitor.py
├── moneymonitor.db
└── README.md

How to Run

1. Install Python 3.
2. Download or clone this repository.
3. Open a terminal in the project folder.
4. Run the following command:

python moneymonitor.py

Menu Options

1. Add Expense
2. View Expenses
3. Search Expense
4. Delete Expense
5. Total Expenses
6. Exit

Sample Categories

- Food
- Travel
- Shopping
- Bills
- Education
- Health
- Entertainment

Future Enhancements

- Update Expense Records
- Monthly Reports
- Expense Categories Analysis
- Graphical User Interface (GUI)
- Export Data to Excel or PDF

Benefits

- Easy to use
- Beginner-friendly project
- Helps manage personal finances
- Demonstrates Python and SQLite integration

Author

Project Name: MoneyMonitor
Type: Mini Project
Language: Python
Database: SQLite
