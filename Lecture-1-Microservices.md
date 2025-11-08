# Lecture 1 — Microservices Architecture

## 1. What are Microservices?
Microservices is an architectural style where a large application is split into **small, independent services**.  
Each service:
- Focuses on one business capability
- Can be developed & deployed independently
- Communicates via APIs

Examples:
- Auth Service
- Payment Service
- Order Service
- Catalog Service

### Why Microservices?
- Easier scaling
- Independent deployments
- Technology flexibility
- Better fault isolation

---

## 2. Core Components

### API Gateway
Acts as a single entry point for clients.
Responsibilities:
- Routing requests
- Authentication/Authorization
- Rate limiting
- Caching
- Logging & monitoring

Examples: AWS API Gateway, Kong, NGINX

---

### Service Discovery
Keeps track of service instances.
Helps services find each other dynamically.

Tools:
- Consul
- Eureka
- etcd

---

### Load Balancer
Distributes traffic across instances.
Ensures:
- High availability
- Scalability
- Fault tolerance

Types:
- L4 (TCP/UDP)
- L7 (HTTP aware)

---

### Database per Service
Each microservice owns its database.
Benefits:
- Loose coupling
- Independent schema evolution
- Better scalability

---

## 3. Communication Styles

### Synchronous
- Request-response
- HTTP/REST or gRPC
- Simple but increases coupling

Use case: login, real-time responses

---

### Asynchronous
- Event-driven
- Message brokers used
- Improves scalability & resilience

Tools:
- Kafka
- RabbitMQ
- AWS SQS

Use case:
- Notifications
- Billing
- Analytics pipelines

---

## 4. SQL vs NoSQL

### SQL
- Structured schema
- Strong consistency
- Complex queries
Examples: MySQL, PostgreSQL

### NoSQL
- Flexible schema
- Horizontally scalable
- High throughput
Examples: MongoDB, DynamoDB

Microservices often use **polyglot persistence** (mix of DBs).