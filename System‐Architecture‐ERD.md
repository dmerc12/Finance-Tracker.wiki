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

```mermaid
erDiagram
    users {
        bigint id PK
        varchar email UK "NOT NULL"
        varchar password_hash "NULL for OAuth"
        varchar oauth_provider
        varchar oauth_id
        boolean enabled
        timestamp created_at
        timestamp updated_at
    }

    accounts {
        bigint id PK
        bigint user_id FK "NOT NULL"
        varchar name "NOT NULL"
        varchar type "NOT NULL"
        decimal balance
        timestamp created_at
        timestamp updated_at
    }

    categories {
        bigint id PK
        varchar name "NOT NULL"
        varchar type "NOT NULL"
        timestamp created_at
    }

    transactions {
        bigint id PK
        bigint account_id FK "NOT NULL"
        bigint category_id FK
        decimal amount "NOT NULL"
        text description
        date transaction_date "NOT NULL"
        varchar type "NOT NULL"
        timestamp created_at
        timestamp updated_at
    }

    users ||--o{ accounts : "has"
    accounts ||--o{ transactions : "contains"
    categories ||--o{ transactions : "categorizes"
```

### Relationships Description

```mermaid
flowchart LR
    U[Users] -->|1:N| A[Accounts]
    A -->|1:N| T[Transactions]
    C[Categories] -->|1:N| T
```

## Data Flow

### Transaction Creation Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant A as Auth Service
    participant TS as Transaction Service
    participant DB as Database

    U->>F: Create Transaction Form
    F->>A: Validate JWT Token
    A-->>F: Token Valid
    F->>TS: POST /api/transactions
    TS->>DB: Verify Account Ownership
    DB-->>TS: Account Valid
    TS->>DB: Insert Transaction
    TS->>DB: Update Account Balance
    DB-->>TS: Success
    TS-->>F: Transaction Created
    F-->>U: Show Success & Update UI
```

### OAuth Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant B as Backend
    participant G as Google OAuth
    participant DB as Database

    U->>F: Click "Login with Google"
    F->>B: Initiate OAuth
    B->>G: Redirect to Auth
    U->>G: Authenticate & Consent
    G->>B: OAuth Callback with Code
    B->>G: Exchange Code for Token
    G-->>B: User Profile + Access Token
    B->>DB: Find/Create User
    DB-->>B: User Data
    B->>B: Generate JWT
    B-->>F: JWT Token
    F-->>U: Redirect to Dashboard
```

## Key Decisions

### 1. Balance Creation Strategy

```mermaid
graph LR
    A[Transaction Created] --> B[Calculate New Balance]
    B --> C[Update Account Balance]
    C --> D[Ensure Data Consistency]
```

### 2. Authentication Flexibility

- Supports both OAuth and email/password
- `password_hash` can be NULL for OAuth-only users
- JWT tokens for stateless authentication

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
('Entertainment', 'EXPENSE'),
('Utilities', 'EXPENSE'),
('Rent/Mortgage', 'EXPENSE'),
('Shopping', 'EXPENSE'),
('Healthcare', 'EXPENSE'),
('Personal Care', 'EXPENSE'),
('Education', 'EXPENSE'),
('Travel', 'EXPENSE'),
('Other Expenses', 'EXPENSE');
```

## UI/UX Architecture

### Design System Implementation
```mermaid
graph TB
    subgraph DesignLayer
        A[Figma Design System]
        B[Design Tokens]
        C[Component Library]
    end

    subgraph DevelopmentLayer
        D[React Components]
        E[Styled System]
        F[Design Token Mapping]
    end

    A -->|Design Tokens| B
    B -->|Components| C
    C -->|Implementation Guide| D
    D -->|Token Usage| E
    E -->|CSS Variables| F
```

### Design-Development Handoff
- **Design Tokens:** Colors, typography, spacing in Figma variables
- **Component Library:** Reusable UI patterns for consistent implementation
- **Responsive Patterns:** Mobile-first design system with breakpoint guidance

### Finance-Specific Components
- Transaction items with income/expense coloring
- Balance summary cards and account displays
- Category tagging system with color coding

## Related Documents

- [API Specification](https://github.com/dmerc12/Finance-Tracker/wiki/API%E2%80%90Specification) - Detailed endpoint documentation
- [Testing Strategy](https://github.com/dmerc12/Finance-Tracker/wiki/Testing%E2%80%90Strategy) - Test architecture and approach
- [Risk Register & Release Plan](https://github.com/dmerc12/Finance-Tracker/wiki/Risk%E2%80%90Register%E2%80%90Release%E2%80%90Plan) - Project risks and release timeline