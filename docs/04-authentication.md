# Authentication Architecture

## Overview

DineSphere implements a dual authentication strategy designed for two distinct categories of users.

Rather than using a single authentication mechanism for every actor, the platform separates administrative authentication from customer session authentication to optimize security, usability, and operational simplicity.

---

# Authentication Strategies

## Administrative Authentication

Used by:

- Platform Administrators
- Restaurant Owners
- Kitchen Staff
- Captains
- Bar Staff

Characteristics

- Email & Password Login
- JWT Authentication
- Role-Based Authorization
- Stateless Sessions
- Spring Security

---

## Customer Authentication

Used by:

- Restaurant Customers
- Hotel Guests

Characteristics

- QR Code Based
- Passwordless Authentication
- Session Based
- Device Bound
- JWT Protected

Customers authenticate by scanning a QR code associated with a table or room instead of creating traditional accounts.

---

# High-Level Authentication Flow

```mermaid
flowchart TD

User["User"]

QR["QR Scan / Login"]

Auth["Authentication Module"]

JWT["JWT Token"]

Security["Spring Security"]

Business["Business Modules"]

User --> QR

QR --> Auth

Auth --> JWT

JWT --> Security

Security --> Business
```

---

# Security Model

Authentication follows a layered security model.

1. Identity Verification
2. Token Generation
3. Token Validation
4. Authorization
5. Session Validation
6. Business Authorization

Every secured request passes through the authentication pipeline before reaching business modules.

---

# Authorization

Access is controlled using Role-Based Access Control (RBAC).

The platform supports multiple roles including:

- Platform Administrator
- Restaurant Owner
- Restaurant Staff
- Captain
- Kitchen Staff
- Bartender
- Customer

Each role receives only the permissions required to perform its business responsibilities.

---

# Session Management

Administrative users operate using stateless JWT authentication.

Customer sessions are established dynamically after QR scanning and remain associated with a specific restaurant context, providing a seamless ordering experience without requiring account registration.

---

# Customer Journey

```mermaid
sequenceDiagram

Customer->>Application: Scan QR

Application->>Authentication: Validate QR

Authentication-->>Customer: Session Token

Customer->>Application: Browse Menu

Customer->>Application: Place Order

Application->>Business Modules: Process Request
```

---

# Engineering Decisions

The authentication architecture was designed around several principles.

## Separate User Categories

Administrative users and restaurant customers have fundamentally different authentication requirements.

Administrative users require persistent identities, while customers require lightweight, temporary access scoped to a dining session.

---

## Stateless APIs

JWT authentication enables horizontal scalability without relying on server-side session storage for authenticated staff users.

---

## QR-Based Customer Access

Customers begin interacting with the platform by scanning a QR code rather than creating an account.

This minimizes friction and significantly improves the dining experience.

---

## Security Principles

The authentication system emphasizes:

- Principle of Least Privilege
- Role-Based Authorization
- Stateless Authentication
- Secure Session Validation
- Clear Separation of Administrative and Customer Flows

---

# Future Improvements

Potential future enhancements include:

- Multi-Factor Authentication for administrators
- OAuth 2.0 Integration
- Social Login
- Single Sign-On (SSO)
- Fine-Grained Permission Management