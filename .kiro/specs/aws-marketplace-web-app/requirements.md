# Requirements Document

## Introduction

UniMerce is a cloud-based marketplace web application built on the AWS ecosystem. The system enables vendors to list products, buyers to browse and purchase items, and administrators to manage the marketplace operations. The application leverages AWS services for scalability, reliability, and security.

## Glossary

- **Marketplace_System**: The complete UniMerce web application including frontend, backend, and AWS infrastructure
- **Vendor**: A user who lists and sells products on the marketplace
- **Buyer**: A user who browses and purchases products from the marketplace
- **Administrator**: A user who manages marketplace operations, vendors, and system configuration
- **Product_Listing**: A product entry containing details such as name, description, price, images, and inventory
- **Order**: A transaction record containing buyer information, purchased items, payment status, and fulfillment details
- **User_Account**: An authenticated user profile with role-based permissions (Vendor, Buyer, or Administrator)
- **Payment_Gateway**: The AWS-integrated payment processing service
- **Inventory_Manager**: The component responsible for tracking product stock levels
- **Search_Engine**: The component that enables product discovery through text queries and filters
- **Notification_Service**: The component that sends email and in-app notifications to users

## Requirements

### Requirement 1: User Registration and Authentication

**User Story:** As a user, I want to create an account and securely log in, so that I can access marketplace features based on my role.

#### Acceptance Criteria

1. WHEN a new user submits valid registration information, THE Marketplace_System SHALL create a User_Account with the specified role
2. THE Marketplace_System SHALL only accept organizational or school email addresses (e.g., @uitm.edu.my) for user registration
3. WHEN a user submits valid login credentials, THE Marketplace_System SHALL authenticate the user and establish a secure session
4. THE Marketplace_System SHALL enforce password complexity requirements of at least 8 characters with mixed case, numbers, and special characters
5. WHEN a user requests password reset, THE Marketplace_System SHALL send a secure reset link to the registered email address
6. THE Marketplace_System SHALL terminate user sessions after 5 minutes of inactivity

### Requirement 2: Product Listing Management

**User Story:** As a vendor, I want to create and manage product listings, so that I can sell my products on the marketplace.

#### Acceptance Criteria

1. WHEN a Vendor submits a new product with valid details, THE Marketplace_System SHALL create a Product_Listing
2. THE Marketplace_System SHALL allow Product_Listings to include up to 10 images per product
3. WHEN a Vendor updates a Product_Listing, THE Marketplace_System SHALL save the changes and update the last-modified timestamp
4. WHEN a Vendor deletes a Product_Listing, THE Marketplace_System SHALL mark it as inactive and hide it from search results
5. THE Marketplace_System SHALL validate that product prices are positive decimal values with up to 2 decimal places

### Requirement 3: Product Search and Discovery

**User Story:** As a buyer, I want to search and filter products, so that I can find items I want to purchase.

#### Acceptance Criteria

1. WHEN a Buyer submits a search query, THE Search_Engine SHALL return relevant Product_Listings ranked by relevance within 500ms
2. THE Search_Engine SHALL support filtering by category, price range, vendor, and availability
3. WHEN a Buyer applies multiple filters, THE Search_Engine SHALL return Product_Listings matching all specified criteria
4. THE Marketplace_System SHALL display Product_Listings with primary image, title, price, and vendor name in search results
5. WHEN a Buyer views a Product_Listing detail page, THE Marketplace_System SHALL display all product information including description, images, price, and inventory status

### Requirement 4: Shopping Cart and Checkout

**User Story:** As a buyer, I want to add products to a cart and complete purchases, so that I can buy multiple items in a single transaction.

#### Acceptance Criteria

1. WHEN a Buyer adds a product to cart, THE Marketplace_System SHALL store the cart item with quantity and selected options
2. WHEN a Buyer modifies cart quantities, THE Marketplace_System SHALL update the cart total in real-time
3. WHEN a Buyer proceeds to checkout, THE Marketplace_System SHALL validate inventory availability for all cart items
4. IF any cart item is out of stock, THEN THE Marketplace_System SHALL notify the Buyer and prevent checkout
5. WHEN a Buyer completes payment, THE Marketplace_System SHALL create an Order and reduce inventory quantities atomically

### Requirement 5: Payment Processing

**User Story:** As a buyer, I want to securely pay for my purchases, so that I can complete transactions with confidence.

#### Acceptance Criteria

1. THE Payment_Gateway SHALL support credit card, debit card, and digital wallet payment methods
2. WHEN a Buyer submits payment information, THE Payment_Gateway SHALL process the transaction within 5 seconds
3. WHEN payment processing succeeds, THE Marketplace_System SHALL confirm the Order and send a confirmation email
4. IF payment processing fails, THEN THE Marketplace_System SHALL display the error reason and allow the Buyer to retry
5. THE Marketplace_System SHALL store payment transaction records with masked card numbers for security

### Requirement 6: Order Management

**User Story:** As a buyer, I want to view my order history and track order status, so that I can monitor my purchases.

#### Acceptance Criteria

1. WHEN a Buyer views their order history, THE Marketplace_System SHALL display all Orders with date, total, and status
2. WHEN a Buyer selects an Order, THE Marketplace_System SHALL display detailed order information including items, quantities, prices, and shipping details
3. WHEN an Order status changes, THE Notification_Service SHALL send an email notification to the Buyer
4. THE Marketplace_System SHALL support Order statuses: Pending, Processing, Shipped, Delivered, and Cancelled
5. WHEN a Vendor updates an Order status, THE Marketplace_System SHALL record the status change with timestamp

### Requirement 7: Vendor Dashboard

**User Story:** As a vendor, I want to view sales analytics and manage orders, so that I can operate my business effectively.

#### Acceptance Criteria

1. WHEN a Vendor accesses the dashboard, THE Marketplace_System SHALL display total sales, order count, and revenue for the current month
2. THE Marketplace_System SHALL display a list of Orders containing the Vendor's products with status and buyer information
3. WHEN a Vendor views sales analytics, THE Marketplace_System SHALL display revenue trends over the past 12 months
4. THE Marketplace_System SHALL allow Vendors to export order data in CSV format
5. WHEN a Vendor marks an Order as shipped, THE Marketplace_System SHALL update the Order status and notify the Buyer

### Requirement 8: Inventory Management

**User Story:** As a vendor, I want to track and manage product inventory, so that I can prevent overselling and maintain accurate stock levels.

#### Acceptance Criteria

1. WHEN a Product_Listing is created, THE Inventory_Manager SHALL initialize the stock quantity to the specified value
2. WHEN an Order is completed, THE Inventory_Manager SHALL decrement stock quantities for all ordered items atomically
3. WHEN inventory reaches zero, THE Marketplace_System SHALL mark the Product_Listing as out of stock
4. WHEN a Vendor updates inventory quantity, THE Inventory_Manager SHALL validate that the value is a non-negative integer
5. IF inventory falls below 10 units, THEN THE Notification_Service SHALL send a low-stock alert to the Vendor

### Requirement 9: Administrator Controls

**User Story:** As an administrator, I want to manage users and monitor marketplace activity, so that I can ensure platform integrity and compliance.

#### Acceptance Criteria

1. WHEN an Administrator views the user management panel, THE Marketplace_System SHALL display all User_Accounts with role, status, and registration date
2. THE Marketplace_System SHALL allow Administrators to suspend or activate User_Accounts
3. WHEN an Administrator suspends a User_Account, THE Marketplace_System SHALL revoke active sessions and prevent new logins
4. THE Marketplace_System SHALL allow Administrators to view all Product_Listings and mark inappropriate content as hidden
5. WHEN an Administrator views the activity dashboard, THE Marketplace_System SHALL display metrics including total users, active listings, and transaction volume

### Requirement 10: Data Storage and Scalability

**User Story:** As a system operator, I want the application to scale automatically and store data reliably, so that the marketplace can handle growth without manual intervention.

#### Acceptance Criteria

1. THE Marketplace_System SHALL store all user data, product listings, and orders in AWS DynamoDB with automatic backups
2. THE Marketplace_System SHALL store product images in AWS S3 with public read access and CDN distribution
3. WHEN traffic increases, THE Marketplace_System SHALL automatically scale compute resources to maintain response times under 1 second
4. THE Marketplace_System SHALL implement database read replicas for query performance optimization
5. THE Marketplace_System SHALL retain all transaction records for at least 7 years for compliance purposes

### Requirement 11: Security and Compliance

**User Story:** As a system operator, I want the application to protect user data and comply with security standards, so that users can trust the platform.

#### Acceptance Criteria

1. THE Marketplace_System SHALL encrypt all data in transit using TLS 1.3 or higher
2. THE Marketplace_System SHALL encrypt all sensitive data at rest using AWS KMS
3. WHEN a user accesses protected resources, THE Marketplace_System SHALL verify authentication tokens and role-based permissions
4. THE Marketplace_System SHALL log all authentication attempts, payment transactions, and administrative actions
5. THE Marketplace_System SHALL implement rate limiting of 100 requests per minute per user to prevent abuse

### Requirement 12: Notification System

**User Story:** As a user, I want to receive timely notifications about important events, so that I stay informed about my marketplace activity.

#### Acceptance Criteria

1. WHEN an Order is created, THE Notification_Service SHALL send a confirmation email to the Buyer within 1 minute
2. WHEN an Order status changes, THE Notification_Service SHALL send an email notification to the Buyer within 1 minute
3. WHEN a Vendor receives a new Order, THE Notification_Service SHALL send an email notification to the Vendor within 1 minute
4. THE Notification_Service SHALL use AWS SES for email delivery with retry logic for failed deliveries
5. THE Marketplace_System SHALL allow users to configure notification preferences for email and in-app notifications
