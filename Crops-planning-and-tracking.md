### Overview
The Crop Planning and Tracking feature enables users to plan and monitor their gardening activities, including crop rotations, planting schedules, and harvest records. This ensures efficient management and data-driven decision-making for better gardening outcomes.

### Models

#### Crop
Represents the structure for individual crops.
- **Attributes:**
  - `id`:Unique identifier
  - `name`, `description`, `imageUrl`
  - `plantingSeason`, `type`, `sunlightRequirement`
  - `soilType`, `daysToMaturity`, `plantingDate`

#### CropsTracking
Tracks activities related to crops for specific users.
- **Attributes:**
  - `id`:Unique identifier
  - `userEmail`, `cropId`, `location`
  - `rotationNotes`, `plannedPlantingDate`, `actualPlantingDate`
  - `plannedHarvestDate`, `actualHarvestDate`, `harvestedQuantity`

### Services

#### CropService
Handles business logic for managing crop records.
- **Methods:**
  - `getAllCrops()`
  - `getCropById(Long id)`
  - `saveCrop(Crop crop)`
  - `deleteCrop(Long id)`

#### CropsTrackingService
Manages crop tracking activities.
- **Methods:**
  - `getAllCropsTracking()`
  - `getCropsTrackingById(Long id)`
  - `saveCropsTracking(CropsTracking cropsTracking)`
  - `deleteCropsTracking(Long id)`
  - `getCropRotationsByUser(String userEmail)`
  - `schedulePlanting(String userEmail, Long cropId, Date plantingDate)`
  - `recordActualPlanting(String userEmail, Long cropId, Date actualPlantingDate)`
  - `scheduleHarvesting(String userEmail, Long cropId, Date harvestingDate)`
  - `recordActualHarvesting(String userEmail, Long cropId, Date actualHarvestDate)`
  - `findRotationNotesByUserEmailAndCropId(String userEmail, Long cropId)`
  - `getCropsAndHarvestedQuantityByUser(String userEmail)`
  - `getLocationForCrop(String userEmail, Long cropId)`

#### PestDetectionService
Handles pest detection using an external API.
- **Methods:**
  - `detectObject(MultipartFile file)`: Detects objects in an uploaded file.
  - `extractClassName(List<Map<String, Object>> detectionResults)`: Extracts the class name from detection results.

### Repositories

#### CropRepository
Provides CRUD operations for the `Crop` entity.
- **Methods:**
  - CRUD operations.

#### CropsTrackingRepository
Provides CRUD operations for the `CropsTracking` entity.
- **Methods:**
  - CRUD operations.
  - Querying by user email.

### Controllers

#### CropController
Handles HTTP requests related to crop records.
- **Endpoints:**
  - `GET /GreenThumb/api/crops`: Retrieves all crops.
  - `GET /GreenThumb/api/crops/{id}`: Retrieves a crop by ID.
  - `POST /GreenThumb/api/crops`: Creates a new crop.
  - `DELETE /GreenThumb/api/crops/{id}`: Deletes a crop.

#### CropsTrackingController
Handles HTTP requests related to crop tracking activities.
- **Endpoints:**
  - `GET /GreenThumb/api/crops-tracking`: Retrieves all crop tracking records.
  - `POST /GreenThumb/api/crops-tracking`: Creates a new crop tracking record.
  - `PUT /GreenThumb/api/crops-tracking/{id}`: Updates crop tracking details.
  - `DELETE /GreenThumb/api/crops-tracking/{id}`: Deletes a crop tracking record.

#### PestDetectionController
Handles HTTP requests related to pest detection.
- **Endpoints:**
  - `POST /api/detection/detect`: Detects objects in an uploaded file.
    - **Request Parameter:** `file` (MultipartFile) - The file to be analyzed for pest detection.
    - **Response:** Returns the detection results or an error message if the file processing fails.

  - `POST /api/detection/extract-class`: Extracts the class name from the detection results of an uploaded file.
    - **Request Parameter:** `file` (MultipartFile) - The file to be analyzed.
    - **Response:** Returns the class name of the detected pest or an error message if the file processing fails.

  - `POST /api/detection/handlePest`: Detects pests in an uploaded file and gets handling advice.
    - **Request Parameter:** `file` (MultipartFile) - The file to be analyzed.
    - **Response:** Returns advice on handling the detected pest or an error message if the file processing fails.