# Maksab – Stage 2: Project Charter

## 1. Project Overview

Maksab is a B2B wholesale marketplace designed to connect home-based businesses and productive families with wholesale suppliers in Saudi Arabia.

The platform aims to simplify wholesale purchasing, provide transparent product pricing, and help small businesses make informed purchasing decisions through an integrated Smart Pricing Calculator.

## 2. Project Objectives

The main objectives of Maksab are:

- Develop a B2B marketplace connecting merchants with wholesale suppliers.
- Provide a Smart Pricing Calculator to help merchants calculate product costs and selling prices.
- Integrate online payment services through Moyasar Payment Gateway.
- Integrate location and mapping services through TomTom Maps API.
- Improve the purchasing experience for home-based businesses.
- Provide a responsive and user-friendly web application.

## 3. Project Stakeholders

| Stakeholder | Role |
|---|---|
| Project Team | Responsible for planning, development, and delivery. |
| Project Supervisor | Provides guidance and evaluates project progress. |
| Merchants | Home-based businesses and productive families using the platform. |
| Suppliers | Businesses providing wholesale products. |
| Moyasar | External payment gateway provider. |
| TomTom | External maps and location services provider. |

## 4. Team Roles and Responsibilities

| Team Member | Role | Responsibilities |
|---|---|---|
| Bayadir Aldossari | Project Manager & Full-Stack Lead | Project coordination, planning, and overall development supervision. |
| Reem Alanazi | Technical & Architecture Lead | System architecture, technical documentation, and API specifications. |
| Shomukh Aldosari | Lead Frontend Engineer | Frontend development and user interface implementation. |
| Shahad Alharbi | Lead Backend Engineer | Backend development, database integration, and API implementation. |

## 5. Project Scope

### 5.1 In-Scope

The following features are included in the MVP:

- User registration and authentication.
- Merchant and supplier accounts.
- Wholesale product listings.
- Product browsing and search.
- Shopping cart functionality.
- Smart Pricing Calculator.
- Online payment integration using Moyasar.
- Location and mapping services using TomTom Maps API.
- Responsive web application.

### 5.2 Out-of-Scope

The following features are excluded from the MVP:

- Training Academy and Workshops.
- Partner Directory.
- Native mobile applications.
- Real-time GPS tracking.
- Advanced AI analytics.
- Automated ERP system integration.

These features may be considered for future development.

## 6. Technical Scope

| Component | Technology |
|---|---|
| Frontend | React.js |
| Backend | Python – Flask |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Payment Gateway | Moyasar |
| Maps and Location Services | TomTom Maps API |
| Containerization | Docker |
| Development Environment | Docker Compose |

## 7. External Integrations

| Integration | Purpose |
|---|---|
| Moyasar Payment Gateway | Processing online payments. |
| TomTom Maps API | Providing maps and location-based services. |
| REST API | Communication between frontend and backend. |

## 8. Project Risks

| Risk | Likelihood | Impact | Owner | Mitigation | Trigger |
|---|---|---|---|---|---|
| Limited development time | High | High | Project Manager | Establish milestones and prioritize MVP features. | Delays in completing tasks. |
| Unreliable supplier data | Medium | High | Backend Lead | Validate supplier information and product data. | Missing or inaccurate product information. |
| Limited technical experience | Medium | Medium | Technical Lead | Research technologies and conduct technical reviews. | Repeated implementation difficulties. |
| Frontend and backend integration issues | Medium | High | Frontend and Backend Leads | Define API contracts and test integrations regularly. | API communication failures. |
| Scope expansion | Medium | High | Project Manager | Follow MVP priorities and control additional requests. | New features added during development. |
| Team delays | Medium | Medium | Project Manager | Monitor task progress and redistribute workloads when necessary. | Missed internal deadlines. |
| Payment gateway integration issues | Medium | High | Backend Lead | Test Moyasar integration using its sandbox environment. | Payment requests fail or return unexpected responses. |
| Maps API configuration issues | Medium | Medium | Technical Lead | Verify TomTom API configuration and test location services. | Maps fail to load or location requests fail. |

## 9. High-Level Project Plan

The project is divided into five main stages.

| Stage | Description | Duration | Start Date | End Date |
|---|---|---|---|---|
| Stage 1 | Idea Development | 2 Weeks | TBD | TBD |
| Stage 2 | Project Charter | 2 Weeks | TBD | TBD |
| Stage 3 | Technical Documentation | 2 Weeks | TBD | TBD |
| Stage 4 | MVP Development | 4 Weeks | TBD | TBD |
| Stage 5 | Project Closure | 2 Weeks | TBD | TBD |

**Total Project Duration: 12 Weeks**

*Note: Actual start and end dates must be added according to the project schedule.*

## 10. Unique Value Proposition

Maksab provides a centralized B2B wholesale marketplace that helps home-based businesses and productive families access wholesale suppliers while making better pricing decisions.

The Smart Pricing Calculator helps merchants understand product costs and determine suitable selling prices.

## 11. Core Workflow

1. A merchant registers and logs into the platform.
2. The merchant browses available wholesale products.
3. The merchant selects products and adds them to the shopping cart.
4. The merchant uses the Smart Pricing Calculator to estimate costs and selling prices.
5. The merchant proceeds to checkout.
6. The payment is processed through Moyasar.
7. The order information is stored and made available to the relevant supplier.

## 12. Business Model

Maksab may generate revenue through the following channels:

- Supplier commissions after the MVP phase.
- Premium services for merchants and suppliers.
- Paid supplier promotion and featured listings.

**Note:** Online payment integration is part of the MVP, while supplier commission collection is planned for a future phase.

## 13. Project Success Criteria

The project will be considered successful when:

- Merchants and suppliers can register and access their accounts.
- Suppliers can list and manage wholesale products.
- Merchants can browse products and use the shopping cart.
- The Smart Pricing Calculator produces accurate pricing calculations.
- Moyasar payment integration works successfully in the testing environment.
- TomTom Maps API integration provides the required location services.
- The application works correctly across supported screen sizes.
- The main MVP features pass the required tests.

---
