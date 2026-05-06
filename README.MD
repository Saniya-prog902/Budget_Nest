# BudgetNest - Family Budget & Expense Management System

## Overview
BudgetNest is a web-based Family Budget and Expense Management System developed using Python and Django framework. The application helps users manage family income, track expenses, generate monthly and yearly reports, and maintain organized financial records in a simple and user-friendly interface.

This project was developed as part of a Python Full Stack Development Internship.

---

## Features

- User Authentication (Login/Logout)
- Dashboard for Financial Overview
- Add and Manage Family Members
- Add and Track Expenses
- Monthly Expense Reports
- Yearly Expense Reports
- Total Expense Calculation
- Reusable Navbar using Django Template Language (DTL)
- Database Integration using SQLite
- Responsive UI Design

---

## Technologies Used

### Frontend
- HTML
- CSS
- Bootstrap

### Backend
- Python
- Django Framework

### Database
- SQLite

### Tools & Platforms
- VS Code
- GitHub
- Django ORM

---

## Project Structure

```bash
BudgetNest/
│
├── family/
│
├── templates/
│   ├── addmember.html
│   ├── familydata.html
│   ├── addexpenses.html
│   ├── viewexpenses.html
│   ├── monthly.html
│   ├── yearly.html
│   ├── total.html
│   └── navbar.html
│
├── static/
│
├── db.sqlite3
├── manage.py
└── requirements.txt
```

---

## Installation & Setup

### Step 1: Clone the Repository

git clone https://github.com/DayyanTamboli/BudgetNest-Expense-Tracker.git

### Step 2: Navigate to Project Directory

cd BudgetNest-Expense-Tracker

### Step 3: Create Virtual Environment

python -m venv venv

### Step 4: Activate Virtual Environment

#### Windows

venv\Scripts\activate

#### Linux/Mac

source venv/bin/activate

### Step 5: Install Dependencies

pip install -r requirements.txt

### Step 6: Apply Migrations

python manage.py makemigrations

python manage.py migrate

### Step 7: Run the Server

python manage.py runserver

### Step 8: Open in Browser

http://127.0.0.1:8000/

---

## Modules Implemented

### Authentication Module
- Secure login/logout functionality
- Session handling

### Family Management Module
- Add family member details
- Store name, age, and income

### Expense Management Module
- Add and view expenses
- Expense categorization

### Reports Module
- Monthly report generation
- Yearly report generation
- Total expense calculation

---

## Challenges Faced

- URL routing issues
- Template integration errors
- Authentication redirection problems
- Database migration conflicts

### Solutions Implemented
- Configured proper Django URL patterns
- Used reusable templates with DTL
- Added login authentication decorators
- Performed database migrations correctly

---

## Learning Outcomes

- Practical implementation of Django Framework
- CRUD Operations using Django ORM
- Authentication & Authorization
- Template Rendering using DTL
- Backend and Frontend Integration
- Debugging and Problem Solving

---

## Future Enhancements

- Graphical Expense Analysis
- AI-based Expense Prediction
- Mobile Responsive UI
- Cloud Database Integration
- REST API Integration

---

## Screenshots

Add project screenshots here:
- Dashboard
- Login Page
- Add Member Page
- Expense Reports

---

## Author

Dayyan Tamboli  
B.Tech Electronics & Computer Engineering Student  
Python Full Stack Developer Intern

---

## License

This project is developed for educational and internship purposes.
