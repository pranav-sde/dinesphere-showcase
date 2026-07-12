# System Architecture

## Overview

DineSphere is designed as a **Modular Monolith** following Domain-Driven Design (DDD) principles.

Rather than splitting the system into independently deployable microservices from the beginning, the application organizes business capabilities into well-defined modules within a single Spring Boot application.

This approach provides clear domain boundaries while avoiding the operational complexity of distributed systems during the early stages of product development.

---

# Architectural Style

The application follows a layered architecture.

```

```
                Client Applications
                        │
                        ▼
                 REST Controllers
                        │
                        ▼
                  Service Layer
                        │
                        ▼
                Domain Business Logic
                        │
                        ▼
             Repository / Persistence
                        │
                        ▼
             MongoDB / Redis / Cache
```

---

# High-Level Architecture

```
                    Browser / Mobile

                           │

                    Spring Boot API

                           │

────────────────────────────────────────────────────

Authentication

Menu

Cart

Orders

Inventory

Kitchen

Captain

Hotel

Bar

Payment

Subscription

Notification

Dashboard

────────────────────────────────────────────────────

            Shared Infrastructure

MongoDB

Redis

WebSocket

Logging

Monitoring

External APIs
```

---

# Why Modular Monolith?

The platform currently serves as a single deployable application.

A Modular Monolith was selected because it provides:

- Faster development
- Easier deployment
- Simpler debugging
- Lower operational cost
- Strong module boundaries
- Easier local development

Each business capability is isolated into its own module, allowing future extraction into independent services if scaling requirements change.

---

# Request Lifecycle

A typical request follows this path:

```
Client

↓

REST Controller

↓

Authentication

↓

Business Service

↓

Validation

↓

Repository

↓

MongoDB

↓

Response
```

Cross-cutting concerns such as authentication, logging, monitoring, caching, and exception handling are applied during request processing.

---

# Module Communication

Business domains communicate through service interfaces inside the application.

Examples include:

- Orders → Inventory
- Orders → Payment
- Kitchen → Orders
- Cart → Orders
- Subscription → Payment

Module boundaries remain explicit to reduce coupling and simplify future service extraction.

---

# Data Layer

The application uses multiple persistence technologies depending on the use case.

## MongoDB

Used for:

- Restaurant Data
- Menu
- Orders
- Customer Information
- Inventory
- Configuration

---

## Redis

Used for:

- Frequently accessed data
- Layered caching
- Performance optimization

---

# Real-Time Communication

The platform uses WebSocket/STOMP to provide real-time updates where immediate communication improves the user experience.

Examples include:

- Order status updates
- Kitchen updates
- Restaurant dashboard refresh
- Staff notifications

---

# Security

Security is implemented using Spring Security and JWT authentication.

Key security capabilities include:

- JWT Authentication
- Role-Based Authorization
- QR Validation
- Session Management
- Endpoint Protection

---

# Observability

Operational visibility is provided through:

- Structured Logging
- Grafana
- Loki
- Prometheus

These tools help monitor application health, diagnose production issues, and analyze performance.

---

# External Integrations

The platform integrates with several external services.

Examples include:

- Razorpay
- WhatsApp
- Telegram

External integrations are isolated from business logic to improve maintainability.

---

# Scalability

The architecture supports future evolution through:

- Independent business domains
- Modular code organization
- Clear separation of responsibilities
- Replaceable infrastructure components
- Migration path toward distributed services

---

# Key Design Principles

- Domain-Driven Design
- Modular Architecture
- Clean Layer Separation
- Low Coupling
- High Cohesion
- Security First
- Scalability by Design
- Production Observability