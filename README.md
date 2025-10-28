# Bankist App

A minimalist online banking application that allows users to manage their accounts, make transfers, request loans, and track their financial movements.

## Features

### 1. User Authentication

- Secure login system using username and PIN
- Username is automatically generated from the user's full name (initials)
- Auto logout timer (5 minutes) for security
- Welcome message displaying the user's first name

### 2. Account Overview

- Display current balance
- Show all account movements (deposits and withdrawals)
- Movement dates with relative time formatting (Today, Yesterday, n days ago, or full date)
- Account summary showing:
  - Total deposits (incoming money)
  - Total withdrawals (outgoing money)
  - Interest earned on deposits

### 3. Transaction Features

- **Money Transfers**

  - Transfer money to other accounts
  - Real-time balance updates
  - Transfer validation (sufficient balance, valid recipient)

- **Loan Requests**

  - Request loans with certain conditions
  - Automatic approval based on account history
  - Requirement: Must have at least one deposit >= 10% of requested loan amount
  - 2.5 second processing delay to simulate bank processing

- **Account Closure**
  - Option to close account
  - Requires username and PIN confirmation

### 4. Additional Features

- Sort movements by amount (ascending/descending)
- Internationalized dates and numbers
- Currency formatting based on user's locale
- Responsive timer showing automatic logout countdown

## Technical Features

- Locale-aware date formatting using `Intl.DateTimeFormat`
- Currency formatting using `Intl.NumberFormat`
- Modern JavaScript features (arrays methods, optional chaining, etc.)
- Event handling for all user interactions
- Real-time UI updates
- Secure user authentication flow

## Data Structure

Each account contains:

- Owner name
- Movement history with dates
- Interest rate
- PIN
- Currency settings
- Locale preferences
- Username (automatically generated)

## Security Features

- Automatic logout after 5 minutes of inactivity
- PIN verification for sensitive operations
- Input field clearing after operations
- Session management

## Note

This is a front-end only demonstration project. Data is not persisted and will be reset upon page refresh.
