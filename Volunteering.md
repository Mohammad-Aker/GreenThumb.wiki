### Overview
The Volunteer Coordination feature manages the participation of volunteers in various events. Ensuring efficient management.

### Models

#### Volunteering
Represents a volunteer activity associated with an event.
- **Attributes:**
  - `id`: Unique identifier.
  - `user`: Participating user.
  - `event`: Associated event.
  - `partner`: Associated partner organization.
  - `role`, `tasks`, `hoursVolunteered`, `status`: Volunteer details.
  - `startDate`, `endDate`: Activity dates.
  - `notes`: Additional notes.

### Services

#### VolunteeringService
Handles business logic for volunteering activities.
- **Methods:**
  - `getAllVolunteering()`.
  - `createVolunteering(Volunteering volunteering)`.
  - `deleteVolunteering(Long id)`.
  - `deleteExpiredVolunteeringRecords()`.
  - `joinEvent(Long eventId, Volunteering volunteering)`.

### Repositories

#### VolunteeringRepository
Data access operations for `Volunteering` entity.
- **Methods:**
  - `findByEndDateBefore(LocalDate date)`: Finds activities ending before a date.
  - `findByUserEmailAndEventName(String userEmail, String eventName)`: Finds activity by user email and event name.

### Controllers

#### VolunteeringController
Handles HTTP requests for volunteering activities.
- **Endpoints:**
  - `GET /volunteering`: Retrieves all volunteering activities.
  - `POST /volunteering`: Creates a new volunteering activity.
  - `DELETE /volunteering/{id}`: Deletes a volunteering activity by ID.
  - `POST /volunteering/deleteExpired`: Deletes expired volunteering records.
  - `POST /volunteering/{eventId}/join`: Allows a user to join an event.