### Overview
The Authentication feature provides secure user registration and login capabilities for the HopeConnect application. It implements JWT (JSON Web Token) based authentication to protect API endpoints and manage user sessions. The system handles user registration with role-based access control and validates credentials during login.

### Models

#### User
Represents a user entity in the system.
- **Attributes:**
  - `email`: Unique identifier and username (Primary Key).
  - `userName`: Full name of the user (String)
  - `email`: Unique email address used for login (String)
  - `password`: Securely hashed password (String)
  - `phoneNumber`: Contact number (String)
  - `role`: User role (Enum: Role)
  - `location`: Physical address (optional)

### Role
Enum representing user roles in the system.
- **Attributes:**
ADMIN, USER, etc. (customizable based on requirements)


## Services
### AuthenticationService
Handles core authentication business logic.
- **Methods:**
  - `register(RegisterPayload request)`: Creates new user account with encoded password and generates JWT token.
  - `authenticate(AuthenticationPayload request)`: Validates credentials and generates JWT token for valid users.


### Repositories
## UserRepository
Data access for User entity using Spring Data JPA CRUD operations.
- Includes custom method findByEmail() for authentication purposes

