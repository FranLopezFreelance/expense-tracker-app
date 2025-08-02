# Expense Tracker App - Project Plan

## 1. Project Goal

Create a cross-platform desktop application for personal expense tracking. The application should be intuitive, allowing users to manage their finances on a month-by-month basis.

## 2. Core Features (MVP)

- **Month Management**: Users can create a new "Month" (e.g., "October 2023") which acts as a container for all financial data for that period.
- **User Authentication**: Users must be able to sign up and log in to access their private data.
- **Expense Logging**: Add new expenses with details like description, amount, date, category, and type (fixed/variable).
- **Expense Listing**: View all expenses recorded for a selected month.
- **Budget Estimation**: Add estimated expenses for a month to plan a budget.
- **Data Persistence**: All data must be stored in a shared, cloud-based database accessible from multiple installations of the application.

## 3. Architecture

- **Application Framework**: **Electron.js**. This allows us to build a desktop application using web technologies (HTML, CSS, JavaScript).
- **Database**: **Firebase Firestore**. A NoSQL, cloud-based database that provides real-time data synchronization and a generous free tier (Spark Plan). This fulfills the requirement for a shared, common data source.
- **Authentication**: **Firebase Authentication**. To manage user accounts (email/password, social logins) and secure data access.

## 4. Data Model (Firestore)

The database will be structured around users to ensure data privacy. Each user's data will be stored within their own document.

```
months (Collection)
└── YYYY-MM (Document ID, e.g., "2023-10")
    ├── year: Number (e.g., 2023)
    ├── month: Number (e.g., 10)
    ├── totalEstimated: Number
    ├── totalActual: Number
    │
    ├── expenses (Sub-collection)
    │   └── {expenseId} (Document)
    │       ├── description: String
    │       ├── amount: Number
    │       ├── date: Timestamp
    │       ├── category: String
    │       └── type: String ("fixed" | "variable")
    │
    └── estimations (Sub-collection)
        └── {estimationId} (Document)
            ├── description: String
            ├── estimatedAmount: Number
            └── category: String
```

## 5. Development Roadmap

1.  **Environment Setup**: Initialize an Electron project.
2.  **Firebase Setup**: Create a Firebase project, enable Firestore, and obtain SDK configuration keys.
3.  **Milestone 1: Month Creation**:
    - Implement the UI to create a new month.
    - Write the logic to connect to Firebase and create a new document in the `months` collection.
4.  **Milestone 2: Expense & Estimation Management**:
    - Implement forms and logic for adding/viewing expenses and estimations within a selected month.
5.  **Milestone 3: Dashboard & Summaries**:
    - Display totals and compare actual vs. estimated spending.
