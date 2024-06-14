<br>

## Welcome to the GreenThumb Project Wiki 🌱

### Overview
GreenThumb is a platform designed to promote urban gardening, sustainable living, and community-driven food production. The project serves as a hub for individuals, communities, and organizations to collaborate, share knowledge, and access resources related to urban gardening and sustainable living practices.
<br>
<br>


### Core Features
1. **Community Gardens**: Directory with locations, plots, and growing conditions for local gardening initiatives.
2. **Crop Planning and Tracking**: Tools for managing crop rotations, planting schedules, and harvest records.
3. **Knowledge Sharing**: Library of gardening guides and tutorials from experienced gardeners and organizations.
4. **Material Exchange**: Platform for exchanging or sharing tools, seeds, compost, and surplus produce.
5. **Volunteer Coordination**: Facilitates volunteer coordination for garden maintenance, events, and workshops.
6. **Local Partnership Integration**: Connects with local nurseries, farms, and organizations to promote their products and events.

<br>

### Additional Features
1. **Chat system**: two-way and real-time communication between volunteers and coordinators empowers seamless collaboration.
Volunteers have access to dedicated groups within each event they're involved in, fostering efficient teamwork.
2. **External APIs**: Used to enhance data collection.
3. **Docker**: Simplifies software deployment by packaging applications into portable containers.

<br>

### Project Architecture
The GreenThumb project follows a modular architecture, ensuring scalability and maintainability. The main components include:

- **Backend**: Built using **Spring Boot**, the backend exposes a RESTful API to manage the data and business logic.
- **Database**: **Google Cloud SQL** is used to store the application data, ensuring reliable and scalable data management. This shared database solution allows the team to collaborate efficiently.
- **Message Broker**: **RabbitMQ** is used for handling the chatting system between representatives and volunteers.
- **External APIs**: Integration with external APIs to provide additional data, such as weather information and soil analysis.

<br>

### Why SpringBoot?

Spring boot framework offers benefits by **simplifying the development process** and reducing the time to deployment. Its **capability to auto-configure** itself based on included dependencies eliminates much of the manual configuration and boilerplate code typically associated with setting up Spring applications. This means you can focus more on developing features rather than wrestling with infrastructure. Spring Boot's embedded server capabilities allow for **easy testing and deployment**, ensuring that the application can be run anywhere without the need for external server configuration. Additionally, Spring Boot integrates with a vast **ecosystem of Spring libraries** for security, data access, and messaging, making it a robust choice for building scalable, secure, and maintainable applications.
<br>

A well-suited architecture style for Spring Boot applications is **Layered architecture**, due to its emphasis on separation of concerns, which aligns perfectly with Spring Boot’s design principles. By structuring an application into distinct layers: controllers, services, repositories, and models, each with its specific responsibility, Spring Boot leverages its strengths in **dependency injection** and **auto-configuration** to facilitate clear, maintainable code management. This approach not only simplifies development by allowing developers to focus on business logic without being bogged down by boilerplate code, but it also enhances scalability and testability.Layers can be independently developed, tested, and scaled, making the architecture ideal for applications where different teams may work on different aspects of the system.

<br>

### Motivation for other Choices
- **RabbitMQ**: Selected for its reliability and ease of integrating asynchronous messaging, which is crucial for the real-time chat functionality.
- **Google Cloud SQL**: Provides a managed, reliable, and scalable relational database service, making it suitable for team collaboration and data sharing.

<br>

### File Structure
&nbsp; &nbsp; 
![rsz_1wewee](https://github.com/Mohammad-Aker/GreenThumb/assets/137376240/7fe4dd55-86d9-46cb-9ca1-16b199ee77de)




1. **Root Directory**:
    - `pom.xml`: The Maven Project Object Model file, which includes project dependencies, plugins, and build configurations.
    - `.gitignore`: Specifies files and directories that should be ignored by Git.
    - `README.md`: An overview and instructions for the project.
    - `.idea`, `.mvn`, `mvnw`, `mvnw.cmd`,`GT.iml`: These files are associated with the IDE (IntelliJ IDEA) and Maven wrapper for project configuration.

2. **src/main/java/com/GreenThumb/GT**:
    - **controllers**: Contains the REST controllers that are responsible for managing incoming requests and responses.
    - **DTO**: Contains Data Transfer Objects used for transferring data between layers of the application.
    - **exceptions**: Contains custom exception handling classes.
    - **models**: Contains Entity classes representing the data model.
    - **repositories**: Contains Interfaces that are extending Spring Data JPA repositories, used for data access operations.
    - **security.config**: Contains configuration classes for security and RabbitMQ setup.
    - **services**: Contains service classes that are responsible for the business logic.
    - **Views**: Contains classes for seperating the views depending on the authentication of the user.
    - **GtApplication**: Contains the main entry point for the Spring Boot application.

   **Note**: Each directory is further divided into subdirectories for each feature of the application, furthermore each subdirectory contains specific 
   classes to that feature, as shown in _figure(2)_.


3. **src/main/resources**:
    - `application.properties`: Configuration file for the Spring Boot application, including database connections, server settings, RabbitMQ setup and other properties.

5. **target**: This directory is used by Maven to store compiled bytecode and build artifacts.

6. **Images and Miscellaneous Files**:
    - 1.jpg, 2.jpg: Image files, which are used for documentation in the README file.

This structure ensures a clear separation of concerns, making the project modular, maintainable, and scalable. Each directory has a specific role, aligning with Java and Spring Boot development best practices, and is further divided into subdirectories for each feature of the application, promoting better organization and easier management of the codebase. 

<br>

### API Documentation
The API is fully documented using Postman. You can access the API documentation by navigating to <a href="https://documenter.getpostman.com/view/36132853/2sA3XPC2vz?fbclid=IwZXh0bgNhZW0CMTAAAR0tcu44KIqRbp8HjjfAHRF1QnBkxzFu8aDxbYGTza4pRAlS5zytNN74sfM_aem_AWDZfjoZP2dm1OYWxrCSFApKQxj7LCv7K9Fj4wvIIK0pLRxTInh2JZzl8CrIi7Wgra5mWrNom5ehE6UdqLtPbkHe"><strong>API documentation</strong></a> once the backend is running. This documentation includes details about all available endpoints, request parameters, response formats, and example requests and responses.

<br>

### Demo
Click on the following link to watch the demo video <a href="Demo Link">🚀 View Demo</a> .


<br>

### UML Diagram
![GreenThumb1](https://github.com/Mohammad-Aker/GreenThumb/assets/137376240/2789dce3-5244-41cb-b8b8-4693cab7d6d5)
- For better resolution, download the draw.io file <a href="https://drive.google.com/file/d/1qY6CHU7LW_4bbohulh888YYd0WM7cZ4e/view?usp=sharing">Click here!</a>


<div align="center">
The system focuses on CommunityGardens, which have a location, description, and status. Users can join gardens and have roles within them. Gardens can have Crops, which are tracked by plantings and harvests. Events and Partners are associated with Volunteering opportunities. Users can also exchange Materials, such as seeds or tools, through requests and exchanges. KnowledgeResources provide educational content and can be rated by Users.
</div>

<br>
<br>
<br>
For more detailed information, please explore the other sections of our wiki. Thank you for contributing to GreenThumb and helping us promote sustainable urban gardening practices!