# Coding Standards

## Overview
This document defines the coding standards, conventions, and best practices for the Finance Tracker project.
All code must adhere to these standards to maintain consistency and quality.

## General Principles
### Code Quality
- **Readability**: Code should be self-documenting and easy to understand
- **Consistency**: Follow established patterns throughout the codebase
- **Simplicity**: Prefer simple, straightforward solutions over clever ones
- **Maintainability**: Write code that is easy to modify and extend

### Security First
- Always validate and sanitize user inputs
- Follow the principle of least privilege
- Never store sensitive information in code
- Use prepared statements for database queries

## Backend Standards (Java/Spring Boot)

### Code Style
```java
// Class naming - PascalCase
public class TransactionService {
    // Method naming - camelCase
    public Transaction createTransaction(TransactionRequest request) {
        // Variable naming - camelCase
        BigDecimal transactionAmount = request.getAmount();

        // Constants - UPPER_SNAKE_CASE
        private static final int MAX_RETRY_ATTEMPTS = 3;
    }
}
```

### Spring Boot Conventions
- Use constructor injection over field injection
- Follow RESTful API design principles
- Use DTOs for API request/response models
- Implement proper exception handling

### Database & JPA
```java
@Entity
@Table(name = "transactions")
public class Transaction {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, precision = 15, scale = 2)
    private BigDecimal amount;

    // Use enum for fixed sets of values
    @Enumerated(EnumType.STRING)
    private TransactionType type;
}
```

## Frontend Standards (React/TypeScript)

### Component Structure
```typescript
// Component naming - PascalCase
const TransactionForm: React.FC<TransactionFormProps> = ({ onSubmit }) => {
    // Variable naming - camelCase
    const [transactionAmount, setTransactionAmount] = useState<string>('');

    // constants - UPPER_SNAKE_CASE or camelCase for React
    const MAX_AMOUNT = 1000000;

    return (
        // JSX formatting
        <form onSubmit={handleSubmit}>
            <input type="number"
                   value={transactionAmount}
                   onChange={handleAmountChange}
            />
        </form>
    );
};
```

### TypeScript Conventions
- Use strict mode in tsconfig.json
- Prefer interfaces over types for object definitions
- Use meaningful type and interface names
- Avoid using `any` type

### State Management (Redux)
```typescript
// Slice structure
const transactionSlice = createSlice({
    name: 'transactions',
    initialState,
    reducers: {
        // Action creators - descriptive names
        addTransaction: (state, action: PayloadAction<Transaction>) => {
            state.transactions.push(action.payload);
        }
    }
});
```

## Testing Standards

### Backend Testing
```java
@Test
@DisplayName("Create transaction should update account balance")
void createTransaction_shouldUpdateAccountBalance() {
    // Given - setup test data
    TransactionRequest request = createValidRequest();

    // When - execute the action
    TransactionResponse response = transactionService.createTransaction(request);

    // Then - verify results
    assertThat(response.getBalance()).isEqualTo(expectedBalance);
}
```

### Frontend Testing
```typescript
describe('TransactionForm', () => {
    it('should submit transaction with valid data', () => {
        // Render component
        render(<TransactionForm onSubmit={mockOnSubmit} />);

        // Interact with elements
        fireEvent.change(screen.getByLabelText(/amount/i), {
            target: { value: '100.00' }
        });

        // Assert expectations
        expect(mockOnSubmit).toHaveBeenCalledWith(expect.objectContaining({
            amount: 100.00
        }));
    });
});
```

## Documentation Standards

### Code Documentation
```java
/**
 * Creates a new transaction and updates the associated account balance.
 * 
 * @param request the transaction creation request containing amount, type, and account
 * @return the created transaction with updated account balance
 * @throws InsufficientFundsException if account has insufficient funds for withdrawal
 */
public TransactionResponse createTransaction(TransactionRequest request) {
    // Method implementation
}
```

### Commit Message Convention
```text
feat: add transaction categorization
fix: resolve balance calculation issue
docs: update API documentation
style: format code according to standards
refactor: improve transaction service structure
test: add unit tests for account service
chore: update dependencies
```

## File Organization

### Backend Structure
```text
src/
├── main/
|   ├── java/
|   |   └── com/
|   |       └── financetracker/
|   |           ├── controller/
|   |           ├── service/
|   |           ├── repository/
|   |           ├── entity/
|   |           ├── dto/
|   |           └── config/
|   └── resources/
└── test
    ├── java/
    |   └── com/
    |       └── financetracker/
    |           ├── unit
    |           |   ├── controller/
    |           |   ├── service/
    |           |   ├── repository/
    |           |   ├── entity/
    |           |   ├── dto/
    |           |   └── config/
    |           └── integration
    |               ├── security/
    |               └── api/
    └── resources/
```

### Frontend Structure
```text
src/
├── components/
|   ├── common/
|   ├── transactions/
|   └── accounts/
├── pages/
├── store/
├── services/
├── types/
└── utils/
```

## Tool Configuration

### ESLint Rules
- Use AirBnB style guide as base
- Maximum line length: 100 characters
- Always use semicolons
- Use single quotes for strings

### Prettier Configuration
```json
{
    "singleQuote": true,
    "trailingComma": "es5",
    "printWidth": 100,
    "tabWidth": 4
}
```

### Checkstyle (Java)
- Enforce Java naming conventions
- Maximum line length: 120 characters
- Require Javadoc for public methods

## Performance Guidelines

### Backend
- Use pagination for large datasets
- Implement proper database indexing
- Use lazy loading where appropriate
- Cache frequently accessed data

### Frontend
- Implement virtual scrolling for large lists
- Use React.memo for expensive components
- Implement proper code splitting
- Optimize bundle size

## Security Guidelines

### Backend Security
- Use parameterized queries exclusively
- Implement proper CORS configuration
- Use HTTPS in production
- Validate all inputs

### Frontend Security
- Sanitize user inputs
- Implement Content Security Policy
- Use secure cookies with HttpOnly flag
- Protect against XSS attacks

## Related Documents
- [Definition of Done](https://github.com/dmerc12/Finance-Tracker/wiki/Definition%E2%80%90of%E2%80%90Done)
- [Testing Strategy](https://github.com/dmerc12/Finance-Tracker/wiki/Testing%E2%80%90Strategy)
- [API Specification](https://github.com/dmerc12/Finance-Tracker/wiki/API%E2%80%90Specification)