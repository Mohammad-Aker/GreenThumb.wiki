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


### Services

#### EventService
Handles business logic for events.
- **Methods:**
  - `getAllEvents()`.
  - `getEventById(Long id)`.
  - `createEvent(Events event)`.
  - `deleteEvent(Long id)`.
  - `createEvent(Events event, String userEmail, Long partnerId)`.


### Repositories
#### EventRepository
Data access for `Events` entity.
- **Methods:**
  - `findById(Long id)`: Finds an event by ID.
  - `findByName(String name)`: Finds an event by name.


### Controllers
#### EventController
Handles HTTP requests for events.
- **Endpoints:**
  - `GET /events`: Retrieves all events.
  - `GET /events/{id}`: Retrieves an event by ID.
  - `DELETE /events/{id}`: Deletes an event by ID (requires `REPRESENTATIVE` or `ADMIN` authority).
  - `POST /events`: Creates a new event (requires `REPRESENTATIVE` authority).