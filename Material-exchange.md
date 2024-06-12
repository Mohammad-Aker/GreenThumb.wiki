### Overview
The Material Exchange feature enables users to exchange gardening materials such as tools, seeds, compost, and surplus produce. It promotes community cooperation and resource sharing by allowing users to request, offer, and exchange resources, mainly used by experts and users.

### Models

#### Resource
Represents the materials available for exchange.
- **Attributes:**
  - `id`: unique identifier.
  - `name` , `description` , `price` , `quantity` , `type` , `owner`

#### ResourceRequest
Represents a user's request for a specific resource.
- **Attributes:**
  - `id`: unique identifier.
  - `user`, `resource`, `resourceType`, `quantity`, `description`, `status`

#### Exchange
Represents the exchange transaction between users.
- **Attributes:**
  - `id`: unique identifier.
  - `resource`, `request`, `fromUser`, `toUser`, `status`, `createdAt`, `updatedAt`

### Repositories

#### ResourceRepository
Provides CRUD operations for `Resource`.

#### ResourceRequestRepository
Provides CRUD operations for `ResourceRequest`.

#### ExchangeRepository
Provides CRUD operations for `Exchange`.

### Services

#### ResourceService
- **Methods:**
  - `getAllResources()`
  - `getResourcesByType(ResourceType type)`
  - `createResource(Resource resource)`
  - `updateResource(Long id, Resource resource)`
  - `deleteResource(Long id)`

#### ResourceRequestService
- **Methods:**
  - `getAllRequestsByUserEmail(String userEmail)`
  - `createRequest(ResourceRequest request)`
  - `updateRequest(Long id, ResourceRequest request)`
  - `deleteRequest(Long id)`

#### ExchangeService
- **Methods:**
  - `getAllExchanges()`
  - `createExchange(Exchange exchange)`
  - `updateExchange(Long id, Exchange exchange)`
  - `manageExchangeStatus(Long id, String status)`

### Controllers

#### ResourceController
Handles HTTP requests related to resources.
- **Endpoints:**
  - **GET `/GreenThumb/api/resources`**: Retrieves all resources or resources by type.
  - **POST `/GreenThumb/api/resources`**: Creates a new resource.
  - **PATCH `/GreenThumb/api/resources/{id}`**: Updates an existing resource.
  - **DELETE `/GreenThumb/api/resources/{id}`**: Deletes a resource.

#### ResourceRequestController
Handles HTTP requests related to resource requests.
- **Endpoints:**
  - **GET `/GreenThumb/api/requests`**: Retrieves all requests by user email.
  - **POST `/GreenThumb/api/requests`**: Creates a new resource request.
  - **GET `/GreenThumb/api/requests/{id}`**: Retrieves a resource request by ID.
  - **PATCH `/GreenThumb/api/requests/{id}`**: Updates an existing request.
  - **DELETE `/GreenThumb/api/requests/{id}`**: Deletes a request.

#### ExchangeController
Handles HTTP requests related to exchanges.
- **Endpoints:**
  - **GET `/GreenThumb/api/exchanges`**: Retrieves all exchanges.
  - **POST `/GreenThumb/api/exchanges`**: Creates a new exchange.
  - **GET `/GreenThumb/api/exchanges/{id}`**: Retrieves exchange details by ID.
  - **PUT `/GreenThumb/api/exchanges/{id}`**: Updates an existing exchange.

#### SearchController
Handles HTTP requests for searching resources, requests, and exchanges.
- **Endpoints:**
  - **GET `/GreenThumb/api/search`**: Searches resources, requests, and exchanges based on criteria.