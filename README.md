# Booking Orchestration Platform

A highly scalable, robust, and resilient 4-tier microservices architecture designed to orchestrate the complex workflows of a modern booking platform (like Airbnb). Built with Node.js, TypeScript, Express, Redis, MySQL, and BullMQ, this platform demonstrates advanced concepts in distributed systems, high concurrency management, pessimistic locking, request tracing, and solid structural patterns.

## High-Level Architecture (HLD)

The platform is divided into four distinct, loosely-coupled microservices interacting via an API Gateway and asynchronous Redis queues:

```mermaid
graph TD
    Client((Client)) -->|HTTP Requests| API_Gateway[UserService / API Gateway <br/> Port: 3000]
    
    API_Gateway -->|Proxies /bookings| Booking_Service[BookingService <br/> Port: 3001]
    API_Gateway -->|Proxies /properties| Property_Service[PropertyService <br/> Port: 3002]
    
    Booking_Service -.->|HTTP GET /users/:id| API_Gateway
    Booking_Service -.->|HTTP GET /properties/:id| Property_Service
    
    Booking_Service -->|Redis Distributed Lock| Redis[(Redis <br/> Port: 6379)]
    Booking_Service -->|Enqueues Job| Redis
    
    Redis -->|Consumes Job| Notification_Service[NotificationService <br/> Port: 3004]
    
    API_Gateway --> UserDB[(User MySQL DB)]
    Booking_Service --> BookingDB[(Booking MySQL DB)]
    Property_Service --> PropertyDB[(Property MySQL DB)]
```

### Microservice Breakdown
1. **UserService (API Gateway)**: Handles user registration, JWT authentication, and acts as the entry point reverse-proxy for the booking and property services.
2. **PropertyService**: Manages the CRUD operations for properties. Only authorized `HOST` and `ADMIN` users can create properties.
3. **BookingService**: The core orchestrator. Manages reservations, handles distributed locking to prevent race conditions, and interfaces with the NotificationService queue.
4. **NotificationService**: A background worker node consuming from a Redis queue to dispatch asynchronous emails (e.g., booking confirmations) using populated templates.

## Key Highlights

- **High-Concurrency Management**: Employs distributed pessimistic locking via Redis (`Redlock`) to guarantee that two users attempting to book the exact same property on the exact same dates simultaneously do not result in overlapping bookings or race conditions.
- **Strict Idempotency & ACID Guarantees**: Prevents duplicate transactions (like double-charging or double-booking due to rapid button clicks) by issuing cryptographic idempotency keys. The confirmation flow uses database-level transactions with pessimistic row locks to ensure absolute ACID compliance.
- **Inter-Service Authentication & Trust**: Implements a dedicated API Gateway (`UserService`) that authenticates external JWTs and securely forwards trusted identity headers (`x-user-id`, `x-user-role`) to downstream microservices, ensuring hardened zero-trust internal network rules.
- **Distributed Request Tracing**: Utilizes `async_hooks` (AsyncLocalStorage) to seamlessly propagate a unique `x-correlation-id` across HTTP proxies and asynchronous Redis message queues (BullMQ), allowing end-to-end lifecycle tracing of a single request across multiple microservices.
- **Fail-Fast Configuration Validation**: Integrates `Zod` environment validation at the startup phase of every microservice to instantly crash the service if critical secrets or variables are missing, averting unexpected runtime failures.

## API Documentation Overview

The primary entry point for all external traffic is the **UserService API Gateway (`http://localhost:3000`)**. Below is a high-level overview of the routes. For detailed payloads, please see the individual service documentation.

### Authentication Endpoints (UserService)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| **POST** | `/api/v1/auth/signup` | Register a new user | None |
| **POST** | `/api/v1/auth/signin` | Authenticate and retrieve a JWT | None |

### Properties (Proxied to PropertyService)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| **GET**  | `/api/v1/properties` | Retrieve a list of all active properties | None |
| **GET**  | `/api/v1/properties/:id` | Retrieve specific property details | None |
| **POST** | `/api/v1/properties` | Create a new property | `HOST` or `ADMIN` Token |

### Bookings (Proxied to BookingService)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| **POST** | `/api/v1/bookings` | Create a preliminary booking reservation, acquiring a lock | Valid Token |
| **POST** | `/api/v1/bookings/confirm/:idempotencyKey` | Confirms the booking and charges the amount | Valid Token |
| **GET**  | `/api/v1/bookings/user/:userId` | Fetch all bookings for a user | User's Token or `ADMIN` |
| **POST** | `/api/v1/bookings/cancel/:id` | Cancel an existing booking | User's Token or `ADMIN` |

## Run the Application Locally

1. Ensure MySQL and Redis are running locally.
2. Create the necessary databases for the services (`airbnb_dev`, `airbnb_booking_dev`, `airbnb_property_dev`).
3. Run `npm install` and `npm run dev` in all four directories sequentially.
4. Access the API gateway on `http://localhost:3000`.
