# 3. Sequence Diagrams

## Overview
This section shows sequence diagrams for three key use cases in the Maksab platform.

---

## 3.1 Use Case 1: User Registration and Login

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
---
## 3.2 Use Case 2: Checkout and Payment Flow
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
---
## 3.3 Use Case 3: Pricing Calculator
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

   
