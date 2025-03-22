# Introduction
This page gathers all the work done during Sprint 2 into a written report.

# Table of Contents

# 1. Business Questions

The following table contains all the business questions that were implemented in this sprint, with their respective type, rationale, and the view in which they were implemented. Notice the questions are a subset of those presented in the [Sprint 1 Deliverable](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-1#6-business-questions).

| # | Business Question | Type | Rationale | View where it was implemented |
| - | ----------------- | ---- | --------- | ----------------------------- |
| 1 | What sports venue gets booked the most? | Type 2 | Understanding the top-rated venue helps highlight quality standards and user preferences. This insight can be used to promote highly-rated venues, , and encourage lower-rated venues to improve their services. Additionally, showcasing top venues can enhance user trust and engagement with the platform. | Home View / Analytics Dashboard | 
| 2 | What sports is the user booking more often? | Type 2 | Understanding which sports are most popular helps optimize resources, improve app recommendations, and offer targeted promotions for trending sports. This can also assist in forming strategic partnerships with relevant sports clubs or equipment providers. | Home View / Analytics Dashboard| 
| 3 | What is the most popular venue based on ratings? | Type 2 | Identifying the most popular venues provides insights into user preferences and venue quality. This information can be leveraged to negotiate exclusive deals, prioritize app promotions, and improve user satisfaction by highlighting highly-rated venues. | Home View / Analytics Dashboard | 
| 4 | What types of crashes are most common during runtime? | Type 1  | This question can help us identify possible problems in the code and it can aid the team in keeping the code clean. | Analytics Dashboard |
| 5 | What percentage of users have at least one liked venue? | Type 3 |Helps us identify whether the users are interacting with the liking feature, thus defining its relevance. | Analytics Dashboard |
| 6 | What is the most popular sport among users, categorized by demographics? | Type 4 | This would help identify user behavior patterns, which are essential for optimizing the user experience. | Analytics Dashboard |

# 2. Analytics Pipeline

The analytics pipeline is designed to clearly define each stage that contributes to the visualization of key business questions. To achieve this, the pipeline is structured into the following six distinct steps:

**1. Data Source and 2. Data ingestion**
The initial stage of the pipeline involves collecting data from this primary source:

* Users Data: Captures user interactions, demographic details, list of bookings and preferences, which are essential for understanding behavior such as preferred sports and interaction timings.


**3. Data Integration**

Process:

* Formats the ingested data into JSON, conforming to the Firebase schema.
* This includes adding fields that capture relevant metrics (e.g., booking counts, venue ratings, liked status) and tagging data with timestamps for interaction analysis.

**4. Data Storage**

The pipeline utilizes two core Firebase services for data storage:

* Cloud Firestore (NoSQL): This database stores users and listings data in a NoSQL structure.
* Firebase Storage: This service is used for storing larger objects like images of the venues or images of the sports that are associated with the data.

**5. Data Computation**

Querying & Aggregation:

* Leverages the Firebase REST API to run targeted queries that filter, aggregate, and compute data points.
* This stage performs calculations such as counting bookings, determining peak interaction periods, and computing the percentage of users who have liked at least one venue.

**6. Presentation**

The final stage of the pipeline is the presentation layer. Here, the processed data is visualized using Power BI.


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

![mvvm](https://github.com/user-attachments/assets/3b43d142-0442-4978-8192-effe3ee89598)


The Flutter application shown in the diagram implements the MVVM (Model-View-ViewModel) architecture pattern, with integration of the BLoC (Business Logic Component) pattern for managing business logic. This architectural approach creates clear separation between the presentation layer and data handling.

In this architecture:

* The View layer consists of Flutter Widgets (UI Components) that the user directly interacts with, sending UI events to the ViewModel and receiving data updates.
* The ViewModel layer serves as the intermediary that processes UI events from the View and communicates with the Model. It contains a BLoC component for managing complex business logic and state.
* The Model layer handles core data operations and connects to Firebase services, including Cloud Storage for files, Cloud Firestore for database operations, and Firebase Authentication for user management.

Data flows bidirectionally through the system - UI events travel from View to ViewModel, the ViewModel processes logic and communicates with the Model, and data updates flow back through the system via callbacks and property change events.
This architecture promotes code modularity, testability, and maintainability by clearly defining responsibilities and communication channels between components.

![image](https://github.com/user-attachments/assets/11d12e09-4aeb-4109-8314-79c27cc09712)

### 3.3.2. Factory Pattern
Factory Pattern
The Factory Pattern is a creational design pattern used to create objects without exposing the instantiation logic to the client. In the Flutter repository, this pattern is implemented in all the Model classes (`sport_model`, `booking_model`, `user_model` and `venue_model`).

**Implementation:** 

The Model class provides two factory constructors:

* Model.fromJson() - Creates a Model instance from a JSON map
* Model.fromFirestore() - Creates a Model instance from a Firestore document snapshot

**Example:**

```dart
import 'package:cloud_firestore/cloud_firestore.dart';

class SportModel {
  final String id;
  final String name;
  final String logo;

  SportModel({required this.id, required this.name, required this.logo});

  factory SportModel.fromJson(Map<String, dynamic> json) {
    return SportModel(
      id: json['id'] ?? '',
      name: json['name'] ?? '',
      logo: json['logo'] ?? '',
    );
  }

  factory SportModel.fromFirestore(
    DocumentSnapshot<Map<String, dynamic>> snapshot,
    SnapshotOptions? options,
  ) {
    return SportModel(
      id: snapshot.id,
      name: snapshot['name'] ?? '',
      logo: snapshot['logo'] ?? '',
    );
  }

  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'name': name,
      'logo': logo,
    };
  }

  Map<String, dynamic> toFirestore() {
    return toJson();
  }
}

```

When fetching data from Firestore, documents can be directly converted to models using `SportModel.fromFirestore(documentSnapshot, null)` instead of manually extracting each field. Similarly, when dealing with JSON data, `SportModel.fromJson(jsonMap)` handles the conversion.

**Why:** 

The Factory Pattern is used to abstract the object creation process, allowing the same model to be instantiated from different data sources (JSON, Firestore) while maintaining clean, reusable code. This approach centralizes the creation logic, making it easier to modify how objects are constructed without changing the client code that uses these models.

**Benefits:** 

This implementation provides a consistent way to create objects regardless of data source, reduces duplicate code, and makes the application more maintainable as data structure changes only need to be updated in one place. The consistent application of this pattern across all models ensures a uniform approach to data handling throughout the application.

### 3.3.3. Singleton Pattern


The Singleton Pattern is a creational design pattern that ensures a class has only one instance while providing a global point of access to this instance. In the Flutter repository, this pattern is implemented in the FirebaseService class to manage Firebase service connections.

**Implementation:** 

The FirebaseService class uses several key techniques to ensure the singleton behavior:

* A private constructor `FirebaseService._privateConstructor()` that prevents external instantiation
* A static final instance `_instance` created with the private constructor
* A public static getter `instance` that provides access to the singleton
* Encapsulated Firebase services (`_firebaseAuth`, `_firebaseFirestore`, `_storage`) with public getters

```dart
import 'package:firebase_auth/firebase_auth.dart';
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:firebase_storage/firebase_storage.dart';

class FirebaseService {

  FirebaseService._privateConstructor();

  // Singleton instance
  static final FirebaseService _instance =
      FirebaseService._privateConstructor();

  // Public accessor for the singleton instance
  static FirebaseService get instance => _instance;

  // Firebase services as instance variables
  final FirebaseAuth _firebaseAuth = FirebaseAuth.instance;
  final FirebaseFirestore _firebaseFirestore = FirebaseFirestore.instance;
  final FirebaseStorage _storage = FirebaseStorage.instance;

  // Public getters
  FirebaseAuth get auth => _firebaseAuth;
  FirebaseFirestore get firestore => _firebaseFirestore;
  FirebaseStorage get storage => _storage;

}
```

**Example:**

Any component in the application can access Firebase services using `FirebaseService.instance.auth` or `FirebaseService.instance.firestore` without creating new connections to Firebase.

```dart
class HomeRepository{
  final FirebaseFirestore _firestore = FirebaseService.instance.firestore;

  ...
}
```


**Why:** 

The Singleton Pattern is used to centralize and manage Firebase service connections. This prevents multiple unnecessary connections to Firebase services and provides a single source of truth for all Firebase interactions in the application.

**Benefits:**

This implementation ensures efficient resource usage by maintaining only one connection to each Firebase service, centralizes Firebase configuration, and simplifies access to Firebase functionality throughout the application. It also makes testing easier by providing a single point for mocking Firebase services.

### 3.3.4. Repository Pattern

The Repository Pattern is an architectural design pattern that abstracts data access logic behind repository classes. It separates the business logic from the data layer by providing a dedicated class to handle interactions with data sources like Firebase Firestore.

**Implementation:**

A repository class handles:

* Firebase Interaction: Connecting to Firebase services (e.g., Firestore) to perform queries or data operations.
* Data Transformation: Converting raw data (often JSON) into application-specific models.
* Error Management: Handling exceptions from Firebase and providing a consistent error strategy.

**Example:**

Components in the application can now access venue data without needing to understand the specifics of the underlying data storage. For example, a view model or service might call getVenuesBySportId on the VenueRepository to retrieve the necessary data:

```dart
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:isis3510_team32_flutter/models/venue_model.dart';

class VenueRepository {
  final FirebaseFirestore _firestore = FirebaseService.instance.firestore;

  Future<List<VenueModel>> getVenuesBySportId(String sportName) async {
    try {
      QuerySnapshot querySnapshot = await _firestore
          .collection('venues')
          .where('sport.name', isEqualTo: sportName)
          .get();

      return querySnapshot.docs.map((doc) {
        return VenueModel.fromJson(doc.data() as Map<String, dynamic>);
      }).toList();
    } catch (e) {
      print('Error fetching venues: $e');
      return []; // Handle errors appropriately
    }
  }
}
```

## 3.4 Kotlin 
The Kotlin application, just as the flutter one, implements the MVVM (Model-View-ViewModel) architecture pattern. This architectural approach creates clear separation between the presentation layer and data handling that lets us distinguish between de database connections and the pure frontend.

### 3.4.1 MVVM
In this architecture:

* The View layer consists of xml files with whcihc the user interacts with. This layer connects directly with the viewModels through the ui components.
* The ViewModel layer serves as the intermediary that processes UI events from the View and communicates with the Model. It is represented by the folder named viewmodel that contains different kt files.
* The Model layer handles core data operations and connects to Firebase services, including Cloud Storage for files, Cloud Firestore for database operations, and Firebase Authentication for user management. This is represented in the data folder which contains the models and repositories.

Data flows bidirectionally through the system - UI events travel from View to ViewModel, the ViewModel processes logic and communicates with the Model, and data updates flow back through the system via callbacks and property change events.
This architecture promotes code modularity, testability, and maintainability by clearly defining responsibilities and communication channels between components.

### 3.4.2 Repository Pattern

The Repository Pattern is a design pattern that abstracts the data layer, allowing the rest of the app (usually the UI or business logic) to access data without worrying about where it comes from (e.g., database, API, etc.).

It helps:
- Centralize data logic
- Promote separation of concerns
- Improve testability and maintainability

In our project, we can see the Repository Pattern in action primarily in the repositories directory.
This follows the repository pattern by:
1. Encapsulation of Data Access, so sll Firebase logic is hidden inside the repositories.
2. Decoupling, the viewModels do not have to worry about how the databse is managed
3. Reusability, if the app changes from Firebase to another backend, you only update the repository layer—not the entire app.

For example in: INSERT PICTURE OF REPOSITORY DIRECTORY AND CODE

### 3.4.3 Service Adapter

### 3.4.4 View Holder

### 3.4.5 Factory

### 3.4.6 Singleton

### 3.4.7 Observer

# 4. Implemented Features

# 5. Ethics Video

