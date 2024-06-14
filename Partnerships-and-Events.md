### Overview
The Event Coordination feature manages the organization and participation of volunteers in various events. While The Local Partnerships feature manages collaborations with organizations.

### Models

#### Events
Represents an event for volunteering purposes.
- **Attributes:**
  - `id`: Unique identifier.
  - `name`, `description`, `date`, `location`, `duration`: Event details.
  - `maxParticipants`: Max number of participants.
  - `organizer`, `eventType`: Organizational details.
  - `partner`: Associated partner organization.

#### Partner
Represents a local partner organization.
- **Attributes:**
  - `id`: Unique identifier.
  - `name`, `description`, `contactEmail`, `contactPhone`, `address`, `website`: Partner details.



### Services

#### EventService
Handles business logic for events.
- **Methods:**
  - `getAllEvents()`.
  - `getEventById(Long id)`.
  - `createEvent(Events event)`.
  - `deleteEvent(Long id)`.
  - `createEvent(Events event, String userEmail, Long partnerId)`.

#### PartnerService
Handles business logic for partner organizations.
- **Methods:**
  - `getAllPartners()`.
  - `getPartnerById(Long id)`.
  - `createPartner(Partner partner)`.
  - `deletePartner(Long id)`.

### Repositories
#### EventRepository
Data access for `Events` entity.
- **Methods:**
  - `findById(Long id)`: Finds an event by ID.
  - `findByName(String name)`: Finds an event by name.

#### PartnerRepository
Data access for `Partner` entity.
- **Methods:**
  - `findById(Long id)`: Finds a partner by ID.

### Controllers
#### EventController
Handles HTTP requests for events.
- **Endpoints:**
  - `GET /events`: Retrieves all events.
  - `GET /events/{id}`: Retrieves an event by ID.
  - `DELETE /events/{id}`: Deletes an event by ID (requires `REPRESENTATIVE` or `ADMIN` authority).
  - `POST /events`: Creates a new event (requires `REPRESENTATIVE` authority).

#### PartnerController
Handles HTTP requests for partners.
- **Endpoints:**
  - `GET /partners`: Retrieves all partners.
  - `GET /partners/{id}`: Retrieves a partner by ID.
  - `DELETE /partners/{id}`: Deletes a partner by ID.
  - `POST /partners`: Creates a new partner.