### Core Feature: Community Gardens

#### Overview
The Community Gardens feature allows users to find and join local gardening initiatives. It provides a directory of community gardens, including their locations, available plots, and specific growing conditions. Users can participate in community gardens, track their contributions, and provide feedback.

#### Components

1. **Model: `CommunityGarden`**
   The `CommunityGarden` model represents a community garden entity, including its attributes such as name, location, description, available plots, establishment year, social media links, rules and regulations, and status. This model ensures that each community garden's information is accurately stored and managed.

   - **Attributes:**
     - `id`: Unique identifier for the community garden.
     - `name`: Name of the community garden.
     - `location`: Physical location of the community garden.
     - `description`: Brief description of the community garden.
     - `availablePlots`: Number of available plots in the garden.
     - `establishmentYear`: Year the garden was established.
     - `socialMediaLinks`: Links to the garden's social media pages.
     - `rulesAndRegulations`: Rules and regulations for participating in the garden.
     - `status`: Status of the garden (Pending, Approved, Rejected).

2. **Model: `UserCommunityGarden`**
   The `UserCommunityGarden` model tracks user participation in community gardens, including roles, contribution hours, feedback, and status.

   - **Attributes:**
     - `id`: Unique identifier.
     - `role`: Role of the user in the community garden.
     - `dateJoined`: Date the user joined the garden.
     - `status`: Status of the user's participation.
     - `contributionHours`: Number of hours contributed by the user.
     - `feedback`: Feedback provided by the user.
     - `user`: Reference to the `User` entity.
     - `communityGarden`: Reference to the `CommunityGarden` entity.

3. **Model: `CropCommunityGarden`**
   The `CropCommunityGarden` model represents the crops grown in community gardens, including plot numbers and crop details.

   - **Attributes:**
     - `id`: Unique identifier.
     - `communityGarden`: Reference to the `CommunityGarden` entity.
     - `crop`: Reference to the `Crop` entity.
     - `plotNumber`: Boolean indicating plot number availability.

4. **Repository: `CommunityGardenRepository`**
   The `CommunityGardenRepository` provides CRUD operations for the `CommunityGarden` entity, allowing for the creation, retrieval, updating, and deletion of community gardens.

5. **Repository: `UserCommunityGardenRepository`**
   The `UserCommunityGardenRepository` provides CRUD operations for the `UserCommunityGarden` entity, managing user participation in community gardens.

6. **Repository: `CropCommunityGardenRepository`**
   The `CropCommunityGardenRepository` provides CRUD operations for the `CropCommunityGarden` entity, managing crops in community gardens.

7. **Service: `CommunityGardenService`**
   The `CommunityGardenService` contains the business logic for managing community gardens, including operations such as creating, updating, deleting, approving, and rejecting gardens, as well as managing user participation.

   - **Methods:**
     - `getAllGardens()`: Retrieves all approved community gardens.
     - `getGardenById(Long id)`: Retrieves a community garden by its ID if it is approved.
     - `createGarden(CommunityGarden communityGarden)`: Creates a new community garden with a pending status.
     - `updateGarden(Long id, CommunityGarden communityGardenDetails)`: Updates the details of an existing community garden.
     - `deleteGarden(Long id)`: Deletes a community garden by its ID.
     - `approveGarden(Long id)`: Approves a community garden by setting its status to approved.
     - `rejectGarden(Long id)`: Rejects a community garden by setting its status to rejected.
     - `joinGarden(Long gardenId, UserCommunityGarden userCommunityGarden)`: Allows a user to join a community garden.
     - `leaveGarden(Long gardenId, String userEmail)`: Allows a user to leave a community garden.

8. **Service: `CropCommunityGardenService`**
   The `CropCommunityGardenService` contains the business logic for managing crops within community gardens, including updating plot numbers.

   - **Methods:**
     - `updatePlotNumber(Long cropCommunityGardenId, boolean plotNumber)`: Updates the plot number for a crop in a community garden.

9. **Controller: `CommunityGardenController`**
   The `CommunityGardenController` handles HTTP requests related to community gardens, providing endpoints for creating, retrieving, updating, deleting, approving, rejecting, joining, and leaving gardens.

   - **Endpoints:**
     - `GET /GreenThumb/api/community-gardens`: Retrieves all approved community gardens.
     - `GET /GreenThumb/api/community-gardens/{id}`: Retrieves a specific community garden by its ID.
     - `POST /GreenThumb/api/community-gardens`: Creates a new community garden.
     - `PUT /GreenThumb/api/community-gardens/{id}`: Updates an existing community garden.
     - `DELETE /GreenThumb/api/community-gardens/{id}`: Deletes a community garden.
     - `PUT /GreenThumb/api/community-gardens/{id}/approve`: Approves a community garden.
     - `PUT /GreenThumb/api/community-gardens/{id}/reject`: Rejects a community garden.
     - `POST /GreenThumb/api/community-gardens/{gardenId}/join`: Allows a user to join a community garden.
     - `DELETE /GreenThumb/api/community-gardens/{gardenId}/delete`: Allows a user to leave a community garden.

10. **Controller: `CropCommunityGardenController`**
    The `CropCommunityGardenController` handles HTTP requests related to crops in community gardens.

    - **Endpoints:**
      - `PUT /api/cropCommunityGarden/{id}`: Updates the plot number for a crop in a community garden.