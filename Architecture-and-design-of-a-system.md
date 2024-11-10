# System Architecture

## System Architecture Overview

The goal of this document is to provide a clear, structured, and concise overview of the software system's architecture during its development phase, detailing key components and their interactions. This documentation should help all project stakeholders understand the system's architecture, deployment, responsibilities distribution, and overall operation. The included diagram visualizes the system's structure and main components.

![Architecture diagram microservices](https://github.com/TeaWhoYou/SeekFit/blob/main/docs/images/AD-system-microservices.png?raw=true)

## Architecture Description

**Architecture Style:**  
The system follows a microservices architecture. This style was chosen for its alignment with our design goals, including modularity, scalability, and ease of maintenance. Microservices enable each service to operate independently, allowing teams to develop, test, deploy, and scale services autonomously. In this system, microservices facilitate the distributed responsibilities of each component, offering flexibility and enabling independent updates.

**Subsystems and Responsibilities:**

- **API Gateway:** Serves as the primary entry point for client applications (both mobile and web). It routes requests to the appropriate microservices and performs authentication and authorization checks.

- **Social Service:** Manages the social features of the application, including friend management and group interactions. It uses a dedicated `Social DB` for storing social-related data.

- **Profile Service:** Handles user profile management, including creating, updating, and retrieving user profile information. It relies on the `Profile DB` to store profile data.

- **Auth Service:** Responsible for user authentication and authorization. It manages user credentials and sessions through `Auth DB` and integrates with Google OAuth for third-party authentication.

- **Scheduler Service:** Manages scheduling features, such as the outfit scheduler and calendar. It uses `Scheduler DB` to persist scheduling data and integrates with external data sources like the OpenWeatherAPI for weather-based scheduling.

- **Wardrobe Services:** Consist of `Clothing Management` and `Fit Management` functionalities. This service manages clothing items and fit suggestions, storing related data in `Wardrobe DB`. Image data is stored in MongoDB, a non-relational database, for efficient handling of unstructured data like images.

- **Notification Service:** Responsible for sending notifications to users via Firebase Cloud Messaging. It stores notification data in `Notification DB`.

**Platform Deployment:**  
The architecture is designed to be deployed on a cloud platform, supporting scalability and ensuring availability. Cloud deployment was chosen to accommodate the need for horizontal scaling as the user base grows and to simplify infrastructure management.

**Data Storage:**  
Each microservice has a dedicated database for data isolation and resilience. The system uses a mix of relational and non-relational databases:
- Relational databases are used in most microservices for structured data.
- MongoDB is employed in the Wardrobe Services for storing image files, leveraging its document-oriented structure to handle unstructured data efficiently.

**Network Protocols:**  
The microservices communicate over HTTP for synchronous calls via RESTful APIs. In the future, message brokers like RabbitMQ or Kafka may be introduced to support asynchronous communication if necessary.

**Global Control Flow:**  
User interactions flow through the API Gateway, which routes requests to appropriate microservices based on functionality. Each microservice processes the request and, if necessary, calls other services or the database to fulfill the user request. Once the response is generated, it is sent back through the API Gateway to the client.

**Software Requirements:**  
The system requires a cloud environment, support for containerized deployments (e.g., Kubernetes), and connectivity to Google OAuth, Firebase, and OpenWeatherAPI. Additionally, MongoDB and relational database management systems should be accessible.

## Rationale for Architectural Choices

Microservices were chosen due to the system's modularity needs and to allow for technology diversity within our development team. Different team members have varied technical backgrounds and preferences; the microservices approach allows each team to use the stack and tools they are most comfortable with. This approach improves productivity, code maintainability, and flexibility. 

**Key Architectural Principles:**
- **High Cohesion:** Each microservice is responsible for a specific functionality, enabling clear responsibility boundaries.
- **Low Coupling:** Microservices are designed to minimize dependencies, reducing the risk of cascading failures and allowing independent scaling and updates.
- **Flexibility and Modularity:** Each microservice can be developed and maintained independently, making it easy to add new services or modify existing ones without impacting the entire system.
  
**Alternative Considerations:**  
While a monolithic approach could have reduced the complexity of deploying multiple services, it was ultimately ruled out due to the limitations it would impose on scalability and team independence.

---

**Note:** See the architecture diagram for a visual representation of the components and their interactions.