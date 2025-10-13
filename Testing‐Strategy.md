# Testing Strategy

## Testing Philosophy
Achieve 100% code coverage with comprehensive testing across all layers, including security, validation, and end-to-end user workflows.
All tests will be clearly documented using Javadoc and `@DisplayName` annotations.

## Testing Pyramid
```mermaid
graph TD
    A[E2E Tests<br/>Selenium/Cucumber] --> B[Integration Tests<br/>MockMvc/Testcontainers]
    B --> C[Unit Tests<br/>JUnit/Mockito]

    subgraph Coverage
        D[100% Code Coverage<br/>JaCoCo]
    end

    subgraph Security
        E[Security Tests<br/>Spring Security Test]
    end

    C --> D
    B --> E
```

## Test Documentation Standards

**Javadoc for Test Classes**
```java
/**
 * Unit tests for {@link TransactionService}.
 * 
 * <p>Verifies business logic for transaction creation, updates, and balance calculations.
 *
 * @author Author's Name
 * @version 1.0
 * @see TransactionService
*/
class TransactionServiceTest {
```

**@DisplayName for Test Methods**
```java
@Test
@DisplayName("Create transaction should update account balance and persist transaction")
void createTransaction_shouldUpdateAccountBalance() {
    // Test implementation
}

@Test
@DisplayName("Create transaction with negative amount should throw ValidationException")
void createTransaction_withNegativeAmount_shouldThrowException() {
    // Test implementation
}
```

## Test Levels & Tools

### 1. Unit Testing (70% of tests)
**Tools:** JUnit 5, Mockito, AssertJ
**Coverage:** 100% of service classes, utilities, helpers
```java
/** 
 * Example unit test with comprehensive documentation
 */
@Test
@DisplayName("Create expense transaction deducts amount from balance")
void createTransaction_shouldUpdateAccountBalance() {
    // Given
    TransactionRequest request = TransactionRequest.builder()
        .amount(new BigDecimal("100.00"))
        .type(TransactionType.EXPENSE)
        .accountId(1L)
        .build();
    when(accountRepository.findById(1L)).thenReturn(Optional.of(existingAccount));
    // When
    TransactionResponse response = transactionService.createTransaction(request);
    // Then
    assertThat(response.getAccount().getNewBalance()).isEqualByComparingTo("900.00");
    verify(transactionRepository).save(any(Transaction.class));
}
```

### 2. Integration Testing (20% of tests)
**Tools:** Spring Boot Test, MockMvc, Testcontainers, H2 (for non-DB specific tests)
**API Integration Tests**
```java
@SpringBootTest
@Testcontainers
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class TransactionControllerIntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15-alpine");

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Test
    @DisplayName("POST /api/transactions should create transaction and return updated balance")
    void shouldCreateTransactionAndUpdateBalance() throws Exception {
        mockMvc.perform(post("/api/transactions")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    {
                        "amount": 100.00,
                        "type": "EXPENSE",
                        "accountId": 1
                    }
                    """)
                .with(user("testuser")))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.account.newBalance").exists());
    }
}
```

### 3. End-to-End Testing (10% of tests)
**Tools:** Selenium WebDriver, Cucumber, JUnit 5
**BDD Feature Files**
```gherkin
# src/test/resources/features/transaction.feature
Feature: Transaction Management
    As a logged-in user
    I want to manage my financial transactions
    So that I can track my income and expenses

    Background: 
        Given I am logged in as "test@example.com"
        And I have an account "Checking Account" with balance 1000.00

    Scenario: Add an expense transaction
        When I navigate to the transactions page
        And I click "Add Transaction"
        And I enter transaction details:
            | Amount      | 45.50            |
            | Description | Grocery shopping |
            | Category    | Food & Dining    |
            | Account     | Checking Account |
        And I click "Save"
        Then I should see the transaction in the list
        And the account balance should be 954.50
```

**Selenium Step Definitions**
```java
/**
 * Step definitions for transaction-related BDD scenarios
 */
public class TransactionSteps {
    
    @When("I enter transaction details:")
    @DisplayName("User enters transaction details in the form")
    public void enterTransactionDetails(DataTable dataTable) {
        Map<String, String> data = dataTable.asMap();
        
        WebElement amountField = driver.findElement(By.id("amount"));
        amountField.sendKeys(data.get("Amount"));
        
        WebElement descriptionField = driver.findElement(By.id("description"));
        descriptionField.sendKeys(data.get("Description"));

        // ... more field interactions
    }

    @Then("the account balance should be {double}")
    @DisplayName("Verify account balance is updated correctly")
    public void verifyAccountBalance(double expectedBalance) {
        WebElement balanceElement = driver.findElement(By.id("account-balance"));
        String actualBalance = balanceElement.getText();
        assertThat(Double.parseDouble(actualBalance)).isEqualTo(expectedBalance);
    }
}
```

## Security Testing

**Authentication & Authorization Tests**
```java
@SpringBootTest
class SecurityTest {
   
    @Test
    @DisplayName("Unauthenticated requests to transactions endpoint should return 401")
    void unauthenticatedUserCannotAccessTransactions() throws Exception {
        mockMvc.perform(get("/api/transactions"))
            .andExpect(status().isUnauthorized());
    }

    @Test
    @DisplayName("User cannot access another user's account data")
    void userCannotAccessOtherUsersData() throws Exception {
        mockMvc.perform(get("/api/accounts/123")
                .with(user("user1")))
            .andExpect(status().isForbidden());
    }

    @Test
    @DisplayName("Password validation rejects weak passwords")
    void passwordMeetsSecurityRequirements() {
        UserRegistrationRequest request = new UserRegistrationRequest(
            "user@example.com", 
            "Weak123" // Too short
        );
        Set<ConstraintViolation<UserRegistrationRequest>> violations = validator.validate(request);
        assertThat(violations).isNotEmpty();
    }
}
```

## Validation Testing

**Input Validation Tests**
```java
@Test
@DisplayName("Transaction with negative amount should return 400 Bad Request")
void createTransaction_withInvalidAmount_shouldReturnBadRequest() throws Exception {
    mockMvc.perform(post("/api/transactions")
            .contentType(MediaType.APPLICATION_JSON)
            .content("""
                {
                    "amount": -100.00,
                    "type": "EXPENSE",
                    "accountId": 1
                }
                """)
            .with(user("testuser")))
        .andExpect(status().isBadRequest())
        .andExpect(jsonPath("$.error").value("Bad Request"));
}
```

## Test Data Strategy

**Test Data Factory**
```java
/**
 * Factory for creating test data with consistent, realistic values
 */
public class TestDataFactory {
    
    public static User createUser(String email) {
        return User.builder()
            .email(email)
            .passwordHash("encodedPassword")
            .enabled(true)
            .build();
    }

    public static Transaction createTransaction(User user, Account account) {
        return Transaction.builder()
            .amount(new BigDecimal("100.00"))
            .type(TransactionType.EXPENSE)
            .user(user)
            .account(account)
            .category(createFoodCategory())
            .build();
    }
}
```

**Database Cleanup**
```java
@Test
@DisplayName("Test with clean database state")
@Sql(scripts = "/cleanup-test-data.sql", executionPhase = AFTER_TEST_METHOD)
void testRequiringCleanDatabase() {
    // Test implementation
}
```

## Coverage Requirements

**100% Coverage Includes:**
- ✅ All service methods
- ✅ All controller endpoints
- ✅ All entity validation
- ✅ All security rules
- ✅ All error handling
- ✅ All utility classes

**JaCoCo Configuration**
```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.8</version>
    <executions>
        <execution>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
        </execution>
        <execution>
            <id>report</id>
            <phase>verify</phase>
            <goals>
                <goal>report</goal>
            </goals>
        </execution>
        <execution>
            <id>check</id>
            <phase>verify</phase>
            <goals>
                <goal>check</goal>
            </goals>
            <configuration>
                <rules>
                    <rule>
                        <element>BUNDLE</element>
                        <limits>
                            <limit>
                                <counter>INSTRUCTION</counter>
                                <value>COVEREDRATIO</value>
                                <minimum>1.0</minimum>
                            </limit>
                        </limits>
                    </rule>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
```

## CI/CD Integration
**GitHub Actions Pipeline**
```yaml
name: Test Pipeline
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Run unit tests
        run: mvn test

      - name: Run integration tests
        run: mvn verify -Pintegration-test

      - name: Run E2E tests
        run: mvn verify -Pe2e-test

      - name: Generate coverage report
        run: mvn jacoco:report

      - name: Check coverage
        run: mvn jacoco:check
```

## Test Environments
| Environment | Purpose                   | Database             |
|-------------|---------------------------|----------------------|
| Local Dev   | Development & Debugging   | Testcontainers       |
| CI Pipeline | Automated Testing         | GitHub Services      |
| Staging     | Pre-production Validation | Dedicated PostgreSQL |

## Success Criteria
- 100% code coverage measured by JaCoCo
- All user stories have corresponding E2E tests
- Security tests cover all authentication scenarios
- Validation tests cover all input constraints
- CI pipeline passes on all commits
- Zero known security vulnerabilities

## Related Documents
- [User Stories](https://github.com/dmerc12/Finance-Tracker/wiki/User%E2%80%90Stories) - Test scenarios and acceptance criteria
- [API Specification](https://github.com/dmerc12/Finance-Tracker/wiki/API%E2%80%90Specification) - Endpoint contracts for integration tests
- [System Architecture](https://github.com/dmerc12/Finance-Tracker/wiki/System%E2%80%90Architecture%E2%80%90ERD) - System boundaries for E2E tests