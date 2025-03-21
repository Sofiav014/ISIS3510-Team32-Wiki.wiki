# Introduction
This page gathers all the work done during Sprint 2 into a written report.

# Table of Contents

# 1. Business Questions

The following table contains all the business questions that were implemented in this sprint, with their respective type, rationale, and the view in which they were implemented. Notice the questions are a subset of those presented in the [Sprint 1 Deliverable](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-1#6-business-questions).

| # | Business Question | Type | Rationale | View where it was implemented |
| - | ----------------- | ---- | --------- | ----------------------------- |
| 1 | What sports venue gets booked the most?
| 2 | What sports is the user booking more often?
| 3 | What is the most popular venue based on ratings?
| 4 | 
| 5 |
| 6 |

# 2. Analytics Pipeline

# 3. Architectural Design

## 3.1. Technology Stack Overview
![Technology Stack Overview](https://github.com/user-attachments/assets/69b59dd6-ca53-4e23-a9fb-08a69cd6235d)

The mobile app project leverages a diverse set of technologies to ensure a high-performance, cross-platform experience, supported by robust backend services and third-party integrations.

**1. Frontend:**

* Flutter (Android-specific): Flutter is used for developing the Android version of the app, leveraging its widget-based architecture to create a reactive and dynamic UI. The language used in Flutter is Dart, which allows for cross-platform development and future expansion or modification.
* Kotlin (Android-specific): For the Android version, Kotlin is utilized to provide native performance and platform-specific features, ensuring the app delivers an optimal experience for Android users. Kotlin is a concise, type-safe programming language that's fully interoperable with Java and supported as an official language for Android development by Google.

**2. Backend Services:**

* Firebase: Core services from Firebase power key app functionalities, including:

   * Firebase Authentication: Provides secure user authentication, allowing users to register and log in via email and password.
   * Firebase Storage: Handles the storage of images and other files uploaded by users for product listings.
   * Firebase Firestore: Provides a scalable NoSQL cloud database for storing and syncing user data, product details, and interactions across client apps. Firestore offers real-time listeners, offline support, and structured data organization through collections and documents, enabling efficient queries and dynamic updates without delays.

**3. Analytics:**

* Custom Analytics Pipeline: The analytics pipeline tracks key user metrics, crashes, and engagement data, providing valuable insights that help answer business questions. These insights drive data-informed improvements, feature optimizations, and enhance decision-making processes for future development.

## 3.2 Component Diagram

![components](https://github.com/user-attachments/assets/7e06a4ec-b89b-42e5-9d3b-4dac8a0a553a)

The diagram above is a UML components diagram for both applications. Recall, a component is an independent and self-contained unit of a system that performs a specific function. In this architecture, the Flutter Mobile Application and Kotlin Mobile Application serve as the client-side components, each communicating with Firebase services. Firebase components include the Firestore Database for storing structured data, Firebase Storage for managing venues images, and Firebase Authentication for securing user access.







## 3.3 Flutter

### 3.3.1. High-Level Architecture Diagram

![mvvm](https://github.com/user-attachments/assets/b9b369e1-8eee-4f74-b6c8-1bb28bb8f04e)

The Flutter application shown in the diagram implements the MVVM (Model-View-ViewModel) architecture pattern, with integration of the BLoC (Business Logic Component) pattern for managing business logic. This architectural approach creates clear separation between the presentation layer and data handling.

In this architecture:

* The View layer consists of Flutter Widgets (UI Components) that the user directly interacts with, sending UI events to the ViewModel and receiving data updates.
* The ViewModel layer serves as the intermediary that processes UI events from the View and communicates with the Model. It contains a BLoC component for managing complex business logic and state.
* The Model layer handles core data operations and connects to Firebase services, including Cloud Storage for files, Cloud Firestore for database operations, and Firebase Authentication for user management.

Data flows bidirectionally through the system - UI events travel from View to ViewModel, the ViewModel processes logic and communicates with the Model, and data updates flow back through the system via callbacks and property change events.
This architecture promotes code modularity, testability, and maintainability by clearly defining responsibilities and communication channels between components.

![image](https://github.com/user-attachments/assets/11d12e09-4aeb-4109-8314-79c27cc09712)

### 3.3.2.



# 4. Implemented Features

# 5. Ethics Video

