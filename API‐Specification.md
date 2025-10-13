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
    "data": { "data" },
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

#### Response (201 Created):

### Login
```http
POST /auth/login
```

#### Request:

#### Response (200 OK):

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

#### Request:

#### Response (200 OK):

### Create Account
```http
POST /accounts
```

#### Request:

#### Response (201 Created):

## Transaction Endpoints

### List Transactions
```http
GET /transactions
```

#### Query Parameters:

#### Response (200 OK):

### Create Transaction
```http
POST /transactions
```

#### Request:

#### Response (201 Created):

## Category Endpoints (Spring Data REST)

### List Categories
```http
GET /categories
```

#### Request:

#### Response (200 OK):

## Dashboard Endpoints

### Get Dashboard Summary
```http
GET /dashboard/summary
```

#### Request:

#### Response (200 OK):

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
- [Testing Strategy](testing-strategy-link-placeholder) - Test cases for these APIs
- [Uses Stories](https://github.com/dmerc12/Finance-Tracker/wiki/User%E2%80%90Stories) - Business requirements



