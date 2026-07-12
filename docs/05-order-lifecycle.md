# Order Lifecycle

## Overview

The Order Lifecycle is the core business workflow of DineSphere.

It orchestrates the complete journey from customer checkout to kitchen preparation, food delivery, payment, and order completion while coordinating multiple business domains including Menu, Cart, Inventory, Kitchen, Captain, Payment, and Notification.

---

# Order Journey

```mermaid
flowchart LR

QR[Scan QR]

Menu[Browse Menu]

Cart[Add Items]

Checkout[Checkout]

Inventory[Inventory Validation]

Kitchen[Kitchen Preparation]

Captain[Serve Customer]

Payment[Billing]

Complete[Order Closed]

QR --> Menu

Menu --> Cart

Cart --> Checkout

Checkout --> Inventory

Inventory --> Kitchen

Kitchen --> Captain

Captain --> Payment

Payment --> Complete
```

---

# Business Workflow

The order lifecycle follows a structured sequence.

1. Customer scans a QR code and starts a dining session.
2. Customer browses the restaurant menu.
3. Items are added to the cart.
4. Checkout validates menu items, pricing, and availability.
5. A new order is created.
6. Inventory is temporarily reserved.
7. Restaurant confirms the order.
8. Kitchen prepares the food.
9. Captain serves the customer.
10. Payment is completed.
11. Table or room session is closed.

---

# Order States

| Status | Description |
|---------|-------------|
| Created | Order initialized |
| Pending | Waiting for restaurant confirmation |
| Preparing | Food preparation started |
| Ready to Serve | Kitchen completed preparation |
| Served | Food delivered to customer |
| Payment Pending | Waiting for billing |
| Payment Requested | Bill generated |
| Paid | Payment completed |
| Closed | Dining session completed |
| Cancelled | Order cancelled |
| Rejected | Inventory validation failed |

---

# Domain Responsibilities

## Cart

Responsible for:

- Cart management
- Checkout initiation
- Order request creation

---

## Orders

Responsible for:

- Order lifecycle
- Pricing
- Tax calculation
- Status transitions
- Business rules

---

## Inventory

Responsible for:

- Stock validation
- Temporary reservation
- Reservation confirmation
- Stock release

---

## Kitchen

Responsible for:

- Kitchen tickets
- Preparation workflow
- Station routing
- Order readiness

---

## Captain

Responsible for:

- Food pickup
- Table service
- Customer requests
- Order completion

---

## Payment

Responsible for:

- Bill generation
- Payment collection
- Payment confirmation
- Table closure

---

# Inventory Reservation Strategy

The platform follows a two-phase reservation strategy.

## Phase 1

Temporary reservation

- Validate stock
- Reserve inventory
- Prevent overselling

## Phase 2

Confirmation

- Confirm reservation after restaurant approval
- Release reservation if the order is cancelled or expires

This approach balances customer experience with inventory accuracy.

---

# Kitchen Workflow

```mermaid
flowchart TD

Order

KitchenTicket

Station

Preparation

Ready

Serve

Order --> KitchenTicket

KitchenTicket --> Station

Station --> Preparation

Preparation --> Ready

Ready --> Serve
```

Kitchen tickets are routed to the appropriate preparation stations, enabling parallel food preparation and efficient order handling.

---

# Captain Workflow

Captains coordinate the final stage of food delivery.

Responsibilities include:

- Managing assigned tables
- Receiving ready notifications
- Delivering completed orders
- Handling customer assistance requests

This separates preparation responsibilities from customer-facing service operations.

---

# Payment Flow

```mermaid
flowchart LR

PaymentPending

BillGenerated

PaymentCompleted

TableClosed

PaymentPending --> BillGenerated

BillGenerated --> PaymentCompleted

PaymentCompleted --> TableClosed
```

The payment workflow finalizes customer billing and completes the dining session.

---

# Real-Time Updates

DineSphere uses WebSocket communication to provide real-time operational updates.

Examples include:

- New orders
- Kitchen ticket updates
- Order status changes
- Captain notifications
- Customer alerts
- Dashboard updates

---

# Engineering Principles

The order processing architecture emphasizes:

- Clear state transitions
- Separation of business responsibilities
- Inventory consistency
- Event-driven notifications
- Real-time communication
- Modular domain boundaries

---

# Key Design Decisions

## State Machine

Order progression follows controlled state transitions to prevent invalid lifecycle changes.

---

## Inventory First

Inventory validation occurs before order confirmation to reduce failed fulfilment.

---

## Domain Separation

Kitchen, Inventory, Orders, and Payments remain independent business domains with clearly defined responsibilities.

---

## Scalability

The workflow is structured to support future extraction into independently deployable services while maintaining a modular monolith architecture today.