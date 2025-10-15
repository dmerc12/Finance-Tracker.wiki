# API Specification

## Overview

RESTful API for the Personal Finance Tracker application. 
Uses JSON for request/response format and JWT for authentication

### Base URL

http://localhost:8080/api

### Authentication
- JWT tokens in Authorization header: `Authorization: Bearer <token>`
- Tokens obtained via login or OAuth flow
- Token expiration: 24 hours

### Common Headers
```http
Content-Type: application/json
Authorization: Bearer <jwt-token>
```

### Standard Responses

#### Success
```json
{
    "data": { "data placeholder" },
    "message": "Operation successful",
    "timestamp": "2024-01-15T10:30:00Z"
}
```

#### Error
```json
{
    "error": "Error description",
    "message": "Detailed error message",
    "timestamp": "2024-01-15T10:30:00Z",
    "path": "/api/endpoint"
}
```

## Authentication Endpoints

### Register User
```http
POST /auth/register
```

#### Request:
```json
{
    "email": "user@example.com",
    "password": "SecurePassword123!",
    "confirmPassword": "SecurePassword123!"
}
```

#### Response (201 Created):
```json
{
    "data": {
        "id": 1,
        "email": "user@example.com",
        "enabled": true,
        "createdAt": "2024-01-15T10:30:00Z"
    },
    "message": "User registered successfully",
    "timestamp": "2024-01-15T10:30:00Z"
}
```

### Login
```http
POST /auth/login
```

#### Request:
```json
{
    "email": "user@example.com",
    "password": "SecurePassword123!"
}
```

#### Response (200 OK):
```json
{
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
        "user": {
            "id": 1,
            "email": "user@example.com"
        }
    },
    "message": "Login successful",
    "timestamp": "2024-01-15T10:30:00Z"
}
```

### OAuth2 Endpoints
```http
GET  /oauth2/authorization/google
POST /oauth2/callback/google
```

## Account Endpoints

### List Accounts
```http
GET /accounts
```

#### Response (200 OK):
```json
{
    "data": [
        {
            "id": 1,
            "name": "Primary Checking",
            "type": "CHECKING",
            "balance": 2500.75,
            "createdAt": "2024-01-01T00:00:00Z",
            "updatedAt": "2024-01-15T10:30:00Z"
        }
    ],
    "message": "Accounts retrieved successfully",
    "timestamp": "2024-01-15T10:30:00Z"
}
```


### Create Account
```http
POST /accounts
```

#### Request:
```json
{
    "name": "Savings Account",
    "type": "SAVINGS",
    "initialBalance": 1000.00
}
```

#### Response (201 Created):
```json
{
    "data": {
        "id": 2,
        "name": "Savings Account",
        "type": "SAVINGS",
        "balance": 1000.00,
        "createdAt": "2024-01-15T10:30:00Z",
        "updatedAt": "2024-01-15T10:30:00Z"
    },
    "message": "Account created successfully",
    "timestamp": "2024-01-15T10:30:00Z"
}
```

## Transaction Endpoints

### List Transactions
```http
GET /transactions
```

#### Query Parameters:
- `accountId` (optional) - Filter by account
- `categoryId` (optional) - Filter by category
- `page` (optional) - Pagination (default: 0)
- `size` (optional) - Page size (default 20)

#### Response (200 OK):
```json
{
    "data": {
        "content": [
            {
                "id": 1,
                "amount": 45.00,
                "description": "Grocery shopping",
                "transactionDate": "2024-01-15",
                "type": "EXPENSE",
                "account": {
                    "id": 1,
                    "name": "Primary Checking"
                },
                "category": {
                    "id": 1,
                    "name": "Food & Dining"

                }
            }
        ],
        "totalElements": 1,
        "totalPages": 1,
        "currentPage": 0
    },
    "message": "Transactions retrieved successfully",
    "timestamp": "2024-01-15T10:30:00Z"
}
```

### Create Transaction
```http
POST /transactions
```

#### Request:
```json
{
    "amount": 45.50,
    "description": "Grocery shopping",
    "transactionDate": "2024-01-15",
    "type": "EXPENSE",
    "accountId": 1,
    "categoryId": 1
}
```

#### Response (201 Created):
```json
{
    "data": {
        "id": 1,
        "amount": 45.50,
        "description": "Grocery shopping",
        "transactionDate": "2024-01-15",
        "type": "EXPENSE",
        "account": {
            "id": 1,
            "name": "Primary Checking",
            "newBalance": 2455.25
        },
        "category": {
            "id": 1,
            "name": "Food & Dining"
        }
    },
    "message": "Transaction created successfully",
    "timestamp": "2024-01-15T10:30:00Z"
}
```

## Category Endpoints

### List Categories
```http
GET /categories
```

#### Query Parameter:
- `page` (optional) - Pagination (default: 0)
- `size` (optional) - Page size (default: 20)
- `sort` (optional) - Sort by field (default: name,asc)

#### Response (200 OK):
```json
{
    "data": {
        "content": [
            {
                "id": 1,
                "name": "Food & Dining",
                "type": "EXPENSE",
                "createdAt": "2024-01-01T00:00:00Z"
            }
        ],
        "totalElements": 15,
        "totalPages": 1,
        "currentPage": 0
    },
    "message": "Categories retrieved successfully",
    "timestamp": "2024-01-15T10:30:00Z"
}
```

## Dashboard Endpoints

### Get Dashboard Summary
```http
GET /dashboard/summary
```

#### Response (200 OK):
```json
{
    "data": {
        "totalBalance": 3500.75,
        "accounts": [
            {
                "id": 1,
                "name": "Primary Checking",
                "type": "CHECKING",
                "balance": 2500.75
            }
        ],
        "recentTransactions": [
            {
                "id": 1,
                "amount": 45.50,
                "description": "Grocery shopping",
                "date": "2024-01-15",
                "type": "EXPENSE",
                "accountType": "Primary Checking",
                "categoryName": "Food & Dining"
            }
        ],
        "spendingByCategory": [
            {
                "category": "Food & Dining",
                "amount": 245.50,
                "percentage": 45
            }
        ]
    },
    "message": "Dashboard summary retrieved successfully",
    "timestamp": "2024-01-15T10:30:00Z"
}
```

## Error Codes
|Code  | Description                             |       
|------|-----------------------------------------|         
|400   | Bad Request - Invalid input             |
|401   | Unauthorized - Invalid or missing token |
|403   | Forbidden - User cannot access resource |
|404   | Not Found - Resource not found          |
|409   | Conflict - Resource already exists      |
|500   | Internal Server Error                   |

## Data Validation

### Account Types
```java
CHECKING, SAVINGS, CREDIT_CARD
```

### Transaction Types
```java
INCOME, EXPENSE
```

### Category Types
```java
INCOME, EXPENSE
```

## Related Documents
- [System Architecture & ERD](https://github.com/dmerc12/Finance-Tracker/wiki/System%E2%80%90Architecture%E2%80%90ERD)
- [Testing Strategy](https://github.com/dmerc12/Finance-Tracker/wiki/Testing%E2%80%90Strategy) - Test cases for these APIs
- [User Stories](https://github.com/dmerc12/Finance-Tracker/wiki/User%E2%80%90Stories) - Business requirements
