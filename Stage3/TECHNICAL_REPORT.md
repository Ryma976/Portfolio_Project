# Stage 3 Report: Technical Documentation

**Portfolio Project – Holberton Saudi Arabia**
**Project:** Maksab (مَكْسَب) – B2B Wholesale Marketplace & Smart Pricing Calculator
**Team:** Reem Alanazi, Bayadir Aldossari, Shomukh Aldosari, Shahad Alharbi
**Document Version:** 1.1

---

## 0. User Stories and Prioritization (MoSCoW)

Maksab is a B2B wholesale marketplace that connects merchants with suppliers of raw materials and packaging, with delivery inside Riyadh. It also provides a pricing calculator that helps merchants estimate unit cost, selling price, and profit.

The platform has two user roles:

* **Merchant:** browses products, manages a cart, sees the delivery fee, checks out and pays, tracks orders, and uses the pricing calculator.
* **Supplier:** lists and manages products and fulfils the orders placed with them.

| Priority | User stories |
|---|---|
| Must Have | US-01, 02, 03, 05, 07, 09, 10, 11, 12, 13, 14, 15, 16 |
| Should Have | US-04, 06, 08 |
| Could Have | None |
| Won't Have (for now) | Admin dashboard, chat, favorites, saved recipes, receipt download, nearby suppliers, live delivery tracking, password reset |

The detailed user stories, their MoSCoW priorities (Must, Should, Could, Won't Have), and the mockups are documented in `00_user_stories.md`.

---

## 1. System Architecture

### Overview
Maksab uses a standard **Three-Tier Architecture** that separates the presentation layer, the business logic, and the data layer. This keeps the system organized and easy to maintain.

### 1.1 Architecture Components

* **Frontend:** Built with **React.js** as a Single Page Application (SPA). It provides a responsive user interface for merchants and suppliers to manage products, carts, and calculations.
* **Backend:** Built with **Python Flask** and placed behind **Nginx** as a reverse proxy. It handles REST API routing, user authentication (JWT), and core business logic.
* **Database:** Uses **PostgreSQL** with **SQLAlchemy ORM** to manage structured tables for users, products, carts, checkouts, orders, payments, and messages.
* **External Services:**
  * **TomTom Maps API:** Used for interactive location selection. The backend checks that the selected coordinates are within Riyadh boundaries.
  * **Moyasar Payment API:** Used to process card payments securely and to send asynchronous payment updates through webhooks.

### 1.2 Data Flow Steps

1. **User Request:** The user interacts with the React frontend (for example, logging in, placing an order, or running cost calculations).
2. **API Call:** React sends an HTTP request with a JSON payload (and a JWT for protected routes) to Nginx, which forwards it to Flask.
3. **Logic Processing:** Flask checks permissions, validates the input, and applies the business logic.
4. **Database Query:** When needed, Flask reads or updates records in PostgreSQL through SQLAlchemy.
5. **JSON Response:** Flask returns a JSON response, and React updates the screen.

---

## 2. Database Design

### 2.1 ER Diagram

```mermaid
erDiagram
    USERS ||--o{ PRODUCTS : "lists (supplier)"
    USERS ||--o| CARTS : owns
    USERS ||--o{ CHECKOUTS : "makes (merchant)"
    USERS ||--o{ ORDERS : "places (merchant)"
    USERS ||--o{ ORDERS : "fulfils (supplier)"
    USERS ||--o{ MESSAGES : sends
    USERS ||--o{ MESSAGES : receives

    CATEGORIES ||--o{ PRODUCTS : classifies
    PRODUCTS ||--o{ CART_ITEMS : "added as"
    PRODUCTS ||--o{ ORDER_ITEMS : "ordered as"
    PRODUCTS |o--o{ MESSAGES : "about (optional)"

    CARTS ||--o{ CART_ITEMS : contains
    CHECKOUTS ||--|{ ORDERS : "splits into"
    CHECKOUTS ||--o{ PAYMENTS : "paid by"
    ORDERS ||--|{ ORDER_ITEMS : contains

    USERS {
        int id PK
        string name
        string email UK
        string password_hash
        string phone
        enum role "merchant | supplier"
        string business_name
        string address_text
        decimal latitude "nullable"
        decimal longitude "nullable"
        datetime created_at
    }
    CATEGORIES {
        int id PK
        string name
        enum type "raw_material | packaging"
    }
    PRODUCTS {
        int id PK
        int supplier_id FK
        int category_id FK
        string name
        text description
        decimal price
        string unit
        int moq
        enum stock_status "in_stock | out_of_stock"
        string image_url
        datetime created_at
        datetime updated_at
    }
    CARTS {
        int id PK
        int user_id FK, UK
        datetime updated_at
    }
    CART_ITEMS {
        int id PK
        int cart_id FK
        int product_id FK
        int quantity
    }
    CHECKOUTS {
        int id PK
        int merchant_id FK
        string delivery_address
        decimal latitude
        decimal longitude
        decimal total
        enum status "pending_payment | paid | failed"
        datetime created_at
    }
    ORDERS {
        int id PK
        int checkout_id FK
        int merchant_id FK
        int supplier_id FK
        decimal total
        decimal delivery_fee
        enum status "pending_payment | paid | processing | shipped | delivered"
        datetime created_at
    }
    ORDER_ITEMS {
        int id PK
        int order_id FK
        int product_id FK
        int quantity
        decimal unit_price
    }
    PAYMENTS {
        int id PK
        int checkout_id FK
        string method
        decimal amount
        string moyasar_payment_id UK
        enum status "pending | paid | failed"
        string receipt_url "nullable"
        datetime paid_at "nullable"
    }
    MESSAGES {
        int id PK
        int sender_id FK
        int receiver_id FK
        int product_id FK "nullable"
        text body
        datetime created_at
    }
```

### 2.2 Class Diagram

```mermaid
classDiagram
    class User {
        +int id
        +string email
        +string role
        +set_password(password)
        +check_password(password) bool
        +update_profile(data)
        +update_location(lat, lng, address)
    }
    class Product {
        +int id
        +decimal price
        +int moq
        +string stock_status
        +update_price(new_price)
        +set_stock_status(status)
        +meets_moq(quantity) bool
    }
    class Cart {
        +int id
        +add_item(product_id, quantity)
        +update_item(item_id, quantity)
        +remove_item(item_id)
        +calculate_total() decimal
        +group_by_supplier() dict
        +clear()
    }
    class CartItem {
        +int quantity
        +get_subtotal() decimal
    }
    class Checkout {
        +int id
        +decimal total
        +string status
        +string delivery_address
        +mark_as_paid()
        +mark_as_failed()
    }
    class Order {
        +int id
        +decimal total
        +decimal delivery_fee
        +string status
        +calculate_total() decimal
        +update_status(new_status)
    }
    class OrderItem {
        +int quantity
        +decimal unit_price
        +get_subtotal() decimal
    }
    class Payment {
        +string moyasar_payment_id
        +string status
        +mark_paid(moyasar_id)
        +mark_failed()
    }
    class Category {
        +int id
        +string name
        +string type
    }
    class Message {
        +int id
        +int sender_id
        +int receiver_id
        +int product_id
        +string body
        +datetime created_at
    }
    class AuthService {
        +register(data) User
        +login(email, password) token
    }
    class OrderService {
        +create_checkout_from_cart(cart, delivery) Checkout
        +update_order_status(order_id, status)
    }
    class PaymentService {
        +create_payment(checkout, method) Payment
        +handle_webhook(payload)
        +verify_payment(moyasar_id) bool
    }
    class MapsService {
        +is_within_riyadh(lat, lng) bool
        +get_distance_km(origin, destination) float
        +calculate_delivery_fee(distance_km) decimal
    }
    class PricingCalculator {
        +calculate_total_cost(material, packaging, labor) decimal
        +calculate_cost_per_unit(total, quantity) decimal
        +suggest_price(cost_per_unit, margin) decimal
        +calculate_profit(price, cost_per_unit) decimal
    }

    User "1" --> "*" Product : lists
    User "1" --> "0..1" Cart : owns
    User "1" --> "*" Checkout : makes
    User "1" --> "*" Order : places / fulfils
    User "1" --> "*" Message : sends / receives
    Category "1" --> "*" Product : classifies
    Cart "1" *-- "*" CartItem : contains
    Checkout "1" *-- "1..*" Order : splits into
    Checkout "1" --> "*" Payment : paid by
    Order "1" *-- "1..*" OrderItem : contains
    Product "1" --> "*" CartItem : added as
    Product "1" --> "*" OrderItem : ordered as
    Product "0..1" --> "*" Message : subject of
    OrderService ..> Checkout : creates
    OrderService ..> Order : creates
    OrderService ..> MapsService : validates location
    PaymentService ..> Payment : creates
    AuthService ..> User : uses
```

---

## 3. Sequence Diagrams

This section shows sequence diagrams for three key use cases in the Maksab platform.

### 3.1 Use Case 1: User Registration and Login

**Description:** A new user fills in the registration form and selects a role (merchant or supplier). The frontend sends the data to the backend, which checks that the email address is not already in use. If it is, the user receives an error message. Otherwise, the backend hashes the password and saves the account. At login, the backend compares the entered password with the stored hash. If it matches, the backend generates a JWT and returns it with the user profile. The frontend saves the token and sends it with every protected request. Plain-text passwords are never stored.

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Backend
    participant Database

    User->>Frontend: Fill registration form & pick role
    Frontend->>Backend: POST /api/auth/register
    Backend->>Database: Check if email exists
    Database-->>Backend: Email check result

    alt Email exists
        Backend-->>Frontend: Error: Email already registered
        Frontend-->>User: Show registration error
    else Email is new
        Backend->>Backend: Hash password
        Backend->>Database: Save new user
        Database-->>Backend: User saved
        Backend-->>Frontend: Account created
        Frontend-->>User: Show success message
    end

    User->>Frontend: Enter email & password
    Frontend->>Backend: POST /api/auth/login
    Backend->>Database: Get user by email
    Database-->>Backend: User data & password hash
    Backend->>Backend: Check password

    alt Password correct
        Backend->>Backend: Generate JWT
        Backend-->>Frontend: Return token & profile
        Frontend->>Frontend: Save token
        Frontend-->>User: Open dashboard
    else Password wrong
        Backend-->>Frontend: Error: Invalid credentials
        Frontend-->>User: Show login error
    end
```

### 3.2 Use Case 2: Checkout and Payment Flow

**Description:** The merchant selects a delivery location on the map and clicks "Checkout". The backend verifies that the coordinates are inside Riyadh, groups the cart items by supplier, and creates one checkout with a separate order for each supplier, all pending payment. It calculates the delivery fee for each order from the distance and returns the fees and total before payment. The merchant then enters the card details, which are sent directly from the browser to Moyasar in exchange for a token. The frontend sends this token to the backend, which creates the payment and returns a link to the bank verification page. After verification, Moyasar notifies the backend through a webhook, and the backend confirms the payment status and amount with Moyasar. If the payment succeeded, the checkout and its orders are marked as paid and the cart is cleared. If it failed, the checkout and payment are marked as failed and the cart is kept so the merchant can try again. When the merchant returns to Maksab, the frontend requests the checkout status and shows the result.

```mermaid
sequenceDiagram
    actor Merchant
    participant Frontend
    participant Backend
    participant Maps as TomTom
    participant Database
    participant Moyasar

    Merchant->>Frontend: Select location on map
    Frontend->>Maps: Load map & get location
    Maps-->>Frontend: Return coordinates

    Merchant->>Frontend: Click "Checkout"
    Frontend->>Backend: POST /api/checkouts
    Backend->>Backend: Check if inside Riyadh
    Backend->>Database: Get cart items per supplier
    Database-->>Backend: Cart items
    Backend->>Maps: Get distance to each supplier
    Maps-->>Backend: Distances
    Backend->>Backend: Calculate delivery fees
    Backend->>Database: Create checkout & orders (pending_payment)
    Database-->>Backend: Saved
    Backend-->>Frontend: Return checkout ID, delivery fees & total

    Merchant->>Frontend: Enter card details
    Frontend->>Moyasar: Send card info to create token
    Moyasar-->>Frontend: Return payment token
    Frontend->>Backend: POST /api/checkouts/{checkout_id}/payment (token)
    Backend->>Moyasar: Process payment
    Moyasar-->>Backend: Return bank redirect link
    Backend->>Database: Save payment (pending)
    Backend-->>Frontend: Send redirect link
    Frontend->>Merchant: Redirect to bank verification

    Merchant->>Moyasar: Complete bank verification
    Moyasar->>Backend: POST /api/webhooks/moyasar
    Backend-->>Moyasar: 200 OK
    Backend->>Moyasar: Verify payment status & amount
    Moyasar-->>Backend: Verified result

    alt Payment successful
        Backend->>Database: Mark payment, checkout & orders as paid
        Backend->>Database: Clear cart
    else Payment failed
        Backend->>Database: Mark payment & checkout as failed
    end

    Moyasar-->>Frontend: Redirect merchant back to Maksab
    Frontend->>Backend: GET /api/checkouts/{checkout_id}
    Backend-->>Frontend: Return payment status
    Frontend-->>Merchant: Show confirmation or failure message
```

### 3.3 Use Case 3: Pricing Calculator

**Description:** This use case shows how a merchant estimates the selling price of a product. The merchant enters the material, packaging, and labor costs, the number of units produced, and the desired profit margin. The backend validates the values. If they are invalid, it returns an error that the frontend displays. Otherwise, it calculates the cost per unit, the suggested selling price, and the profit per unit, and returns them to be shown on the screen. Nothing is saved, because the calculator is stateless.

```mermaid
sequenceDiagram
    actor Merchant
    participant Frontend
    participant Backend

    Merchant->>Frontend: Enter costs, quantity & profit margin
    Frontend->>Backend: POST /api/calculator/price

    alt Valid numbers
        Backend->>Backend: Calculate total & unit cost
        Backend->>Backend: Calculate selling price & profit
        Backend-->>Frontend: Return calculated values
        Frontend-->>Merchant: Show cost, price & profit
    else Invalid numbers
        Backend-->>Frontend: Error: Invalid input
        Frontend-->>Merchant: Show input error
    end
```

---

## 4. API Specifications

### 4.1 Overview

Maksab uses a Flask backend to handle requests from the React frontend. All routes start with `/api`, and requests and responses use JSON. Protected routes require a JWT in the header: `Authorization: Bearer <token>`.

All errors use one format:

```json
{
  "error": "Description of what went wrong"
}
```

The values in the examples below are for illustration only.

### 4.2 Authentication

#### POST /api/auth/register

Creates a merchant or supplier account.

**Access:** Public

**Request:**

```json
{
  "name": "Sara Ahmed",
  "email": "sara@example.com",
  "password": "StrongPass123",
  "phone": "0500000000",
  "role": "merchant",
  "business_name": "Sara Sweets"
}
```

**Response `201 Created`:**

```json
{
  "id": 1,
  "email": "sara@example.com",
  "role": "merchant"
}
```

**Errors:** `400` invalid input, `409` email already registered.

#### POST /api/auth/login

Checks the login details and returns a JWT.

**Access:** Public

**Request:**

```json
{
  "email": "sara@example.com",
  "password": "StrongPass123"
}
```

**Response `200 OK`:**

```json
{
  "token": "<jwt>",
  "user": {
    "id": 1,
    "name": "Sara Ahmed",
    "role": "merchant"
  }
}
```

**Errors:** `401` invalid credentials.

#### GET /api/users/me

Returns the logged-in user.

**Access:** Logged-in user

**Request body:** none

**Response `200 OK`:**

```json
{
  "id": 1,
  "name": "Sara Ahmed",
  "email": "sara@example.com",
  "phone": "0500000000",
  "role": "merchant",
  "business_name": "Sara Sweets"
}
```

**Errors:** `401` not logged in.

### 4.3 Categories and Products

#### GET /api/categories

Returns the product categories.

**Access:** Public

**Request body:** none

**Response `200 OK`:**

```json
{
  "categories": [
    {
      "id": 3,
      "name": "Boxes",
      "type": "packaging"
    }
  ]
}
```

#### GET /api/products

Returns the available products.

**Access:** Public

**Query parameters:** `search`, `category_id`, `in_stock` (all optional).

**Request body:** none

**Response `200 OK`:**

```json
{
  "products": [
    {
      "id": 10,
      "supplier_id": 2,
      "category_id": 3,
      "name": "Kraft Paper Box",
      "price": 1.5,
      "unit": "piece",
      "moq": 100,
      "stock_status": "in_stock",
      "image_url": "https://example.com/box.jpg"
    }
  ]
}
```

#### GET /api/products/{product_id}

Returns the details of one product.

**Access:** Public

**Request body:** none

**Response `200 OK`:**

```json
{
  "id": 10,
  "supplier_id": 2,
  "category_id": 3,
  "name": "Kraft Paper Box",
  "price": 1.5,
  "unit": "piece",
  "moq": 100,
  "stock_status": "in_stock",
  "image_url": "https://example.com/box.jpg",
  "description": "Food-safe packaging box"
}
```

**Errors:** `404` product not found.

#### POST /api/products

Adds a product.

**Access:** Supplier

**Request:**

```json
{
  "category_id": 3,
  "name": "Kraft Paper Box",
  "price": 1.5,
  "unit": "piece",
  "moq": 100,
  "stock_status": "in_stock",
  "image_url": "https://example.com/box.jpg",
  "description": "Food-safe packaging box"
}
```

**Response `201 Created`:**

```json
{
  "id": 10,
  "supplier_id": 2,
  "category_id": 3,
  "name": "Kraft Paper Box",
  "price": 1.5,
  "unit": "piece",
  "moq": 100,
  "stock_status": "in_stock",
  "image_url": "https://example.com/box.jpg",
  "description": "Food-safe packaging box"
}
```

**Errors:** `400` invalid input, `401` not logged in, `403` not a supplier.

#### PATCH /api/products/{product_id}

Updates a product owned by the supplier. Send only the fields that change.

**Access:** Supplier (owner)

**Request:**

```json
{
  "price": 1.75,
  "stock_status": "out_of_stock"
}
```

**Response `200 OK`:**

```json
{
  "id": 10,
  "supplier_id": 2,
  "category_id": 3,
  "name": "Kraft Paper Box",
  "price": 1.75,
  "unit": "piece",
  "moq": 100,
  "stock_status": "out_of_stock",
  "image_url": "https://example.com/box.jpg",
  "description": "Food-safe packaging box"
}
```

**Errors:** `400` invalid input, `403` not the owner, `404` product not found.

#### DELETE /api/products/{product_id}

Removes a product from the marketplace. A product that appears in past orders is not hard-deleted; it is marked out of stock so order history stays valid.

**Access:** Supplier (owner)

**Request body:** none

**Response `204 No Content`:** no body

**Errors:** `403` not the owner, `404` product not found.

### 4.4 Cart

#### GET /api/cart

Returns the merchant's cart.

**Access:** Merchant

**Request body:** none

**Response `200 OK`:**

```json
{
  "cart_id": 5,
  "items": [
    {
      "item_id": 7,
      "product_id": 10,
      "supplier_id": 2,
      "quantity": 200,
      "unit_price": 1.5,
      "subtotal": 300.0
    }
  ],
  "total": 300.0
}
```

**Errors:** `401` not logged in.

#### POST /api/cart/items

Adds a product to the cart, or updates its quantity if it is already there. Items can come from different suppliers.

**Access:** Merchant

**Request:**

```json
{
  "product_id": 10,
  "quantity": 200
}
```

**Response `200 OK`:**

```json
{
  "cart_id": 5,
  "items": [
    {
      "item_id": 7,
      "product_id": 10,
      "supplier_id": 2,
      "quantity": 200,
      "unit_price": 1.5,
      "subtotal": 300.0
    }
  ],
  "total": 300.0
}
```

**Errors:** `400` quantity below MOQ or product out of stock, `404` product not found.

#### PATCH /api/cart/items/{item_id}

Changes the quantity of a cart item.

**Access:** Merchant

**Request:**

```json
{
  "quantity": 200
}
```

**Response `200 OK`:**

```json
{
  "cart_id": 5,
  "items": [
    {
      "item_id": 7,
      "product_id": 10,
      "supplier_id": 2,
      "quantity": 200,
      "unit_price": 1.5,
      "subtotal": 300.0
    }
  ],
  "total": 300.0
}
```

**Errors:** `400` quantity below MOQ, `404` item not found.

#### DELETE /api/cart/items/{item_id}

Removes an item from the cart.

**Access:** Merchant

**Request body:** none

**Response `200 OK`:**

```json
{
  "cart_id": 5,
  "items": [],
  "total": 0.0
}
```

**Errors:** `404` item not found.

### 4.5 Checkout and Payments

#### POST /api/checkouts

Creates a checkout from the cart, with one order per supplier. It checks that the location is inside Riyadh and returns the delivery fees before payment.

**Access:** Merchant

**Request:**

```json
{
  "delivery_address": "Al Olaya, Riyadh",
  "latitude": 24.6949,
  "longitude": 46.6803
}
```

**Response `201 Created`:**

```json
{
  "checkout_id": 20,
  "total": 325.0,
  "status": "pending_payment",
  "orders": [
    {
      "order_id": 31,
      "supplier_id": 2,
      "total": 300.0,
      "delivery_fee": 25.0
    }
  ]
}
```

**Errors:** `400` empty cart or location outside Riyadh.

#### GET /api/checkouts/{checkout_id}

Returns a checkout and its payment status.

**Access:** Merchant (owner)

**Request body:** none

**Response `200 OK`:**

```json
{
  "checkout_id": 20,
  "total": 325.0,
  "status": "paid",
  "orders": [
    {
      "order_id": 31,
      "supplier_id": 2,
      "total": 300.0,
      "delivery_fee": 25.0
    }
  ]
}
```

**Errors:** `403` not the owner, `404` checkout not found.

#### POST /api/checkouts/{checkout_id}/payment

Starts a Moyasar payment for a checkout. The amount is taken from the database, not from the browser.

**Access:** Merchant (owner)

**Request:**

```json
{
  "token": "token_xxxxxxxx"
}
```

**Response `201 Created`:**

```json
{
  "payment_id": 12,
  "status": "pending",
  "redirect_url": "<bank verification URL>"
}
```

**Errors:** `400` invalid token, `404` checkout not found, `409` checkout already paid.

#### POST /api/webhooks/moyasar

Receives payment notifications from Moyasar (main fields shown; amounts are in halalas). The backend checks `secret_token` and verifies the status and amount with Moyasar before updating the checkout and orders.

**Access:** Moyasar (secret token)

**Request:**

```json
{
  "type": "payment_paid",
  "secret_token": "<webhook secret>",
  "data": {
    "id": "<moyasar payment id>",
    "status": "paid",
    "amount": 32500,
    "currency": "SAR"
  }
}
```

**Response `200 OK`:**

```json
{
  "received": true
}
```

**Errors:** `401` invalid secret token.

### 4.6 Orders

#### GET /api/orders

Returns the logged-in merchant's orders.

**Access:** Merchant

**Request body:** none

**Response `200 OK`:**

```json
{
  "orders": [
    {
      "order_id": 31,
      "supplier_id": 2,
      "total": 300.0,
      "delivery_fee": 25.0,
      "status": "paid",
      "created_at": "2026-12-01T10:00:00Z"
    }
  ]
}
```

**Errors:** `401` not logged in.

#### GET /api/orders/{order_id}

Returns the details of one order.

**Access:** Merchant (owner)

**Request body:** none

**Response `200 OK`:**

```json
{
  "order_id": 31,
  "supplier_id": 2,
  "total": 300.0,
  "delivery_fee": 25.0,
  "status": "paid",
  "created_at": "2026-12-01T10:00:00Z",
  "items": [
    {
      "product_id": 10,
      "quantity": 200,
      "unit_price": 1.5
    }
  ]
}
```

**Errors:** `403` not allowed, `404` order not found.

#### GET /api/supplier/orders

Returns the paid orders assigned to the logged-in supplier.

**Access:** Supplier

**Request body:** none

**Response `200 OK`:**

```json
{
  "orders": [
    {
      "order_id": 31,
      "supplier_id": 2,
      "total": 300.0,
      "delivery_fee": 25.0,
      "status": "paid",
      "created_at": "2026-12-01T10:00:00Z",
      "delivery_address": "Al Olaya, Riyadh"
    }
  ]
}
```

**Errors:** `401` not logged in, `403` not a supplier.

#### PATCH /api/supplier/orders/{order_id}/status

Updates the order status to `processing`, `shipped`, or `delivered`.

**Access:** Supplier (owner)

**Request:**

```json
{
  "status": "processing"
}
```

**Response `200 OK`:**

```json
{
  "order_id": 31,
  "status": "processing"
}
```

**Errors:** `400` invalid status, `403` not the owner, `404` order not found.

### 4.7 Smart Pricing Calculator

#### POST /api/calculator/price

Calculates the production cost, suggested selling price, and profit. The costs are totals for the whole batch, and `profit_margin` is a percentage of the selling price.

**Access:** Merchant

**Request:**

```json
{
  "material_cost": 20.0,
  "packaging_cost": 5.0,
  "labor_cost": 10.0,
  "quantity": 10,
  "profit_margin": 30
}
```

**Response `200 OK`:**

```json
{
  "total_production_cost": 35.0,
  "cost_per_unit": 3.5,
  "suggested_price_per_unit": 5.0,
  "expected_profit_per_unit": 1.5
}
```

**Errors:** `400` negative costs, quantity not greater than zero, or margin outside 0 to less than 100.

### 4.8 External APIs

#### Moyasar
Moyasar processes payments, including 3D Secure bank verification, and sends webhook notifications. The Sandbox environment is used for testing. Card details are never stored in the Maksab database.

#### TomTom Maps
TomTom Maps displays the interactive map where merchants pin their delivery location, and provides the distance used for the delivery fee.

It was chosen because:
* It provides a web maps SDK that supports interactive pin selection.
* It offers search and routing services in addition to map display.
* One provider covers both the map and the distance calculation.

### 4.9 HTTP Status Codes

| Code | Meaning |
| :--- | :--- |
| `200 OK` | The request succeeded. |
| `201 Created` | A new resource was created. |
| `204 No Content` | The request succeeded with no response body. |
| `400 Bad Request` | The request contains invalid information. |
| `401 Unauthorized` | The user is not authenticated or the token is invalid. |
| `403 Forbidden` | The user does not have permission. |
| `404 Not Found` | The resource does not exist. |
| `409 Conflict` | The request conflicts with existing data. |
| `500 Internal Server Error` | An unexpected server error occurred. |

---

## 5. SCM and QA Strategies

### 5.1 Source Control Management (SCM)

The team of four members uses Git and GitHub to manage the code.

#### Branching Strategy
A simple branching strategy protects the core code. It uses four types of branches.

**`main`**
*Purpose:* The final, stable version of Maksab that will be presented to evaluators and visitors.
*Rules:*
1. Direct pushes are not allowed.
2. Code enters only through a merge, after it has been tested.

**`development`**
*Purpose:* The integration branch where the four members combine their finished work.
*Rules:*
1. Every completed feature branch is merged into `development`.
2. After the version in `development` is tested, it is merged into `main`.

**`feature/*`**
*Purpose:* A separate branch for each part of the project, so that work in progress does not disrupt others.
*Rules:*
1. A finished feature is merged into `development`.
2. The branch is deleted after merging.

**`hotfix/*`**
*Purpose:* An exceptional branch used only for urgent fixes.

### 5.2 Pull Requests and Code Review

1. **Open a feature branch:** The member creates a branch from `development` and works on her part.
2. **Open a Pull Request:** When finished, she pushes the branch to GitHub and requests a merge into `development`.
3. **Code Review:** Another team member checks that the code works correctly and matches the database design and APIs.
4. **Merge and clean up:** After approval, the work is merged and the feature branch is deleted.
5. **Release to `main`:** Merging `development` into `main` is done only for complete versions and requires approval from the team leaders.

### 5.3 Quality Assurance Strategy

#### Testing Levels

| Level | What it tests | Tool | Examples |
|---|---|---|---|
| Unit testing | A single function or method in isolation | PyTest | Pricing formulas, `meets_moq`, `calculate_total`, `is_within_riyadh` |
| Integration testing | API, business logic, and database working together | PyTest with the Flask test client and a test database | Register then log in; add to cart then check out; webhook updates payment, checkout, and orders |
| API testing | Requests, responses, and status codes | Postman | Success and error cases for each endpoint |
| Manual testing | Complete user journeys in the browser | Manual | Merchant purchase flow and supplier product listing |

External services (Moyasar and TomTom) are mocked in automated tests. The payment flow is also tested manually in the Moyasar sandbox.

#### Code Quality Tools
**Flake8** (Python) and **ESLint** (React) check the code for errors and style problems.

#### Main Test Cases

| Test case | Expected result |
|---|---|
| Merchant or supplier logs in with correct credentials | A token is returned and the dashboard opens |
| Login with a wrong password | `401` error |
| Registration with an existing email | `409` error |
| Calculator with valid numbers | Correct cost, price, and profit |
| Calculator with invalid numbers | `400` error |
| Adding a quantity below the MOQ | `400` error |
| Checkout with a location outside Riyadh | Checkout is rejected |
| Successful sandbox payment | Orders are marked as paid and the cart is cleared |
| Failed sandbox payment | Checkout is marked as failed and the cart is kept |

### 5.4 Deployment Pipeline

Code moves from the team members' devices to the live website through three environments:

* **Local (personal devices):** Each member develops and tests her own feature.
* **Staging (`development` branch):** The combined code is deployed to a testing environment.
* **Production (`main` branch):** The fully approved version used for the final presentation.

**Continuous Integration (GitHub Actions):** When code is pushed to GitHub, the code quality checks and automated tests run. Merging is allowed only if they pass.

---

## 6. Technical Justifications

* **React:** Its component-based structure allows code reuse and makes interactive screens, such as the pricing calculator and shopping cart, easier to build.
* **Flask and Python:** Flask is a lightweight framework for REST APIs, and Python's clear syntax suits the backend logic and pricing formulas.
* **PostgreSQL:** A relational database that reliably stores structured data such as users, products, and orders.
* **TomTom Maps API:** Provides interactive location selection and coordinates, which are needed to limit delivery to Riyadh.
* **Moyasar:** Supports local payment methods (mada and Apple Pay) and offers a sandbox mode for testing.
* **Nginx and Gunicorn:** Nginx serves the frontend files and acts as a reverse proxy, while Gunicorn runs the Flask application.

---

## Summary

This technical documentation covers:

* User Stories and Prioritization
* System Architecture
* Database Design
* Sequence Diagrams
* API Specifications
* SCM and QA Strategies
* Technical Justifications

