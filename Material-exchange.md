### Core Feature: Material Exchange

#### Overview
The Material Exchange feature enables users to exchange gardening materials such as tools, seeds, compost, and surplus produce. It promotes community cooperation and resource sharing by allowing users to request, offer, and exchange resources, this feature is mainly used by experts and users.

#### Components

1. **Model: `Resource`**
   Represents the materials available for exchange.
   - Attributes: `id`, `name`, `description`, `price`, `quantity`, `type`, `owner`.

2. **Model: `ResourceRequest`**
   Represents a user's request for a specific resource.
   - Attributes: `id`, `user`, `resource`, `resourceType`, `quantity`, `description`, `status`.

3. **Model: `Exchange`**
   Represents the exchange transaction between users.
   - Attributes: `id`, `resource`, `request`, `fromUser`, `toUser`, `status`, `createdAt`, `updatedAt`.

4. **Repository: `ResourceRepository`**
   Provides CRUD operations for `Resource`.

5. **Repository: `ResourceRequestRepository`**
   Provides CRUD operations for `ResourceRequest`.

6. **Repository: `ExchangeRepository`**
   Provides CRUD operations for `Exchange`.

7. **Service: `ResourceService`**
   The `ResourceService` contains the business logic for managing resources. It handles operations such as:
   - Retrieving all resources or resources by type.
   - Creating new resources.
   - Updating existing resources.
   - Deleting resources.

8. **Service: `ResourceRequestService`**
   The `ResourceRequestService` includes the business logic for managing resource requests. It handles operations such as:
   - Retrieving all requests by user email.
   - Creating new requests.
   - Updating existing requests.
   - Deleting requests.

9. **Service: `ExchangeService`**
   The `ExchangeService` includes the business logic for managing exchanges. It handles operations such as:
   - Retrieving all exchanges.
   - Creating new exchanges.
   - Updating existing exchanges.
   - Managing the status of exchanges.

#### API Documentation

1. **ResourceController**
   - **GET `/GreenThumb/api/resources`**
     - Retrieves all resources or resources by type.
   - **POST `/GreenThumb/api/resources`**
     - Creates a new resource.
   - **PATCH `/GreenThumb/api/resources/{id}`**
     - Updates an existing resource.
   - **DELETE `/GreenThumb/api/resources/{id}`**
     - Deletes a resource.

2. **ResourceRequestController**
   - **GET `/GreenThumb/api/requests`**
     - Retrieves all requests by user email.
   - **POST `/GreenThumb/api/requests`**
     - Creates a new resource request.
   - **GET `/GreenThumb/api/requests/{id}`**
     - Retrieves a resource request by ID.
   - **PATCH `/GreenThumb/api/requests/{id}`**
     - Updates an existing request.
   - **DELETE `/GreenThumb/api/requests/{id}`**
     - Deletes a request.

3. **ExchangeController**
   - **GET `/GreenThumb/api/exchanges`**
     - Retrieves all exchanges.
   - **POST `/GreenThumb/api/exchanges`**
     - Creates a new exchange.
   - **GET `/GreenThumb/api/exchanges/{id}`**
     - Retrieves exchange details by ID.
   - **PUT `/GreenThumb/api/exchanges/{id}`**
     - Updates an existing exchange.

4. **SearchController**
   - **GET `/GreenThumb/api/search`**
     - Searches resources, requests, and exchanges based on criteria.

#### Example Use Cases
- **Offering Resources**: Users can offer surplus gardening materials.
- **Requesting Resources**: Users can request specific materials needed.
- **Material Exchange**: Facilitates the exchange of materials among users.
- **Search and Filter**: Allows users to search and filter resources, requests, and exchanges.

