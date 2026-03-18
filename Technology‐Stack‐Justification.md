# Technology Stack & Justification

## Backend Framework

### Option 1: Spring Boot (Java)
**Pros:**
- Strong type safety and performance
- Excellent OAuth support via Spring Security
- Mature ecosystem with extensive libraries
- Good for complex business logic

**Cons:**
- More verbose than Python options
- Slower development velocity for rapid prototyping

### Option 2: Django (Python)
**Pros:**
- Rapid development with built-in admin
- Excellent ORM and database migrations
- django-allauth provides comprehensive OAuth
- Python ecosystem great for data/analytics

**Cons:**
- Less performant than Java for high throughput
- Python's dynamic typing can lead to runtime errors

### Decision: **Spring Boot**
**Justification:**
Strong OAuth integration, type safety benefits for financial data, and better performance for future scaling.

## Frontend Framework

### Option 1: React with Redux (Typescript)
**Pros:**
- Redux provides predictable state management for complex financial data
- Excellent DevTools for debugging state changes
- Great for managing user sessions, transactions, and account data
- Massive ecosystem and community support
- TypeScript provides type safety
- Excellent OAuth client libraries

**Cons:**
- Redux adds some boilerplate code
- Additional learning curve for Redux patterns

### Option 2: Angular (Typescript)
**Pros:**
- Full-featured framework (routing, HTTP client included)
- Strong type safety throughout
- Built-in dependency injection
- Comprehensive documentation

**Cons:**
- Heavier bundle size
- Steeper initial learning curve
- Less flexible than React+Redux combination

### Decision: **React with Redux and TypeScript**
**Justification:**
Redux's predictable state container is ideal for financial data management, combined with React's flexibility and TypeScript's type safety.

## Database

### Option 1: PostgreSQL
**Pros:**
- Excellent JSON support for flexible data
- Strong ACID compliance
- Great for complex queries
- Free and open source

**Cons:**
- Slightly more complex setup than MySQL

### Option 2: MySQL
**Pros:**
- Widely used, extensive documentation
- Simple setup and administration
- Good performance for most use cases

**Cons:**
- Less advanced features than PostgreSQL

### Decision: **PostgreSQL**
**Justification:**
Better JSON support for future features, strong financial data integrity, and excellent Spring Boot integration.

## Authentication Strategy

### Primary: **OAuth 2.0 + JWT**
- Google OAuth as primary provider
- JWT tokens for stateless authentication
- Fallback: Traditional email/password registration

### Implementation Approach:
1. Spring Security OAuth2 for backend
2. React OAuth libraries for frontend
3. JWT tokens stored in secure HTTP-only cookies
4. Session management with refresh tokens

## Additional Technologies

### Build Tools and DevOps:
- **Maven** (Spring Boot dependency management)
- **Docker** for containerization
- **GitHub Actions** for CI/CD

### Frontend Libraries:
- **React Router** (frontend routing)
- **Redux Toolkit** (modern Redux with less boilerplate)
- **React-Redux** (React bindings for Redux)
- **Axios** (HTTP client)
- **Chart.js** or **Recharts** (dashboard charts)
- **Tailwind CSS** (utility-first styling framework) - replaces Bootstrap 5

### Backend Libraries & Approach:
- **Spring Security OAuth2** (authentication)
- **Spring Data JPA** (database access)
- **Lombok** (reduce boilerplate code - getters/setters/constructors)
- **Spring Boot Starter Web** (REST API)
- **JJWT** (JWT token handling)
- **Testcontainers** (for production-realistic integration testing)

## Development Setup
- Java 21+ for backend
- Node.js 22+ for frontend
- PostgreSQL 18+ for database
- IDE: Intellij IDEA or VS Code with Redux DevTools extension
- Lombok plugin required for IDE

## Design System & UI Framework

### Framework: Tailwind CSS
- **Source:** [Official Tailwind CSS Styles (Figma Community)](https://www.figma.com/community/file/958383439532195363)
- **Decision:** Adopted Tailwind to match the Figma prototype exactly, reducing manual conversion and ensuring pixel-perfect implementation.
- **Key Design Tokens:** (defined as CSS custom properties in theme.css)
    - **Primary:** `#030213` (main actions, navigation)
    - **Success:** `#10b981` (income, positive amounts)
    - **Danger:** `#d4183d` (expenses, negative amounts)
    - **Background:** `#ffffff` (light), `oklch(0.145 0 0)` (dark)
    - **Foreground:** `oklch(0.145 0 0)` (light), `oklch(0.985 0 0)` (dark)
    - **Muted:** `#ececf0`
    - **Border:** `rgba(0, 0, 0, 0.1)`
    - **Radius:** `0.625rem` (base), with variants for smaller/larger radii
    - **Font Family:** Inter (with fallback), hierarchical scale defined in `theme.css`
    - **Full token set:** see `theme.css` in the repository

### Status
- ✅ Tailwind configured with Vite plugin
- ✅ Dark mode support via `.dark` class
- ✅ Custom theme variables integrated

### Design Implementation
- **Figma File:** [Figma Mockups](https://www.figma.com/design/0hrLjbyvJxnPjiXWu7Qacf/Mockups?node-id=0-1&t=oYtXgY81LyL215dn-1) - All mockups
- **Completed:** 
    - ✅ Authentication flow complete 
    - ✅ Dashboard complete
    - ✅ Account Management complete
    - ✅ Transaction Management complete
    - ✅ Settings complete
    - ✅ Analytics complete
- **Planned Post-MVP:**
    - 📋 Custom Category Management
    - 💰 Budget Management
    - 🔁 Recurring Transactions
    - 🔐 OAuth Integration

### Access
- **Figma Design System:** [Figma project design system](https://www.figma.com/design/m5S1m9HKdWFguLa6AyyAUh/Bootstrap?node-id=0-1&p=f&t=X93VREURiWkw1Xd6-0)