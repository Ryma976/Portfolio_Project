# API Specifications

## 1. Overview

Maksab uses a Flask backend to handle requests from the React frontend. All routes start with `/api`, and requests and responses use JSON. Protected routes require a JWT in the header: `Authorization: Bearer <token>`.

All errors use one format:

```json
{
  "error": "Description of what went wrong"
}
```

The values in the examples below are for illustration only.

## 2. Authentication

### POST /api/auth/register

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

### POST /api/auth/login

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

### GET /api/users/me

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

## 3. Categories and Products

### GET /api/categories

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

### GET /api/products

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

### GET /api/products/{product_id}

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

### POST /api/products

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

### PATCH /api/products/{product_id}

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

### DELETE /api/products/{product_id}

Removes a product from the marketplace. A product that appears in past orders is not hard-deleted; it is marked out of stock so order history stays valid.

**Access:** Supplier (owner)

**Request body:** none

**Response `204 No Content`:** no body

**Errors:** `403` not the owner, `404` product not found.

## 4. Cart

### GET /api/cart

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

### POST /api/cart/items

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

### PATCH /api/cart/items/{item_id}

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

### DELETE /api/cart/items/{item_id}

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

## 5. Checkout and Payments

### POST /api/checkouts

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

### GET /api/checkouts/{checkout_id}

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

### POST /api/checkouts/{checkout_id}/payment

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

### POST /api/webhooks/moyasar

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

## 6. Orders

### GET /api/orders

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

### GET /api/orders/{order_id}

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

### GET /api/supplier/orders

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

### PATCH /api/supplier/orders/{order_id}/status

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

## 7. Smart Pricing Calculator

### POST /api/calculator/price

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

## 8. External APIs

### Moyasar
Moyasar processes payments, including 3D Secure bank verification, and sends webhook notifications. The Sandbox environment is used for testing. Card details are never stored in the Maksab database.

### TomTom Maps
TomTom Maps displays the interactive map where merchants pin their delivery location, and provides the distance used for the delivery fee.

It was chosen because:
* It provides a web maps SDK that supports interactive pin selection.
* It offers search and routing services in addition to map display.
* One provider covers both the map and the distance calculation.

## 9. HTTP Status Codes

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
