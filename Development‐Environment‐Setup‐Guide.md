# Development Environment Setup Guide

## Prerequisites

### Required Software
- **Java 25** - [Download Java JDK 25](https://www.oracle.com/java/technologies/downloads/#java25)
- **Node.js 22** - [Download Node.js 22](https://nodejs.org/en/download)
- **PostgreSQL 18** - [Download PostgreSQL](https://www.postgresql.org/download/)
- **Git** - [Download Git](https://git-scm.com/downloads)
- **Docker** - [Download Docker](https://www.docker.com/products/docker-desktop/)

### Recommended IDEs
- **IntelliJ IDEA** (Community or Ultimate) - [Download](https://www.jetbrains.com/idea/)
- **VS Code** - [Download](https://code.visualstudio.com/download)

### Browser Requirements
- Chrome 90+ or Firefox 88+ for Selenium E2E testing

## Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/dmerc12/Finance-Tracker.git
cd Finance-Tracker
```

### 2. Verify Prerequisites
```bash
# Check Java version
java -version

# Check Node.js version
node --version

# Check PostgreSQL version
psql --version
```

## Backend Setup

### 1. Install Lombok Plugin (InteliJ IDEA)
1. Open IntelliJ IDEA
2. Go to **Settings/Preferences → Plugins**
3. Search for "Lombok" and install
4. Restart IDE
5. Enable annotation processing: **Settings → Build → Compiler → Annotation Processors** → Check "Enable annotation processing"

### 2. Configure PostgreSQL Database
```sql
-- Connect to PostgreSQL as admin user
psql -U postgres

-- Create database and user
CREATE DATABASE finance_tracker;
CREATE USER finance_user WITH PASSWORD 'finance_password';
GRANT ALL PRIVILEGES ON DATABASE finance_tracker TO finance_user;

-- Connect to the new database
\c finance_tracker

-- Create schema (if needed)
CREATE SCHEMA IF NOT EXISTS finance_schema;
```

### 3. Backend Configuration
Create `src/main/resources/application-dev.properties`:
```properties
# Database Configuration
spring.datasource.url=jdbc:postgresql://localhost:5432/finance_tracker
spring.datasource.username=finance_user
spring.datasource.password=finance_password

# JPA Configuration
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=true
spring.jsa.properties.hibernate.format_sql=true

# Server Configuration
server.port=8080

# Logging
logging.level.com.backend=DEBUG
```

### 4. Build and Run Backend
```bash
# Navigate to backend directory
cd backend

# Build the project
mvn clean compile

# Run the application
mvn spring-boot:run

# Or run tests
mvn test
```

## Frontend Setup

### 1. Install Dependencies
```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Or if using yarn
yarn install
```

### 2. Frontend Configuration
Create `frontend/.env.development`:
```env
REACT_APP_API_BASE_URL=http://localhost:8080/api
REACT_APP_GOOGLE_OAUTH_CLIENT_ID=google_oauth_client_id_here
```

### 3. Start Frontend Development Server
```bash
# Start development server
npm run dev

# Or build and start for production
npm run build
npm start
```

## Database Initialization

### 1. Run Database Migrations
This will be handled automatically by Spring Boot with `ddl-auto=create-drop`.
For production, switch to `validate` or `update`.

### 2. Verify Initial Data
This application will automatically create default categories on startup. You can verify by checking the `categories` table.

## Testing Environment Setup

### 1. Unit & Integration Tests
```bash
# Run all tests
mvn test

# Run tests with coverage
mvn jacoco:report
```

### 2. E2E Testing Setup
```bash
# Install Selenium and Cucumber dependencies
npm install --save-dev @cucumber/cucumber selenium-webdriver

# Or for Java-based Selenium
mvn test -Pe2e-test
```

### 3. Test Database (Testcontainers)
No additional setup required - Testcontainers will automatically manage PostgreSQL containers for integration tests.

## IDE-Specific Configuration

### IntelliJ IDEA Setup
1. **Import Project:** File → New → Project from Existing Sources → Select `pom.xml`
2. **Configure SDK:** Project Structure → Project → Set SDK to Java 25
3. **Enable Lombok:** Settings → Build → Compiler → Annotation Processors → Enable
4. **Run Configurations:**
- **Backend:** Spring Boot → Main class: `com.financetracker.FinanceTrackerApplication`
- **Frontend:** npm → Scripts: `start`

### VS Code Setup
1. **Install Extensions:**
- Java Extension Pack
- Spring Boot Extension Pack
- ESLint
- Prettier
- Auto Rename Tag
2. **Settings:** Enable format on save and auto import organization

## Docker Development

### 1. Docker Compose for Database
Create `docker-compose.yml`:
```yaml
version: '3.8'
services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: finance_tracker
      POSTGRES_USER: finance_user
      POSTGRES_PASSWORD: finance_password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile.dev
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: docker
      SPRING_DATASOURCE_URL:jdbc:postgresql://postgres:5432/finance_tracker
    depends_on:
      - postgres

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile.dev
    ports:
      - "3000:3000"
    environment:
      REACT_APP_API_BASE_URL: http://localhost:8080/api
    volumes:
      - ./frontend:/app
      - /app/node_modules

volumes:
  postgres_data:
```

### 2. Run Full Stack with Docker
```bash
# Start all services
docker-compose -f docker-compose.dev.yml up -d

# View logs
docker-compose -f docker-compose.dev.yml logs -f
```

## Deployment Setup

### Railway (Backend + Database)
The application is configured for Railway deployment with:
- Automatic PostgreSQL provisioning
- Spring Boot application deployment
- Environment-based configuration

### Cloudflare Pages (Frontend)
The frontend is configured for Cloudflare Pages with:
- Automatic builds from Git
- Environment variables for API configuration
- Edge deployment for global performance

## Common Issues & Troubleshooting

### Port Already in Use
```bash
# Find process using port 8080
lsof -i :8080

# Kill the process
kill -9 <PID>
```

### Database Connection Issues
1. Verify PostgreSQL is running: `sudo systemctl status postgresql`
2. Check connection: `psql -h localhost -U finance_user -d finance_tracker`
3. Verify credentials in `application-dev.properties`

### Node.js Dependency Issues
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and reinstall
rm -rf node_modules
npm install
```

### Lombok Not Working in IntelliJ
1. Verify Lombok plugin is installed
2. Enable annotation processing
3. Restart IDE
4. Invalidate caches: File → Invalidate Caches / Restart

## Environment Verification

### 1. Backend Health Check
```bash
curl http://localhost:8080/actuator/health
```
Expected response: `{"status":"UP"}`

### 2. Frontend Health Check
Open browser to `http://localhost:3000` - should see React application

### 3. Database Connection
```bash
psql -h localhost -U finance_user -d finance_tracker -c "SELECT version();"
```

## Next Steps
1. **Run the application:** Backend on port 8080, frontend on port 3000
2. **Verify setup:** Create a test user and transaction
3. **Run tests:** Ensure all tests pass with `mvn verify`
4. **Start developing:** Refer to [API Specification](https://github.com/dmerc12/Finance-Tracker/wiki/API%E2%80%90Specification) and [User Stories](https://github.com/dmerc12/Finance-Tracker/wiki/User%E2%80%90Stories)

## Getting Help
- Check application logs for detailed error messages
- Review [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- Review [React Documentation](https://react.dev/)
- Check project [Issues](https://github.com/dmerc12/Finance-Tracker/issues) for known problems

## Related Documents
- [System Architecture & ERD](https://github.com/dmerc12/Finance-Tracker/wiki/System%E2%80%90Architecture%E2%80%90ERD)
- [API Specification](https://github.com/dmerc12/Finance-Tracker/wiki/API%E2%80%90Specification)
- [Testing Strategy](https://github.com/dmerc12/Finance-Tracker/wiki/Testing%E2%80%90Strategy)