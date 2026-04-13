# CS4135 — Software Architectures Project  
## Group 3 — Project Wiki (Home)

**Department of Computer Science and Information Systems**  
**Faculty of Science and Engineering, University of Limerick**

---

### Repository links

| Resource | URL |
|----------|-----|
| GitHub repository | https://github.com/cormacGreaney/CS4135_Group67 |
| GitHub Wiki | https://github.com/cormacGreaney/CS4135_Group67/wiki |

---

### Team

| Name | Student ID | Role |
|------|------------|------|
| Cormac Greaney | 22352228 | Project Manager / Scrum Master |
| Jakub Pawlowicz | 22342052 | Backend Lead (Spring Boot) |
| Robert Lyons | 22348581 | Frontend Lead (React) |
| Neil Coleman | 21237344 | DevOps / CI-CD & Deployment |
| William Walsh | 22345302 | QA / Testing Lead |
| Jan Lawinski | 22340343 | Documentation / Architecture Lead |

Roles give clear ownership for decisions and reviews; everyone may contribute across areas when needed.

---

### Table of contents (this wiki)

1. **Home** (this page) — summary, links, quick start  
2. **Stack documentation** — one page per major part of the system (see list below)

**Stack documentation pages**

| # | Page | Description |
|---|------|-------------|
| 1 | API Gateway | Spring Cloud Gateway, routes, CORS, environment-based service URLs |
| 2 | User Service | Authentication, JWT, users, PostgreSQL |
| 3 | Product Service | Catalogue, images, MySQL, internal stock API |
| 4 | Order Service | Orders, cart operations, MySQL, RabbitMQ integration |
| 5 | Payment Service | Simulated payments, PostgreSQL, RabbitMQ, order callbacks |
| 6 | Database — PostgreSQL (User Service) | `user_service` database in Docker Compose |
| 7 | Database — PostgreSQL (Payment Service) | `payment_service` database (separate instance) |
| 8 | Database — MySQL (Order Service) | `order_service` database |
| 9 | Database — MySQL (Product Service) | `product_service` database |
| 10 | Frontend | React (Vite), routing, API client, Compose setup |
| 11 | RabbitMQ | Topic exchange, routing keys, queues, order–payment flow |
| 12 | Docker and Compose | Full stack, env vars, volumes, CI/CD pointers |

Use the wiki sidebar or search to open each page.

---

### Project overview
This project is an **e-commerce platform** used to demonstrate **software architecture** ideas from CS4135: **microservices** and clear service boundaries, an **API gateway**, **stateless JWT security**, **database per service**, and **synchronous REST** together with **asynchronous messaging** (RabbitMQ) between order and payment flows.

At a high level, **customers** browse a product catalogue, manage a cart, place orders, and complete **simulated** payments; **administrators** maintain products and can work with order-related APIs as implemented. The **React (Vite)** client sends all API traffic through the **gateway**; backend services are not the browser’s direct entry point in normal use.

---

### Quick start (local full stack)

**Prerequisites:** Docker and Docker Compose (see root `README.md` for Java/Node notes if you run pieces outside Compose).

From the **repository root**:

```text
npm run dev