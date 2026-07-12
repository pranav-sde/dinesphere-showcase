# Business Domains

## Overview

DineSphere is organized as a collection of independent business domains.

Each domain owns a specific business capability and encapsulates its own business logic, making the application easier to maintain, test, and evolve.

Although the current implementation is a Modular Monolith, the domain boundaries are intentionally designed to support future service extraction if required.

---

# Domain Overview

| Domain | Responsibility | Primary Users |
|----------|----------------|---------------|
| Authentication | Identity, Sessions, Authorization | All Users |
| Menu | Restaurant Menus & Categories | Owners, Customers |
| Cart | Customer Cart Management | Customers |
| Orders | Order Lifecycle | Customers, Staff |
| Inventory | Stock Validation | Kitchen, Owners |
| Kitchen | Kitchen Operations | Kitchen Staff |
| Captain | Table Service Workflow | Waiters |
| Hotel | Room Service Operations | Hotel Guests |
| Bar | Beverage Operations | Bar Staff |
| Payment | Billing & Payment Processing | Customers |
| Subscription | Restaurant Subscription Plans | Owners |
| Notification | Customer Communication | All Users |
| Dashboard | Reporting & Analytics | Owners |

---

# Authentication Domain

## Responsibilities

- Customer authentication
- Restaurant owner authentication
- Session management
- JWT generation
- QR validation
- Authorization

### Depends On

- User Repository
- Restaurant Repository

### Used By

- Every secured module

---

# Menu Domain

## Responsibilities

- Categories
- Menu Items
- Pricing
- Availability
- Restaurant Menus

### Used By

- Customer Ordering
- Cart
- Orders

---

# Cart Domain

## Responsibilities

- Customer Cart
- Quantity Management
- Item Validation
- Checkout Preparation

### Depends On

- Menu

### Used By

- Orders

---

# Orders Domain

## Responsibilities

- Order Creation
- Order Status
- Pricing
- Taxes
- Discounts
- Customer Orders

### Depends On

- Cart
- Inventory
- Payment

### Used By

- Kitchen
- Captain
- Dashboard

---

# Inventory Domain

## Responsibilities

- Stock Validation
- Ingredient Availability
- Reservation
- Inventory Updates

### Used By

- Orders
- Kitchen

---

# Kitchen Domain

## Responsibilities

- Kitchen Tickets
- Food Preparation
- Order Progress
- Kitchen Dashboard

### Used By

- Captain
- Dashboard

---

# Captain Domain

## Responsibilities

- Table Management
- Order Delivery
- Customer Requests

### Depends On

- Orders

---

# Hotel Domain

## Responsibilities

- Room Ordering
- Guest Management
- Hotel Operations

---

# Bar Domain

## Responsibilities

- Beverage Orders
- Drink Inventory
- Bar Operations

---

# Payment Domain

## Responsibilities

- Bill Generation
- Online Payments
- Payment Status
- Refund Handling

---

# Subscription Domain

## Responsibilities

- Restaurant Plans
- Billing
- Feature Access
- Subscription Renewal

---

# Notification Domain

## Responsibilities

- WhatsApp Notifications
- Telegram Notifications
- Customer Alerts
- Restaurant Alerts

---

# Dashboard Domain

## Responsibilities

- Sales Analytics
- Order Statistics
- Restaurant Insights
- Operational Metrics

---

# Design Principles

Each domain follows these principles:

- Single Responsibility
- High Cohesion
- Low Coupling
- Clear Business Ownership
- Independent Business Logic
- Future Service Extraction Ready