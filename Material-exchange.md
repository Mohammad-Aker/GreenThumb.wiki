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
  - **GET `/GreenThumb/api/materials`**: Retrieves all materials or materials by type.
  - **POST `/GreenThumb/api/materials/create`**: Creates a new material.
  - **PATCH `/GreenThumb/api/materials/{id}`**: Updates an existing material.
  - **DELETE `/GreenThumb/api/materials/{id}`**: Deletes a material.--------------------

#### ResourceRequestController
Handles HTTP requests related to resource requests.
- **Endpoints:**
  - **GET `/GreenThumb/api/requests/get-all`**: Retrieves all requests by user email.------------
  - **POST `/GreenThumb/api/requests/create`**: Creates a new material request.
  - **GET `/GreenThumb/api/requests/{id}`**: Retrieves a material request by ID.
  - **PATCH `/GreenThumb/api/requests/{id}`**: Updates an existing request.
  - **DELETE `/GreenThumb/api/requests/{id}`**: Deletes a request.

#### ExchangeController
Handles HTTP requests related to exchanges.
- **Endpoints:**
  - **GET `/GreenThumb/api/exchanges/get-all`**: Retrieves all exchanges.
  - **POST `/GreenThumb/api/exchanges/create`**: Creates a new exchange.
  - **GET `/GreenThumb/api/exchanges/{id}`**: Retrieves exchange details by ID.
  - **PATCH `/GreenThumb/api/exchanges/{id}`**: Updates an existing exchange.

#### SearchController
Handles HTTP requests for searching resources, requests, and exchanges.
- **Endpoints:**
  - **GET `/GreenThumb/api/search`**: Searches resources, requests, and exchanges based on criteria.