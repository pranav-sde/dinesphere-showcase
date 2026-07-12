# 🍽️ DineSphere

> Production-Style QR-Based Restaurant Ordering Platform built using Java, Spring Boot, Microservices, Redis, Kafka and AWS.

[![Java](https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk)]()
[![Spring Boot](https://img.shields.io/badge/SpringBoot-3.x-green?style=for-the-badge&logo=spring)]()
[![Kafka](https://img.shields.io/badge/Kafka-EventDriven-black?style=for-the-badge)]()
[![Redis](https://img.shields.io/badge/Redis-Cache-red?style=for-the-badge&logo=redis)]()
[![Docker](https://img.shields.io/badge/Docker-Container-blue?style=for-the-badge&logo=docker)]()
[![AWS](https://img.shields.io/badge/AWS-Cloud-yellow?style=for-the-badge&logo=amazonaws)]()

---

## 🚀 Overview

DineSphere is a production-inspired QR-based restaurant ordering platform designed using a microservices architecture.

Customers can simply scan a QR code placed on their table to browse menus, place orders, and track their order status without downloading an application or creating an account.

The platform focuses on scalability, security, modularity, and low-latency communication while supporting restaurant operations such as order management, inventory handling, and payment processing.

## ✨ Features

- QR-based Table Ordering
- JWT-based Customer Sessions
- Restaurant Dashboard
- Menu Management
- Cart Management using Redis
- Order Management
- Inventory Reservation
- Payment Integration
- Event-driven Communication
- Real-time Order Tracking
- Dockerized Services
- Hotels, Rooms and Table Integrated QR
- Live Waiter Calling functionality

  

  ## 🛠 Tech Stack



| Layer | Technology |

|--------|------------|

| Language | Java |

| Framework | Spring Boot |

| Architecture | Microservices |

| API Gateway | Spring Cloud Gateway |

| Authentication | JWT |

| Database | MongoDB + MySQL |

| Cache | Redis |

| Messaging | Kafka |

| Containerization | Docker |

| Cloud | AWS |





## 🏗 System Architecture



> System Architecture Diagram



![Architecture](architecture/system-architecture.png)





## 🔧 Microservices



### API Gateway



- Single entry point

- JWT validation

- Routing

- Authentication



---



### Authentication Service



- Customer Session Creation

- Owner Authentication

- JWT Generation

- QR Validation



---



### Menu Service



- Categories

- Items

- Availability

- Restaurant Menus



---



### Cart Service



- Redis-based Cart

- Session Storage

- Fast Checkout



---



### Order Service



- Order Lifecycle

- Pricing

- Taxes

- Status Updates



---



### Inventory Service



- Stock Validation

- Reservation

- Release Inventory



---



### Payment Service



- Payment Processing

- Order Confirmation


