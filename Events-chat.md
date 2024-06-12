### Overview
The Volunteer Coordination Group Chat feature enhances real-time communication among volunteers during events using RabbitMQ.

### Models

#### Message
Represents a group chat message format.
- **Attributes:**
  - `eventName` , `content`
  - `sender`: The email of the sender, set from the authentication token.

### Services

#### MessageStorageService
Manages in-memory message storage.
- **Methods:**
  - `saveMessage(String eventName, Message message)`: Saves a message to storage.
  - `getMessagesForEvent(String eventName)`: Retrieves messages for a specific event.
  - `clearMessagesForEvent(String eventName)`: Clears messages for a specific event.

#### RabbitMQConfig
Configures RabbitMQ settings for message handling.
- **Configuration:**
  - `connectionFactory()`: Configures RabbitMQ connection.
  - `amqpTemplate()`: Configures RabbitMQ template with JSON message converter.
  - `exchange()`: Configures RabbitMQ exchange.
  - `eventQueue()`: Configures RabbitMQ queue.
  - `jsonBinding()`: Binds queue to exchange.

#### RabbitMQJsonConsumer
Handles consumption of JSON messages from RabbitMQ.
- **Methods:**
  - `consumeJsonMessage(Message message)`: Consumes and stores JSON messages from RabbitMQ.

#### RabbitMQJsonProducer
Handles production of JSON messages to RabbitMQ.
- **Methods:**
  - `sendJsonMessage(Message message)`: Sends JSON messages to RabbitMQ.

### Controllers

#### MessageJsonController
Handles HTTP requests for event group chat messages.
- **Endpoints:**
  - **POST `/GreenThumb/api/chat/publish`**
    - **Description**: Sends a message to the event group chat.
    - **Request Body:** 
      - `eventName`: Name of the event.
      - `content`: Content of the message.
    - **Authentication**: Required.
    - **Response:** 
      - `200 OK`: Message sent.
      - `403 Forbidden`: Unauthorized.
      - `404 Not Found`: Event not found.
      - `400 Bad Request`: Empty content.

  - **GET `/GreenThumb/api/chat/messages`**
    - **Description**: Retrieves messages for a specific event.
    - **Parameters:** 
      - `eventName`: Name of the event.
    - **Authentication**: Required.
    - **Response:** 
      - `200 OK`: List of messages.
      - `403 Forbidden`: Unauthorized.