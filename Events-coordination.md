### Core Feature: Event Coordination Feature

### Overview
The Event Coordination feature manages the organization and participation of volunteers in various events. Ensuring smooth coordination and efficient management.

### Models

#### Events
Represents an event for volunteering purposes.
- **Attributes:**
  - `id`: Unique identifier.
  - `name`, `description`, `date`, `location`, `duration`: Event details.
  - `maxParticipants`: Max number of participants.
  - `organizer`, `eventType`: Organizational details.
  - `partner`: Associated partner organization.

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

#### EventService
Handles business logic for events.
- **Methods:**
  - `getAllEvents()`.
  - `getEventById(Long id)`.
  - `createEvent(Events event)`.
  - `deleteEvent(Long id)`.
  - `createEvent(Events event, String userEmail, Long partnerId)`.

#### VolunteeringService
Handles business logic for volunteering activities.
- **Methods:**
  - `getAllVolunteering()`.
  - `createVolunteering(Volunteering volunteering)`.
  - `deleteVolunteering(Long id)`.
  - `deleteExpiredVolunteeringRecords()`.
  - `joinEvent(Long eventId, Volunteering volunteering)`.

### Repositories

#### EventRepository
Data access for `Events` entity.
- **Methods:**
  - `findById(Long id)`: Finds an event by ID.
  - `findByName(String name)`: Finds an event by name.

#### VolunteeringRepository
Data access for `Volunteering` entity.
- **Methods:**
  - `findByEndDateBefore(LocalDate date)`: Finds activities ending before a date.
  - `findByUserEmailAndEventName(String userEmail, String eventName)`: Finds activity by user email and event name.

### Controllers

#### EventController
Handles HTTP requests for events.
- **Endpoints:**
  - `GET /events`: Retrieves all events.
  - `GET /events/{id}`: Retrieves an event by ID.
  - `DELETE /events/{id}`: Deletes an event by ID (requires `REPRESENTATIVE` or `ADMIN` authority).
  - `POST /events`: Creates a new event (requires `REPRESENTATIVE` authority).

#### VolunteeringController
Handles HTTP requests for volunteering activities.
- **Endpoints:**
  - `GET /volunteering`: Retrieves all volunteering activities.
  - `POST /volunteering`: Creates a new volunteering activity.
  - `DELETE /volunteering/{id}`: Deletes a volunteering activity by ID.
  - `POST /volunteering/deleteExpired`: Deletes expired volunteering records.
  - `POST /volunteering/{eventId}/join`: Allows a user to join an event.