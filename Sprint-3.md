# Introduction

This page gathers all the work done during Sprint 3 into a written report.

# Table of Contents

# 9.a. Implemented Features

This section lists all the features that are delivered in this third sprint. The features are comprised of those implemented for the second sprint and those implemented for the current sprint.

| # | Feature | Views in which it was implemented | Description  | By whom? | Sprint # |
| - | ------- | ----------- | --------------------------------- | -------- | :-------:|
| 1 | User Authentication | Login and Initiation View | Allows the user to register and login using OAuth2 Google provider, as well as guiding the user through an initiation process to fill the database with user preferences | Wyo Hann Chu - Leidy Lozano / Nicolas Saavedra | 2 |
| 2 | Find Venues | Search View | This feature helps a user find a suitable venue for booking a match, using GPS to list venues based on proximity to the user’s location. | Leidy Lozano - Ana Padilla / Sergio Oliveros | 2 |
| 3 | Matches You May Want to Join | Home View | Lists upcoming matches the user might be intrested based on the user's favorite sports. | Ana Padilla / Sofia Velasquez | 2 |
| 4 | Popularity Report | Home View | Shows the best-rated venue and the most booked venue, answering business questions related to venue popularity. | Ana Padilla - Wyo Hann Chu / Sofia Velasquez | 2 |
| 5 | Upcoming Booking | Home View| Shows the user's upcoming bookings | Ana Padilla / Sofia Velasquez | 2 |
| 6 | Data Storing with Firebase Firestore | Background | Stores user preferences and relevant data, constantly fetched from Firestore for updates. | Whole team | 2 |
| 7 | Check your preferences | Profile view | Displays the preferences the user set during the login process and also allows them to view their liked venues | Wyo Hann Chu / Nicolas Saavedra | 3 |
| 8 | Edit your preferences | Profile view | Allows the user to edit the preferences they established during login (Name, gender, birthdate and favorite sports) | Wyo Hann Chu / Nicolas Saavedra | 3 |
| 9 | Dark Mode | Profile View | Change the default theme to a dark mode. | Wyo Hann Chu / Nicolas Saavedra | 3 |
| 10 | Venue Detail | Venue List View | Select a venue from the list to view its details, check current bookings, and access the option to create a new one. | Leidy Lozano / Sergio Oliveros | 3 |
| 11 | Create a new booking | Create Booking View | Create a booking from a previously selected venue, choosing its date, duration and number of needed players. | Ana Padilla / Sofia Velasquez | 3 |

# 3. & 9.b. Business Questions

The following table contains all the business questions that were implemented in this sprint, with their respective type, rationale, and the view in which they were implemented. Notice the questions are a subset of [those presented in the Sprint 1 Deliverable](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-1#6-business-questions), and they differ from [those used in the Sprint 2 Deliverable](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#1-business-questions).

| # | Business Question | Type | Rationale | View where it was implemented | By whom? |
| - | ----------------- | ---- | --------- | ----------------------------- | -------- |
| 1 | How long does it take a user to fill in their preferences after logging in? | * | Measuring the time users take to fill in their preferences helps identify any difficulties in the setup process. Improving this step can make the experience smoother, encourage engagement, and increase retention by ensuring users complete their setup easily. | Analytics pipeline / Initiation view | #TODO |
| 2 | What is the average loading time for the home view? | 1 | Given that the home view contains the recommendations section and popularity report, it's important to analyze their loading times and how they impact the user experience. | Analytics pipeline / Home view | #TODO |
| 3 | How many users customize their theme settings versus letting the app handle it automatically? | 3 | Evaluating the usage of the manual feature versus the automatic feature helps asses whether they should be maintained or removed. | Analytics pipeline | #TODO | 
| 4 | Which matches should we recommend to the user? | 2 | Personalized bookings recommendations enhance user experience by making booking quicker and more intuitive. By suggesting matches based on user preferences, the platform can increase engagement, improve retention, and drive more reservations. | Home view | #TODO |
| 5 | How long does a user take to fill out a reservation? | * | Measuring the time taken to complete a reservation helps evaluate the booking flow’s efficiency. A lengthy process may indicate confusing steps or excessive fields, suggesting the need for optimization to improve user experience and reduce drop-off rates. | Analytics pipeline / Booking view | #TODO |
| 6 | What view is the most used to book matches? | 3 | Comparing engagement across different entry points reveals user behavior and preferences. This can guide UI/UX improvements, refine recommendation algorithms, and help determine whether to promote certain features or simplify navigation. | Analytics pipeline | #TODO |


# 2., 6. & 9.c. Eventual Connectivity Strategies

## Eventual Connectivity Scenarios

| # | Title | Event Description | System Response | Possible Antipatterns | Caching and Retrieving Strategy | Storage Type | Stored Data Type |
| - | ----- | ----------------- | --------------- | --------------------- | ------------------------------- | ------------ | ---------------- |
| 1 | No connectivity on home view | The user navigates to the home screen, but has no internet connection to load their upcoming bookings, bookings they may want to join or the popularity report. | The app loads cached data for popularity report and upcoming bookings using a local database. If there is no cached data available, it shows a fallback empty state. For bookings you may want to join, it displays a "no internet connection" message. | Anti-pattern #3 Non-informative message | The app loads cached data for popularity report and upcoming bookings using a local database. If there is no cached data available, it shows a fallback empty state. For bookings you may want to join, it displays a "no internet connection" message. | NoSQL database Flutter: Hive ; Kotlin: #TODO | Upcoming bookings list and popularity report data |
| 2 | No connectivity when creating a booking | The user enters the booking creation screen without an internet connection. |  The app shows the date picker and placeholder UI for time slots, but doesn't load actual time slots. When the user taps on the “Create Booking” button, a notification appears saying "No internet connection", and the booking is not created. | Anti-pattern #3 Non-informative message | No caching strategy is used; this flow is network-only. | None (network-only) | No data is stored locally. | 
| 3 | No connectivity while logging in | The user attempts to log into the system while they have no connection | The app attempts to connect. If it detects it doesn't have internet beforehand, it will reject the attempt and tell the user it needs a connection. It will also do this on a timeout if it takes too long to connect | Anti-pattern #3 Non-informative message | No caching strategy is used; this flow is network-only. | None (network-only) | No data is stored locally. |
| 4 | Losing connectivity while in initiation | The user manages to log in, but loses connection while doing the initiation process that asks for more information | The initiation process records the progress the user has during the process, and will allow the user to continue up to the upload part, where it will refuse if it detects missing connection. If the user leaves the app and comes back, it can resume from where it left off. | Anti-pattern #3 Non-informative message | The state is stored in memory, which is dumped on exit to Hive by serializing to JSON. This is then extracted back from Hive on start of the application. | NoSQL database Flutter: Hive, Kotlin: #TODO | Map containing keys and values that contain the info of the progress |


## Eventual Connectivity Diagrams

The eventual connectivity diagrams show how the application behaves on the eventual connectivity scenarios.

### Scenario 1

![jLLDR-8m4BtdLunweWSEU-LGLRjLjQgsg2fgJxqCPY0MZYUo7L3__KwS9Y4uoqUbvG3IsE_bpNl3vDu7TA4gJ1PqC0GBHHQTPlW1K_ZD1S6xfdsMeGhiuCsJoqe1QALBj27UY1SEYtNXcLTa1jK_hD0yOC0bUXgSF6f7iPZL_32zwsXdCCUTtc0W21ohMNjKN-iUD8DVEQajM0fxTbkG](https://github.com/user-attachments/assets/87a6dbac-9813-43f0-ba4c-e30c4d616d52)


### Scenario 2

![dLN1Rk903BtdAopkNFR8OLKLn6rHLRgxbxqu4qCiXZ6QSK3y_Nfeaa8RqRHpYCAC_SP-poyy9CMepTuNoke9reu2HXRu0LDO2Smb17BAHzOp_Aqfm3mIAeSj83oAxEojAD2fHFYTA1O7WsF71mpw6afjr1-cqyrftlWb5VcRtIL7AZ5HKMGucFxyY3A35HvvQvkWqXw_rV8XF6FqTyrW](https://github.com/user-attachments/assets/44fe3e7a-b899-4f0e-b90b-9f032a8aa1b6)






# 5. & 9.d. Local Storage

## Flutter

## Kotlin

# 4. & 9.e. Multi-threading / Concurrency Strategy

## Flutter

## Kotlin

# 7. & 9.f. Caching Strategy

# 10. Ethics Video

