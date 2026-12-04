# Components, Classes & Database Design

## Overview

Maksab uses **PostgreSQL** with the **SQLAlchemy ORM**. Every table maps to one model class in the Flask backend, and every table, class, and component below exists to serve a user story from Task 0. The Smart Pricing Calculator is stateless (Saved Recipe Database is Won't Have), so it has no table.

**Naming convention:** database tables use plural names (`users`, `orders`), while the matching model classes use singular names (`User`, `Order`). This also avoids PostgreSQL reserved words (`user`, `order`).

**Cart and checkout model (marketplace style):** a Merchant can add products from several Suppliers in one cart and pays **once**. At checkout the system creates one **Checkout** (one payment) that splits into one **Order per Supplier**, so each Supplier sees and fulfils only their own order.

---

## 1. Database Design

### ER Diagram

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

### Table Descriptions

| Table | Purpose | Key Notes |
| :--- | :--- | :--- |
| **users** | Merchants and Suppliers in one table. | `role` separates them. Passwords hashed. Latitude/longitude are empty until the user pins a location. |
| **categories** | Product categories. | `type` is `raw_material` or `packaging`; supports the category filter. |
| **products** | Wholesale items listed by Suppliers. | `moq` is the Minimum Order Quantity. `stock_status` supports availability updates. |
| **carts** | One cart per Merchant (`user_id` is unique). | May hold products from several Suppliers. Persists across sessions. |
| **cart_items** | Products and quantities in a cart. | Unique on (`cart_id`, `product_id`); quantity changes instead of duplicating a row. |
| **checkouts** | One purchase action by a Merchant. | Holds the delivery address, pinned coordinates, grand total, and payment status. One checkout = one payment. |
| **orders** | The part of a checkout that belongs to one Supplier. | `total` is that Supplier's items subtotal, and `delivery_fee` is based on distance (US-14). Each Supplier updates only their own order status. |
| **order_items** | Line items of an order. | `unit_price` is a **snapshot**, so later price changes do not alter old orders. |
| **payments** | Moyasar transactions for a checkout. | `moyasar_payment_id` is unique to prevent duplicate processing. No card data is stored. |
| **messages** | Merchant-Supplier messages. | Reserved for a future version (chat is Won't Have for now). |

### Design Decisions

- **One payment, many orders.** The cart accepts products from several Suppliers. At checkout, `checkouts` records the single payment, and the cart is split into one `orders` row per Supplier. When Moyasar confirms the payment, the checkout and all its orders become `paid` together.
- **Delivery location lives on the checkout** (one address for the whole purchase). Suppliers read it through their order's `checkout_id`.
- **Money columns** use `NUMERIC(10,2)` (decimal), never float. Moyasar expects amounts in the smallest currency unit (halalas), so the backend converts SAR x 100 when calling the API.
- **Products referenced by orders are never hard-deleted.** Suppliers mark them `out_of_stock` instead, so order history stays valid.
- **Refunds and order cancellation are out of MVP scope.**
- **No separate Profile table:** business name, address, and coordinates live in `users`, since each user has exactly one business.
- **No card data stored:** `payments` keeps only the Moyasar payment ID and status.
- **Calculator is not stored:** it is standalone.
- **Delivery fee is stored per order** because the distance differs for each Supplier. The checkout `total` is the sum of all order totals plus their delivery fees.
- **Messages** are outside the MVP (chat is Won't Have); the table is reserved for a future version.

---

## 2. Backend Classes

Model classes (SQLAlchemy) represent database tables. Service classes hold business logic and wrap external APIs (Facade pattern).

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

### Class Descriptions

| Class | Type | Description |
| :--- | :--- | :--- |
| **User** | Model | A Merchant or Supplier account (identified by `role`) with business profile and optional pinned location. |
| **Category** | Model | A product category: raw material or packaging. |
| **Product** | Model | A wholesale item listed by a Supplier, with price, unit, MOQ, and stock status. |
| **Cart** | Model | A Merchant's cart; may hold products from several Suppliers. |
| **CartItem** | Model | One product and quantity inside a cart. |
| **Checkout** | Model | One purchase action with one delivery location and one payment. Splits into one Order per Supplier. |
| **Order** | Model | The part of a checkout that belongs to a single Supplier, with its own status. |
| **OrderItem** | Model | A line item of an order, with the price at purchase time. |
| **Payment** | Model | A Moyasar payment attempt for a checkout (ID and status only, no card data). |
| **Message** | Model | A message between a Merchant and a Supplier. Reserved for a future version. |
| **AuthService** | Service | Handles registration and login, and issues the JWT token. |
| **OrderService** | Service | Turns a cart into a checkout and per-Supplier orders; updates order status. |
| **PaymentService** | Service | Wraps Moyasar: creates payments, handles the webhook, and verifies payments. |
| **MapsService** | Service | Wraps TomTom Maps: Riyadh boundary check, distance, and delivery fee. |
| **PricingCalculator** | Service | Computes cost per unit, suggested price, and profit per unit (stateless). |

### Key Behaviors

| Class | Method | What it does |
| :--- | :--- | :--- |
| **Cart** | `add_item` | Rejects a quantity below the product's MOQ and an out-of-stock product. Accepts products from any Supplier. |
| **Cart** | `group_by_supplier` | Groups items by Supplier so the cart can show a subtotal per Supplier. |
| **OrderService** | `create_checkout_from_cart` | Validates the location, creates one `Checkout`, and creates one `Order` per Supplier group with price-snapshot items. Status starts as `pending_payment`. |
| **PaymentService** | `handle_webhook` | Receives the Moyasar notification. |
| **PaymentService** | `verify_payment` | Fetches the payment from Moyasar and checks status and amount against the checkout. Only then is `Checkout.mark_as_paid()` called, which marks all its orders `paid` and clears the cart. The webhook payload alone is never trusted. |
| **MapsService** | `is_within_riyadh` | Rejects pins outside Riyadh (US-13). |

### Pricing Formulas

`margin` is a percentage of the **selling price**. Requires `quantity > 0` and `0 <= margin < 100`.

```text
total_cost      = material + packaging + labor
cost_per_unit   = total_cost / quantity
suggested_price = cost_per_unit / (1 - margin / 100)
profit_per_unit = suggested_price - cost_per_unit
```

The calculator therefore needs a **quantity** input (units produced in the batch) in addition to the three costs and the margin.

---

## 3. Frontend Components (React)

| Component | Purpose | API used | Stories |
| :--- | :--- | :--- | :--- |
| `AuthContext` | Holds the logged-in user and token, protects routes by role, and handles logout | `POST /api/auth/login`, `GET /api/users/me` | US-02 |
| `RegisterForm`, `LoginForm` | Registration with role selection, and login | `POST /api/auth/register`, `POST /api/auth/login` | US-01, 02 |
| `ProductManager`, `ProductForm` | Supplier adds, edits, and removes products | `POST /api/products`, `PATCH/DELETE /api/products/{product_id}` | US-03, 04 |
| `SupplierOrders` | Supplier views paid orders and updates their status | `GET /api/supplier/orders`, `PATCH /api/supplier/orders/{order_id}/status` | US-05, 06 |
| `SearchBar`, `FilterPanel` | Search by name; filter by category and availability | `GET /api/categories`, `GET /api/products` | US-07, 08 |
| `ProductList`, `ProductCard` | Display product summaries | `GET /api/products` | US-07 |
| `ProductDetailPage` | Full details, MOQ check, Add to Cart | `GET /api/products/{product_id}`, `POST /api/cart/items` | US-09, 10 |
| `CartPage` | Items grouped by Supplier; edit quantities, remove items, live total | `GET /api/cart`, `PATCH/DELETE /api/cart/items/{item_id}` | US-10 |
| `PricingCalculatorPage` | Cost inputs and margin; shows price and profit | `POST /api/calculator/price` | US-11, 12 |
| `LocationPicker` | TomTom map with a draggable pin (Riyadh only) | TomTom Maps API | US-13 |
| `CheckoutPage`, `PaymentForm` | Summary per Supplier, delivery fee, one Moyasar payment (card details go directly to Moyasar, never through Flask) | `POST /api/checkouts`, `POST /api/checkouts/{checkout_id}/payment`, `GET /api/checkouts/{checkout_id}` | US-14, 15 |
| `OrderHistoryPage` | Past orders and their status | `GET /api/orders`, `GET /api/orders/{order_id}` | US-16 |

All API calls go through one `api.js` service that attaches the token and handles errors. Merchant and Supplier pages are protected by role.

---

## 4. Design Justifications

| Decision | Justification |
| :--- | :--- |
| PostgreSQL (relational) | Data is highly relational, and orders and payments need ACID transactions. Foreign keys and CHECK constraints enforce integrity. |
| Single `users` table with `role` | Merchants and Suppliers share login and profile fields, which keeps authentication simple. |
| Multi-supplier cart with one payment | Matches how marketplaces work: the Merchant pays once, and each Supplier still gets an independent order. |
| `checkouts` table | Separates the payment (one per purchase) from fulfilment (one per Supplier), so a single payment can cover several Suppliers. |
| One order per Supplier | Each Supplier fulfils and tracks only their own items. |
| `unit_price` snapshot | Order history stays accurate after price changes. |
| Separate `payments` table | A checkout can have several payment attempts (failed, then successful). |
| Service classes (Facade) | Keeps Moyasar, TomTom, and calculator logic out of routes and easy to test with Pytest. |
| Server-side payment verification | Prevents faked payments; orders are paid only after Moyasar confirms. |
| Component-based React UI | Reusable components and no page reloads for cart, calculator, and map. |

---

## 5. Traceability: User Stories to Design

The IDs and priorities below match `00_user_stories.md`.

| User Story | Priority | Tables | Classes | Frontend Components |
| :--- | :--- | :--- | :--- | :--- |
| US-01 Sign up and pick role | Must | users | User, AuthService | RegisterForm |
| US-02 Log in / log out | Must | users | User, AuthService | LoginForm, AuthContext |
| US-03 Add products | Must | products, categories | Product, Category | ProductForm |
| US-04 Update price / stock | Should | products | Product | ProductManager |
| US-05 View new paid orders | Must | orders, order_items | Order | SupplierOrders |
| US-06 Change order status | Should | orders | Order, OrderService | SupplierOrders |
| US-07 Search products | Must | products | Product | SearchBar, ProductList |
| US-08 Filter by category and stock | Should | products, categories | Product, Category | FilterPanel |
| US-09 Product details and MOQ | Must | products | Product | ProductDetailPage |
| US-10 Manage cart | Must | carts, cart_items | Cart, CartItem | CartPage |
| US-11 Cost per piece | Must | none (stateless) | PricingCalculator | PricingCalculatorPage |
| US-12 Selling price and profit | Must | none (stateless) | PricingCalculator | PricingCalculatorPage |
| US-13 Pin location | Must | users, checkouts | MapsService | LocationPicker |
| US-14 Delivery fee before paying | Must | orders (`delivery_fee`), checkouts | MapsService, OrderService | CheckoutPage |
| US-15 Pay with Moyasar | Must | checkouts, payments, orders | Checkout, Payment, PaymentService | CheckoutPage, PaymentForm |
| US-16 Order history and status | Must | orders, order_items, checkouts | Order, Checkout | OrderHistoryPage |
