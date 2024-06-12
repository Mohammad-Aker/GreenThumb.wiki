## Welcome to the GreenThumb Project Wiki

### Overview
GreenThumb is a platform designed to promote urban gardening, sustainable living, and community-driven food production. The project serves as a hub for individuals, communities, and organizations to collaborate, share knowledge, and access resources related to urban gardening and sustainable living practices.

### Core Features
1. **Community Gardens**: Directory of community gardens with locations, available plots, and growing conditions, enabling users to join local gardening initiatives.
2. **Crop Planning and Tracking**: Tools for planning and tracking gardening activities, including crop rotations, planting schedules, and harvest records.
3. **Knowledge Sharing**: Library of gardening guides and tutorials contributed by experienced gardeners and organizations.
4. **Material Exchange**: Platform for exchanging or sharing gardening resources like tools, seeds, compost, and surplus produce.
5. **Volunteer Coordination**: Facilitates coordination of volunteers for garden maintenance, events, and workshops.
6. **Local Partnership Integration**: Integrates with local nurseries, farms, and organizations to promote their products and events.

### Project Architecture
The GreenThumb project follows a modular architecture, ensuring scalability and maintainability. The main components include:

- **Backend**: Built using **Spring Boot**, the backend exposes a RESTful API to manage the data and business logic.
- **Database**: **Google Cloud SQL** is used to store the application data, ensuring reliable and scalable data management. This shared database solution allows the team to collaborate efficiently.
- **Message Broker**: **RabbitMQ** is used for handling the chatting system between representatives and volunteers.
- **External APIs**: Integration with external APIs to provide additional data, such as weather information and soil analysis.

### Motivation for Choices
- **Spring Boot**: Chosen for its simplicity, speed of development, and extensive ecosystem, making it ideal for building scalable web applications.
- **RabbitMQ**: Selected for its reliability and ease of integrating asynchronous messaging, which is crucial for the real-time chat functionality.
- **Google Cloud SQL**: Provides a managed, reliable, and scalable relational database service, making it suitable for team collaboration and data sharing.
  
### Usage Guide
To set up and run the GreenThumb project locally, follow these steps:

#### Prerequisites
- Java 11 or higher
- Maven
- Access to the configured Google Cloud SQL instance
- RabbitMQ

#### Setup Instructions
1. **Clone the Repository**:
   ```sh
   git clone https://github.com/Mohammad-Aker/GreenThumb
   ```
2. **Configure the Database**:
   - Access the Google Cloud SQL instance and set up the database configurations in `application.properties`.

3. **Run the Backend**:
   ```sh
   mvn spring-boot:run
   ```

4. **Setup RabbitMQ**:
   - Ensure RabbitMQ server is running.
   - Configure RabbitMQ settings in `application.properties`.

### API Documentation
The API is fully documented using Postman. You can access the API documentation by navigating to [link] once the backend is running. This documentation includes details about all available endpoints, request parameters, response formats, and example requests and responses.

### Demo
Click on the following link to watch the demo video [link].

For more detailed information, please explore the other sections of our wiki. Thank you for contributing to GreenThumb and helping us promote sustainable urban gardening practices!