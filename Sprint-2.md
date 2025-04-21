# Introduction
This page gathers all the work done during Sprint 2 into a written report.

# Table of Contents

* [1. Business Questions](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#1-business-questions)
* [2. Analytics Pipeline](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#2-analytics-pipeline)
   * [1. Data Source and 2. Data ingestion](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#1-data-source-and-2-data-ingestion)
   * [3. Data Integration](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#3-data-integration)
   * [4. Data Storage](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#4-data-storage)
   * [5. Data Computation](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#5-data-computation)
   * [6. Presentation](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#6-presentation)
     * [Dashboard](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#dashboard)
* [3. Architectural Design](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#3-architectural-design)
   * [3.1. Technology Stack Overview](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#31-technology-stack-overview)
   * [3.2 Component Diagram](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#32-component-diagram)
   * [3.3 Flutter](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#33-flutter)
     * [3.3.1. High-Level Architecture Diagram](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#331-high-level-architecture-diagram)
     * [3.3.2. Adapter Pattern](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#332-adapter-pattern)
     * [3.3.3. Singleton Pattern](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#333-singleton-pattern)
     * [3.3.4. Repository Pattern](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#334-repository-pattern)
   * [3.4 Kotlin](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#34-kotlin)
     * [3.4.1 High-Level Architecture Diagram](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#341-high-level-architecture-diagram)
     * [3.4.2 Factory Pattern](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#342-factory-pattern)
     * [3.4.3 Singleton Pattern](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#343-singleton-pattern)
     * [3.4.4 Repository Pattern](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#344-repository-pattern)
* [4. Implemented Features](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#4-implemented-features)
* [5. Ethics Video](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#5-ethics-video)



# 1. Business Questions

The following table contains all the business questions that were implemented in this sprint, with their respective type, rationale, and the view in which they were implemented. Notice the questions are a subset of those presented in the [Sprint 1 Deliverable](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-1#6-business-questions).

| # | Business Question | Type | Rationale | View where it was implemented | By whom? |
| - | ----------------- | ---- | --------- | ----------------------------- | -------- |
| 1 | What sports venue gets booked the most? | Type 2 | Understanding the top-rated venue helps highlight quality standards and user preferences. This insight can be used to promote highly-rated venues, , and encourage lower-rated venues to improve their services. Additionally, showcasing top venues can enhance user trust and engagement with the platform. | Home View / Analytics Dashboard | Ana Sofía Padilla |
| 2 | What sports is the user booking more often? | Type 2 | Understanding which sports are most popular helps optimize resources, improve app recommendations, and offer targeted promotions for trending sports. This can also assist in forming strategic partnerships with relevant sports clubs or equipment providers. | Home View / Analytics Dashboard| Leidy Lozano|
| 3 | What is the most popular venue based on ratings? | Type 2 | Identifying the most popular venues provides insights into user preferences and venue quality. This information can be leveraged to negotiate exclusive deals, prioritize app promotions, and improve user satisfaction by highlighting highly-rated venues. | Home View / Analytics Dashboard | Sergio Oliveros |
| 4 | What types of crashes are most common during runtime? | Type 1  | This question can help us identify possible problems in the code and it can aid the team in keeping the code clean. | Analytics Dashboard | Nicolás Saavedra |
| 5 | What percentage of users have at least one liked venue? | Type 3 |Helps us identify whether the users are interacting with the liking feature, thus defining its relevance. | Analytics Dashboard | Wyo Hann Chu|
| 6 | What is the most popular sport among users, categorized by demographics? | Type 4 | This would help identify user behavior patterns, which are essential for optimizing the user experience. | Analytics Dashboard | Sofía Velasquez |

# 2. Analytics Pipeline

The analytics pipeline is designed to clearly define each stage that contributes to the visualization of key business questions. To achieve this, the pipeline is structured into the following six distinct steps:

## **1. Data Source and 2. Data ingestion**
The initial stage of the pipeline involves collecting data from this primary source:

* Users Data: Captures user interactions, demographic details, list of bookings and preferences, which are essential for understanding behavior such as preferred sports and interaction timings.


## **3. Data Integration**

Process:

* Formats the ingested data into JSON, conforming to the Firebase schema.
* This includes adding fields that capture relevant metrics (e.g., booking counts, venue ratings, liked status) and tagging data with timestamps for interaction analysis.

## **4. Data Storage**

The pipeline utilizes two core Firebase services for data storage:

* Cloud Firestore (NoSQL): This database stores users and listings data in a NoSQL structure.
* Firebase Storage: This service is used for storing larger objects like images of the venues or images of the sports that are associated with the data.

## **5. Data Computation**

Querying & Aggregation:

* Leverages the Firebase REST API to run targeted queries that filter, aggregate, and compute data points.
* This stage performs calculations such as counting bookings, determining peak interaction periods, and computing the percentage of users who have liked at least one venue.

## **6. Presentation**

The final stage of the pipeline is the presentation layer. Here, the processed data is visualized using Power BI.

![Presentation](https://github.com/user-attachments/assets/ea13a53f-6023-4024-9626-62dad2d86d1e)

### Dashboard

**What sports venue gets booked the most? (Type 2)**

![image](https://github.com/user-attachments/assets/cfdb911c-5930-4880-bea6-a93dd5d3420b)

**What sports is the user booking more often? (Type 2)**

![image](https://github.com/user-attachments/assets/6ba151fa-246f-41d9-87ad-7542480a2332)
![image](https://github.com/user-attachments/assets/67594419-da23-4046-80e0-4c91a5b118c4)




**What is the most popular venue based on ratings? (Type 2)**

![image](https://github.com/user-attachments/assets/ec880f8c-a1c4-4314-b3ab-a48b0063d4cd)


**What types of crashes are most common during runtime? (Type 1)**

![imagen](https://github.com/user-attachments/assets/11d3621f-9336-4fd6-a299-33a9539ff224)



**What percentage of users have at least one liked venue? (Type 3)**

![image](https://github.com/user-attachments/assets/84eacec6-c765-4d2d-9907-abacf4d1d205)


**What is the most popular sport among users, categorized by demographics? (Type 4)**

![image](https://github.com/user-attachments/assets/bd8a9de5-2c7f-4273-b568-9c86f3912413)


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

### 3.3.2. Adapter Pattern

The Adapter Pattern is a structural design pattern that allows objects with incompatible interfaces to work together by translating one interface into another. In the Flutter repository, this pattern is reflected in how the Model classes (`sport_model`, `booking_model`, `user_model`, and `venue_model`) adapt external data sources (e.g., JSON, Firestore) into the internal structure expected by the app.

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

Here, fromJson() and fromFirestore() serve as adapters that translate external data formats into a common internal model (SportModel), allowing the application to work seamlessly with multiple data sources.

**Why:** 

The Adapter Pattern is used to bridge the gap between external data formats and internal application structures. It helps keep data transformation logic encapsulated within the model, so that the rest of the application can interact with consistent, well-defined objects without worrying about the original data source or format.

**Benefits:** 

Using the Adapter Pattern provides flexibility to work with various data sources while maintaining a clean and consistent internal API. It promotes code reuse, improves readability, and decouples data acquisition from business logic—making the application easier to maintain and extend.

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

### 3.4.1 High-Level Architecture Diagram

The Kotlin application, just as the flutter one, implements the MVVM (Model-View-ViewModel) architecture pattern. The SportHUB application implements the MVVM (Model-View-ViewModel) architecture pattern to clearly separate presentation logic from data handling. This architectural approach creates a clean separation of concerns while promoting code modularity, testability, and maintainability. Furthermore, we also implemeneted a few design patterns, three of them are described here.

![AD_Kotlin](https://github.com/user-attachments/assets/81b8becb-3068-4a79-95d3-cd9f0e041ffd)

In our implementation:

- **View Layer**: Consists of Android Activities and Fragments. These components are solely responsible for displaying the UI and capturing user interactions, sending them to the ViewModel and receiving data updates.

- **ViewModel Layer**: Acts as an intermediary between the View and the Model. It processes UI events, executes business logic, and communicates with the Model to retrieve or modify data. ViewModels are independent of Android components, making them easily testable.

- **Model Layer**: Handles core data operations and connects to Firebase services, including Firebase Authentication for user management, Cloud Firestore for database operations, and Firebase Storage for file storage.

Data flows bidirectionally through the system - UI events travel from View to ViewModel, the ViewModel processes logic and communicates with the Model, and data updates flow back through the system via LiveData and observers.

![image](https://github.com/user-attachments/assets/55b8fb00-6bd6-4484-9b04-d48648feab4e)


### 3.4.2 Factory Pattern

The Factory Pattern is a creational design pattern used to create objects without exposing the instantiation logic to the client. In our repository, this pattern is implemented in the model classes (Sport, Booking, User, Venue).

**Implementation:**

Model classes provide factory methods to create instances from different data sources:
- `fromMap()` - Creates a model instance from a map (HashMap)
- `fromFirestore()` - Creates a model instance from a Firestore document

**Example:**

```kotlin
data class Sport(
    val id: String = "",
    val name: String = "",
    val logo: String = ""
) {
    companion object {
        fun fromMap(map: Map<String, Any>): Sport {
            return Sport(
                id = map["id"] as? String ?: "",
                name = map["name"] as? String ?: "",
                logo = map["logo"] as? String ?: ""
            )
        }
        
        fun fromFirestore(document: DocumentSnapshot): Sport {
            val data = document.data ?: mapOf<String, Any>()
            return Sport(
                id = document.id,
                name = data["name"] as? String ?: "",
                logo = data["logo"] as? String ?: ""
            )
        }
    }
    
    fun toMap(): Map<String, Any> {
        return mapOf(
            "id" to id,
            "name" to name,
            "logo" to logo
        )
    }
}
```

When fetching data from Firestore, documents can be directly converted to models using `Sport.fromFirestore(documentSnapshot)` instead of manually extracting each field.

**Benefits:**
- Provides a consistent way to create objects regardless of data source
- Reduces duplicate code
- Improves maintainability by centralizing data structure changes

### 3.4.3 Singleton Pattern

The Singleton Pattern ensures a class has only one instance while providing a global point of access to this instance. In our application, this pattern is implemented in the handling of Firebase services.

**Implementation:**

The UserRepository class uses the Singleton pattern:

```kotlin
class UserRepository private constructor() {
    // Single instance of Firestore
    private val db = FirebaseFirestore.getInstance()
    private val auth = FirebaseAuth.getInstance()
    
    // Repository methods
    fun getCurrentUser(): FirebaseUser? = auth.currentUser
    
    fun getUserData(userId: String): Task<DocumentSnapshot> {
        return db.collection("users").document(userId).get()
    }
    
    fun updateUserBirthDate(userId: String, birthDate: Timestamp): Task<Void> {
        return db.collection("users").document(userId).update("birth_date", birthDate)
    }
    
    companion object {
        @Volatile
        private var INSTANCE: UserRepository? = null
        
        fun getInstance(): UserRepository {
            return INSTANCE ?: synchronized(this) {
                val instance = UserRepository()
                INSTANCE = instance
                instance
            }
        }
    }
}
```

**Benefits:**
- Ensures a single connection to Firebase services
- Centralizes Firebase configuration
- Simplifies access to Firebase functionality throughout the application
- Makes testing easier by providing a single point for mocking services

### 3.4.4 Repository Pattern

The Repository Pattern abstracts data access logic behind dedicated classes. It separates business logic from the data layer by providing a specialized class to handle interactions with data sources like Firebase Firestore.

**Implementation:**

A repository handles:
- **Firebase Interaction**: Connecting to Firebase services to perform queries or data operations.
- **Data Transformation**: Converting raw data into application-specific models.
- **Error Management**: Handling exceptions from Firebase and providing a consistent error strategy.

**Example:**

```kotlin
class VenueRepository private constructor() {
    private val db = FirebaseFirestore.getInstance()
    
    fun getVenuesBySportId(sportName: String): Task<List<Venue>> {
        return db.collection("venues")
            .whereEqualTo("sport.name", sportName)
            .get()
            .continueWith { task ->
                if (task.isSuccessful) {
                    task.result?.documents?.mapNotNull { doc ->
                        try {
                            Venue.fromFirestore(doc)
                        } catch (e: Exception) {
                            Log.e("VenueRepository", "Error parsing venue: ${e.message}")
                            null
                        }
                    } ?: emptyList()
                } else {
                    Log.e("VenueRepository", "Error fetching venues: ${task.exception?.message}")
                    emptyList()
                }
            }
    }
    
    companion object {
        @Volatile
        private var INSTANCE: VenueRepository? = null
        
        fun getInstance(): VenueRepository {
            return INSTANCE ?: synchronized(this) {
                val instance = VenueRepository()
                INSTANCE = instance
                instance
            }
        }
    }
}
```

With this implementation, application components can access venue data without needing to understand the specifics of the underlying data storage.

**Benefits:**
- Clearly separates responsibilities
- Provides a clean API for accessing data
- Centralizes error handling logic
- Makes it easier to change the underlying data source without affecting the rest of the application
# 4. Implemented Features

| # |  Feature | View | Description | Characteristics |
| - | -------- | ---- | ----------- | --------------- |
| 1 | User Authentication | Login and Initiation View | Allows the user to register and login using OAuth2 Google provider, as well as guiding the user through an initiation process to fill the database with user preferences | User Authentication / Aids the smart feature functionality (liked sports) |
| 2 | Find Venues | Search View | This feature helps a user find a suitable venue for booking a match, using GPS to list venues based on proximity to the user’s location. | Context-aware feature (sort based on user location) / Uses phone sensors (GPS) |
| 3 | Matches You May Want to Join | Home View | Lists upcoming matches the user might be intrested based on the user's favorite sports. | Smart feature (based on user preferences) |
| 4 | Popularity Report | Home View | Shows the best-rated venue and the most booked venue, answering business questions related to venue popularity. | Business Question (BQ) type 2 / Displays venue ratings and bookings |
| 5 | Upcoming Booking | Home View| Shows the user's upcoming bookings | External service (Firestore) |
| 6 | Data Storing with Firebase Firestore | Background | Stores user preferences and relevant data, constantly fetched from Firestore for updates. | External service (Firestore) /  Data storage |


# 5. Ethics Video

Find the ethics video [here](https://youtu.be/pfx4w6PeHrI)!