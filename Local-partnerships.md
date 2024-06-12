### Core Feature: Local Partnerships Feature

### Overview
The Local Partnerships feature manages collaborations with local nurseries, farms, and organizations, allowing them to promote their products, services, and events within the GreenThumb platform.

### Models

#### Partner
Represents a local partner organization.
- **Attributes:**
  - `id`: Unique identifier.
  - `name`, `description`, `contactEmail`, `contactPhone`, `address`, `website`: Partner details.

### Services

#### PartnerService
Handles business logic for partner organizations.
- **Methods:**
  - `getAllPartners()`: Retrieves all partners.
  - `getPartnerById(Long id)`: Retrieves a partner by ID.
  - `createPartner(Partner partner)`: Creates a new partner.
  - `deletePartner(Long id)`: Deletes a partner by ID.

### Repositories

#### PartnerRepository
Data access for `Partner` entity.
- **Methods:**
  - `findById(Long id)`: Finds a partner by ID.

### Controllers

#### PartnerController
Handles HTTP requests for partners.
- **Endpoints:**
  - `GET /partners`: Retrieves all partners.
  - `GET /partners/{id}`: Retrieves a partner by ID.
  - `DELETE /partners/{id}`: Deletes a partner by ID.
  - `POST /partners`: Creates a new partner.