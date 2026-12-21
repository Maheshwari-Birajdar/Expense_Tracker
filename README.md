# Expense Tracker – Python Flask Project

## Project Overview

The Expense Tracker is a web-based application developed using Python and Flask to manage and track daily expenses.

It allows users to add, delete, view, and filter their expenses. It also provides graphical insights into spending patterns using Pie Charts and Bar Charts.

## Features

- Add new expenses with description, category, amount, and date.
- Delete existing expense records.
- View all expense records.
- Filter expenses by day, month, quarter, and year.
- Filter expenses using a custom date range.
- Calculate total expenses.
- Visualize category-wise expenses using Pie Charts and Bar Charts.

## Technologies Used

- Python
- Flask
- SQLite Database
- HTML
- CSS
- JavaScript
- Chart.js

## Project Structure

Expense_Tracker/
│
├── app.py
├── expenses.db
│
├── templates/
│   └── index.html
│
└── static/
    └── style.css

## How to Run the Project in VS Code

### Step 1: Open the Project Folder

- Open VS Code.
- Click on File → Open Folder.
- Select the downloaded Expense Tracker project folder.

### Step 2: Open the Terminal

Go to Terminal → New Terminal.

### Step 3: Install Flask

Run the following command:


pip install flask


### Step 4: Run the Application

Execute the following command in the VS Code terminal:


python app.py


### Step 5: Open the Application in Browser

After running the application, open your browser and visit:


http://127.0.0.1:5000/


Your Expense Tracker application will now be running locally.

## Database

This project uses SQLite to store expense records.

The database contains the following fields:

- ID
- Description
- Category
- Amount
- Date

## Data Visualization

The application provides two charts to understand expense patterns:

- Pie Chart – Displays category-wise expense distribution.
- Bar Chart – Shows total spending for each category.

## Project Objective

To develop a simple expense management application and gain practical experience in Python programming, Flask web development, database connectivity, and data visualization.
