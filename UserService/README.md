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

## Interactive API Documentation (Swagger)

To avoid cluttering this README with dozens of endpoints and JSON payloads, we have fully integrated **Swagger (OpenAPI 3.0)** directly into the Gateway!

Once you start the `UserService` locally, you can access the interactive API documentation at:

```
http://localhost:3000/api-docs
```

From there, you can interact with every single endpoint across the entire microservice ecosystem, including Authentication, Bookings, Properties, and Health Checks. You can even securely authenticate and pass Bearer Tokens directly within the Swagger UI to test protected routes.
