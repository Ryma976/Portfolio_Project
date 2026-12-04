# 1. System Architecture

## Overview
Maksab uses a **Three-Tier Architecture** to separate the user interface, backend processing, and data storage. This setup keeps the application organized and easy to maintain.

---

## 1.1 High-Level Architecture Diagram

```mermaid
graph TD
    subgraph Frontend["1. Presentation Tier"]
        ReactApp["React.js SPA<br/>Merchant & Supplier UI"]
    end

    subgraph Backend["2. Logic Tier"]
        Nginx["Nginx Reverse Proxy"]
        
        subgraph Flask["Python Flask API"]
            AuthService["JWT Auth Module"]
            ProductService["Products Module"]
            CartService["Cart & Order Module"]
            CalcService["Pricing Calculator Module"]
            PaymentService["Payment Module"]
        end
    end

    subgraph External["External Services"]
        TomTom["TomTom Maps API"]
        Moyasar["Moyasar Payment API"]
    end

    subgraph Database["3. Data Tier"]
        Postgres[(PostgreSQL Database)]
    end

    %% Data Flow
    ReactApp -->|HTTPS / JSON Requests| Nginx
    Nginx -->|Forward Requests| Flask
    
    Flask -->|Validate Riyadh Boundary| TomTom
    Flask -->|Process Payment & Webhook| Moyasar
    
    Flask <-->|Read and Write Data via SQLAlchemy| Postgres
```
## 1.2 System Components

* **Frontend (React.js):** A Single-Page Application (SPA) used by Merchants and Suppliers to browse products, manage carts, use the pricing calculator, and view orders.
* **Backend (Python Flask & Nginx):** Handles API requests, role authentication (JWT), pricing calculations, and checkout validation. Nginx acts as a reverse proxy to handle incoming HTTP/HTTPS traffic.
* **Database (PostgreSQL):** Stores relational data including users, products, active carts, checkouts, orders, and payment statuses.
* **External Services:**
  * **TomTom Maps API:** Allows merchants to pin their delivery address and checks if the location is within Riyadh boundaries.
  * **Moyasar API:** Handles online payments and sends status updates back to the backend via webhooks.

---

## 1.3 Data Flow Steps

1. **User Request:** The merchant or supplier interacts with the React interface (e.g., login, add item to cart, or enter cost values in the calculator).
2. **API Communication:** React sends an HTTP request with a JSON payload (and a JWT token if authenticated) to Nginx, which routes it to Flask.
3. **Business Logic Execution:** Flask validates the request data, checks permissions, and performs required operations (e.g., calculating unit production costs or validating checkout coordinates).
4. **Database Query:** Flask interacts with PostgreSQL using SQLAlchemy ORM to fetch or update records.
5. **JSON Response:** Flask returns the JSON result back to React, which dynamically updates the user's screen.

---

## 1.4 Technical Choices

* **React.js:** Good for interactive components such as the pricing calculator and the cart.
* **Python Flask:** A lightweight framework for building REST APIs quickly.
* **PostgreSQL:** A reliable relational database for payment and order records.
* **TomTom Maps API:** Lets merchants pin their delivery location on the map and supports distance-based delivery fees.
* **Moyasar API:** Supports local payment methods such as mada, as well as Visa.
* **Nginx:** Sits in front of Flask to handle HTTPS and act as a reverse proxy.

