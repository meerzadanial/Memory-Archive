# Design Document: UniMerce AWS Marketplace Web Application

## Overview

UniMerce is a cloud-native marketplace web application built on AWS infrastructure that connects vendors with buyers through a secure, scalable platform. The system implements a three-tier architecture with a React-based frontend, Node.js/Express backend API, and AWS managed services for data storage, authentication, payment processing, and notifications.

### Key Design Principles

1. **Cloud-Native Architecture**: Leverage AWS managed services to minimize operational overhead and maximize scalability
2. **Role-Based Access Control**: Implement fine-grained permissions for Vendor, Buyer, and Administrator roles
3. **Atomic Transactions**: Ensure data consistency for critical operations like order placement and inventory updates
4. **Security First**: Encrypt data in transit and at rest, implement rate limiting, and follow AWS security best practices
5. **Event-Driven Notifications**: Use asynchronous messaging for email notifications to decouple services

### Technology Stack

- **Frontend**: React 18+ with TypeScript, React Router, Material-UI
- **Backend**: Node.js 18+ with Express.js, TypeScript
- **Authentication**: AWS Cognito for user management and JWT tokens
- **Database**: AWS DynamoDB for user data, products, orders, and inventory
- **File Storage**: AWS S3 with CloudFront CDN for product images
- **Email**: AWS SES for transactional emails
- **Payment**: Stripe API integrated with AWS Lambda
- **Infrastructure**: AWS CDK for infrastructure as code
- **Hosting**: AWS Amplify for frontend, AWS ECS Fargate for backend API

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        Web[React Web App]
    end
    
    subgraph "CDN & Static Assets"
        CF[CloudFront CDN]
        S3[S3 Bucket - Images]
    end
    
    subgraph "Application Layer"
        ALB[Application Load Balancer]
        API[ECS Fargate - Express API]
    end
    
    subgraph "Authentication"
        Cognito[AWS Cognito]
    end
    
    subgraph "Data Layer"
        DDB[DynamoDB Tables]
        Cache[ElastiCache Redis]
    end
    
    subgraph "External Services"
        Stripe[Stripe Payment API]
        SES[AWS SES]
    end
    
    subgraph "Event Processing"
        SQS[SQS Queue]
        Lambda[Lambda Functions]
    end
    
    Web -->|HTTPS| CF
    Web -->|API Calls| ALB
    CF --> S3
    ALB --> API
    API --> Cognito
    API --> DDB
    API --> Cache
    API --> SQS
    SQS --> Lambda
    Lambda --> SES
    Lambda --> Stripe
    API --> Stripe
```

### Database Schema Design

#### DynamoDB Tables

**Users Table**
- Partition Key: `userId` (String)
- Attributes: `email`, `role`, `status`, `createdAt`, `lastLogin`, `preferences`
- GSI: `email-index` for email lookups

**Products Table**
- Partition Key: `productId` (String)
- Sort Key: `vendorId` (String)
- Attributes: `title`, `description`, `price`, `images[]`, `category`, `status`, `createdAt`, `updatedAt`
- GSI: `vendorId-index` for vendor product queries
- GSI: `category-index` for category filtering

**Inventory Table**
- Partition Key: `productId` (String)
- Attributes: `quantity`, `reserved`, `lastUpdated`
- Optimistic locking with version field

**Orders Table**
- Partition Key: `orderId` (String)
- Sort Key: `buyerId` (String)
- Attributes: `items[]`, `total`, `status`, `paymentId`, `createdAt`, `updatedAt`, `shippingDetails`
- GSI: `buyerId-index` for buyer order history
- GSI: `vendorId-status-index` for vendor order management

**Carts Table**
- Partition Key: `userId` (String)
- Attributes: `items[]`, `updatedAt`, `ttl` (for automatic cleanup)

### Security Architecture

```mermaid
graph LR
    Client[Client Request] --> WAF[AWS WAF]
    WAF --> ALB[Load Balancer]
    ALB --> API[API Gateway]
    API --> Auth[JWT Validation]
    Auth --> RBAC[Role Check]
    RBAC --> Handler[Request Handler]
    Handler --> KMS[AWS KMS]
    KMS --> Data[Encrypted Data]
```

**Security Layers**:
1. **Network**: AWS WAF for DDoS protection and rate limiting
2. **Transport**: TLS 1.3 for all connections
3. **Authentication**: AWS Cognito with JWT tokens
4. **Authorization**: Role-based access control middleware
5. **Data**: AWS KMS for encryption at rest, field-level encryption for sensitive data

## Components and Interfaces

### Frontend Components

#### 1. Authentication Module
- **LoginPage**: User login form with email/password
- **RegisterPage**: User registration with role selection and email validation
- **PasswordResetPage**: Password reset flow
- **AuthContext**: React context for managing authentication state

#### 2. Buyer Components
- **ProductSearchPage**: Search bar, filters, and product grid
- **ProductDetailPage**: Product information, images, add-to-cart
- **ShoppingCartPage**: Cart items, quantity adjustment, checkout button
- **CheckoutPage**: Shipping details, payment form, order summary
- **OrderHistoryPage**: List of past orders with status
- **OrderDetailPage**: Detailed order information

#### 3. Vendor Components
- **VendorDashboard**: Sales metrics, revenue charts, recent orders
- **ProductListPage**: Vendor's product listings with edit/delete actions
- **ProductFormPage**: Create/edit product form with image upload
- **VendorOrdersPage**: Orders containing vendor's products
- **InventoryManagementPage**: Stock levels with low-stock alerts

#### 4. Admin Components
- **AdminDashboard**: Platform metrics, user statistics, transaction volume
- **UserManagementPage**: User list with suspend/activate actions
- **ContentModerationPage**: Product listings review and moderation

### Backend API Endpoints

#### Authentication Endpoints
```
POST   /api/auth/register          - Create new user account
POST   /api/auth/login             - Authenticate user
POST   /api/auth/logout            - Invalidate session
POST   /api/auth/reset-password    - Request password reset
POST   /api/auth/confirm-reset     - Confirm password reset with token
```

#### Product Endpoints
```
GET    /api/products               - Search and filter products
GET    /api/products/:id           - Get product details
POST   /api/products               - Create product (Vendor)
PUT    /api/products/:id           - Update product (Vendor)
DELETE /api/products/:id           - Delete product (Vendor)
GET    /api/vendors/:id/products   - Get vendor's products
```

#### Cart Endpoints
```
GET    /api/cart                   - Get user's cart
POST   /api/cart/items             - Add item to cart
PUT    /api/cart/items/:id         - Update cart item quantity
DELETE /api/cart/items/:id         - Remove item from cart
DELETE /api/cart                   - Clear cart
```

#### Order Endpoints
```
POST   /api/orders                 - Create order from cart
GET    /api/orders                 - Get user's orders
GET    /api/orders/:id             - Get order details
PUT    /api/orders/:id/status      - Update order status (Vendor)
GET    /api/vendors/:id/orders     - Get vendor's orders
```

#### Payment Endpoints
```
POST   /api/payments/intent        - Create payment intent
POST   /api/payments/confirm       - Confirm payment
GET    /api/payments/:id           - Get payment status
```

#### Admin Endpoints
```
GET    /api/admin/users            - List all users
PUT    /api/admin/users/:id/status - Suspend/activate user
GET    /api/admin/products         - List all products
PUT    /api/admin/products/:id     - Moderate product content
GET    /api/admin/metrics          - Get platform metrics
```

### Service Layer Components

#### 1. AuthenticationService
```typescript
interface AuthenticationService {
  register(email: string, password: string, role: UserRole): Promise<User>
  login(email: string, password: string): Promise<AuthToken>
  validateToken(token: string): Promise<User>
  resetPassword(email: string): Promise<void>
  confirmReset(token: string, newPassword: string): Promise<void>
}
```

#### 2. ProductService
```typescript
interface ProductService {
  createProduct(vendorId: string, data: ProductData): Promise<Product>
  updateProduct(productId: string, data: Partial<ProductData>): Promise<Product>
  deleteProduct(productId: string): Promise<void>
  getProduct(productId: string): Promise<Product>
  searchProducts(query: SearchQuery): Promise<ProductSearchResult>
}
```

#### 3. InventoryService
```typescript
interface InventoryService {
  initializeStock(productId: string, quantity: number): Promise<void>
  reserveStock(items: CartItem[]): Promise<ReservationResult>
  commitReservation(reservationId: string): Promise<void>
  releaseReservation(reservationId: string): Promise<void>
  updateStock(productId: string, quantity: number): Promise<void>
  checkAvailability(productId: string, quantity: number): Promise<boolean>
}
```

#### 4. OrderService
```typescript
interface OrderService {
  createOrder(userId: string, cartItems: CartItem[], paymentId: string): Promise<Order>
  getOrder(orderId: string): Promise<Order>
  getUserOrders(userId: string): Promise<Order[]>
  getVendorOrders(vendorId: string): Promise<Order[]>
  updateOrderStatus(orderId: string, status: OrderStatus): Promise<Order>
}
```

#### 5. PaymentService
```typescript
interface PaymentService {
  createPaymentIntent(amount: number, currency: string): Promise<PaymentIntent>
  confirmPayment(paymentIntentId: string, paymentMethod: string): Promise<PaymentResult>
  getPaymentStatus(paymentId: string): Promise<PaymentStatus>
  refundPayment(paymentId: string, amount: number): Promise<RefundResult>
}
```

#### 6. NotificationService
```typescript
interface NotificationService {
  sendOrderConfirmation(order: Order): Promise<void>
  sendOrderStatusUpdate(order: Order): Promise<void>
  sendVendorNotification(vendorId: string, order: Order): Promise<void>
  sendLowStockAlert(vendorId: string, product: Product): Promise<void>
  sendPasswordReset(email: string, resetToken: string): Promise<void>
}
```

## Data Models

### User Model
```typescript
interface User {
  userId: string
  email: string
  role: 'vendor' | 'buyer' | 'admin'
  status: 'active' | 'suspended'
  createdAt: string
  lastLogin: string
  preferences: {
    emailNotifications: boolean
    inAppNotifications: boolean
  }
}
```

### Product Model
```typescript
interface Product {
  productId: string
  vendorId: string
  title: string
  description: string
  price: number
  images: string[]  // S3 URLs
  category: string
  status: 'active' | 'inactive' | 'hidden'
  createdAt: string
  updatedAt: string
}
```

### Inventory Model
```typescript
interface Inventory {
  productId: string
  quantity: number
  reserved: number
  version: number  // For optimistic locking
  lastUpdated: string
}
```

### Order Model
```typescript
interface Order {
  orderId: string
  buyerId: string
  items: OrderItem[]
  total: number
  status: 'pending' | 'processing' | 'shipped' | 'delivered' | 'cancelled'
  paymentId: string
  shippingDetails: ShippingAddress
  createdAt: string
  updatedAt: string
  statusHistory: StatusChange[]
}

interface OrderItem {
  productId: string
  vendorId: string
  title: string
  quantity: number
  price: number
}

interface StatusChange {
  status: OrderStatus
  timestamp: string
  updatedBy: string
}
```

### Cart Model
```typescript
interface Cart {
  userId: string
  items: CartItem[]
  updatedAt: string
  ttl: number  // Unix timestamp for DynamoDB TTL
}

interface CartItem {
  productId: string
  quantity: number
  price: number
  title: string
  image: string
}
```

## Error Handling

### Error Classification

1. **Client Errors (4xx)**
   - `400 Bad Request`: Invalid input data
   - `401 Unauthorized`: Missing or invalid authentication
   - `403 Forbidden`: Insufficient permissions
   - `404 Not Found`: Resource does not exist
   - `409 Conflict`: Resource conflict (e.g., out of stock)
   - `429 Too Many Requests`: Rate limit exceeded

2. **Server Errors (5xx)**
   - `500 Internal Server Error`: Unexpected server error
   - `502 Bad Gateway`: External service failure
   - `503 Service Unavailable`: Temporary service outage
   - `504 Gateway Timeout`: External service timeout

### Error Response Format

```typescript
interface ErrorResponse {
  error: {
    code: string
    message: string
    details?: any
    timestamp: string
    requestId: string
  }
}
```

### Error Handling Strategies

#### 1. Input Validation
- Validate all inputs at API boundary using Joi or Zod schemas
- Return 400 with detailed validation errors
- Sanitize inputs to prevent injection attacks

#### 2. Authentication Errors
- Return 401 for missing/invalid tokens
- Return 403 for insufficient permissions
- Log all authentication failures for security monitoring

#### 3. Business Logic Errors
- Inventory conflicts: Return 409 with available quantity
- Payment failures: Return 402 with error reason from Stripe
- Order state conflicts: Return 409 with current state

#### 4. External Service Failures
- Implement circuit breaker pattern for Stripe and SES
- Retry with exponential backoff (3 attempts)
- Fallback to SQS queue for async operations
- Return 503 if service is unavailable

#### 5. Database Errors
- Handle DynamoDB throttling with exponential backoff
- Implement optimistic locking for inventory updates
- Log all database errors for monitoring
- Return 500 for unexpected database errors

#### 6. Transaction Rollback
- For order creation failures:
  1. Release inventory reservations
  2. Cancel payment intent
  3. Clear cart only on success
  4. Log transaction for audit trail

### Logging and Monitoring

- Use structured logging (JSON format) with correlation IDs
- Log levels: ERROR, WARN, INFO, DEBUG
- CloudWatch Logs for centralized log aggregation
- CloudWatch Alarms for error rate thresholds
- X-Ray for distributed tracing

## Testing Strategy

### Overview

This application requires a comprehensive testing strategy that addresses infrastructure configuration, API functionality, business logic, and user interface. Given the nature of this cloud-based marketplace application, we will NOT use property-based testing because:

1. **Infrastructure as Code**: AWS CDK/CloudFormation configurations are declarative and best tested with snapshot tests
2. **CRUD Operations**: Most endpoints perform simple create/read/update/delete operations better suited to example-based tests
3. **External Service Integration**: Payment and email services require integration tests with mocks
4. **UI Components**: React components are best tested with component tests and visual regression

### Testing Approach

#### 1. Infrastructure Tests

**AWS CDK Snapshot Tests**
- Test CDK stack synthesis output
- Verify resource configurations (DynamoDB tables, S3 buckets, IAM roles)
- Ensure security policies are correctly applied
- Validate CloudFormation template structure

**Example**:
```typescript
test('DynamoDB tables have encryption enabled', () => {
  const template = Template.fromStack(stack);
  template.hasResourceProperties('AWS::DynamoDB::Table', {
    SSESpecification: {
      SSEEnabled: true
    }
  });
});
```

#### 2. Unit Tests

**Backend Service Layer**
- Test business logic in isolation with mocked dependencies
- Focus on edge cases and error conditions
- Test input validation and sanitization
- Test authorization logic

**Coverage Targets**:
- Service layer: 90%+ coverage
- Utility functions: 100% coverage
- Middleware: 85%+ coverage

**Example Test Cases**:
- Email validation accepts only organizational domains
- Password complexity requirements are enforced
- Price validation accepts positive decimals with 2 decimal places
- Inventory updates handle concurrent modifications correctly
- Cart total calculation is accurate with multiple items

#### 3. Integration Tests

**API Endpoint Tests**
- Test complete request/response cycles
- Use test database (DynamoDB Local or test tables)
- Mock external services (Stripe, SES)
- Test authentication and authorization flows
- Verify database state changes

**Key Integration Test Scenarios**:
- User registration and login flow
- Product creation with image upload to S3
- Complete checkout flow: cart → payment → order creation → inventory update
- Order status updates trigger notifications
- Admin user suspension revokes active sessions

**Example**:
```typescript
describe('POST /api/orders', () => {
  it('creates order and updates inventory atomically', async () => {
    // Setup: Create user, products, add to cart
    // Execute: POST /api/orders
    // Verify: Order created, inventory decremented, cart cleared
  });
  
  it('returns 409 when item is out of stock', async () => {
    // Setup: Product with 0 inventory
    // Execute: POST /api/orders
    // Verify: 409 response, no order created
  });
});
```

#### 4. End-to-End Tests

**User Journey Tests** (using Playwright or Cypress)
- Buyer journey: Search → Product detail → Add to cart → Checkout → Payment
- Vendor journey: Login → Create product → View orders → Update status
- Admin journey: Login → View users → Suspend user → Moderate content

**Test Environment**:
- Separate AWS account or isolated resources
- Test data seeding scripts
- Stripe test mode
- SES sandbox mode

#### 5. Frontend Tests

**Component Tests** (React Testing Library)
- Test component rendering with various props
- Test user interactions (clicks, form submissions)
- Test conditional rendering based on state
- Mock API calls with MSW (Mock Service Worker)

**Example**:
```typescript
test('ProductCard displays product information', () => {
  render(<ProductCard product={mockProduct} />);
  expect(screen.getByText(mockProduct.title)).toBeInTheDocument();
  expect(screen.getByText(`$${mockProduct.price}`)).toBeInTheDocument();
});
```

**Visual Regression Tests** (Percy or Chromatic)
- Capture screenshots of key pages
- Detect unintended UI changes
- Test responsive layouts

#### 6. Performance Tests

**Load Testing** (using Artillery or k6)
- Test API endpoints under load (100-1000 concurrent users)
- Verify response times stay under 1 second
- Test auto-scaling behavior
- Identify bottlenecks

**Scenarios**:
- Product search with high concurrency
- Simultaneous order creation (inventory contention)
- Image upload and CDN delivery

#### 7. Security Tests

**Automated Security Scanning**
- OWASP dependency check for vulnerable packages
- AWS Security Hub for infrastructure vulnerabilities
- Penetration testing for authentication bypass attempts
- Rate limiting verification

**Manual Security Review**:
- Code review for SQL injection, XSS vulnerabilities
- IAM policy review for least privilege
- Encryption verification for sensitive data

### Test Data Management

**Test Data Strategy**:
- Use factories or builders for creating test objects
- Seed database with realistic test data for E2E tests
- Clean up test data after each test run
- Use unique identifiers to avoid conflicts

**Example Factory**:
```typescript
function createTestProduct(overrides?: Partial<Product>): Product {
  return {
    productId: uuid(),
    vendorId: 'test-vendor',
    title: 'Test Product',
    description: 'Test description',
    price: 29.99,
    images: ['https://test.com/image.jpg'],
    category: 'electronics',
    status: 'active',
    createdAt: new Date().toISOString(),
    updatedAt: new Date().toISOString(),
    ...overrides
  };
}
```

### Continuous Integration

**CI Pipeline** (GitHub Actions or AWS CodePipeline):
1. Lint and format check
2. Unit tests
3. Integration tests
4. Build Docker images
5. Deploy to staging environment
6. Run E2E tests
7. Security scanning
8. Deploy to production (manual approval)

### Test Execution

**Local Development**:
```bash
npm run test:unit          # Run unit tests
npm run test:integration   # Run integration tests with Docker Compose
npm run test:e2e           # Run E2E tests against local environment
```

**CI Environment**:
```bash
npm run test:ci            # Run all tests with coverage
npm run test:security      # Run security scans
npm run test:performance   # Run load tests
```

### Success Criteria

- Unit test coverage: 85%+ overall, 90%+ for service layer
- All integration tests pass
- E2E tests cover critical user journeys
- No high-severity security vulnerabilities
- API response times < 1 second under normal load
- Zero data loss or corruption in transaction tests

---

## Implementation Notes

### Critical Implementation Considerations

1. **Atomic Order Creation**: Use DynamoDB transactions to ensure order creation, inventory update, and cart clearing happen atomically
2. **Inventory Reservation**: Implement two-phase commit for inventory (reserve → commit/release) to prevent overselling
3. **Session Management**: Use Redis for session storage with 5-minute TTL and sliding expiration
4. **Image Upload**: Implement presigned S3 URLs for direct browser-to-S3 uploads to reduce API load
5. **Search Performance**: Use DynamoDB GSIs for filtering, consider ElasticSearch for advanced search features
6. **Rate Limiting**: Implement at multiple layers (WAF, API Gateway, application middleware)
7. **Idempotency**: Use idempotency keys for payment and order creation to handle retries safely

### Deployment Strategy

1. **Infrastructure**: Deploy AWS resources using CDK in separate stacks (network, database, compute, monitoring)
2. **Database Migration**: Use DynamoDB table versioning and blue-green deployment for schema changes
3. **API Deployment**: Use ECS rolling updates with health checks
4. **Frontend Deployment**: Deploy to S3/CloudFront with cache invalidation
5. **Rollback Plan**: Maintain previous task definitions and CloudFormation stacks for quick rollback

### Monitoring and Observability

- **Metrics**: CloudWatch metrics for API latency, error rates, DynamoDB throttling
- **Logs**: Structured JSON logs with correlation IDs for request tracing
- **Tracing**: AWS X-Ray for distributed tracing across services
- **Alerts**: CloudWatch Alarms for error rates, latency thresholds, inventory issues
- **Dashboards**: CloudWatch dashboards for real-time system health monitoring
