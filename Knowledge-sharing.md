### Core Feature: Knowledge Sharing

#### Overview
The Knowledge Sharing feature provides a curated library of gardening guides, tutorials, and best practices. This feature fosters knowledge sharing within the community by allowing users to contribute and access valuable gardening resources.

#### Components

1. **Model: `KnowledgeResource`**
   The `KnowledgeResource` model represents a knowledge resource entity, including attributes such as:
   - `title`: Unique title of the resource.
   - `data`: Content of the resource stored as a binary large object (BLOB).
   - `user`: Reference to the `User` entity who uploaded the resource.
   - `author`: Author of the resource.
   - `category`: Category of the resource (e.g., Gardening Basics, Plant Care, Sustainable Living).
   - `tags`: Set of tags associated with the resource.
   - `averageRating`: Average rating of the resource.
   - `createdDate`: Date when the resource was created.
   - `ratings`: List of ratings associated with the resource.

2. **Model: `ResourceRating`**
   The `ResourceRating` model represents the ratings and reviews given to a knowledge resource, including attributes such as:
   - `id`: Unique identifier for the rating.
   - `resource`: Reference to the `KnowledgeResource` entity being rated.
   - `user`: Reference to the `User` entity who provided the rating.
   - `rating`: Numerical rating given by the user.
   - `reported`: Boolean indicating if the rating has been reported.
   - `reportDescription`: Description of the report if the rating is reported.
   - `createdDate`: Date when the rating was created.

3. **Repository: `KnowledgeResourceRepository`**
   The `KnowledgeResourceRepository` provides CRUD operations for the `KnowledgeResource` entity. It allows for the creation, retrieval, updating, and deletion of knowledge resources. It also supports finding resources by title and category.

4. **Repository: `ResourceRatingRepository`**
   The `ResourceRatingRepository` provides CRUD operations for the `ResourceRating` entity. It supports operations such as finding ratings by resource title, checking if a user has already rated or reported a resource, and retrieving all reported ratings.

5. **Service: `KnowledgeResourceService`**
   The `KnowledgeResourceService` contains the business logic for managing knowledge resources. It handles operations such as:
   - Retrieving all resources.
   - Getting a resource by title.
   - Sorting and filtering resources.
   - Storing new resources.
   - Adding tags to resources.
   - Updating existing resources.
   - Deleting resources by title or category.

6. **Service: `ResourceRatingService`**
   The `ResourceRatingService` includes the business logic for managing resource ratings and reports. It handles operations such as:
   - Rating a resource.
   - Reporting a resource.
   - Retrieving ratings for a resource.
   - Retrieving reported resources.
   - Clearing all reports.

7. **Controller: `KnowledgeResourceController`**
   The `KnowledgeResourceController` handles HTTP requests related to knowledge resources. It provides endpoints for:
   - Retrieving all resources.
   - Searching for a resource by title.
   - Downloading a resource.
   - Sorting and filtering resources.
   - Uploading a new resource.
   - Adding tags to a resource.
   - Updating a resource.
   - Deleting a resource by title or category.

8. **Controller: `ResourceRatingController`**
   The `ResourceRatingController` handles HTTP requests related to resource ratings and reports. It provides endpoints for:
   - Rating a resource.
   - Reporting a resource.
   - Retrieving ratings for a resource.
   - Retrieving reported resources.
   - Clearing all reports.

#### Example Use Cases
- **Uploading Resources**: Users can upload gardening guides, tutorials, and other resources, which are categorized and tagged for easy access.
- **Rating and Reporting**: Users can rate the resources they use, helping others identify high-quality content. They can also report inappropriate or inaccurate resources.
- **Searching and Filtering**: Users can search for resources by title, sort them by various criteria, and filter them based on tags, categories, and ratings.

By utilizing these components, the Knowledge Sharing feature provides a comprehensive solution for contributing and accessing valuable gardening knowledge, fostering a collaborative and informed community.