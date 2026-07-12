<div align="center">

# 🍽️ DineSphere Architecture

### Enterprise Restaurant Operations Platform

**Modular Monolith • Domain-Driven Design • Production-Oriented Architecture**

Built using **Java**, **Spring Boot**, **MongoDB**, **Redis**, **JWT**, **WebSocket**, **Docker**, and **AWS**.

---

![Java](https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/SpringBoot-3.x-green?style=for-the-badge&logo=springboot)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-green?style=for-the-badge&logo=mongodb)
![Redis](https://img.shields.io/badge/Redis-Layered%20Cache-red?style=for-the-badge&logo=redis)
![Docker](https://img.shields.io/badge/Docker-Container-blue?style=for-the-badge&logo=docker)
![AWS](https://img.shields.io/badge/AWS-Cloud-orange?style=for-the-badge&logo=amazonaws)

</div>

---

# Overview

DineSphere is an enterprise-style restaurant operations platform designed for restaurants and hotels.

Customers can scan a QR code, browse menus, place orders, and track order status without downloading an application, while restaurant owners manage menus, inventory, kitchen workflows, billing, subscriptions, and customer communication through a unified backend platform.

The project is implemented as a **Modular Monolith** with clearly separated business domains, making it easy to evolve into independently deployable services in the future while maintaining operational simplicity.

---

# Problem Statement

Traditional restaurant operations depend heavily on waitstaff, resulting in:

- Delayed order taking
- Manual kitchen coordination
- Slow billing
- Limited operational visibility
- Poor customer experience during peak hours

DineSphere digitizes the complete restaurant workflow from QR scanning to billing while maintaining clear separation between business domains.

---

# Core Features

- QR-based Customer Ordering
- Secure Customer Sessions
- Restaurant Dashboard
- Menu Management
- Cart Management
- Order Lifecycle Management
- Kitchen Ticket System
- Captain Workflow
- Inventory Reservation
- Hotel Room Ordering
- Bar Management
- Billing & GST
- Subscription Management
- WhatsApp & Telegram Notifications
- Real-time Updates using WebSocket
- Production Monitoring

---

# Architecture Overview

The system follows a **Modular Monolith** architecture with well-defined domain boundaries.

Business capabilities are organized into independent modules including:

- Authentication
- Orders
- Menu
- Cart
- Inventory
- Kitchen
- Captain
- Hotel
- Payment
- Subscription
- Notification
- Administration

Although deployed as a single application, each module maintains independent responsibilities and clear interfaces, allowing future migration to microservices with minimal redesign.

---

# Technology Stack

| Category | Technology |
|------------|------------|
| Language | Java 21 |
| Framework | Spring Boot 3 |
| Architecture | Modular Monolith |
| Authentication | JWT (RSA + HMAC) |
| Database | MongoDB |
| Cache | Layered Cache (Memory + Redis) |
| Communication | REST + WebSocket |
| Security | Spring Security |
| Containerization | Docker |
| Cloud | AWS |
| Monitoring | Grafana • Loki • Prometheus |

---

# Project Modules

| Domain | Responsibility |
|----------|----------------|
| Authentication | Identity, JWT, Sessions, QR Management |
| Menu | Categories, Menu Items, Pricing |
| Cart | Customer Cart Management |
| Orders | Complete Order Lifecycle |
| Inventory | Stock Reservation & Validation |
| Kitchen | Kitchen Ticket Management |
| Captain | Table Service Workflow |
| Hotel | Room Service Operations |
| Bar | Beverage Inventory |
| Payment | Billing & Subscription Payments |
| Notification | WhatsApp & Telegram |
| Subscription | Plans & Feature Gating |
| Dashboard | Restaurant Analytics |

---

# Engineering Principles

- Domain Driven Design
- Modular Architecture
- Clean Layer Separation
- Layered Caching
- Event-Driven Components
- Production Observability
- Security First
- Scalability by Design

---

# Documentation

This repository contains architecture documentation including:

- System Context
- Container Architecture
- Component Design
- Authentication Flow
- Order Lifecycle
- Kitchen Workflow
- Deployment Architecture
- Database Design
- Security Model
- Architecture Decision Records (ADR)

---

# Repository Roadmap

- [x] Project Overview
- [ ] System Context Diagram
- [ ] Container Diagram
- [ ] Component Diagram
- [ ] Authentication Architecture
- [ ] Order Lifecycle
- [ ] Deployment Architecture
- [ ] Database Design
- [ ] Security Documentation
- [ ] Monitoring Documentation
- [ ] Architecture Decision Records

---

# Disclaimer

This repository documents the architecture and engineering decisions behind DineSphere.

The production source code remains private.

---

<div align="center">

### Designed & Developed by

## Pranav Muley

**Backend Software Engineer**

Building scalable backend systems with Java, Spring Boot, and Distributed System principles.

</div>
