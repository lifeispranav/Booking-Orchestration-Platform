# User Service (API Gateway)

The User Service serves a dual purpose in the architecture: it manages user identity (Authentication & Authorization) and acts as the **API Gateway** proxying incoming traffic to the internal downstream microservices.

## Internal Architecture & Request Flow

This service strictly adheres to **SOLID Principles**, specifically the Single Responsibility Principle and Dependency Inversion. The codebase is decoupled into distinct layers, ensuring that HTTP logic does not bleed into business logic or database interactions.

```mermaid
graph TD
    Client((Incoming Request)) -->|HTTP| Router[Router Layer <br/> `src/routers`]
    
    Router -->|Validates Schema & Routes| Controller[Controller Layer <br/> `src/controllers`]
    
    Controller -->|Orchestrates| Proxy[Proxy Service <br/> `src/services/*Proxy.service`]
    Controller -->|Executes Business Logic| Service[Service Layer <br/> `src/services`]
    
    Proxy -->|Internal HTTP Call| Downstream((Downstream Microservices))
    Service -->|Data Access| Repository[Repository Layer <br/> `src/repositories`]
    
    Repository --> DB[(MySQL User DB)]
```

### Folder Structure
- **`src/controllers`**: Parses incoming HTTP requests, extracts parameters/bodies, calls services, and formats HTTP responses.
- **`src/services`**: Contains core business logic (e.g., password hashing, JWT generation) and Proxy Services (forwarding traffic with secure internal headers).
- **`src/repositories`**: Abstracts all database queries. If we ever swap Sequelize for Prisma (or another ORM), only this layer changes.
- **`src/routers`**: Maps HTTP methods and routes to specific controller handlers and injects middleware.
- **`src/middlewares`**: Handles JWT verification, validation logic, and general error processing.

## Security & Inter-Service Trust

As the API Gateway, the User Service holds the responsibility of stripping any potentially spoofed headers from external clients and injecting mathematically verified claims from the JWT.
It generates a unique `correlationId` using the `uuid` library for every incoming request and passes it to downstream services alongside `x-user-id` and `x-user-role`.

## API Documentation

As the API Gateway, the `UserService` directly handles Authentication and proxies requests to `BookingService` and `PropertyService`. Below is the comprehensive list of routes exposed by this gateway.

### 1. Authentication Routes (`/api/v1/auth`)

| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| **POST** | `/register` | Registers a new user account. | `None` |
| **POST** | `/login` | Authenticates a user and issues a JWT token. | `None` |
| **GET** | `/profile` | Fetches the authenticated user's profile data. | `Valid JWT` |
| **GET** | `/users/:id` | Internal endpoint utilized heavily by downstream microservices (like `BookingService`) to dynamically hydrate user profile information before enqueuing notification tasks. | `None (Internal)` |

**Example Request Payload (`POST /register`):**
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "password": "securepassword",
  "role": "GUEST" 
}
```

### 2. Property Routes (`/api/v1/properties`)
*Proxied to the internal `PropertyService`.*

| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| **GET** | `/` | A public endpoint retrieving a list of all active properties available for booking. | `None` |
| **GET** | `/:id` | Public endpoint to fetch comprehensive details of a specific property listing. | `None` |
| **POST** | `/` | Allows an authorized host or admin to create a new listing. The `hostId` is securely injected server-side to prevent spoofing. | `HOST` or `ADMIN` JWT |

**Example Request Payload (`POST /`):**
```json
{
  "name": "Luxury Oceanfront Villa",
  "description": "A beautiful villa on the beach",
  "addressId": 12,
  "pricePerNight": 450.00,
  "maxGuests": 6
}
```

### 3. Booking Routes (`/api/v1/bookings`)
*Proxied to the internal `BookingService`. All booking routes inherently require authentication.*

| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| **POST** | `/` | Places a temporary hold/reservation on a property. Acquires a distributed lock to prevent overlapping dates. Returns an `idempotencyKey`. | `Valid JWT` |
| **POST** | `/confirm/:idempotencyKey` | Finalizes the reservation using the provided idempotency key within an ACID transaction. Emits an async event to the notification queue. | `Valid JWT` |
| **GET** | `/:id` | Fetches a specific booking by its ID. | `Valid JWT` |
| **GET** | `/user/:userId` | Retrieves all bookings for a specific user. Authorization rules ensure a user can only access their own data, unless accessed by an `ADMIN`. | `Valid JWT` |
| **POST** | `/cancel/:id` | Cancels an active reservation. Users can only cancel their own reservations. | `Valid JWT` |

**Example Request Payload (`POST /`):**
```json
{
  "propertyId": 1,
  "totalGuests": 2,
  "bookingAmount": 300,
  "checkInDate": "2026-09-01T12:00:00Z",
  "checkOutDate": "2026-09-03T12:00:00Z"
}
```

### 4. System Health (`/api/v1/ping`)

| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| **GET** | `/` | Liveness probe to verify the Gateway is running and accepting HTTP requests. | `None` |
