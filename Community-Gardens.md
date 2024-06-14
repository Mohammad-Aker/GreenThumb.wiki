### Overview
The Community Gardens feature allows users to find and join local gardening initiatives. It provides a directory of community gardens, including locations, available plots, and specific growing conditions. Users can participate, track their contributions, and provide feedback.

### Models

#### CommunityGarden
Represents a community garden entity.
- **Attributes:**
  - `id`: Unique identifier.
  - `name`, `location`, `description`
  - `availablePlots`, `establishmentYear`
  - `socialMediaLinks`, `rulesAndRegulations`
  - `status`

#### UserCommunityGarden
Tracks user participation in community gardens.
- **Attributes:**
  - `id`: Unique identifier.
  - `role`, `dateJoined`
  - `status`, `contributionHours`, `feedback`
  - `user`, `communityGarden`

#### CropCommunityGarden
Represents crops grown in community gardens.
- **Attributes:**
  - `id`: Unique identifier.
  - `communityGarden`, `crop`
  - `plotNumber`

### Services

#### CommunityGardenService
Handles business logic for community gardens that is explained in details in the controllers section.
- **Methods:**
  - `getAllGardens()`.
  - `getGardenById(Long id)`.
  - `createGarden(CommunityGarden garden)`.
  - `updateGarden(Long id, CommunityGarden details)`.
  - `deleteGarden(Long id)`.
  - `approveGarden(Long id)`.
  - `rejectGarden(Long id)`.
  - `joinGarden(Long gardenId, UserCommunityGarden userGarden)`.
  - `leaveGarden(Long gardenId, String userEmail)`.

#### CropCommunityGardenService
Manages crops within community gardens.
- **Methods:**
  - `updatePlotNumber(Long id, boolean plotNumber)`.

### Repositories

#### CommunityGardenRepository
Data access for `CommunityGarden` entity using CRUD operations.


#### UserCommunityGardenRepository
Data access for `UserCommunityGarden` entity using CRUD operations.

#### CropCommunityGardenRepository
Data access for `CropCommunityGarden` entity using CRUD operations.


### Controllers

#### CommunityGardenController
Handles HTTP requests for community gardens.
- **Endpoints:**
  - `GET /GreenThumb/api/community-gardens/get-all`: Retrieves all approved community gardens.
  - `GET /GreenThumb/api/community-gardens/:id`: Retrieves a specific garden by ID.
  - `POST /GreenThumb/api/community-gardens/create`: Creates a new community garden.
  - `PUT /GreenThumb/api/community-gardens/:id`: Updates a community garden.
  - `DELETE /GreenThumb/api/community-gardens/:id`: Deletes a community garden.
  - `PATCH /GreenThumb/api/community-gardens/approve/:id`: Approves a community garden.
  - `PATCH /GreenThumb/api/community-gardens/reject/:id`: Rejects a community garden.
  - `POST /GreenThumb/api/community-gardens/join/{gardenId}`: Joins a community garden.
  - `DELETE /GreenThumb/api/community-gardens/leave/{gardenId}`: Leaves a community garden.

#### CropCommunityGardenController
Handles HTTP requests for crops in community gardens.
- **Endpoints:**
  - `PUT /api/cropCommunityGarden/{id}`: Updates the plot number for a crop in a community garden.