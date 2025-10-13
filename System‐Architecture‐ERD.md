# System Architecture & ERD

## System Architecture Overview

### High-Level Architecture

```mermaid
graph TB
    subgraph Frontend
        A[React App<br/>TypeScript/Redux]
    end

    subgraph Backend
        B[Spring Boot API<br/>Java 21]
    end

    subgraph Database
        C[PostgreSQL<br/>v18]
    end

    subgraph AuthProviders
        D[Google OAuth]
    end

    A <-->|REST API|B
    B <-->|JPA/Hibernate| C
    A -->|OAuth Flow| D
    D -->|OAuth Callback| B
```

### Application Layers
```mermaid
flowchart TD
    subgraph Frontend["Frontend (React + TypeScript)"]
        direction TB
        F1[UI Components] --> F2[Redux Store]
        F2 --> F3[API Service]

        subgraph ReduxStore["Redux State"]
            direction LR
            RS1[User State]
            RS2[Transactions]
            RS3[Accounts]
            RS4[UI State]
         end
    end

    subgraph Backend["Backend (Spring Boot)"]
        direction TB
        B1[Controllers] --> B2[Services]
        B2 --> B3[Repositories]

        subgraph Controllers["REST Controllers"]
            direction LR
            C1[AuthController]
            C2[AccountController]
            C3[TransactionController]
        end

        subgraph Services["Business Services"]
            direction LR
            S1[UserService]
            S2[AccountService]
            S3[TransactionService]
        end

    end

    subgraph Database["Database (PostgreSQL)"]
        D1[Users Table]
        D2[Accounts Table]
        D3[Transactions Table]
        D4[Categories Table]
    end

    F3 -->|HTTP Requests| B1
    B3 -->|JPA Queries| Database
```

## Entity Relationship Diagram (ERD)

### Database Schema

### Relationships Description

## Data Flow

### Transaction Creation Flow

### OAuth Authentication Flow

## Key Decisions

### 1. Balance Creation Strategy
```mermaid
graph LR
    A[Transaction Created] --> B[Calculate New Balance]
    B --> C[Update Account Balance]
    C --> D[Ensure Data Consistency]
```

### 2. Authentication Flexibility
- Supports both OAuth hand email/password
- `password_hash` can be NULL for OAuth-only users
- JWT Tokens for stateless authentication

### 3. Category System
- Flat structure for MVP
- Pre-defined categories ensure consistency
- Database design allows for hierarchical expansion

## Database Initialization

### Pre-defined Categories
```sql
-- Income Categories
INSERT INTO categories (name, type) VALUES
('Salary', 'INCOME'),
('Freelance', 'INCOME'),
('Investments', 'INCOME'),
('Gifts', 'INCOME'),
('Other Income', 'INCOME');

-- Expense Categories
INSERT INTO categories (name, type) VALUES
('Food & Dining', 'EXPENSE'),
('Transportation', 'EXPENSE'),
```

## Related Documents
- [API Specification]() - Detailed endpoint documentation
- [Testing Strategy]() - Test architecture and approach
- [Risk Register & Release Plan]() - Project risks and release timeline