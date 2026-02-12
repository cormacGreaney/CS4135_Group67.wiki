# Architecture Overview
## Architectural Approach

The system is designed using a microservices architecture. Instead of building one large monolithic backend, the application is split into multiple independent services. Each service is responsible for a specific business capability and can be developed, tested, and evolved separately.

This approach improves maintainability, scalability, and separation of concerns. It also reflects how modern e-commerce platforms are structured in production environments.

## High-Level Structure

At a high level, the system will consist of:

Frontend (React)
*  API Gateway
*  Backend Services
*  Databases (per service where appropriate)

The React frontend communicates only with the API Gateway. The gateway routes requests to the appropriate backend service. This prevents the frontend from needing to know internal service details.

## Core Services

### API Gateway

Acts as the single entry point to the backend system.
Responsible for:

* Routing requests to services
* Enforcing security policies
* Hiding internal service structure

###  User Service

Responsible for:

* User registration and login
* Password management
* JWT authentication
* Role-based access control (Customer/Admin)

This service ensures all protected endpoints are accessed securely.

### Product Service

Responsible for:

* Managing the product catalogue
* Product search and filtering
* Admin product CRUD operations

This service is read-heavy and may be scaled independently if required.

### Order Service

Responsible for:

* Cart management
* Order creation
* Order history retrieval
* Managing order status

This service coordinates the checkout flow.

### Payment Service

Responsible for:

* Simulated payment processing
* Updating order status after payment
* Emitting payment-related events (if asynchronous communication is introduced)

This is isolated to avoid tight coupling between payment logic and order management.

## Communication Style

Services communicate primarily through REST APIs for synchronous operations (e.g., fetching products or creating orders).

As the system evolves, asynchronous messaging (e.g., via a message broker) may be introduced for event-driven workflows such as order-created or payment-confirmed events.

## Design Principles

* Clear service boundaries
* Database per service (where applicable)
* Stateless authentication using JWT
* Separation of concerns
* Incremental development (start simple, evolve architecture)