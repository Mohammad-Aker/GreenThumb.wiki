## Exception Handling

### Overview
The exception handling mechanism in GreenThumb ensures that errors are managed gracefully, providing meaningful messages to the users and maintaining the stability of the application. It ensure robust error management across the GreenThumb application. Each specific exception class provides a clear indication of what went wrong, and the global exception handler ensures that these exceptions are handled uniformly, providing consistent feedback to the users and developers.

### Exception Classes

1. **EventNotFoundException**
   - **Description**: Thrown when a requested event is not found.
   - **Usage**: Used in event-related services and controllers.

2. **InvalidOperationException**
   - **Description**: Thrown when an invalid operation is attempted.
   - **Usage**: Used across various services to ensure operations follow business rules.

3. **InvalidRequestException**
   - **Description**: Thrown when a request is invalid, such as incorrect parameters.
   - **Usage**: Utilized in services to validate incoming requests.

4. **ResourceNotFoundException**
   - **Description**: Thrown when a requested resource is not found.
   - **Usage**: Commonly used in services and repositories for resource validation.

5. **UnauthorizedOperationException**
   - **Description**: Thrown when an unauthorized operation is attempted.
   - **Usage**: Used to enforce security and authorization rules in the application.

6. **UserNotAuthorizedException**
   - **Description**: Thrown when a user is not authorized to perform an action.
   - **Usage**: Applied in user-related services and controllers.

7. **UserNotFoundException**
   - **Description**: Thrown when a requested user is not found.
   - **Usage**: Used in user-related services and controllers.

### Global Exception Handler

**GlobalExceptionHandler**
   - **Description**: A centralized handler for all exceptions, ensuring that they are caught and appropriate responses are sent to the client.
   - **Methods**:
     - `handleEventNotFoundException(EventNotFoundException ex)`: Handles `EventNotFoundException`.
     - `handleInvalidOperationException(InvalidOperationException ex)`: Handles `InvalidOperationException`.
     - `handleInvalidRequestException(InvalidRequestException ex)`: Handles `InvalidRequestException`.
     - `handleResourceNotFoundException(ResourceNotFoundException ex)`: Handles `ResourceNotFoundException`.
     - `handleUnauthorizedOperationException(UnauthorizedOperationException ex)`: Handles `UnauthorizedOperationException`.
     - `handleUserNotAuthorizedException(UserNotAuthorizedException ex)`: Handles `UserNotAuthorizedException`.
     - `handleUserNotFoundException(UserNotFoundException ex)`: Handles `UserNotFoundException`.
     - `handleOtherExceptions(Exception ex)`: Catches all other exceptions and provides a general error response.
