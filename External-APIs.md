Several external APIs are utilized to enhance the Crops Services and Controllers functionalities. Below are the APIs and their integration details:

#### 1. **Weather API**
- **Purpose**: To fetch weather data relevant to crops' needs.
- **Integration**:
  - `WeatherApiService` calls the Weather API to retrieve weather information.
  - Used in `CropsTrackingController` to provide weather data for specific crops based on their location.

#### 2. **Soil Data API**
- **Purpose**: To obtain soil composition and quality data.
- **Integration**:
  - `SoilDataService` and `SoilService` interact with the Soil Data API to fetch detailed soil data.
  - Implemented in `CropsTrackingController` to offer soil data for crop management.

#### 3. **Geocoding API**
- **Purpose**: To convert addresses into geographical coordinates.
- **Integration**:
  - `GeocodingService` interfaces with the Geocoding API to get latitude and longitude from crop locations.
  - Utilized in `CropsTrackingController` for various functionalities, including fetching weather and soil data.

#### 4. **Pest Detection API**
- **Purpose**: To identify pests from uploaded images and provide information on handling them.
- **Integration**:
  - `PestDetectionService` uses the Pest Detection API to analyze images and identify pests.
  - The service is used in `PestDetectionController` to process images and provide pest management advice.
