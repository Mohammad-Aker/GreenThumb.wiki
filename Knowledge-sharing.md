### Overview
The Knowledge Sharing feature provides a curated library of gardening guides, tutorials, and best practices, fostering knowledge sharing within the community by allowing users to contribute and access valuable gardening resources.

### Models

#### KnowledgeResource
Represents a knowledge resource entity.
- **Attributes:**
  - `title`: Unique title.
  - `data`: Content as a BLOB.
  - `user`: Uploader reference.
  - `author`: Resource author.
  - `category`: Resource category.
  - `tags`: Associated tags.
  - `averageRating`: Average rating.
  - `createdDate`: Creation date.
  - `ratings`: List of ratings.

#### ResourceRating
Represents the ratings and reviews given to a knowledge resource.
- **Attributes:**
  - `id`: Unique identifier.
  - `resource`: Resource reference.
  - `user`: User reference.
  - `rating`: Numerical rating.
  - `reported`: Report status.
  - `reportDescription`: Report description.
  - `createdDate`: Creation date.

### Repositories

#### KnowledgeResourceRepository
CRUD operations for `KnowledgeResource`.
- **Methods:**
  - `findByTitle(String title)`
  - `findByCategory(ResourceCategory category)`

#### ResourceRatingRepository
CRUD operations for `ResourceRating`.
- **Methods:**
  - `findByResource_Title(String title)`
  - `existsByUserAndResource(User user, KnowledgeResource resource)`
  - `findAllByReportedIsTrue()`

### Services

#### KnowledgeResourceService
- **Methods:**
  - `getAllResources()`
  - `getResourcesByTitle(String title)`
  - `sortResources(String sortField, String sortDirection)`
  - `filterResources(String author, Set<String> tags, Double averageRating, ResourceCategory category)`
  - `storeFile(MultipartFile file, KnowledgeResourceDTO knowledgeResourceDTO)`
  - `addTags(String title, Set<String> newTags, String currentUserEmail)`
  - `updateResource(String title, String currentUserEmail, String author, ResourceCategory category, Set<String> tags)`
  - `deleteResource(String title, String userEmail, String userRole)`
  - `deleteResourcesByCategory(ResourceCategory category)`

#### ResourceRatingService
- **Methods:**
  - `rateResource(String title, User user, Double rating)`
  - `reportResource(String title, User user, String reportDescription)`
  - `getRatingsForResource(String resourceTitle)`
  - `getReportedResources()`
  - `clearAllReports()`

### Controllers

#### KnowledgeResourceController
Handles HTTP requests related to knowledge resources.
- **Endpoints:**
  - **GET `/GreenThumb/api/learningResources/allResources`**: Retrieves all resources.
  - **GET `/GreenThumb/api/learningResources/search`**: Searches for a resource by title.
  - **GET `/GreenThumb/api/learningResources/download/{title}`**: Downloads a resource.
  - **GET `/GreenThumb/api/learningResources/sort`**: Sorts resources.
  - **GET `/GreenThumb/api/learningResources/filter`**: Filters resources.
  - **POST `/GreenThumb/api/learningResources/upload`**: Uploads a new resource.
  - **PUT `/GreenThumb/api/learningResources/{title}/tags`**: Adds tags to a resource.
  - **PATCH `/GreenThumb/api/learningResources/update`**: Updates a resource.
  - **DELETE `/GreenThumb/api/learningResources/deleteByTitle`**: Deletes a resource by title.
  - **DELETE `/GreenThumb/api/learningResources/deleteByCategory`**: Deletes resources by category.

#### ResourceRatingController
Handles HTTP requests related to resource ratings and reports.
- **Endpoints:**
  - **PUT `/rating/rate`**: Rates a resource.
  - **POST `/rating/report`**: Reports a resource.
  - **GET `/rating/ratings`**: Retrieves ratings for a resource.
  - **GET `/rating/reports`**: Retrieves reported resources.
  - **POST `/rating/clear`**: Clears all reports.