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

### 1. User Signup
| Details | Description |
|---|---|
| **Endpoint** | `POST /api/v1/auth/signup` |
| **Description** | Registers a new user account. |
| **Auth Required** | `None` |

**Request Payload:**
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "password": "securepassword",
  "role": "GUEST" 
}
```

### 2. User Signin
| Details | Description |
|---|---|
| **Endpoint** | `POST /api/v1/auth/signin` |
| **Description** | Authenticates a user and issues a JWT token. |
| **Auth Required** | `None` |

**Request Payload:**
```json
{
  "email": "john@example.com",
  "password": "securepassword"
}
```
**Response**: Returns a JSON payload containing the authenticated `token`.

### 3. Get User Details
| Details | Description |
|---|---|
| **Endpoint** | `GET /api/v1/auth/users/:id` |
| **Description** | Internal endpoint utilized heavily by downstream microservices (like `BookingService`) to dynamically hydrate user profile information (such as email addresses) before enqueuing notification tasks. |
| **Auth Required** | `Internal Zero-Trust` |
