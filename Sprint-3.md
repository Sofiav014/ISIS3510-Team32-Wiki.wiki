# Introduction

This page gathers all the work done during Sprint 3 into a written report.

# Table of Contents

* [9.a. Implemented Features](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#9a-implemented-features)
* [3. & 9.b. Business Questions](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#3--9b-business-questions)
* [2., 6. & 9.c. Eventual Connectivity Strategies](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#2-6--9c-eventual-connectivity-strategies)
  * [Eventual Connectivity Scenarios](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#eventual-connectivity-scenarios)
  * [Eventual Connectivity Diagrams](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#eventual-connectivity-diagrams)
    * [Scenario 1](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#scenario-1)
    * [Scenario 2](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#scenario-2)
    * [Scenario 3](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#scenario-3)
    * [Scenario 4](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#scenario-4)
    * [Scenario 5](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#scenario-5)
    * [Scenario 6](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#scenario-6)
* [5. & 9.d. Local Storage](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#5--9d-local-storage)
  * [Flutter](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#flutter)
  * [Kotlin](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#kotlin)
* [4. & 9.e. Multi-threading / Concurrency Strategy](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#4--9e-multi-threading--concurrency-strategy)
  * [Flutter](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#flutter-1)
  * [Kotlin](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#kotlin-1)
* [7. & 9.f. Caching Strategy](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#7--9f-caching-strategy)
  * [Flutter](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#flutter-2)
  * [Kotlin](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#kotlin-2)
* [10. Ethics Video](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#10-ethics-video)


# 9.a. Implemented Features

This section lists all the features that are delivered in this third sprint. The features are comprised of those implemented for the second sprint and those implemented for the current sprint.

| # | Feature | Views in which it was implemented | Description  | By whom? | Sprint # |
| - | ------- | ----------- | --------------------------------- | -------- | :-------:|
| 1 | User Authentication | Login and Initiation View | Allows the user to register and login using OAuth2 Google provider, as well as guiding the user through an initiation process to fill the database with user preferences | Wyo Hann Chu, <br> Leidy Lozano, <br> Nicolas Saavedra | 2 |
| 2 | Find Venues | Search View | This feature helps a user find a suitable venue for booking a match, using GPS to list venues based on proximity to the user’s location. | Leidy Lozano, <br> Ana Padilla, <br> Sergio Oliveros | 2 |
| 3 | Matches You May Want to Join | Home View | Lists upcoming matches the user might be intrested based on the user's favorite sports. | Ana Padilla, <br> Sofia Velasquez | 2 |
| 4 | Popularity Report | Home View | Shows the best-rated venue and the most booked venue, answering business questions related to venue popularity. | Ana Padilla, <br> Wyo Hann Chu, <br> Sofia Velasquez | 2 |
| 5 | Upcoming Booking | Home View| Shows the user's upcoming bookings | Ana Padilla, <br> Sofia Velasquez | 2 |
| 6 | Data Storing with Firebase Firestore | Background | Stores user preferences and relevant data, constantly fetched from Firestore for updates. | Whole team | 2 |
| 7 | Check your preferences | Profile view | Displays the preferences the user set during the login process and also allows them to view their liked venues | Wyo Hann Chu, <br> Nicolas Saavedra | 3 |
| 8 | Dark Mode | Profile View | Change the default theme to a dark mode. | Wyo Hann Chu, <br> Nicolas Saavedra | 3 |
| 9 | Venue Detail | Venue List View | Select a venue from the list to view its details, check current bookings, and access the option to create a new one. | Leidy Lozano, <br> Sergio Oliveros | 3 |
| 10 | Create a new booking | Create Booking View | Create a booking from a previously selected venue, choosing its date, duration and number of needed players. | Ana Padilla, <br> Sofia Velasquez | 3 |

# 3. & 9.b. Business Questions

The following table contains all the business questions that were implemented in this sprint, with their respective type, rationale, and the view in which they were implemented. Notice the questions are a subset of [those presented in the Sprint 1 Deliverable](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-1#6-business-questions), and they differ from [those used in the Sprint 2 Deliverable](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#1-business-questions).

| # | Business Question | Type | Rationale | View where it was implemented | By whom? |
| - | ----------------- | ---- | --------- | ----------------------------- | -------- |
| 1 | How long does it take a user to fill in their preferences after logging in? | * | Measuring the time users take to fill in their preferences helps identify any difficulties in the setup process. Improving this step can make the experience smoother, encourage engagement, and increase retention by ensuring users complete their setup easily. | Analytics pipeline / Initiation view | Wyo Hann Chu |
| 2 | What is the average loading time for the home view? | 1 | Given that the home view contains the recommendations section and popularity report, it's important to analyze their loading times and how they impact the user experience. | Analytics pipeline / Home view | Leidy Lozano |
| 3 | How many users customize their theme settings versus letting the app handle it automatically? | 3 | Evaluating the usage of the manual feature versus the automatic feature helps asses whether they should be maintained or removed. | Analytics pipeline | Nicolas Saavedra | 
| 4 | Which matches should we recommend to the user? | 2 | Personalized bookings recommendations enhance user experience by making booking quicker and more intuitive. By suggesting matches based on user preferences, the platform can increase engagement, improve retention, and drive more reservations. | Home view | Ana Sofia Padilla |
| 5 | How long does a user take to fill out a reservation? | * | Measuring the time taken to complete a reservation helps evaluate the booking flow’s efficiency. A lengthy process may indicate confusing steps or excessive fields, suggesting the need for optimization to improve user experience and reduce drop-off rates. | Analytics pipeline / Booking view | Sofía Velasquez |
| 6 | What view is the most used to book matches? | 3 | Comparing engagement across different entry points reveals user behavior and preferences. This can guide UI/UX improvements, refine recommendation algorithms, and help determine whether to promote certain features or simplify navigation. | Analytics pipeline | Sergio Oliveros |



# 2., 6. & 9.c. Eventual Connectivity Strategies

## Eventual Connectivity Scenarios
| # | Title | Event Description | System Response | Possible Antipatterns | Caching and Retrieving Strategy | Storage Type | Stored Data Type |
| - | ----- | ----------------- | --------------- | --------------------- | ------------------------------- | ------------ | ---------------- |
| 1 | No connectivity on home view | The user navigates to the home screen, but has no internet connection to load their upcoming bookings, bookings they may want to join or the popularity report. | The user sees their most recent popularity report and upcoming bookings if data was previously stored. If not, the app shows an empty state. A warning is displayed for unavailable suggestions due to no internet. | Anti-pattern #3 Non-informative message | The app queries the local NoSQL database to retrieve any previously stored data for popularity reports and upcoming bookings. If data is not found, the app defaults to showing a fallback UI state. Bookings suggestions are not stored locally. | Flutter: Hive ; Kotlin: SharedPreferences  | Upcoming bookings list and popularity report data |
| 2 | No connectivity when creating a booking | The user enters the booking creation screen without an internet connection. |  The app shows the date picker and placeholder UI for time slots, but doesn't load actual time slots. When the user taps on the “Create Booking” button, a notification appears saying "No internet connection", and the booking is not created. | Anti-pattern #3 Non-informative message | No caching strategy is used; this flow is network-only. | None (network-only) | No data is stored locally. | 
| 3 | No connectivity while logging in | The user attempts to log into the system while they have no connection | The app attempts to connect. If it detects it doesn't have internet beforehand, it will reject the attempt and tell the user it needs a connection. It will also do this on a timeout if it takes too long to connect | Anti-pattern #3 Non-informative message | No caching strategy is used; this flow is network-only. | None (network-only) | No data is stored locally. |
| 4 | Losing connectivity while in initiation | The user manages to log in, but loses connection while doing the initiation process that asks for more information | The initiation process records the progress the user has during the process, and will allow the user to continue up to the upload part, where it will refuse if it detects missing connection. If the user leaves the app and comes back, it can resume from where it left off. | Anti-pattern #3 Non-informative message | The state is stored in memory, which is dumped on exit to Hive by serializing to JSON. This is then extracted back from Hive on start of the application. | NoSQL database Flutter: Hive, Kotlin: SharedPreferences  | Map containing keys and values that contain the info of the progress |
| 5 | No connectivity when accesing the Find Venues view | The user managed to log in, and is currently in the home view, but then connection is lost. Then they try to access the Find Venues View. | The Sport Icons won't be shown, a placeholder icon will be there instead and a Snackbar will notify the user the absence of connection and its consequences. | Anti-pattern #3 Non-informative message | Generic Fallback to Local resource | None (No need since we make use of a generic fallback) | No data is stored locally. |
| 6 | No connectivity while trying to access the Venue List | The user is in the find venues and then selects any sport, aware or not of the lack of internet | If there's cached information, the venue list will display the cached venues. If not, it will become a generic fallback, notifying the user of internet absence | Anti-pattern #3 Non-informative message, Anti-pattern #4 Lost content | Cached on network response (Online First) | Local Cache Structure (Map) | Venue Object | 

## Eventual Connectivity Diagrams

The eventual connectivity diagrams show how the application behaves on the eventual connectivity scenarios.

### Scenario 1

![Scenario 1](https://github.com/user-attachments/assets/4505e3e8-cbc7-4d01-9f27-3f7404aa175f)


### Scenario 2

![Scenario 2](https://github.com/user-attachments/assets/e16bd20d-cd14-405b-809d-d7df20005f48)

### Scenario 3

![image](https://github.com/user-attachments/assets/5ade441e-2f6d-4249-824c-3176e8709e4b)

### Scenario 4

![image](https://github.com/user-attachments/assets/4b35010b-1efb-4a5e-8ad1-22987035b2d1)

### Scenario 5

![image](https://github.com/user-attachments/assets/0a598756-8165-4891-9aaf-51ca8645a21c)

### Scenario 6

![image](https://github.com/user-attachments/assets/9ad1a538-6b6a-4126-a31e-989a308364fa)

# 5. & 9.d. Local Storage

## Flutter

For the Flutter application, the primary strategy we implemented for local storage involves the use of the Hive library to ensure data persistence and offline functionality. For scenarios like navigating to the home screen without an internet connection, the app queries Hive to retrieve previously stored data, such as upcoming bookings and the popularity report. If data is available, it is displayed to the user; if not, the app defaults to a generic fallback accompanied with a warning that suggestions cannot be loaded due to the lack of connectivity.

The Hive box is used to store and persist data related to the home view, focusing on the user's upcoming bookings. This specific information is deemed essential for continuous accessibility because it is unique to each user and reflects their interaction history with the application. For instance, if a user makes a booking with internet access and subsequently loses connectivity (such as when mobile data is unavailable), this persisted home view data allows them to still review important information.

This functionality is primarily managed by the `HomeViewRepository` class. This class is responsible for fetching data from Firebase and handling the Hive boxes used in the home view. When data is retrieved from Firebase, it is also stored locally. Subsequently, upon loading the home view, the application determines whether to utilize the persisted data from Hive or fetch the latest version from the network, based on the device's current connectivity status.

This implementation is evident in the `HomeViewModel`, where fetched data is cached into a Hive box for local storage.
![image](https://github.com/user-attachments/assets/4600d772-a9e5-430f-84be-a952662ebcbe)

If no connection is detected, the application utilizes the persisted data to load the view for the user.

![image](https://github.com/user-attachments/assets/84f18622-f2c1-4102-9b21-6ed1ba97cbf1)


## Kotlin
In the Kotlin application, the local storage strategy relies on the use of SharedPreferences to ensure data persistence and support offline functionality. For example, when navigating to the home screen, the HomeViewModel checks the network status. If the device is offline, it queries SharedPreferences ("home_cache") to retrieve previously saved data, such as recommended bookings, upcoming bookings, and the popularity report. If cached data exists, it is loaded and displayed to the user; if not, the app falls back to an empty or default state.
When an internet connection is available, the app fetches fresh data from the repository and updates the cache accordingly using Gson for JSON serialization and deserialization. Also shared preferences are used to store the different users theme selection in the app, so when changing accounts the correct theme is loaded

# 4. & 9.e. Multi-threading / Concurrency Strategy

## Flutter

In our Flutter implementation, multi-threading is handled using Isolates in the Flutter environment. These prove to be our main gateway to multithreading and performance improvements by delegating tasks outside the main thread. Our usage of Isolates was made in order to test out the capabilities of isolates compared to traditional async/await operations in the main thread.

Our usage here is duing the Authentication process, where we fetch the user's model, and the user's auth details. To perform a fair comparison, we did the authentication based on the traditional async/await model, while we tested out the fetching using the Isolates for the userModel

![image](https://github.com/user-attachments/assets/2900d83b-9de3-4190-bb49-a83f61dfab7f)

Our results allowed us to test out the differences between management of regular single-threaded Futures and Isolates. We expect to be using isolates with more depth in later stages of the project with more intensive workloads to put devices under, and test out different manners of threading as well such as the `compute()` functions.

## Kotlin

In our Kotlin implementation, multi-threading is handled primarily using Kotlin Coroutines, which provide an efficient and structured way to manage asynchronous tasks without blocking the main thread. This is crucial to maintaining a responsive and smooth user experience, especially during operations like authentication, network requests, and data storage.

One key example is during the Google Sign-In authentication flow in SignInActivity. When the user selects a Google account and authentication begins, we immediately launch a coroutine using lifecycleScope.launch(Dispatchers.Main) to start the process. The actual sign-in with Firebase and data-saving operations are offloaded to Dispatchers.IO, ensuring that network-bound and disk-bound operations do not interfere with the UI thread.

This approach enables us to maintain clean code while handling concurrency safely and effectively, ensuring that expensive operations like Firestore writes or image uploads do not freeze or slow down the app.

![image](https://github.com/user-attachments/assets/a246c042-caca-4e61-b753-d5a53f453b4e)


Additionally, other parts of the app—such as fetching remote venue or booking data—also use coroutines to separate background work from UI updates. This enhances performance and stability, especially when dealing with high-latency operations or poor connectivity.

# 7. & 9.f. Caching Strategy

For our application, having the latest data is crucial, particularly for booking and occupancy checks, as users depend on this information for timely actions. Recognizing this, we are nonetheless committed to providing a seamless user experience by effectively managing eventual connectivity scenarios. Our strategy aims to deliver the most current information possible while ensuring the application remains functional and responsive, even when network conditions are less than ideal.

Consequently, the overarching strategy we implemented for our application is an "online first" approach. This means that when data is required, our application initially attempts to retrieve the most current information from the internet. Only if an internet connection is unavailable does the application then check the device's local storage for any previously saved data.

## Flutter 

For the Flutter version of our application, we've employed caching strategies to optimize performance. A key area where caching is implemented is within the venue search views. However, our approach to handling images across the entire application follows a "cache falling back to network" model. This means the application first attempts to load images from the local cache and only retrieves them from the network if they are not found locally.

Image caching in our application is handled seamlessly by the `cached_network_image` package. This library automatically manages the image lifecycle: when an image URL is encountered, it first looks in the local cache. If found, the cached image is displayed instantly, improving load times. If not, the image is downloaded from the network. Given that images typically don't change often, this approach minimizes network usage. To ensure users eventually see updated images, cached versions have an expiration period. Once this period is over, the next request for that image will trigger a network update.

This is exemplified in the following widget:

![image](https://github.com/user-attachments/assets/acf4ef80-da33-4216-a554-aa70840a1e83)

This widget showcases that alongside its caching features, this class includes the functionality to display specific icons to represent image loading in progress or the absence of an image.


The image following illustrates that even without an internet connection, previously retrieved venues remain accessible in their individual views. However, a notification informs the user that this data may not be the latest version.
![image](https://github.com/user-attachments/assets/a06b1cae-82d2-405d-ad1d-934d8fbded90)
![image](https://github.com/user-attachments/assets/a18be6d0-7607-4b73-ba34-31b214fe4428)

In the case venues were never initially fetched, the generic fallback is displayed. 

![image](https://github.com/user-attachments/assets/ee1ab827-81bc-4120-97dc-7674e2b033a3)

This caching strategy is primarily implemented within the `VenueRepository` class. Queries made to Firestore are stored in the private `_venueCache` Map. To ensure data consistency and allow access to cached venues from any view utilizing the `VenueRepository`, the singleton pattern has been implemented for this class.

![image](https://github.com/user-attachments/assets/187074a6-0319-47f9-aa70-c55d311d0cf4)


## Kotlin 

For the Kotlin implementation, we decided to use a local cache data structure. This can be seen in the `VenueListView`, where the view model holds a Map structure that stores data using the Sport ID as the key and the list of venues as the values.

This approach simplified data management, enabling a smooth and seamless caching experience. It is a feasible solution given that there are not many elements to cache. In the following code snippet, the creation of the mentioned data structure can be appreciated. This snippet belongs to the `FindVenuesViewModel` class.

![image](https://github.com/user-attachments/assets/45c3ec04-4504-4fa2-a84f-2a6ffeb9c6c2)

In the following snippet, the usage of this cache can be observed, following a network-first approach. The cached data is only used if the internet connection flag is set to false; otherwise, the data is fetched from the backend service as usual. This snippet belongs to the `FindVenuesViewModel`class.

![image](https://github.com/user-attachments/assets/e87985f7-06bb-49c6-a4ec-eb7fbf3b7ff4)

Finally, if both the connection is unavailable and the cache is empty, the flow ends with a generic fallback. The user can return to the `FindVenuesView`, where a broadcast receiver monitors the internet connection status and notifies the user via a Snackbar when connectivity is restored.

![image](https://github.com/user-attachments/assets/77fd7e2f-8295-47ef-a728-319bddd77090)

# 10. Ethics Video

Find the ethics video [here](https://youtu.be/uYWesdwWzVw)!

