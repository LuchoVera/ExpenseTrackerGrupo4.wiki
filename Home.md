# Expense Tracker Grupo 4
This project is a RESTful API developed using ASP.NET Core (C#), designed to help users manage their personal finances by tracking income, expenses, and generating insightful financial reports. The API supports key features such as budgeting, monthly summaries, savings goals, and expense categorization, providing users with comprehensive tools for financial management.

Key Features:
- User Authentication: Secure login and registration system to protect user data.
- Income & Expense Tracking: Log transactions and track financial movements.
- Budgeting Logic: Set and manage budgets to meet financial goals.
- Savings Goals: Define and track specific savings objectives.
- Expense Categorization: Classify expenses by categories for better analysis.

## Docs
Plan & Endpoints: [Expense Tracking API](https://docs.google.com/document/d/1OsFkdaPCMw5Pw-56FxjZ0JfLEFSOdLEpWRiI7Fyrb-4/edit?usp=sharing)

## Project Management
Trello Board: [Project Management Tool](https://trello.com/invite/b/66e77cdfc39162ab7768b37b/ATTI993eb8348cefe276fbe57d8d044218c162BF556A/progra-6-expense-tracker-api)

## Project UML
![ExpenseTrackerGroup4](https://github.com/user-attachments/assets/5e3c94e7-7dd6-4d03-8828-e8d810a5db25)

# API ENDPOINTS

## User Endpoints

1. POST `/api/auth/register`

Registers a new user.

Request body: `{ "name": "string", "email": "string", "password": "string" }`

2. POST `/api/auth/login`

Authenticates a user and returns a JWT token.

Request body: `{ "email": "string", "password": "string" }`

Response:  `{ "token": "string" }`

3. PUT `/api/user/profile`

Updates user profile details.

Request body: `{ "name": "string", "email": "string", "password": "string" }`

4. POST `/api/auth/password-reset`

Send an email to reset the user's password.

Request body: `{ "email": "string" }`


## Expense Endpoints

1. POST `/api/expenses`

Creates a new expense.

Request body: `{ "amount": 100.0, "description": "string", "category": "string", "date": "yyyy-mm-dd" }`

2. GET `/api/expenses`

Retrieves all expenses for the user with optional filtering (by date, category).

Query params: `?startDate=yyyy-mm-dd&endDate=yyyy-mm-dd&category=string`

3. GET `/api/expenses/{id}`

Retrieves a single expense by its ID.

4. PUT `/api/expenses/{id}`

Updates a specific expense.

Request body: `{ "amount": 100.0, "description": "string", "category": "string", "date": "yyyy-mm-dd" }`

5. DELETE `/api/expenses/{id}`

Deletes an expense.



## Income Endpoints

1. POST `/api/income`

Add a new income.

Request body: `{ "amount": 1000.0, "source": "string", "date": "yyyy-mm-dd" }`

2. GET `/api/incomes`

Retrieves all expenses for the user with optional filtering (by date, source).

Query params: `{startDate=yyyy-mm-dd&endDate=yyyy-mm-dd&source=string}`

3. GET `/api/income/{id}`

Retrieves a single income record by ID.

4. PUT `/api/income/{id}`

Updates an income record.

Request body: `{ "amount": 1000.0, "source": "string", "date": "yyyy-mm-dd" }`

5. DELETE `/api/income/{id}`

Deletes an income record.


## Budget Endpoints

1. POST `/api/budget`

Set a monthly budget.

Request body: `{ "budgetAmount": 1000.0, "month": "yyyy-mm" }`

2. GET `/api/budget`

Get the current month's budget and track expenses against it.

3. PUT `/api/budget/{id}`

Updates a Budget

## Goals Endpoints

1. POST `/api/goals `

Create a savings goal. Request body: `{ "goalAmount": 5000.0, "deadline": "yyyy-mm-dd" }`

2. GET `/api/goals`

Retrieve savings goals and track progress

3. DELETE `/api/goals/{id}`

Deletes a goal.

4. PUT `/api/goals/{id}`

Updates a goal. Request body: `{ "goalAmount": 5000.0, "deadline": "yyyy-mm-dd" }`
