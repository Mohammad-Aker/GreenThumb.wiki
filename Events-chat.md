### Volunteer Coordination Group Chat

The Volunteer Coordination Group Chat feature facilitates efficient communication among volunteers during events by leveraging RabbitMQ for message handling. The provided endpoints allow volunteers to send and receive messages in real-time, enhancing coordination and collaboration within the GreenThumb community.

#### Components

1. **Model: `Message`**
  - Fields:
  - `eventName`: Name of the event.
  - `content`: Content of the message.
  - `sender`: The email of the sender, set from the authentication token.
- Description: Represents a message sent in the group chat for a specific event.


2. **Service: `MessageStorageService`**
- Methods:
  - `saveMessage(String eventName, Message message)`: Saves a message to storage.
  - `getMessagesForEvent(String eventName)`: Retrieves messages for a specific event.
  - `clearMessagesForEvent(String eventName)`: Clears messages for a specific event.
- Description: Manages in-memory storage of messages for different events.

3. **Service: `RabbitMQConfig`**
- Configuration:
  - `connectionFactory()`: Configures RabbitMQ connection.
  - `jackson2JsonMessageConverter()`: Configures JSON message converter.
  - `amqpTemplate()`: Configures RabbitMQ template.
  - `exchange()`: Configures RabbitMQ exchange.
  - `eventQueue()`: Configures RabbitMQ queue.
  - `jsonBinding(Queue eventQueue, TopicExchange exchange)`: Configures binding between queue and exchange.
- Description: Configures RabbitMQ settings and components.

4. **Service: `RabbitMQJsonConsumer`**
- Methods:
  - `consumeJsonMessage(Message message)`: Consumes JSON messages from RabbitMQ and stores them.
- Description: Handles consumption of JSON messages from RabbitMQ.

5. **Service: `RabbitMQJsonProducer`**
- Methods:
  - `sendJsonMessage(Message message)`: Sends JSON messages to RabbitMQ.
- Description: Handles production of JSON messages to RabbitMQ.

#### API Documentation

1. **MessageJsonController**

- **POST `/GreenThumb/api/chat/publish`**
  - **Description**: Sends a JSON message to the event group chat.
  - **Request Body**:
    - `eventName`: Name of the event.
    - `content`: Content of the message.
  - **Authentication**: Required.
  - **Response**: 
    - `200 OK`: Json message sent to RabbitMQ.
    - `403 Forbidden`: User not authorized to publish to this chat.
    - `404 Not Found`: Event not found.
    - `400 Bad Request`: Message content cannot be empty.

- **GET `/GreenThumb/api/chat/messages`**
  - **Description**: Retrieves all messages for a specific event.
  - **Parameters**:
    - `eventName`: Name of the event.
  - **Authentication**: Required.
  - **Response**: 
    - `200 OK`: Returns list of messages.
    - `403 Forbidden`: User not authorized to view this chat.

