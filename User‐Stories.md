# User Stories

## Authentication & User Management

### US-1: User Registration
**As a** new user
**I want to** create an account with email and password
**So that** I can securely access my financial data

**Acceptance Criteria:**
- [ ] Registration form with email, password, and confirm password fields
- [ ] Password meets security requirements (min length, complexity)
- [ ] Email validation and duplicate email prevention
- [ ] Success message and automatic login after registration

### US-2: User Login
**As a** registered user
**I want to** login with my email and password
**So that** I can access my financial dashboard

**Acceptance Criteria:**
- [ ] Login form with email and password
- [ ] Error handling for invalid credentials
- [ ] Session persistence across browser refreshes
- [ ] Redirect to dashboard after successful login

### US-3: User Logout
**As a** logged-in user
**I want to** securely logout
**So that** my financial data remains protected

**Acceptance Criteria:**
- [ ] Logout button visible in navigation
- [ ] Session is properly terminated
- [ ] Redirect to login page after logout
- [ ] Cannot access protected routes after logout

## Account Management

### US-4: Create Financial Account
**As a** user
**I want to** create new financial accounts
**So that** I can track transactions across my different accounts

**Acceptance Criteria:**
- [ ] Form to create account with name, type (checking/savings/credit card), and initial balance
- [ ] Account appears in accounts list after creation
- [ ] Account balance displays correctly on dashboard

### US-5: View All Accounts
**As a** user
**I want to** see all my financial accounts in one place
**So that** I can get a complete financial picture

**Acceptance Criteria:**
- [ ] Accounts list shows account name, type, and current balance
- [ ] Accounts are sorted by type or name
- [ ] Total balance across all accounts is displayed

### US-6: Edit/Delete Accounts
**As a** user
**I want to** edit or delete financial accounts
**So that** I can manage my account list as my financial situation changes

**Acceptance Criteria:**
- [ ] Edit option for each account in the list
- [ ] Delete option with confirmation dialog
- [ ] Prevent deletion of accounts with existing transactions (or handle transaction reassignment)

## Transaction System

### US-7: Add Transaction
**As a** user
**I want to** add new income and expense transactions
**So that** I can track my financial activity

**Acceptance Criteria:**
- [ ] Form with amount, description, date, category, and account selection
- [ ] Support for both income (positive) and expense (negative) amounts
- [ ] Transaction appears in transaction list after creation
- [ ] Account balance updates to reflect new transaction

### US-8: View Transaction List
**As a** user
**I want to** see a list of all my transactions
**So that** I can review my financial history

**Acceptance Criteria:**
- [ ] Transactions displayed in reverse chronological order
- [ ] Each transaction shows amount, description, date, category, and account
- [ ] Income and expenses are visually distinct (different colors/icons)

### US-9: Edit/Delete Transactions
**As a** user
**I want to** edit or delete existing transactions
**So that** I can correct mistakes or remove unwanted entries

**Acceptance Criteria:**
- [ ] Edit option for each transaction
- [ ] Delete option with confirmation
- [ ] Account balances update correctly when transactions are modified or deleted

### US-10: Filter Transactions
**As a** user
**I want to** filter transactions by account and category
**So that** I can focus on specific areas of my spending

**Acceptance Criteria:**
- [ ] Filter by account (dropdown with all accounts)
- [ ] Filter by category (dropdown with all categories)
- [ ] Clear filters option
- [ ] Transaction list updates immediately when filters change

## Dashboard

### US-11: View Financial Overview
**As a** user
**I want to** see a dashboard with my financial overview
**So that** I can quickly understand my current financial situation

**Acceptance Criteria:**
- [ ] Total balance across all accounts
- [ ] List of accounts with individual balances
- [ ] Recent transactions (last 10-20)
- [ ] Spending by category breakdown (simple chart or list)

## Categories

### US-12: Pre-defined Categories
**As a** user
**I want to** use pre-defined categories for transactions 
**So that** I can consistently categorize my spending

**Acceptance Criteria:**
- [ ] Default categories provided (Food, Transport, Entertainment, Utilities, etc.)
- [ ] Categories are consistent across the application
- [ ] Transactions can be assigned to categories during creation/editing