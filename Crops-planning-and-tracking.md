### Core Feature: Crop Planning and Tracking

#### Overview
The Crop Planning and Tracking feature enables users to plan and track their gardening activities, including crop rotations, planting schedules, and harvest records. This feature ensures that users can efficiently manage their gardening activities and make data-driven decisions, providing a comprehensive solution for managing gardening activities, helping users to achieve better gardening outcomes and maintain efficient gardening practices.

#### Components

1. **Model: `Crop`**
   The `Crop` model represents the structure for individual crops, including attributes such as:
   - `id`: Unique identifier for the crop.
   - `name`: Name of the crop.
   - `description`: Brief description of the crop.
   - `imageUrl`: URL to an image of the crop.
   - `plantingSeason`: Optimal season for planting the crop.
   - `type`: Type of the crop (e.g., vegetable, fruit, herb).
   - `sunlightRequirement`: Sunlight requirement for the crop.
   - `soilType`: Suitable soil type for the crop.
   - `daysToMaturity`: Number of days the crop takes to mature.
   - `plantingDate`: Date when the crop was planted.

2. **Model: `CropsTracking`**
   The `CropsTracking` model tracks the activities related to crops, including user-specific details such as:
   - `id`: Unique identifier.
   - `userEmail`: Email of the user tracking the crop.
   - `cropId`: ID of the crop being tracked.
   - `location`: Location where the crop is planted.
   - `rotationNotes`: Notes related to crop rotation.
   - `plannedPlantingDate`: Planned date for planting the crop.
   - `actualPlantingDate`: Actual date when the crop was planted.
   - `plannedHarvestDate`: Planned date for harvesting the crop.
   - `actualHarvestDate`: Actual date when the crop was harvested.
   - `harvestedQuantity`: Quantity of the crop harvested.

3. **Repository: `CropRepository`**
   The `CropRepository` provides CRUD operations for the `Crop` entity, allowing for the creation, retrieval, updating, and deletion of crop records.

4. **Repository: `CropsTrackingRepository`**
   The `CropsTrackingRepository` provides CRUD operations for the `CropsTracking` entity. It includes methods to manage crop rotations, planting and harvesting schedules, and track harvested quantities. It also allows querying by user email to personalize the data for each user.

5. **Service: `CropService`**
   The `CropService` contains the business logic for managing crop records. It interacts with the `CropRepository` to perform operations such as:
   - Retrieving all crops.
   - Getting crop details by ID.
   - Saving new crop records.
   - Deleting crops.

6. **Service: `CropsTrackingService`**
   The `CropsTrackingService` includes the business logic for tracking crops. It handles operations such as:
   - Retrieving all crop tracking records.
   - Managing crop rotations.
   - Scheduling and recording planting and harvesting dates.
   - Tracking harvested quantities.
   This service interacts with the `CropsTrackingRepository` to perform these operations.

7. **Controller: `CropController`**
   The `CropController` handles HTTP requests related to crop records. It provides endpoints for:
   - Retrieving all crops.
   - Getting crop details by ID.
   - Deleting crop records.
   This controller interacts with the `CropService` to process these requests.

8. **Controller: `CropsTrackingController`**
   The `CropsTrackingController` handles HTTP requests related to crop tracking activities. It includes endpoints for:
   - Managing crop rotations.
   - Scheduling and recording planting and harvesting dates.
   - Retrieving rotation notes.
   - Getting harvested quantities by user.
   This controller interacts with the `CropsTrackingService` to process these requests.

#### Example Use Cases
- **Scheduling Planting**: Users can schedule planting dates for their crops, ensuring optimal planting times based on their gardening plan.
- **Recording Harvests**: Users can record actual harvest dates and quantities, allowing them to track their gardening productivity and yield.
- **Crop Rotations**: Users can manage crop rotations to maintain soil health and optimize their gardening practices.
- **Weather and Soil Data Integration**: External API integrations provide users with relevant weather and soil data to make informed decisions about planting and harvesting.
