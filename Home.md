# CS4135 - E-Commerce Microservices Platform
## Project Overview

This project implements an e-commerce web application using a microservices architecture. The goal is to design and develop a scalable and modular system that reflects modern backend architectural practices while delivering a functional full-stack application.

The system allows customers to browse products, manage a cart, place orders, and complete a simulated payment process. Administrative users can manage products and monitor orders.

The project is being developed as part of the CS4135 Software Architectures module.

***

## Architecture Style

We are using a microservices architecture. Each major business capability is implemented as an independent service with clearly defined responsibilities.

The services communicate through REST APIs via an API Gateway. This keeps service boundaries clean and allows individual services to evolve independently.

Planned services include:

* API Gateway
* User Service (authentication and profiles)
* Product Service (catalogue and search)
* Order Service (cart and checkout)
* Payment Service (payment simulation)

***

## Technology Stack

### Frontend
* React (Vite)

### Backend
* Spring Boot (Java)

### Database
* PostgreSQL (or H2 during development)

### Version Control
* GitHub

***

## Repository

GitHub Repository:
https://github.com/cormacGreaney/CS4135_Group67

***

## Team Members

* Cormac Greaney
* Neil Coleman
* Robert Lyons
* Jakub Pawlowicz
* William Walsh
* Jan Lawinski