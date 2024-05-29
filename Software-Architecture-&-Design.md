This section outlines the architectural design and layered structure of the web application, providing an overview of the components and their interactions. The architecture follows a modular approach, separating concerns into distinct layers for improved maintainability, scalability, and flexibility.

# Architecture

<img width="991" alt="Archtichture" src="https://github.com/hansilverl/M-Haderech/assets/80597930/e50a6fdc-8a8b-42eb-99e1-bd117f63d711">

- ### Client Layer

  The Client Layer encompasses the user interfaces and client-side components that interact with the application. This layer includes desktop and mobile browsers, catering to a wide range of devices and platforms. Users, whether guests or registered, interact with the application through this layer, accessing features such as filling out questionnaires, viewing questionnaire history (for registered users), and potentially making donations.

- ### Access Layer

  The Access Layer acts as an intermediary between the Client Layer and the Service Layer. It handles the communication between the client-side components and the application's core functionality. This layer is responsible for routing requests, enforcing access controls, and ensuring secure data transmission.

- ### Service Layer

  The Service Layer encapsulates the application's business logic and core functionalities. It processes requests from the Access Layer and interacts with the Database Layer to retrieve or persist data as needed. The Service Layer includes modules for various features, such as:

  - **Fill Questionnaire**: Handles the logic for presenting questionnaires to users, calculating scores, and saving responses.
  - **View Questionnaire History**: Manages the retrieval and display of completed questionnaire history and scores for registered users.
  - **User Management**: Handles user authentication, registration, and account management functionalities.
  - **Content Management**: Provides interfaces for admins to manage and update website content, such as posts or information pages.
  - **Donation Management**: Facilitates the donation process, including payment processing and record-keeping.
  - **Questionnaire Management**: Allows admins to create, modify, and remove questionnaires, as well as generate statistical reports based on questionnaire data.

- ### Database Layer

  The Database Layer is responsible for persisting and retrieving data for the application. In this architecture, Firebase is utilized as the database solution. This layer interacts with the Service Layer to store and retrieve data as required by the various application functionalities, such as user accounts, questionnaire responses, donation records, and content management data.

  The layered architecture promotes separation of concerns, enhancing code organization, maintainability, and testability. Each layer has a well-defined responsibility, and changes within one layer have minimal impact on the others, facilitating future modifications and enhancements. Additionally, this architecture supports scalability, as individual layers can be scaled independently based on resource demands or performance requirements.
