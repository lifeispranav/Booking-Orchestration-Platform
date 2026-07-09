# Property Service

The Property Service is a decoupled microservice specifically dedicated to the management and retrieval of listing data (accommodations/properties). 

## Internal Architecture & Request Flow

To maintain the **Single Responsibility Principle** and robust testing capabilities, the Property Service breaks its logic into encapsulated layers.

```mermaid
graph TD
    API_Gateway((API Gateway)) -->|Internal HTTP| Router[Router Layer <br/> `src/routers`]
    
    Router -->|Internal Auth & Role Middleware| Controller[Controller Layer <br/> `src/controllers`]
    
    Controller -->|Orchestrates| Service[Service Layer <br/> `src/services`]
    
    Service -->|Data Access| Repository[Repository Layer <br/> `src/repositories`]
    
    Repository --> DB[(MySQL Property DB)]
```

### Folder Structure
- **`src/controllers`**: Handles incoming HTTP representations and manages authorization overrides. For instance, when a property is created, the controller maps the `x-user-id` from the internal header directly into the payload, negating any spoofed `hostId` attempts by malicious actors.
- **`src/services`**: Contains the direct business logic concerning property management.
- **`src/repositories`**: Interfaces with Sequelize ORM to retrieve and store property records.
- **`src/routers`**: The routing facade mapping endpoint paths to specific controller logic.
- **`src/middlewares`**: Contains strictly zero-trust internal authentication handlers (`internalAuthMiddleware`) and Role-Based Access Control (`roleMiddleware`).

## Security & Role Enforcement

Because property creation implies hosting privileges, the Property Service does not arbitrarily trust internal traffic. It relies on the API Gateway proxying the `x-user-role` header. The service enforces a strictly typed `requireRole(['HOST', 'ADMIN'])` middleware barrier, ensuring guests cannot manipulate listings.

## API Documentation

### 1. Create a Property
| Details | Description |
|---|---|
| **Endpoint** | `POST /api/v1/properties` |
| **Description** | Allows an authorized host or admin to create a new listing. The `hostId` is securely injected server-side to prevent spoofing. |
| **Auth Required** | `HOST` or `ADMIN` Token |

**Request Payload:**
```json
{
  "name": "Luxury Oceanfront Villa",
  "description": "A beautiful villa on the beach",
  "addressId": 12,
  "pricePerNight": 450.00,
  "maxGuests": 6
}
```

### 2. Fetch All Properties
| Details | Description |
|---|---|
| **Endpoint** | `GET /api/v1/properties` |
| **Description** | A public endpoint retrieving a list of all active properties available for booking. |
| **Auth Required** | `None` |

### 3. Fetch Single Property Details
| Details | Description |
|---|---|
| **Endpoint** | `GET /api/v1/properties/:id` |
| **Description** | Public endpoint to fetch comprehensive details of a specific property listing. Used extensively by the `BookingService` prior to executing a distributed lock. |
| **Auth Required** | `None` |

### 4. System Health
| Details | Description |
|---|---|
| **Endpoint** | `GET /api/v1/ping` |
| **Description** | Liveness probe to verify the service is running. |
| **Auth Required** | `None` |
