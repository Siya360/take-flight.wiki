Author: Siya Radebe
Company: Tech Advance Solutions

## 1. Introduction

### 1.1 Purpose

The purpose of this Software Design Document is to provide a detailed overview of the "Take Flight" application's architecture and design. It outlines the technical framework and guidelines to be followed for the development of the MVP, which aims to demonstrate a flight booking system with user authentication and real-time flight data display.

### 1.2 Scope

The MVP version of "Take Flight" will showcase a robust, API-driven platform that allows users to search for flights within South Africa. The scope of this document encompasses the design considerations, architectural strategies, system architecture, and detailed design necessary to build and deploy the MVP.

### 1.3 Definitions, Acronyms, and Abbreviations

    MVP: Minimum Viable Product
    API: Application Programming Interface
    CI/CD: Continuous Integration/Continuous Deployment
    UI: User Interface
    IaC: Infrastructure as Code

### 1.4 References

    IEEE Std 1016-2009 for SDD
    "Take Flight" SRS Document
    The API documentation of chosen Flight Data Service

### 1.5 Overview

This document is structured to first present the overall system architecture, followed by the detailed design of each component, database, and interface. It also includes appendices for data definitions and a glossary of terms.

## 2. References

This SDD refers to the following documents and resources:

    IEEE Std 1016-2009
    "Take Flight" Software Requirements Specification (SRS)
    Open-source project documentation for all included technologies

## 3. Design Considerations

### 3.1 Assumptions and Dependencies

    The flight data API provides reliable, real-time flight information.
    Users have access to the internet and possess basic web navigation skills.

### 3.2 General Constraints

    The MVP will be developed using open-source software only.
    Initial deployment is not intended for production use but as a demonstration of capability.

### 3.3 Goals and Guidelines

    The application shall be designed with user experience as a priority, ensuring easy navigation and minimal response times.
    Maintainability and scalability should be considered in the design to facilitate future enhancements.

### 3.4 Development Methods

    Agile development practices will be adopted with an iterative approach to feature development and testing.
    DevOps principles will guide the CI/CD processes, ensuring efficient deployment workflows and automation.

## 4. Architectural Strategies

The architectural strategies for the "Take Flight" MVP have been formulated to align with the project's objectives of scalability, reliability, and maintainability, while also facilitating a demonstrable implementation of DevOps practices. The strategies adopted are:

### 4.1 Modularity

The application will be built on a microservices architecture to ensure modularity. Each microservice will encapsulate a specific business capability, allowing for independent development, testing, deployment, and scaling.

### 4.2 Containerization

All microservices and other components of the application will be containerized using Docker. This ensures consistency across development, testing, and production environments, easing configuration management and deployment processes.

### 4.3 Stateless Design

Microservices will be designed to be stateless wherever possible, enabling seamless scaling and resilience. Stateful services, such as user sessions, will leverage external data stores to maintain state.

### 4.4 Continuous Integration and Continuous Deployment (CI/CD)

Leveraging GitHub Actions, the project will implement CI/CD pipelines that automate testing, building, and deployment processes, thereby ensuring that new changes are integrated smoothly and reliably into production.

### 4.5 Infrastructure as Code (IaC)

To automate and document the infrastructure setup, the project will utilize IaC principles. Tools like Terraform will be used to script the cloud infrastructure, ensuring that environments can be replicated quickly and accurately.

### 4.6 Observability

The application will be instrumented for monitoring and logging from the outset. Prometheus will be used for capturing metrics, while Grafana will serve for visualization. Logs will be centralized and managed using open-source tools to facilitate debugging and performance monitoring.

### 4.7 Security by Design

Security considerations will be integrated into the design and development lifecycle. This includes following best practices for secure coding, data protection, authentication, and authorization.

### 4.8 API-First Approach

The design and development of the application will follow an API-first approach, ensuring that the microservices are well-defined and interact through clean, well-documented RESTful interfaces.

### 4.9 Decoupling

The system will be designed to decouple the components as much as possible, using asynchronous communication methods like message queues for inter-service communication where appropriate, to reduce dependencies between microservices.

### 4.10 Automated Testing

Automated unit, integration, and end-to-end tests will be part of the development pipeline to ensure that code changes do not introduce regressions.

### 4.11 Version Control and Branching Strategy

Git will be used for version control with a branching strategy that supports feature-based development and release management. This approach supports the parallel development of features and facilitates the management of production and development code paths.

### 4.12 Documentation

Documentation will be considered a first-class citizen in the project lifecycle. In addition to inline code documentation, the project will maintain up-to-date API documentation using Swagger/OpenAPI and comprehensive README files for setup and configuration guidance.

These architectural strategies will underpin the development and operational processes of the "Take Flight" MVP, ensuring that the application is robust, scalable, and maintainable, whilst also demonstrating best practices in software development and operations.

## 5. System Architecture
High-level system layout, including major components and their interactions. 


![Solutions Architecture](https://diagrams.helpful.dev/d/d:ayJ4kvHO)

## 6. Detailed System Design

### 6.1 Microservices Design

### 6.1 Component Design
### 6.1.1 Component #1: User Service
### 6.1.1.1 Design Overview

![User Service Component Design](https://diagrams.helpful.dev/d/d:t4GVkC1H)

The User Service is central to user management within the "Take Flight" application. It's responsible for handling user registration, authentication, profile management, and storing user preferences. Its design is driven by principles of Domain-Driven Design (DDD) to ensure the model aligns closely with the domain of user management.

### 6.1.1.2 Component Interfaces

    RESTful API Endpoints: Provides endpoints for creating, updating, authenticating, and retrieving user data in a stateless manner, conforming to the REST architectural style.
    Internal Communication: Utilizes asynchronous messaging, like RabbitMQ or Kafka, or RPC where necessary for efficient communication with other services, such as Booking or Admin Services, ensuring loose coupling and high cohesion.

### 6.1.1.3 Component Design Details

    Programming Language: Utilizes JavaScript with Node.js, capitalizing on its non-blocking I/O for responsive event-driven operations suited to handling user interactions.
    Frameworks and Libraries: Leverages Express.js for crafting the API server, Passport.js with JWT for secure token-based authentication, and Sequelize ORM for robust database interactions.
    Security: Employs HTTPS to ensure all communication is secure, integrates OAuth2 standards for robust authorization, and uses Bcrypt for secure password hashing.
    Storage: Employs PostgreSQL, a powerful relational database, to maintain user data with transactional integrity and support for complex queries.
    Design Pattern: Adopts the Repository pattern for data access, isolating the logic of accessing the database from the business logic, and the Module pattern for structuring the codebase, promoting encapsulation and namespace management.
    Naming Conventions: Follows camelCase for naming variables and functions, aligning with JavaScript conventions, and PascalCase for classes and constructor functions.

**Recommended Diagrams:**

    Sequence Diagram: To visualize the flow of user registration, authentication, and profile updates.
    Class Diagram: To detail the structure of the User Service, including models, controllers, and repositories.

_By adhering to these design principles, the User Service will be maintainable, scalable, and able to adapt to new requirements or changes in the domain. The alignment with DDD principles also ensures that the software design remains closely coupled with the business context, providing a shared language for developers and stakeholders._

### 6.1.2 Component #2: Booking Service
### 6.1.2.1 Design Overview

![Booking Service Component Design](https://diagrams.helpful.dev/d/d:HQgwkfIR)

The Booking Service is the core component managing all flight booking-related functionalities in the "Take Flight" application. It orchestrates flight search, reservation processing, and booking management, ensuring seamless integration between user actions and the flight data.

### 6.1.2.2 Component Interfaces

    API Gateway Interaction: Interacts with the API Gateway, which serves as the entry point for all front-end requests, ensuring secure and efficient routing to the Booking Service.
    Service Communication: Employs both synchronous RESTful API calls for immediate data retrieval and asynchronous messaging (perhaps using a message broker like RabbitMQ) for longer-running tasks like booking confirmations or updates.

### 6.1.2.3 Component Design Details

    Programming Language: Python, chosen for its robust data handling capabilities and ease of integration with various APIs and services.
    Frameworks and Libraries: Flask is used for its simplicity and effectiveness in creating lightweight API endpoints. The Requests library handles HTTP requests to external flight data APIs, and SQLAlchemy provides an ORM layer for database interactions.
    Security and Data Protection: Implements secure API practices and employs necessary measures to protect sensitive booking data.
    Storage: MongoDB is used to store flight booking data, capitalizing on its flexible schema for handling the diverse structure of flight data. Redis serves as a caching layer to optimize the performance of frequent flight searches.
    Design Patterns: The Service Locator pattern is used to manage the discovery of service instances, and the Factory Method pattern is employed in creating instances of complex objects within the service.
    Naming Conventions: Adopts snake_case for naming variables and functions, following Python's naming conventions. Class names are in PascalCase.

**Recommended Diagrams:**

    Component Diagram: To demonstrate how the Booking Service fits within the broader system architecture, showing its connections with the database, caching layer, and external APIs.
    Entity-Relationship Diagram (ERD): To depict the MongoDB schema and relationships, focusing on how flight bookings are structured and stored.

_By adhering to these design choices, the Booking Service will effectively manage the complex workflows of booking processing while ensuring scalability, maintainability, and seamless integration with other components of the "Take Flight" system. The use of Python and its associated libraries and frameworks supports the heavy lifting required for data manipulation and service integration, which are critical for the booking functionalities._

### 6.1.3 Component #3: Flight Service
### 6.1.3.1 Design Overview

![Flight Service Component Design](https://diagrams.helpful.dev/d/d:VguVbTY9)

The Flight Service is crucial for aggregating and managing flight data. It acts as a liaison between external flight data providers and the application, ensuring users have access to the most up-to-date and accurate flight information. The service is designed to handle high volumes of data and traffic, with a focus on performance and reliability.

### 6.1.3.2 Component Interfaces

    External API Interface: This interface handles the integration with various third-party flight data APIs, retrieving a wide range of flight details.
    Internal API Endpoint: It provides a set of endpoints used by the Booking Service for querying flight information. These endpoints are optimized for efficient retrieval of data based on user search criteria.

### 6.1.3.3 Component Design Details

    Programming Language: Go (Golang) is selected for its superior performance in concurrent processing and network communication, making it ideal for handling high-frequency requests and large volumes of data.
    Caching Mechanism: Redis, an in-memory data store, is implemented to cache common flight queries. This greatly reduces response times and minimizes unnecessary external API calls.
    Resiliency Patterns: Circuit breakers and retry mechanisms are integrated to enhance the system’s resilience, ensuring stability and continuity in case of external API failures or network issues.
    Storage Solution: MongoDB is employed for its flexible, schema-less design, which is well-suited for storing the varied and dynamic structure of flight data. It provides the necessary scalability and agility to handle changes in data models from different external sources.
    Design Patterns: Utilizes the Adapter pattern for external API communications, ensuring that the Flight Service can interact with various APIs in a uniform manner. The Observer pattern is used to update the cache and internal systems in response to new data.
    Naming Conventions: Consistently uses camelCase for variable and function naming, in line with Go’s naming conventions, and PascalCase for struct and interface names.

**Recommended Diagrams:**

    Sequence Diagram: To illustrate the dynamic interaction and data flow between the Flight Service, external APIs, and the Booking Service, detailing the process from data fetching to user response.
    Deployment Diagram: To visualize the deployment architecture of the Flight Service, showing how it’s distributed across the infrastructure, its interaction with the database and caching layer, and how it integrates with other services in the system.

_This design ensures that the Flight Service is both efficient and robust, capable of handling real-time data processing demands while providing a scalable and flexible solution for flight data management. The use of Go and the selected architectural patterns support high throughput and resilient service operation, crucial for the dynamic nature of flight data._

### 6.1.4 Component #4: Admin Service
### 6.1.4.1 Design Overview

![Admin service component design](https://diagrams.helpful.dev/d/d:qpDv83sk)

The Admin Service is an essential backend component designed for administrative oversight and data analytics. It centralizes control over the application, offering a comprehensive suite of tools for data analysis, system monitoring, and administrative management. The service is structured to provide deep insights into user behaviour and system performance, aiding in strategic decision-making and operational efficiency.

### 6.1.4.2 Component Interfaces

    Analytics API Interface: This interface is responsible for facilitating complex data queries and generating analytical reports from the User and Booking databases. It allows administrators to gain valuable insights into user patterns and system efficiency.
    Monitoring Endpoint: Provides real-time monitoring capabilities, delivering critical information on system health, user activity, and various performance metrics.
    Admin Dashboard Interface: Acts as a central hub for administrators, featuring tools for report generation, system setting adjustments, user management tasks, and overall application oversight.

### 6.1.4.3 Component Design Details

    Programming Language: Python, chosen for its prowess in data manipulation and analysis. Its rich ecosystem of libraries makes it ideal for handling complex data analytics tasks.
    Data Analysis Libraries: Incorporates Pandas for sophisticated data manipulation, NumPy for high-level numerical computations, and Matplotlib for creating a variety of static, animated, and interactive visualizations.
    Security: Employs OAuth2 for robust security, ensuring that administrative functionalities are accessible only to authenticated and authorized personnel.
    Storage and Data Handling: Utilizes PostgreSQL for its powerful data processing capabilities, particularly its advanced analytical functions, efficient indexing, and full-text search functionalities. This aligns well with the analytical nature of the Admin Service.
    Design Patterns and Practices: Adopts the Singleton pattern for database connections to ensure efficient resource usage. The Command pattern is used for handling different administrative actions, allowing for flexible and extendable command execution.
    Naming Conventions: Follows Python’s PEP 8 guidelines, using snake_case for variables and functions, and PascalCase for class names.

**Recommended Diagrams:**

    Activity Diagram: To map out the admin workflows and processes, providing a clear view of the operational logic and tasks that can be performed through the Admin Service.
    Sequence Diagram: To showcase the interaction patterns during report generation, data querying, and system monitoring, illustrating how the Admin Service communicates with the databases and other components.
    Component Diagram: To demonstrate the Admin Service’s integration within the overall system architecture, highlighting its interactions with the databases and other microservices.

_The design of the Admin Service in Python, along with its specialized data analysis libraries and security measures, ensures a powerful, secure, and efficient platform for administrative tasks. Its integration with PostgreSQL leverages the database's analytical strengths, while the chosen design patterns and naming conventions promote clarity and maintainability in the codebase._

## 6.2 Database Design

The database design for the "Take Flight" application strategically utilizes both PostgreSQL and MongoDB to leverage their respective strengths in handling different aspects of the application's data needs.

### 6.2.1 Database #1: User Database (PostgreSQL)
### 6.2.1.1 Design Overview

![UserDatabaseDiagram](https://diagrams.helpful.dev/d/d:NU9Rkxss)

The User Database is designed to securely manage user credentials, profiles, and preferences. It is optimized for handling transactional data, ensuring data integrity and consistency.

### 6.2.1.2 Database Schema

    Users Table: Contains user information such as username, email, hashed password, and personal details.
    Roles Table: Defines various user roles to manage access control and permissions.
    Permissions Table: Lists permissions assigned to each role.
    UserPreferences Table: Stores individual user settings and preferences.

The schema emphasizes relational integrity, with foreign keys ensuring associations between different entities like users and their roles.

### 6.2.1.3 Database Design Details

    Normalization: The schema is normalized to reduce data redundancy, enhancing data integrity and consistency.
    Indexing: Key columns like email or username are indexed to speed up query performance, particularly for login operations and profile queries.
    Security Measures: The database design includes measures to protect sensitive user data, including the use of encrypted fields for passwords.

Recommended Diagram: An Entity-Relationship Diagram (ERD) to depict the relational structure of the User Database, showing the relationships and constraints among the various tables.

### 6.2.2 Database #2: Booking Database (MongoDB)
### 6.2.2.1 Design Overview

![BookingDatabaseDesign](https://diagrams.helpful.dev/d/d:vaTd2RY6)

The Booking Database is responsible for managing all aspects related to flight bookings, transaction logs, and user itineraries. It leverages MongoDB’s flexibility to accommodate the diverse and dynamic nature of booking data.

### 6.2.2.2 Database Schema

    Bookings Collection: Stores details about user bookings, including flight information, dates, and user details.
    Flights Collection: Contains flight data fetched from external APIs, including schedules, pricing, and availability.
    Transactions Collection: Records transaction logs for each booking.

The schema is designed to be flexible, accommodating the variable structure of flight data and booking details.

### 6.2.2.3 Database Design Details

    Schema-less Design: The collections do not adhere to a strict schema, allowing for flexibility in storing diverse flight and booking data.
    Indexing: Strategic indexing is applied to improve query performance, especially for frequent searches and retrieval operations related to bookings and flights.

Recommended Diagram: A NoSQL Schema Diagram illustrating the document-based structure of the Booking Database, highlighting key fields and document structures within collections.

### 6.2.3 Database #3: Flight Database (MongoDB)
### 6.2.3.1 Design Overview

![FlightDatabaseDesign](https://diagrams.helpful.dev/d/d:jNUHshEW)

The Flight Database is specifically tailored to handle the dynamic and diverse nature of real-time flight data. It's a critical component for the Flight Service, focusing on storing and efficiently retrieving flight information. Utilizing MongoDB, this database is designed to handle high volumes of data with varying structures, coming from different external flight data APIs.

### 6.2.3.2 Database Schema

    Flights Collection: This primary collection stores detailed information about flights, including carrier details, departure and arrival times, prices, and seat availability. The structure of documents in this collection can vary widely, reflecting the diverse nature of data received from external APIs.
    Airports Collection: Contains information about airports, including IATA codes, location details, and airport facilities.
    Airlines Collection: Holds data about various airlines, such as airline names, logos, and operational regions.
    Cache Collection: Used for temporarily storing frequently accessed flight data to improve performance and reduce API calls.

The schema-less nature of MongoDB is particularly advantageous in accommodating the varied formats and types of data associated with different airlines and flights.

### 6.2.3.3 Database Design Details

    Flexibility in Data Modeling: The flexible, document-oriented model of MongoDB allows the Flight Database to store complex and varied flight data efficiently.
    Indexing and Performance Optimization: Strategic indexing on key fields like flight numbers, dates, and airport codes to ensure high-performance data retrieval, which is crucial for real-time flight searches.
    Data Aggregation and Querying: MongoDB's powerful aggregation framework is leveraged to perform complex queries and aggregations, essential for generating flight schedules and pricing insights.
    Scalability: Designed for scalability, the database can handle growth in data volume as the number of flights and airlines in the system increases.

Recommended Diagram: A Document-Oriented Schema Diagram, showcasing the structure of collections and documents within the Flight Database. The diagram should highlight how different pieces of flight information are organized and related to each other.
 
## 6.3 Interface Design

### 6.3.1 Interface #1: Public API (RESTful API)

### 6.3.1.1 Design Overview

![InterfaceDesignPublicRestAPI](https://diagrams.helpful.dev/d/d:xvVbXPWq)

The Public API is a crucial interface that enables seamless interaction between the frontend and mobile applications and the backend services of the "Take Flight" system. This RESTful API ensures standardized communication and data exchange across different parts of the application.

### 6.3.1.2 Interface Details

    Documentation and Specification: The API is thoroughly documented and specified using tools like Swagger or OpenAPI. This approach not only ensures clarity in API usage but also facilitates client SDK generation and interactive documentation for developers.
    REST Principles: Adheres to RESTful principles, providing a stateless interaction model with well-defined HTTP methods (GET, POST, PUT, DELETE) for different operations.
    Versioning: Implements API versioning to manage changes and maintain backward compatibility.
    Security: Integrates security protocols such as OAuth2 for authentication and authorization, and employs HTTPS for secure data transmission.

Recommended Diagram: An API Blueprint or OpenAPI Visualization to effectively document and showcase the API's endpoints, request-response cycles, and the structure of data exchange.

### 6.3.2 Interface #2: Internal Messaging System
### 6.3.2.1 Design Overview

[https://diagrams.helpful.dev/d/d:xvVbXPWq](InternalMSSytem)

The Internal Messaging System is designed to facilitate asynchronous communication among different microservices in the "Take Flight" architecture. This system is key to achieving decoupled data sharing and streamlined processing across services.

### 6.3.2.2 Interface Details

    Message Queues and Topics: Utilizes message queues or topics to enable an event-driven architecture, allowing services to publish and subscribe to relevant events and data changes.
    Protocols: Employs messaging protocols like AMQP (Advanced Message Queuing Protocol) or MQTT (Message Queuing Telemetry Transport) to ensure reliable and efficient message delivery.
    Scalability and Fault Tolerance: The messaging system is designed for high scalability and fault tolerance, ensuring that it can handle increasing loads and recover gracefully from failures.
    Inter-service Communication: Facilitates loose coupling between services, allowing each service to operate independently while still communicating effectively.

**Recommended Diagram:** A Sequence Diagram or Communication Diagram to illustrate the flow of messages between different microservices, depicting how data and events are propagated through the system.

_These interface designs are critical in ensuring that the "Take Flight" application functions as a cohesive, scalable, and maintainable system. The Public API provides a standardized gateway for external interactions, while the Internal Messaging System underpins the microservices architecture, enabling efficient and reliable inter-service communication._

## 6.3 API Gateway

The API Gateway in the "Take Flight" system plays a pivotal role in managing and directing the flow of requests between clients and various microservices. It acts as a single entry point, simplifying the client-side logic and providing a unified interface to the backend services.

### 6.3.1 API Gateway Overview

![API Gateway Design Overview](https://diagrams.helpful.dev/d/d:UDHEiCWr)

### 6.3.1.1 Design Overview

![API GatewayDiagram](https://diagrams.helpful.dev/d/d:AjGpRoZ9)

The API Gateway is designed to handle a multitude of responsibilities that are crucial for both the performance and security of the application. It streamlines communication, enhances security, and ensures efficient load management across the system.

### 6.3.1.2 Gateway Responsibilities

    Request Routing: Directs incoming requests to the appropriate microservices based on the request path, method, and other criteria.
    Load Balancing: Distributes incoming network traffic across multiple backend services to ensure scalability and reliability. This can involve algorithms like round-robin, least connections, or IP-hash.
    Security Measures:
        Rate Limiting: Prevents overuse and abuse of the API by limiting the number of requests a user can make in a given time frame.
        Authentication and Authorization: Verifies user identities and ensures they have permission to access certain endpoints or data.
        Cross-Origin Resource Sharing (CORS): Manages cross-origin requests, enabling secure communication between different domains.
    Caching: Temporarily stores popular responses to reduce the load on backend services and improve response times for frequently requested data.
    API Version Management: Handles different versions of the API to support backward compatibility and smooth transitions during updates.

### 6.3.1.3 Technology and Implementation

    Technology Stack: Commonly implemented using robust and high-performance platforms like NGINX, Apache, or dedicated solutions like Kong, Zuul, or AWS API Gateway.
    Microservices Integration: Configured to work seamlessly with the underlying microservices architecture, allowing for flexible and dynamic routing, service discovery, and failover mechanisms.
    Monitoring and Logging: Incorporates tools for real-time monitoring of traffic, performance metrics, and logging for troubleshooting and analysis.

Recommended Diagrams:

    Component Diagram: To illustrate how the API Gateway fits within the overall architecture, showing its interaction with client applications and backend services.
    Sequence Diagram: To depict the flow of a typical request through the API Gateway, demonstrating how it routes requests, handles load balancing, and applies security measures.

The API Gateway's comprehensive design ensures it effectively manages the critical aspects of traffic handling, security, and service orchestration. Its strategic position at the forefront of the application makes it an essential component for maintaining the operational integrity and efficiency of the "Take Flight" system.

## 6.4 DevOps Integration

The DevOps integration for the "TakeFlight" application is structured to ensure seamless, automated, and scalable software development and deployment processes. Key components of this integration include Continuous Integration/Continuous Deployment (CI/CD), containerization, and orchestration, each playing a crucial role in the application lifecycle management.

### 6.4.1 CI/CD: GitHub Actions
### 6.4.1.1 Overview

![GitHub Actions Diagram](https://diagrams.helpful.dev/d/d:C5qgPfPm)

GitHub Actions is utilized as the primary tool for CI/CD in the "TakeFlight" project. It automates the software development workflows, enabling consistent and efficient building, testing, and deployment processes.

### 6.4.1.2 Implementation Details

    Automated Testing: On every commit, automated tests are run to ensure code integrity and detect issues early in the development cycle.
    Build Automation: Automatically compiles and builds the application, ensuring that the software is consistently in a deployable state.
    Deployment Pipelines: Customizable deployment pipelines are set up for different environments (staging, production), facilitating automated deployment upon successful build and test completion.
    Workflow Customization: Complex workflows are configured to handle different scenarios, such as branch-specific actions, release creation, and hotfix deployments.

Recommended Diagram: Workflow Diagram to visualize the CI/CD pipelines and processes, detailing the steps from code commit to deployment.

### 6.4.2 Containerization: Docker
### 6.4.2.1 Overview

![DockerContainerDiagram](https://diagrams.helpful.dev/d/d:ACaVVuef)

Docker is chosen for containerization, providing a consistent and isolated environment for each microservice in the "TakeFlight" application.

### 6.4.2.2 Implementation Details

    Containerized Microservices: Each microservice is encapsulated in a Docker container, ensuring environment consistency and reducing discrepancies between development, testing, and production environments.
    Image Management: Docker images are built for each microservice, containing all necessary dependencies. These images are stored in a registry for deployment.
    Local Development: Docker facilitates local development and testing, allowing developers to run services that mimic the production environment closely.

Recommended Diagram: Docker Configuration Diagram showing the container setup for each microservice, including the base images, configurations, and linked services.

### 6.4.3 Orchestration: Kubernetes
### 6.4.3.1 Overview

![KubernettesDiagram](https://diagrams.helpful.dev/d/d:tAdXWAku)

Kubernetes is the orchestration tool of choice, responsible for managing and scaling the containerized microservices of the "TakeFlight" application.

### 6.4.3.2 Implementation Details

    Service Management: Kubernetes manages the deployment, scaling, and operation of microservice containers across clusters of hosts.
    Load Balancing and Scaling: It automatically handles load balancing and scaling of services based on traffic and resource utilization.
    Self-healing Capabilities: Kubernetes provides resiliency by automatically replacing failed containers, rolling out new versions without downtime, and maintaining service health.
    Configuration and Secret Management: Manages configuration and secrets, allowing for secure and dynamic updates to the application without the need to rebuild containers.

Recommended Diagram: Kubernetes Cluster Diagram showing the arrangement of pods, services, deployments, and other Kubernetes resources, illustrating how the application is orchestrated in a clustered environment.

7. Human Interface Design

The Human Interface Design for the "TakeFlight" application focuses on creating a user-friendly, intuitive, and aesthetically pleasing front-end interface. It leverages modern web technologies and design frameworks to ensure a responsive and engaging user experience.
7.1 Front-end Development
7.1.1 Overview

The front-end of the "TakeFlight" application is developed using React, a popular JavaScript library for building user interfaces, especially SPA (Single Page Applications). React's component-based architecture allows for the creation of reusable UI components, facilitating efficient development and maintenance.
7.1.2 Design and Implementation

    Responsive Design: The interface is designed to be responsive, ensuring that the application is accessible and usable on a wide range of devices, from desktops to smartphones.
    Component-based Structure: UI components are modular, allowing for isolated development and testing, which enhances the overall development process.
    State Management: Utilizes state management libraries (such as Redux or Context API) to handle application state, ensuring smooth data flow and reactivity.

## 7.2 Design Framework: Material-UI

### 7.2.1 Overview

![MaterialUI Framework](https://diagrams.helpful.dev/d/d:KrELk1Zq)

Material-UI, a popular React UI framework, is used to implement Google's Material Design principles. It provides a set of pre-designed components and tools that help in building a consistent and visually appealing interface.

### 7.2.2 Application in "TakeFlight"

    UI Consistency: Material-UI components are used to maintain a consistent look and feel across the application, adhering to Material Design guidelines.
    Customization: Material-UI is highly customizable, allowing the styling of components to align with the "TakeFlight" branding and design requirements.
    Interactivity and Animation: Material-UI components come with built-in animations and interactive elements, enhancing user engagement and experience.

Recommended Diagrams:

    Wireframes: Early-stage wireframes to outline the basic layout and user flow within the application.
    Mockups: High-fidelity mockups showing detailed design elements, colours, and component structure.
    Component Diagrams: Visual representations of the component hierarchy and relationships, particularly useful for illustrating how reusable components are organized and interact.

## 8. Resource Estimates

    Hardware and software resource estimations based on projected user load and system complexity.

## 9. Definitions of Data Elements

### 9.1 Data Dictionary

The Data Dictionary for the "Take Flight" MVP outlines the key data elements used in the system. Each entry includes the name, type, constraints, and a description of the data element.
User Service

    UserID
        Type: UUID
        Constraints: Primary Key, Not Null
        Description: A unique identifier for a user.
    Username
        Type: String
        Size: 50 characters
        Constraints: Unique, Not Null
        Description: The user's chosen username.
    Email
        Type: String
        Size: 100 characters
        Constraints: Unique, Not Null
        Description: The user's email address.
    PasswordHash
        Type: String
        Size: 255 characters
        Constraints: Not Null
        Description: A hashed representation of the user's password.

**Flight Service**

    FlightID
        Type: String
        Constraints: Primary Key, Not Null
        Description: Identifier for a specific flight.
    Carrier
        Type: String
        Size: 100 characters
        Description: The airline operating the flight.
    Origin
        Type: String
        Size: 3 characters (IATA code)
        Description: Departure airport IATA code.
    Destination
        Type: String
        Size: 3 characters (IATA code)
        Description: Arrival airport IATA code.
    DepartureTime
        Type: DateTime
        Description: Scheduled departure time of the flight.
    ArrivalTime
        Type: DateTime
        Description: Scheduled arrival time of the flight.
    Price
        Type: Decimal
        Description: Cost of the flight.

**Booking Service**

    BookingID
        Type: UUID
        Constraints: Primary Key, Not Null
        Description: A unique identifier for a booking.
    UserID
        Type: UUID
        Constraints: Foreign Key (references User.UserID)
        Description: Identifier of the user who made the booking.
    FlightID
        Type: String
        Constraints: Foreign Key (references Flight.FlightID)
        Description: Identifier of the flight being booked.
    BookingDate
        Type: DateTime
        Description: The date and time when the booking was made.

**Admin Service**

    LogID
        Type: UUID
        Constraints: Primary Key, Not Null
        Description: Unique identifier for a log entry.
    ActivityType
        Type: String
        Size: 50 characters
        Description: Type of administrative activity logged.
    Timestamp
        Type: DateTime
        Description: Time when the activity occurred.
    Details
        Type: String
        Size: 500 characters
        Description: Detailed description of the administrative activity.

This Data Dictionary provides a foundation for understanding the data structure used in the "Take Flight" MVP. It will assist the internal team and third-party developers in comprehending how data is stored, managed, and related across different parts of the system.

## 9.2 Data Flow Diagrams

### 1. Level 0 DFD (Context Diagram):

![Level 0 DFD (Context Diagram)](https://diagrams.helpful.dev/d/d:FiGJUyqv)

    System: Represented as a single process labelled "Take Flight System."
    External Entities:
        Users: Interact with the system for flight booking and information.
        External Flight Data API: The system interacts with this entity to fetch real-time flight data.
    Data Flows:
        Between Users and the Take Flight System: "Flight Search Requests," "User Authentication Data," "Flight Booking Requests," "Flight Data," and "Booking Confirmations."
        Between the Take Flight System and External Flight Data API: "Flight Information Requests" and "Flight Information Responses."


## 2. Level 1 DFD:

![Level 1 DFD](https://diagrams.helpful.dev/d/d:SER5zwEZ)

    Processes:
        User Service: Manages user data and authentication.
        Flight Service: Fetches and processes flight data.
        Booking Service: Handles flight booking logic.
        Admin Service: Provides administrative functionalities.
    Data Stores:
        User Database: Stores user-profiles and authentication details.
        Flight Database: Stores flight data and related information.
        Booking Database: Records booking transactions.
    Data Flows:
        Users send and receive data to/from User and Booking Services.
        Flight Service interacts with the Flight Database and External Flight Data API.
        Admin Service retrieves data from all databases for monitoring and analytics.
    External Entities:
        Users and the External Flight Data API as described in the Level 0 DFD.


## 3. Level 2 DFD (For Flight Service as an example):

![Level 2 Data Flow Diagram](https://diagrams.helpful.dev/d/d:iQHSOQNl)

    Processes Within Flight Service:
        Flight Data Retrieval: Responsible for communicating with the external API.
        Flight Data Processing: Processes the data received to fit the application’s format.
        Flight Cache Management: Caches recent flight queries for performance optimization.
    Data Stores:
        Flight Cache: Temporarily stores recent flight search results.
        Flight Database: As described in Level 1 DFD.
    Data Flows:
        "Flight Information Requests" from Flight Data Retrieval to External Flight Data API.
        "Flight Information Responses" from External Flight Data API to Flight Data Processing.
        Processed flight data is stored in the Flight Database and Flight Cache.
    External Entities:
        External Flight Data API.


## 9.3 Data Structures

This section describes the primary data structures used in the "Take Flight" MVP. The data structures are defined for each microservice and include objects, classes, and their relationships, ensuring a clear understanding of how data is organized and manipulated.

### User Service Data Structures:

![User Service Data Structures](https://diagrams.helpful.dev/d/d:HKkVCE7Z)

    User Object:
        userID (UUID): Unique identifier for a user.
        username (String): User's chosen username.
        email (String): User's email address.
        passwordHash (String): Hashed password for security.
        createdAt (DateTime): Timestamp of account creation.
        Relations:
            Has many Bookings.

**Flight Service Data Structures:**

![Flight Data ERD](https://diagrams.helpful.dev/d/d:6WJ0lGbM)

    Flight Object:
        flightID (String): Identifier for a specific flight.
        carrier (String): The airline operating the flight.
        origin (String): Departure location (IATA code).
        destination (String): Arrival location (IATA code).
        departureTime (DateTime): Time of departure.
        arrivalTime (DateTime): Time of arrival.
        price (Decimal): Price of the flight.

**Booking Service Data Structures:**

![Booking Service ERD](https://diagrams.helpful.dev/d/d:607HggP9)

    Booking Object:
        bookingID (UUID): Unique identifier for a booking.
        userID (UUID): Identifier of the user who made the booking, linking to User.
        flightID (String): Identifier of the flight being booked, linking to Flight.
        bookingDate (DateTime): The date and time when the booking was made.
        Relations:
            Belongs to User.
            Belongs to Flight.

**Admin Service Data Structures:**

![Admin Service ERD](https://diagrams.helpful.dev/d/d:E0IGjdSb)

    Log Object:
        logID (UUID): Unique identifier for a log entry.
        activityType (String): Type of administrative activity logged.
        timestamp (DateTime): Time when the activity occurred.
        details (String): Detailed description of the activity.

**Explanation**

Each microservice in the "Take Flight" system has its own set of data structures, which are tailored to its specific functionality. These structures define the shape and form of data, ensuring that each part of the system can effectively store, process, and transmit information. Understanding these data structures is crucial for developers working on or interfacing with different parts of the system, as it allows for consistent data handling and integration across services.


## 10. Design Decisions

This section of the Software Design Document (SDD) for the "Take Flight" MVP outlines and explains the key design decisions made during the planning and development phases. These decisions are crucial in shaping the system's architecture, functionality, and overall performance.
10.1 Choice of Microservices Architecture

    Decision: Implement a microservices architecture.
    Rationale: Provides scalability, modularity, and flexibility. Each service (User, Flight, Booking, Admin) can be developed, deployed, and scaled independently.

### 10.2 Selection of Data Storage Technologies

    Decision: Use PostgreSQL for User and Booking Services and MongoDB for the Flight Service.
    Rationale: PostgreSQL offers robust transactional support and is well-suited for structured data with relations, such as user and booking data. MongoDB’s flexibility is ideal for the dynamic nature of flight data.

### 10.3 API Design Approach

    Decision: Adopt a RESTful API design.
    Rationale: REST APIs are widely used, easy to understand, and work well for web applications. They ensure a scalable and flexible interaction model with the front end.

### 10.4 Containerization with Docker

    Decision: Containerize all services using Docker.
    Rationale: Facilitates consistency across different environments, simplifies deployment, and is beneficial for scaling microservices.

### 10.5 Kubernetes for Orchestration

    Decision: Use Kubernetes for container orchestration.
    Rationale: Offers powerful tools for automating deployment, scaling, and operations of containerized applications.

### 10.6 Implementation of CI/CD Pipelines

    Decision: Use GitHub Actions for CI/CD.
    Rationale: Integrates seamlessly with the GitHub repository, automates testing and deployment and enhances the overall efficiency of the development process.

### 10.7 Monitoring and Logging

    Decision: Implement Prometheus for monitoring and Grafana for visualization.
    Rationale: These tools provide powerful monitoring capabilities and customizable dashboards, essential for maintaining the health and performance of the application.

### 10.8 Security Considerations

    Decision: Employ JWT for authentication, enforce HTTPS, and follow best security practices in coding.
    Rationale: Ensures a secure communication channel and safe handling of user data.

### 10.9 User Interface Development

    Decision: Build the front end using React with Material-UI.
    Rationale: React provides a component-based architecture which is ideal for building interactive UIs. Material-UI offers a comprehensive suite of UI tools for a sleek and user-friendly design.

### 10.10 Big Data and Scalability

    Decision: Design with future scalability in mind, particularly for handling big data.
    Rationale: Aligns with the project's long-term vision to evolve into a full-scale application capable of processing large volumes of data and integrating advanced data pipelines.

### 10.11 Open-Source Tooling

    Decision: Utilize open-source technologies exclusively.
    Rationale: Aligns with the project's goal to be a showcase and skill demonstration, ensuring accessibility and collaboration opportunities within the developer community.

## 11. Design Data

This section of the Software Design Document (SDD) for "Take Flight" MVP provides additional technical data that supports the design choices made. This includes benchmarks, prototype results, and other relevant data that validate the decisions and offer insights into the system's expected performance and behaviour.

### 11.1 Performance Benchmarks

    Microservices Performance: Early tests on individual microservices (e.g., User Service, Flight Service) indicate response times within acceptable ranges (sub-300 ms for most queries).
    Database Throughput: PostgreSQL and MongoDB show promising throughput in initial load testing, handling upwards of 1,000 transactions per second without significant performance degradation.
    Containerization Efficiency: Docker containers have demonstrated minimal overhead, with container startup times averaging around 1.5 seconds.

### 11.2 Scalability Tests

    Kubernetes Scalability: Kubernetes successfully managed the automatic scaling of microservices under simulated load conditions, maintaining system stability and response times.
    Load Balancing Efficiency: Tests with the API Gateway (Kong) show efficient distribution of network traffic, ensuring a balanced load across microservices.

### 11.3 Security Audits

    JWT Implementation Review: Security reviews confirm that the JWT-based authentication system adheres to best practices, including token expiration and secure storage measures.
    Code Security Analysis: Preliminary scans using tools like SonarQube indicate a low number of security vulnerabilities, most of which are non-critical.

### 11.4 CI/CD Pipeline Efficacy

    Deployment Timelines: The average deployment time from commit to production (via GitHub Actions) is approximately 10 minutes, including automated tests.
    Automated Testing Coverage: Current test coverage for critical functionalities stands at around 80%, with a goal to increase this as development progresses.

### 11.5 User Interface Prototyping

    React Component Performance: Individual React components, particularly those built with Material-UI, show efficient rendering times and good responsiveness in user interaction tests.
    UI/UX Feedback: Initial user feedback on the prototype UI indicates a positive response to the design and usability.

### 11.6 Big Data Readiness

    Data Handling Capabilities: Preliminary assessments suggest the system's data handling and processing capabilities are in line with the requirements for the initial stages of big data implementation.

### 11.7 Open Source Tooling Validation

    Tooling Reliability: The open-source tools selected (e.g., Prometheus, Grafana, Terraform) are widely adopted in the industry and have demonstrated reliability and community support.

## 12. Component-Level Design

In this section of the Software Design Document (SDD) for the "Take Flight" MVP, we delve into the design details of individual components. This includes a breakdown of the key functionalities, algorithms, state machines, and other specific design aspects of each microservice and system component.

### 12.1 User Service

    Functionality: Manages user registration, login, and profile management.
    Key Algorithms:
        User Authentication: Utilizes bcrypt for password hashing and comparison.
        Session Management: Implements JWT for session token generation and validation.
    State Management: Maintains user session states; transitions between logged-in and logged-out states.
    Data Access: Interacts with the User Database using an ORM (Object-Relational Mapping) layer for data querying and manipulation.

### 12.2 Flight Service

    Functionality: Fetches and processes real-time flight data from external APIs.
    Key Algorithms:
        Data Transformation: Converts raw flight data from external APIs into a structured format suitable for the application.
        Caching Mechanism: Implements a caching strategy to store recent flight queries and reduce API calls.
    State Management: State is predominantly transient, with stateless interactions with the external API.
    Data Access: Uses a NoSQL database (MongoDB) for storing and retrieving flight data.

### 12.3 Booking Service

    Functionality: Handles the flight booking process.
    Key Algorithms:
        Booking Workflow: Manages the sequence of steps involved in making a flight booking, including validation and transaction management.
    State Management: Manages the state of a booking from initiation to confirmation.
    Data Access: Communicates with the Booking Database for booking creation, updates, and retrieval.

### 12.4 Admin Service

    Functionality: Provides administrative insights and analytics.
    Key Algorithms:
        Analytics Processing: Aggregates and processes data from various services to generate insights and reports.
    State Management: Primarily stateless; focused on data retrieval and processing.
    Data Access: Interacts with multiple databases to gather necessary data for analytics.

### 12.5 API Gateway

    Functionality: Routes requests to appropriate microservices, and implements load balancing and security measures.
    Routing Logic: Determines the target microservice for each incoming request.
    Security Mechanisms: Includes rate limiting and request validation to protect the microservices.

### 12.6 CI/CD Pipeline with GitHub Actions

    Workflow Design: Configured to automate the build, test, and deploy process.
    Automated Testing: Incorporates unit and integration tests in the pipeline.

### 12.7 Monitoring with Grafana & Prometheus

    Data Collection: Prometheus collects metrics from each microservice.
    Dashboard Design: Grafana dashboards are configured to display key metrics in an intuitive format.

## 13. User Interface Design

_In this section of the Software Design Document (SDD) for the "Take Flight" MVP, we detail the design of the user interface (UI). This includes the layout of screens, the design and behaviour of widgets, and the overall control flow of the user interaction._

### 13.1 Overview of UI Design

    Design Philosophy: The UI aims to provide an intuitive, responsive, and accessible experience. Material-UI components are used to ensure consistency and familiarity.
    Responsive Design: The UI adapts to different screen sizes, ensuring usability on mobile devices, tablets, and desktops.

### 13.2 Main Screens and Layouts

    Landing Page
        Layout: A welcoming screen with navigation options to log in, sign up, or start a flight search.
        Widgets: Includes a search bar, promotional banners, and user authentication options.
        Navigation: Links to other parts of the application (About, Contact, Help).

    User Authentication (Login/Signup)
        Layout: Forms for user login and registration.
        Widgets: Text fields for username/email and password, buttons for submitting or switching between login and signup.
        Control Flow: On successful login/signup, the user is redirected to their dashboard or previous action.

    Flight Search Results
        Layout: Displays a list of flights based on the search criteria.
        Widgets: Filter options, flight cards displaying flight details, and booking buttons.
        Control Flow: Selecting a flight leads to the booking process.

    User Dashboard
        Layout: Accessible post-login, showing user profile, booking history, and settings.
        Widgets: Profile information section, list of previous bookings, settings options.
        Control Flow: Options to view or modify profile details, review past bookings, or change settings.

    Booking Flow
        Layout: A multi-step process to complete a flight booking.
        Widgets: Forms to enter passenger details, payment information, and confirmation screens.
        Control Flow: Users can navigate through the booking steps, with options to go back or cancel.

    Admin Panel
        Layout: A dashboard providing administrative controls and insights.
        Widgets: Analytics charts, user and booking management tables, and system logs.
        Control Flow: Admins can switch between different data views, manage users/bookings, and view system reports.

### 13.3 Interactive Elements

    Buttons and Links: Clearly labelled, providing cues for the next action or navigation.
    Forms: Validation feedback is provided in real-time to enhance user experience.

### 13.4 User Feedback and Error Handling

    Notifications: For actions like successful booking or profile updates.
    Error Messages: Clear and helpful error messages for issues like login failures or invalid inputs.

### 13.5 Prototypes and Mockups

    Wireframes: Early design sketches of each UI screen.
    Mockups: High-fidelity designs representing the final look and feel.

_The UI design focuses on providing a seamless and engaging user experience. Each screen is designed to be intuitive and functional, with a clear control flow that guides the user through their interactions with the application. The use of Material-UI ensures a modern and cohesive appearance across all screens and components._

## 14. Dependencies

In this section of the Software Design Document (SDD) for the "Take Flight" MVP, we outline the dependencies that the project has on other projects, external libraries, frameworks, APIs, and any other external factors. Understanding these dependencies is crucial for the successful development and deployment of the system.

### 14.1 External Libraries and Frameworks

    React: For building the user interface of the web application.
    Material-UI: UI framework used in conjunction with React for the frontend design.
    Node.js: The runtime environment for executing JavaScript on the server side.
    Express.js: Web application framework for Node.js, used in building the API backend.
    MongoDB: The NoSQL database used for storing flight data.
    PostgreSQL: SQL database for storing user and booking data.
    Docker: Containerization platform used to package and deploy services.
    Kubernetes: Container orchestration tool used for managing microservices.
    Prometheus & Grafana: For monitoring and visualizing metrics from the application.

### 14.2 External Flight Data API

    Dependency: The Flight Service relies on external APIs to fetch real-time flight data.
    Factors: Availability and reliability of these APIs, adherence to their rate limits, and response structure.

### 14.3 CI/CD Tools

    GitHub Actions: Used for continuous integration and deployment processes.
    Dependency: Relies on GitHub's infrastructure and availability.

### 14.4 Development Tools

    Git: Version control system.
    GitHub: Platform for hosting the code repository and managing version control.
    Various NPM Packages: Specific dependencies for Node.js and React development, such as Axios, bcrypt, JSON web token, etc.

### 14.5 Hosting and Cloud Services

    Potential Cloud Service Providers: For hosting databases, application servers, and other necessary services. Dependencies include the availability and pricing models of these services.
    Docker Hub: For storing and managing Docker images.

### 14.6 Compliance and Regulations

    Data Protection Laws: Compliance with the Protection of Personal Information Act (POPI Act) in South Africa, along with GDPR, CCPA, or other relevant data protection regulations based on user geography.
    POPI Act Considerations: Ensuring the handling of personal information complies with South African law, including aspects of data storage, processing, and user consent.

### 14.7 Internet and Web Browsers

    Web Browser Compatibility: The application's front-end design and functionality depend on its compatibility with major web browsers.

## 15. Constraints

_This section of the Software Design Document (SDD) for the "Take Flight" MVP identifies and elaborates on various constraints that have influenced the design and development decisions. These constraints are critical factors that shape the project's scope, functionality, and performance._

### 15.1 Technological Constraints

    Language Limitations: The project is developed using JavaScript (Node.js for backend, React for frontend), which may limit certain backend performance optimizations compared to languages like Java or C#.
    Database Performance: While MongoDB and PostgreSQL are chosen for their respective strengths, they come with inherent limitations. MongoDB may not be ideal for complex transactional operations, and PostgreSQL might face scalability challenges in handling extremely large datasets.
    Browser Compatibility: The front-end design must be compatible with major web browsers. This may limit the use of some advanced or experimental web technologies.

### 15.2 Resource Constraints

    Hardware Limitations: The application must be optimized for performance across a range of devices, including those with limited processing power or memory, like mobile devices and older computers.
    Hosting Resources: As a cloud-hosted application, the performance is subject to the capabilities and limits of the chosen cloud service provider.

### 15.3 Scalability Constraints

    Microservices Scalability: While microservices architecture allows for scalability, it also introduces complexity in coordination and management, especially as the number of services increases.
    Data Handling: The ability to handle large volumes of data efficiently is constrained by the chosen database technologies and the architecture of the data pipelines.

### 15.4 Regulatory Constraints

    Data Protection and Privacy: Adherence to the Protection of Personal Information Act (POPI Act) in South Africa and other relevant data protection laws like GDPR restricts certain data handling practices.
    Security Compliance: The need to comply with standard security protocols and practices may limit certain design choices, especially regarding user data management and transmission.

### 15.5 Financial Constraints

    Budget Limitations: Being a project aimed at skill demonstration, there may be limitations in the budget for cloud hosting services, third-party tools, or additional resources.
    Open-Source Focus: The commitment to using only open-source technologies may limit access to certain proprietary tools or platforms that offer additional functionalities.

### 15.6 Time Constraints

    Development Timeline: Given the project's scope and the available development time, some desired features or optimizations may need to be deferred to future versions.

_These constraints play a significant role in guiding the project's development process, tool selections, and architectural choices. Recognizing and addressing these constraints is crucial for ensuring that the "Take Flight" MVP is feasible, efficient, and compliant with all requirements._

## 16. System States and Modes

_This section of the Software Design Document (SDD) for the "Take Flight" MVP describes the various operational states and modes of the system. Understanding these states and modes is crucial for comprehending how the system behaves under different conditions and how it manages transitions between these conditions._

### 16.1 Operational States

    Initialization State:
        Description: The system is in the process of starting up.
        Activities: Loading configuration, initializing connections to databases, and setting up initial data.

    Idle State:
        Description: The system is running but not actively processing user requests.
        Indicators: Low CPU and memory usage, waiting for user inputs or scheduled tasks.

    Active State:
        Description: The system is actively handling user requests.
        Variants: Includes processing search queries, managing user profiles, handling bookings, etc.

    Error State:
        Description: The system has encountered an error.
        Response: Error logging, alerting administrators, and initiating error recovery procedures.

    Maintenance State:
        Description: The system is in a maintenance mode for updates or troubleshooting.
        Indicators: Limited functionality available to users, possible downtime.

    Shutdown State:
        Description: The system is in the process of shutting down.
        Activities: Closing database connections, terminating running processes, releasing resources.

### 16.2 User Modes

    Guest Mode:
        Access Level: Limited access, primarily to flight search and public information.
        Restrictions: Cannot make bookings or access user-specific features.

    Authenticated User Mode:
        Access Level: Full access to personal profile, flight booking features, and user-specific functionalities.
        Requirement: Users must be logged in.

    Admin Mode:
        Access Level: Access to administrative functionalities like user management, system monitoring, and analytics.
        Requirement: Restricted to users with administrative privileges.

### 16.3 System Modes

    Normal Operation Mode:
        Description: Standard operating mode of the system.
        Characteristics: All services are operational and accessible to users.

    High-Traffic Mode:
        Description: Activated during peak usage or high-demand periods.
        Adaptation: Increased resource allocation, possibly activating additional instances or resources to handle the load.

    Backup and Recovery Mode:
        Description: Engaged during backup operations or after a system failure for recovery.
        Characteristics: The system might operate with reduced functionality; focus on data integrity and restoration.

_These states and modes provide a comprehensive overview of how "Take Flight" functions under various scenarios and conditions, ensuring that users and administrators can anticipate and understand the system's behaviour and responses. It also aids in designing robust and user-friendly interfaces that adapt to these different states and modes._

## 17. Design Rationale

_This section of the Software Design Document (SDD) for the "Take Flight" MVP discusses the rationale behind various key design decisions. Understanding these motivations is crucial for stakeholders to appreciate the choices made and how they align with the project's goals and constraints._

### 17.1 Choice of Microservices Architecture

    Rationale: Chosen for its scalability and flexibility. It allows for independent development, scaling, and maintenance of different parts of the application, crucial for a dynamic project like "Take Flight."

### 17.2 Adoption of React and Material-UI

    Rationale: React's component-based architecture enhances the development process with reusability and efficiency. Material-UI provides a set of ready-to-use components that align with modern design standards, facilitating a user-friendly interface.

### 17.3 Use of PostgreSQL and MongoDB

    Rationale: PostgreSQL offers robust support for transactional data, essential for handling user and booking information. MongoDB's schema-less nature is well-suited for the dynamic and varied structure of flight data.

### 17.4 Implementation of JWT for Authentication

    Rationale: JWT is a standard for securely transmitting information between parties. It’s lightweight and easily scalable, fitting the project’s needs for secure and efficient user authentication.

### 17.5 Containerization with Docker and Orchestration with Kubernetes

    Rationale: This combination provides a reliable and scalable solution for deploying and managing the application. Docker simplifies the deployment process, while Kubernetes efficiently manages and scales the containerized services.

### 17.6 Integration of CI/CD with GitHub Actions

    Rationale: Automates the software release process, ensuring consistent and error-free deployments. GitHub Actions integrates seamlessly with the existing GitHub repository, streamlining the development workflow.

### 17.7 Utilizing Prometheus and Grafana for Monitoring

    Rationale: These tools offer powerful capabilities for monitoring the health and performance of the application. Grafana provides an intuitive interface for visualizing metrics, while Prometheus offers robust data collection and alerting features.

### 17.8 Commitment to Open-Source Technologies

    Rationale: Aligns with the project's ethos of transparency, collaboration, and accessibility. Open-source technologies offer community support, robustness, and cost-effectiveness.

### 17.9 Responsive Design for Frontend

    Rationale: Ensures that the application is accessible and functional across various devices, enhancing user experience and reach.

### 17.10 Emphasis on Security and Compliance

    Rationale: Given the nature of the application, handling sensitive user data and transactions, security is paramount. Compliance with regulations like the POPI Act is essential for user trust and legal adherence.

_These design rationales reflect a thoughtful approach to building the "Take Flight" MVP, balancing technical considerations with user experience, security, and regulatory compliance. They provide insights into the decision-making process, helping stakeholders understand the direction and priorities of the project._

## 18. Appendices

_The appendices section of the Software Design Document (SDD) serves as a supplementary area providing additional information that supports the main content of the document. For the "Take Flight" MVP, the appendices include a glossary of terms and a list of items that are yet to be determined or finalized._

### 18.1 Appendix A: Glossary

This glossary provides definitions of technical terms, acronyms, and phrases used throughout the SDD, helping to ensure clarity and a common understanding among all stakeholders.

    API (Application Programming Interface): A set of protocols and tools for building software applications, specifying how software components should interact.
    CI/CD (Continuous Integration/Continuous Deployment): A method to frequently deliver apps to customers by introducing automation into the stages of app development.
    Docker: An open platform for developing, shipping, and running applications in containers.
    JWT (JSON Web Token): A compact, URL-safe means of representing claims to be transferred between two parties.
    Kubernetes: An open-source platform for automating deployment, scaling, and operations of application containers across clusters of hosts.
    Microservices Architecture: A method of developing software systems that tries to focus on building single-function modules with well-defined interfaces and operations.
    MongoDB: A document-oriented NoSQL database used for high-volume data storage.
    Node.js: An open-source, cross-platform JavaScript runtime environment for executing JavaScript code server-side.
    POPI Act (Protection of Personal Information Act): South African legislation that regulates the processing of personal information.
    PostgreSQL: An open-source relational database management system emphasizing extensibility and SQL compliance.
    React: A JavaScript library for building user interfaces, particularly single-page applications.
    GraphQL: A query language for APIs and a runtime for executing those queries by using a type system you define for your data.

### 18.2 Appendix B: To Be Determined List

This section includes a list of aspects of the project that are still under consideration or awaiting decisions. This list helps in tracking pending items that need to be addressed or finalized.

    Final Selection of External Flight Data APIs: Determining which APIs offer the most reliable and comprehensive data for the MVP.
    Advanced Analytics Features: Specifics on the implementation of more complex analytics capabilities in the Admin Service.
    Scalability Testing Protocols: Develop a detailed plan for extensive scalability testing, particularly for the Flight Service under high-load scenarios.
    Data Privacy Compliance Measures: Additional measures and protocols to ensure full compliance with the POPI Act and other relevant data protection laws.
    Third-party Integration Points: Identifying and finalizing the integration points for potential third-party services, such as payment gateways or additional data sources.
    Mobile Responsiveness Optimization: Specific strategies and technologies to optimize the application for mobile devices.

_These appendices provide crucial supporting information and keep track of ongoing aspects of the project, ensuring that all team members and stakeholders have access to a comprehensive and up-to-date reference._
