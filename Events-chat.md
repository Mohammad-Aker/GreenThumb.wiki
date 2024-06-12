### Volunteer Coordination Group Chat

The Volunteer Coordination Group Chat feature enhances real-time communication among volunteers during events using RabbitMQ.

#### Components

1. **Model: `Message`**
   - Fields: `eventName`, `content`, `sender`
   - Description: Represents a group chat message.

2. **Service: `MessageStorageService`**
   - Methods: `saveMessage(eventName, message)`, `getMessagesForEvent(eventName)`, `clearMessagesForEvent(eventName)`
   - Description: Manages in-memory message storage.

3. **Service: `RabbitMQConfig`**
   - Configures RabbitMQ connection, JSON message converter, template, exchange, queue, and bindings.

4. **Service: `RabbitMQJsonConsumer`**
   - Consumes and stores JSON messages from RabbitMQ.

5. **Service: `RabbitMQJsonProducer`**
   - Sends JSON messages to RabbitMQ.

#### API Documentation

**MessageJsonController**

- **POST `/GreenThumb/api/chat/publish`**
  - **Description**: Sends a message to the event group chat.
  - **Request Body**: `eventName`, `content`
  - **Authentication**: Required
  - **Response**: 
    - `200 OK`: Message sent.
    - `403 Forbidden`: Unauthorized.
    - `404 Not Found`: Event not found.
    - `400 Bad Request`: Empty content.

- **GET `/GreenThumb/api/chat/messages`**
  - **Description**: Retrieves messages for a specific event.
  - **Parameters**: `eventName`
  - **Authentication**: Required
  - **Response**: 
    - `200 OK`: List of messages.
    - `403 Forbidden`: Unauthorized.