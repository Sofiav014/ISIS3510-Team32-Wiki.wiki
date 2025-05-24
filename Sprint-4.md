# Introduction

This page gathers all deliverables expected for Sprint 4.     

# Table of Contents

* [4 & 7.a. Delivered Features](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-4#4--7a-delivered-features)
* [2. Value Proposition](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-4#2-value-proposition)
* [3. Micro-optimization Strategies](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-4#3-micro-optimization-strategies)
  * [Flutter App Micro-optimizations](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-4#flutter-app-micro-optimizations)
  * [Kotlin App Micro-optimizations](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-4#kotlin-app-micro-optimizations)
* [5. Implemented Views](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-4#5-implemented-views)
* [6 & 7b. Business Questions](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-4#6--7b-business-questions)
* [4.a & 7.e. Multi-threading Strategy for Sprint 4](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-4#4a--7e-multi-threading-strategy-for-sprint-4)
* [4.b & 7.d. Local Storage Strategy for Sprint 4](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-4#4b--7d-local-storage-strategy-for-sprint-4)
* [4.c. & 7.f. Caching Strategy for Sprint 4](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-4#4c--7f-caching-strategy-for-sprint-4)
* [4.d. & 7.c. Eventual Connectivity Strategies](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-4#4d--7c-eventual-connectivity-strategies)
* [Ethics Video](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-4#ethics-video)

# 4 & 7.a. Delivered Features

This section lists all the features in the app, detailing which were implemented in Sprint 2, Sprint 3, and Sprint 4.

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
| 11 | See the details of a booking | Booking detail View | Allows users to tap on a booking to see full details, including time, venue, participants, and booking status (past, ongoing, future). | Sofia Velasquez, <br> Ana Padilla | 4 |
| 12 | Change Settings | Settings View | Lets the user update their name, gender, and date of birth through an editable form. | Nicolas Saavedra, <br> Wyo Hann Chu | 4 |
| 13 | See all the user bookings | Calendar View | Displays all the user’s bookings in a calendar layout for easy browsing. | Sergio Oliveros, <br> Leidy Lozano | 4 |
| 14 | Join a booking | Home View, Venue Detail View | Allows users to join an existing booking instead of creating a new one. | Sofia Velasquez, <br> Ana Padilla | 4 |
| 15 | Favorite Venue | Venue Detail View | Lets users mark a venue as a favorite by liking it; the liked venues are saved to their user profile. | Sergio Oliveros, <br> Leidy Lozano | 4 |
| 16 | Profile Photo Upload | Profile View | Enables users to upload a profile photo using the camera or choosing one from the gallery.|  Nicolas Saavedra, <br> Wyo Hann Chu | 4 |


# 2. Value Proposition

**Less hassle, more play.**

SportHUB **transforms how you experience sports** by removing every barrier between you and the game. From discovering courts to connecting with players, we've built the complete sports ecosystem in your pocket.

**Your Sports Life, Simplified:**

✅ **Smart Court Discovery** – Find and book venues with real-time availability and sport-specific filtering  
✅ **Dynamic Player Network** – Create games, join existing bookings, or leave when plans change  
✅ **Personalized Experience** – Custom profiles, themes (dark/light mode), and settings tailored to you  
✅ **Seamless Social Integration** – Connect with players and build your sports community  
✅ **Future-Ready Platform** – Built for connectivity with upcoming features that enhance your game

**For Players:** Stop juggling multiple apps, group chats, and phone calls. SportHUB gives you one platform to find courts, organize games, manage payments, and connect with your sports community.

**For Venues:** Maximize your facility usage with better visibility, streamlined bookings, and direct access to active players in your area.

SportHUB isn't just a booking app – it's your **complete sports companion** that adapts to how you play. Whether you're a casual player or sports enthusiast, we make every aspect of your sports life effortless and connected.

**Stop planning, start playing.**

# 3. Micro-optimization Strategies

## Flutter App Micro-optimizations

#### 1. Avoid unnecessary List generation in getAvailableTimes:

Before:

```dart
List<Map<String, String>> allTimeSlots = List.generate(
      16,
      (index) => {
        'start': '${(7 + index).toString().padLeft(2, '0')}:00',
        'end': '${(7 + index + 1).toString().padLeft(2, '0')}:00',
      },
    );
```

After:

```dart
static const List<Map<String, String>> allTimeSlots = [
  {'start': '07:00', 'end': '08:00'},
  {'start': '08:00', 'end': '09:00'},
  // ...etc...
];
```
Generating the same list every time the function is called is wasteful. Defining it as a static const saves CPU and memory.

#### 2. Use final for Variables That Don’t Change

Before:

```dart
List<String> availableTimeSlots = allTimeSlots
    .where((slot) { ... })
    .map((slot) => '${slot['start']} - ${slot['end']}')
    .toList();
```

After:

```dart
final availableTimeSlots = allTimeSlots
    .where((slot) { ... })
    .map((slot) => '${slot['start']} - ${slot['end']}')
    .toList();
```
Using `final` helps the Dart compiler optimize memory and prevents accidental reassignment.


#### 3. Batch Firestore Writes

Before:

```dart
      // Update the venue document with the new booking
      await _firestore.collection('venues').doc(venueId).update({
        'bookings': FieldValue.arrayUnion([
          {
            'end_time': endTime,
            'id': bookingRef.id,
            'max_users': maxUsers,
            'start_time': startTime,
            'users': [userId],
          }
        ]),
      });

      // Update the user document with the new booking
      await _firestore.collection('users').doc(userId).update({
        'bookings': FieldValue.arrayUnion([
          {
            'end_time': endTime,
            'id': bookingRef.id,
            'max_users': maxUsers,
            'start_time': startTime,
            'users': [userId],
            'venue': venueInfo,
          }
        ]),
      });

```

After:

```dart
    final batch = _firestore.batch();

    ...

    // Add booking to bookings collection
    batch.set(bookingRef, bookingData);

    // Update venue document with new booking
    batch.update(_firestore.collection('venues').doc(venueId), {
      'bookings': FieldValue.arrayUnion([
        {
          'end_time': endTime,
          'id': bookingId,
          'max_users': maxUsers,
          'start_time': startTime,
          'users': [userId],
        }
      ]),
    });

    // Update user document with new booking
    batch.update(_firestore.collection('users').doc(userId), {
      'bookings': FieldValue.arrayUnion([
        {
          'end_time': endTime,
          'id': bookingId,
          'max_users': maxUsers,
          'start_time': startTime,
          'users': [userId],
          'venue': venueInfo,
        }
      ]),
    });

    ...

    await batch.commit();

```
When updating multiple documents in Firestore, using a batch write helps reduce network overhead and improve consistency.

**Batch Firestore Writes** means grouping multiple write operations (like `set`, `update`, or `delete`) into a single atomic operation using Firestore's `WriteBatch` API. This allows you to send all the changes to Firestore in one network request, which is:

- **Faster** (fewer network round-trips)
- **Atomic** (all succeed or all fail together)
- **Consistent** (no partial updates)

#### 4. Use Indexed Loops Instead of for-each Loops

Before:

```dart
for (VenueModel sportVenue in sportVenues) {
  _venueCache.put(sportVenue.id, sportVenue);
}
```

After:

```dart
for (int i = 0; i < sportVenues.length; i++) {
  final sportVenue = sportVenues[i];
  _venueCache.put(sportVenue.id, sportVenue);
}

```

Using an indexed `for` loop instead of a `for-in` loop avoids creating an iterator and accesses list elements directly by index. This is slightly faster and more memory-efficient, especially in large lists or performance-critical code like saving to Hive.


#### Flutter DevTools

Now, since all of the changes made are such small changes it was not worth comparing what the profiler shows for each of the changes. Instead, we navigate through the application before the changes and compare to the same navigation process after the micro-optimizations are made. First off, here we can see some of the data the profiler shows before the micro-optimizations:

- App performance and GUI rendering

![imagen](https://github.com/user-attachments/assets/867493e8-9e65-4de3-ba26-debd39f97a74)

- Memory allocation in the application

![imagen](https://github.com/user-attachments/assets/9f0f8313-b5b8-4e6e-b3d8-6922066a74af)

- CPU Profiler

![imagen](https://github.com/user-attachments/assets/1570a1c0-cedc-4afb-bb60-c9b032039b10)

Now when comparing to after we made the micro-optimizations we see the following results:

- App performance and GUI rendering

![imagen](https://github.com/user-attachments/assets/ccbec568-90cb-4ece-a848-593423bdf14b)

- Memory allocation in the application

![imagen](https://github.com/user-attachments/assets/12ed5216-5b67-4ada-8891-732ce9047087)

- CPU Profiler

![imagen](https://github.com/user-attachments/assets/41dfe7e4-7de2-448f-9bf9-95ec91e85ddf)


After applying a series of micro-optimizations to your Flutter app, we observed clear improvements across rendering, memory, and CPU performance. On the rendering side, frame jank was significantly reduced, with raster times dropping from 26.7 ms to 17.8 ms and FPS increasing from 57 to 58. This was largely due to the elimination of excessive `Canvas.saveLayer()` calls, leading to faster paint times and a more efficient rendering pipeline. In terms of memory, although total usage increased from 13.8 MB to 19.3 MB, this growth reflected more efficient object caching and retention—especially for models like `VenueModel` and `BookingModel`. However, the sharp rise in SVG-related instances (e.g., `SvgAssetLoader`) suggests some over-instantiation that should be reviewed. Finally, the CPU profiler indicated a more balanced distribution of work post-optimization, though rendering and native paint methods (`drawPath`, `saveLayer`) still dominate CPU time. Overall, the app is now smoother and more efficient, with most performance costs more controlled, but further gains can be achieved by refining vector rendering and compositing strategies.





## Kotlin App Micro-optimizations

#### 1. Use android:baselineAligned="false" in LinearLayouts

Before:
<br>
![image](https://github.com/user-attachments/assets/d65d92fc-39a1-47ca-b0a8-3773b8aa89b7)

After:
<br>
![image](https://github.com/user-attachments/assets/62e6633d-45e2-4ece-97d1-62b1a4bc64e5)

- The `android:baselineAligned` attribute is used to align texts to the same invisible line in which the text sits on. When this attribute is true in linear layouts, it forces the texts to align themselvers with each other, therefore, there is extra work required to align the texts.

#### 2. Optimize RecyclerViews with `setHasFixedSize`

Before:


```kotlin
    private fun setupRecyclerView(view: View) {
        val recyclerView = view.findViewById<RecyclerView>(R.id.recyclerViewVenues)
        venueAdapter = VenueAdapter { selectedVenue ->
            val action = VenueListFragmentDirections
                .actionVenueListFragmentToVenueDetailFragment(selectedVenue)
            println("Selected Venue ID: ${selectedVenue.id}")
            findNavController().navigate(action)
        }

        recyclerView.apply {
            layoutManager = LinearLayoutManager(requireContext())
            adapter = venueAdapter
        }
    }


```
After:

```kotlin
    private fun setupRecyclerView(view: View) {
        val recyclerView = view.findViewById<RecyclerView>(R.id.recyclerViewVenues)
        venueAdapter = VenueAdapter { selectedVenue ->
            val action = VenueListFragmentDirections
                .actionVenueListFragmentToVenueDetailFragment(selectedVenue)
            println("Selected Venue ID: ${selectedVenue.id}")
            findNavController().navigate(action)
        }

        recyclerView.apply {
            layoutManager = LinearLayoutManager(requireContext())
            adapter = venueAdapter
            setHasFixedSize(true)
        }
    }
```

- Explanation

**Description**: The `RecyclerView.setHasFixedSize(true) `method was invoked on `RecyclerView` instances throughout the application. This method serves as a declaration to the `RecyclerView` that the dimensions (width and height) of its child views, as managed by the adapter, will not change. This guarantee does not relate to the number of items in the list, but rather to the consistent size of each individual item view.

**Performance Rationale**: By default, any update to a` RecyclerView.Adapter` (such as adding, removing, or updating an item) can trigger a request for a new layout pass. The `RecyclerView` must then re-measure all of its visible children to accommodate potential size changes. By setting this flag to true, we provide a guarantee that allows the `RecyclerView` framework to apply significant optimizations. It can confidently skip the re-measurement of item views during data updates, leading to faster layout calculations and smoother animations, particularly when scrolling or when the underlying dataset changes frequently.

#### 3. Defer View Inflation with `<ViewStub>`

Before:
```xml
    <TextView
        android:id="@+id/textViewEmptyState"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="No bookings for this day"
        android:textSize="16sp"
        android:textColor="?android:attr/textColorSecondary"
        android:visibility="gone"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/textViewBookingLabel"
        tools:visibility="visible" />
```

***

```kotlin
            if (bookings.isEmpty()) {
                // Only show empty state if network IS available
                if (bookingsViewModel.isNetworkAvailable.value == true) {
                    binding.recyclerViewBookings.visibility = View.GONE
                    binding.textViewEmptyState.visibility = View.VISIBLE
                }
            } else {
                binding.recyclerViewBookings.visibility = View.VISIBLE
                binding.textViewEmptyState.visibility = View.GONE
            }
        }

        bookingsViewModel.isNetworkAvailable.observe(viewLifecycleOwner) { isAvailable ->
            // Enable/disable button based on network status
            binding.buttonOpenCalendar.isEnabled = isAvailable

            if (isAvailable) {
                // If network is back, dismiss the snackbar if it's showing
                noConnectionSnackbar?.dismiss()
            } else {
                // If no network, hide the list/empty-state and show the snackbar
                binding.recyclerViewBookings.visibility = View.GONE
                binding.textViewEmptyState.visibility = View.GONE
                showNoConnectionSnackbar()
            }
        }
```
After:

```xml
    <ViewStub
        android:id="@+id/viewStubEmptyState"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout="@layout/layout_empty_state"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/textViewBookingLabel" />
```
***

```kotlin
        bookingsViewModel.bookingsForSelectedDate.observe(viewLifecycleOwner) { bookings ->
            bookingAdapter.submitList(bookings)

            if (bookings.isEmpty()) {
                if (bookingsViewModel.isNetworkAvailable.value == true) {
                    binding.recyclerViewBookings.visibility = View.GONE

                    // If the empty state view hasn't been inflated yet, inflate it.
                    if (emptyStateView == null) {
                        emptyStateView = binding.viewStubEmptyState.inflate()
                    }
                    // Now that we know it's inflated, make it visible.
                    emptyStateView?.visibility = View.VISIBLE
                }
            } else {
                binding.recyclerViewBookings.visibility = View.VISIBLE
                // If the view has been inflated before, make sure it's hidden.
                emptyStateView?.visibility = View.GONE
            }
        }

        bookingsViewModel.isNetworkAvailable.observe(viewLifecycleOwner) { isAvailable ->
            binding.buttonOpenCalendar.isEnabled = isAvailable

            if (isAvailable) {
                noConnectionSnackbar?.dismiss()
            } else {
                binding.recyclerViewBookings.visibility = View.GONE
                // Also hide the stub-inflated view if there's no connection
                emptyStateView?.visibility = View.GONE
                showNoConnectionSnackbar()
            }
        }
```

- Explanation

**Description**: The` <ViewStub>` tag is utilized for UI components that are not required for the initial screen display. A `ViewStub `is a lightweight, zero-dimension placeholder that is not fully inflated with its parent layout. It remains in the view hierarchy as an inexpensive stub until it is programmatically inflated, at which point it replaces itself with the layout resource specified in its android:layout attribute. This technique was applied to the "empty state" message view.

**Performance Rationale**: The process of inflating XML layouts into View objects is computationally non-trivial and consumes memory. For UI elements that are displayed conditionally (e.g., error panels, loading indicators, or empty-state messages), including them directly in the main layout adds to the initial inflation time and memory footprint, regardless of whether they are ever shown. The use of `<ViewStub>` defers this performance cost until the moment the view is actually required. This results in a faster initial screen load, a lower memory profile at startup, and a more responsive user experience by avoiding the upfront cost of inflating views that may never be seen by the user.


#### 4. Partial Updates with `DiffUtil` Payloads

Before:
```kotlin
    override fun onBindViewHolder(holder: BookingViewHolder, position: Int) {
        holder.bind(getItem(position), onBookingClicked)
    }
```
```kotlin
class BookingDiffCallback : DiffUtil.ItemCallback<Booking>() {
    override fun areItemsTheSame(oldItem: Booking, newItem: Booking): Boolean {
        return oldItem.id == newItem.id
    }

    @SuppressLint("DiffUtilEquals")
    override fun areContentsTheSame(oldItem: Booking, newItem: Booking): Boolean {
        return oldItem == newItem
    }
}
```
After:
```kotlin
    override fun onBindViewHolder(
        holder: BookingViewHolder,
        position: Int,
        payloads: MutableList<Any>
    ) {
        if (payloads.isEmpty() || payloads[0] != "PAYLOAD_SPOTS_CHANGED") {
            // If no payload, do a full re-bind as usual
            super.onBindViewHolder(holder, position, payloads)
        } else {
            // If we have our specific payload, only update the spots TextView
            val booking = getItem(position)
            holder.updateSpots(booking)
        }
    }
```

***

```kotlin
class BookingDiffCallback : DiffUtil.ItemCallback<Booking>() {
    override fun areItemsTheSame(oldItem: Booking, newItem: Booking): Boolean {
        return oldItem.id == newItem.id
    }

    @SuppressLint("DiffUtilEquals")
    override fun areContentsTheSame(oldItem: Booking, newItem: Booking): Boolean {
        return oldItem == newItem
    }

    override fun getChangePayload(oldItem: Booking, newItem: Booking): Any? {
        // If the number of users changed, that's what we want to update.
        if (oldItem.users.size != newItem.users.size) {
            return "PAYLOAD_SPOTS_CHANGED"
        }
        return null // Return null to trigger a full re-bind
    }
}
```

- Explanation

**Description**: When calculating the difference between two lists, `DiffUtil` can determine not only that an item has changed, but also provide metadata about the change in a "payload" object. By overriding `getChangePayload `in the `DiffUtil`.ItemCallback and the corresponding `onBindViewHolder`(holder, position, payloads) method in the `RecyclerView.Adapter`, the system can perform targeted updates to a ViewHolder's views.

**Performance Rationale:** The standard behavior when an item's content changes is to perform a full re-bind of the entire ViewHolder, re-setting all of its views (e.g., all TextViews, ImageViews, etc.). This can be highly inefficient, especially if only a small piece of data has changed, such as a counter or a status indicator. Payloads allow for a more specific update. Instead of re-binding everything, the adapter can use the payload information to update only the specific view that has changed. This avoids redundant operations, prevents unnecessary image re-loading, and drastically reduces the amount of code executed on the UI thread during an item update. The result is exceptionally smooth animations and a highly performant `RecyclerView`, even with complex items and frequent data updates.

#### Android Studio Profiling Tools

**Before**

![Imagen de WhatsApp 2025-05-24 a las 03 23 25_a34eea33](https://github.com/user-attachments/assets/cd4c04bf-baf8-4846-8807-9547ecf502ae)

***
![Imagen de WhatsApp 2025-05-24 a las 03 26 03_2280c6a5](https://github.com/user-attachments/assets/412d45b5-8aee-4c8b-8087-c7695304d3b9)


**After**

![Imagen de WhatsApp 2025-05-24 a las 04 24 07_3ea3c26d](https://github.com/user-attachments/assets/7d0ff198-4f52-4cb8-a736-1afe14630672)


***
![image](https://github.com/user-attachments/assets/d7844d9d-dc30-4cff-bc8e-385e75421aea)


***
- Explanation

As demonstrated by the profiler results, the implemented micro-optimizations yielded a measurable improvement in the application's performance. The following key metrics highlight these gains:

* **CPU and Threads:** The live trace shows a reduction in active threads from 107 to 98. Furthermore, the CPU usage graph displays fewer significant peaks, indicating a smoother execution with less processing strain.

* **Memory Usage:** A significant reduction in memory consumption was observed. The total memory footprint decreased from **260.5 MB to 205.3 MB**. This was a result of individual component improvements, most notably:
    * **Java Heap:** Reduced from 21 MB to 17.7 MB.
    * **Graphics:** Decreased from 83.9 MB to 50.5 MB.
    * **Native:** Dropped from 70.8 MB.

Overall, these optimizations contributed to a lighter and more efficient application. Finally, a reduction in janky frames was observed, indicating smoother UI rendering. Regarding the thread states, a direct one-to-one comparison is not pertinent, as the screenshot did not capture the exact same set of threads in both sessions. However, the presence of yellow segments in the "After" image, which typically represent threads in a waiting or sleeping state, indicates a clear opportunity for future improvements in the application's thread lifecycle management.


# 5. Implemented Views

The following table lists all the views in the app. The features available in each view have been detailed in the [Delivered Features section](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-4#4--7a-delivered-features) above.

Notice that, obviously, each view is implemented in both the Kotlin and Flutter apps.

| Name | Sprint # |
| ---- | -------- |
| Home View | 2 | 
| Login View | 2 |
| Initiation View | 2 |
| Venue List View | 2 | 
| Venue Detail View | 3 |
| Create Booking View | 3 |
| Profile View | 3 |
| Calendar View | 4 |
| Settings View | 4 |
| Booking Detail View | 4 |


# 6 & 7b. Business Questions

The following table contains all the business questions that were implemented in this sprint, with their respective type, rationale, and the view in which they were implemented. Notice the questions differ from [those used in the Sprint 2 Deliverable](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-2#1-business-questions) and [those used in the Sprint 3 Deliverable](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#3--9b-business-questions).

| # | Business Question | Type | Rationale | View where it was implemented | By whom? |
| - | ----------------- | ---- | --------- | ----------------------------- | -------- |
| 1 | What is the average loading time for the profile view? | 1 | Given that the profile view contains the liked venue list and the user's information, it's important to analyze its loading time and how it impacts the user experience. | Analytics pipeline / Profile View| Leidy Lozano |
| 2 | What is the average loading time for the venue list view?  | 1 | The Venue List View fetches sport-specific venues from the Firebase backend. As these requests can result in prolonged loading times, detrimental to user experience, it's essential to quantitatively measure this view's loading duration. | Analytics pipeline / Venue List View| Sergio Oliveros |
| 3 | Which time has the highest user interaction on the app? | 4 | Recognizing peak usage periods can assist in securing better ad placements and rates with external advertisers aiming to increase visibility. | Analytics pipeline | Sofia Velasquez |
| 4 | What percentage of users cancel a booking on the same day they join it? | * | Recognizing if a high percentage of users are canceling bookings they joined the same day could help us improve how we recommend bookings to the users and might also indicate if they are joining bookings by mistake. | Analytics pipeline | Ana Sofía Padilla Daza |
| 5 | What is the average size of the profile picture file that users upload from their phone? | 1 | Helps to figure out a decent balance between profile image quality and saving space both on the device and in network usage. | Analytics pipeline / Profile Upload | Nicolas Saavedra Gonzalez |
| 6 | Which core feature is being used the least in the application? | 3 | Identifying underutilized features provides insight into potential usability issues or features that may not meet user needs. This information helps prioritize product improvements, reduce clutter, and ensure development resources are focused on impactful features. | Analytics pipeline | Wyo Hann Chu |

# 4.a & 7.e. Multi-threading Strategy for Sprint 4

## Flutter

In the Flutter app, we implemented a multithreading strategy to improve performance in the booking detail view. The approach starts by immediately displaying cached or locally stored booking data to ensure a responsive UI. In parallel, we initiate a background operation using an isolate to fetch the most recent booking information from Firestore. If the fetched data differs from the local version, the UI is seamlessly updated to reflect the latest changes. This strategy ensures a fast and responsive experience for the user while still maintaining data accuracy by offloading the network-intensive fetch operation to a separate thread.

![imagen](https://github.com/user-attachments/assets/04157c9e-50b5-47c8-85ee-30264e657a00)


## Kotlin
In the Kotlin app, we implemented a comprehensive multi-threading strategy using **Kotlin Coroutines** with structured concurrency to improve performance across multiple ViewModels and operations, particularly focusing on database operations and network requests.

### Key Multi-threading Implementations:

#### 1. **BookingRepository - Atomic Booking Operations**
The most significant multi-threading improvement is in the `BookingRepository` where we use **batch transactions** with coroutines for atomic booking operations:

```kotlin
suspend fun createBooking(booking: Booking) {
   withContext(Dispatchers.IO) {
       try {
           db.runBatch { batch ->
               batch.set(bookingRef, bookingData)
               batch.update(userRef, "bookings", FieldValue.arrayUnion(bookingData))
               batch.update(venueRef, "bookings", FieldValue.arrayUnion(bookingVenueData))
               
               venue.sport?.name?.let { sportName ->
                   batch.update(metadataRef, "sports_bookings.$sportName", FieldValue.increment(1))
               }
               batch.update(metadataRef, "venues_bookings.${venue.id}", FieldValue.increment(1))
           }.await()
       } catch (e: Exception) {
           throw e
       }
   }
}
```

#### 2. **ProfileViewModel - Theme and Image Management**
We implemented multi-threading for profile picture updates and theme changes:
```kotlin
fun updateProfilePicture(userId: String, imageUrl: String) {
    viewModelScope.launch {
        try {
            if (!ConnectivityHelper.isNetworkAvailable(getApplication())) {
                withContext(Dispatchers.Main) {
                    _errorMessage.value = "No internet connection. Cannot update profile picture."
                }
                return@launch
            }

            withContext(Dispatchers.IO) {
                firestore.collection("users")
                    .document(userId)
                    .update("profile_picture_url", imageUrl)
                    .await()
            }

            // Update local state immediately on main thread
            withContext(Dispatchers.Main) {
                _profilePictureUrl.value = imageUrl
                Log.d("ProfileViewModel", "Profile picture updated successfully: $imageUrl")
            }
        } catch (e: Exception) {
            // Handle errors appropriately
        }
    }
}
```

# 4.b & 7.d. Local Storage Strategy for Sprint 4

## Flutter

For the Flutter application, we use Hive as a local NoSQL storage solution to support offline functionality in the booking detail view. When the background isolate finishes fetching fresh data from Firestore, we update the corresponding Hive box with the latest booking information. Hive’s key-value pair structure, organized into boxes, allows us to efficiently store and retrieve bookings by their unique identifiers. This approach ensures that users always see the most up-to-date data available, even when they are offline, by leveraging persistent local storage. Additionally, Hive’s thread-safe design makes it well-suited for integrating with our multithreading strategy, enabling seamless updates without blocking the main thread.

![imagen](https://github.com/user-attachments/assets/5cc082ae-2126-4405-a74b-12025116a7ca)


## Kotlin

In the Kotlin implementation, we developed a comprehensive local storage strategy using **Room Database** combined with **SharedPreferences** to provide robust offline functionality and data persistence across different app components.

### Key Local Storage Implementations:

#### 1. **Room Database for Favorite Venues**
We implemented a complete Room database solution for storing favorite venues locally:

**Database Setup:**
```kotlin
@Database(entities = [VenueEntity::class], version = 1, exportSchema = false)
@TypeConverters(Converters::class)
abstract class AppDatabase : RoomDatabase() {
    abstract fun favoriteVenueDao(): FavoriteVenueDao

    companion object {
        @Volatile
        private var INSTANCE: AppDatabase? = null

        fun getDatabase(context: Context): AppDatabase {
            return INSTANCE ?: synchronized(this) {
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "sporthub_database"
                )
                    .fallbackToDestructiveMigration()
                    .build()
                INSTANCE = instance
                instance
            }
        }
    }
}
```


# 4.c. & 7.f. Caching Strategy for Sprint 4

## Flutter

For the flutter application we used a library for storage and caching of images, we used especially cached_network_image, so the images from the network are stored in a local directory for easy access and rendering. This change helps the app to load and run smoothly, because it doesn't need to fetch multiple times the same image from the network every time we load the same screen, also, it helps different screens that access the same image, for example after loading the home view if the user enters the detail view of a booking the image is already loaded in the cache so it doesn't need to make another request for the image. Inside the app we only need to change all the Image.network to CachedNetworkImage, we can also personalize the placeholder while it loads and an error widget if the request failed.

![imagen](https://github.com/user-attachments/assets/1dc94934-d8b5-4441-b8ad-3e4838b955e1)


## Kotlin

For the Kotlin application, we decided to go with Image caching with Glide. When an internet connection is available, Glide is configured with `DiskCacheStrategy.ALL` to fetch the profile picture from its URL and automatically cache both the original and the processed (circular) versions of the image onto the device's disk. If the device is offline, the strategy intelligently adapts by issuing a modified request that includes the `onlyRetrieveFromCache(true)` command, which explicitly prevents any network activity and forces Glide to load the image exclusively from the local disk cache. This dual approach provides a seamless user experience by ensuring fast, efficient loading on subsequent views and preserving the user's profile picture by displaying the cached image even without an active internet connection.

```kotlin

            if (ConnectivityHelper.isNetworkAvailable(requireContext())) {
                // Load the profile picture with circular crop and border
                Glide.with(this)
                    .load(imageUrl)
                    .diskCacheStrategy(DiskCacheStrategy.ALL)
                    .placeholder(R.drawable.ic_profile_outline)
                    .error(R.drawable.ic_profile_outline)
                    .circleCrop()
                    .into(profileImage)

                addProfilePictureIcon.visibility = View.VISIBLE
                Log.d("ProfileFragment", "Profile image loaded successfully")
            } else {
                // No connectivity - show cached image if available, otherwise default
                Glide.with(this)
                    .load(imageUrl)
                    .diskCacheStrategy(DiskCacheStrategy.ALL)
                    .onlyRetrieveFromCache(true) // Only load from cache when offline
                    .placeholder(R.drawable.ic_profile_outline)
                    .error(R.drawable.ic_profile_outline)
                    .circleCrop()
                    .into(profileImage)

                addProfilePictureIcon.visibility = View.VISIBLE
                Log.d("ProfileFragment", "Loading profile image from cache (offline)")
            }
```

# 4.d. & 7.c. Eventual Connectivity Strategies

Every single view in the application was implemented with an eventual connectivity strategy. For all existing views, eventual connectivity strategies have been described in [previous deliverables](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-3#2-6--9c-eventual-connectivity-strategies). The following table summarizes the eventual connectivity strategy for each new view implemented in Sprint 4.

| # | Title | Event Description | System Response | Possible Antipatterns | Caching and Retrieving Strategy | Storage Type | Stored Data Type |
| - | ----- | ----------------- | --------------- | --------------------- | ------------------------------- | ------------ | ---------------- |
| 7 | No connectivity on Booking Detail View | The user navigates to the Booking Detail View, but the device currently has no internet connection. | The app receives the booking model passed from the previous view and renders the full detail screen using that data. A background process attempts to fetch the most recent booking from the server. If the data is outdated and connectivity is restored, the view updates. If offline, a message warns the user that data may be outdated. Booking actions such as Join or Cancel are disabled. | Anti-pattern #3: Non-informative message | The view uses locally passed model data immediately. A background network call attempts to update the UI if a fresher version of the booking is available. No fallback redirection occurs. UI reflects offline state gracefully and clearly. | Flutter: Hive<br><br>Kotlin: Local Cahce Structure| Booking object (with fields such as ID, court, venue, date, time, participant count). Action states like “Join” or “Cancel” are shown conditionally. |
| 8  | No connectivity on Profile View Load          | The user navigates to the Profile View, but the device has no internet connection.   | The app loads a placeholder UI for the profile with default or cached data if available. An error message explicitly informs the user about the lack of connection. No live profile data is fetched until connectivity is restored. | Anti-pattern #3: Non-informative message if error not clear enough                       | Uses locally cached profile data if any; otherwise shows placeholder. No background fetch is attempted while offline. UI clearly indicates offline status.      | Flutter: Hive<br>Kotlin: Room DB, Shared Preferences | Profile object or placeholder data (e.g., default avatar, empty fields) |
| 9  | No connectivity when switching profile images | User attempts to change/upload a profile image, but there is no internet connection. | The app immediately throws an error before attempting the upload or network request. The UI prevents the user from proceeding with the upload and shows a clear connectivity error message.                                         | Anti-pattern #1: Delayed error feedback if upload is attempted before connectivity check | No caching of failed uploads. The app intercepts upload attempts and aborts early if offline. User must retry after connectivity is restored.                   | Flutter: Local cache for images<br>Kotlin: Local Cache with Glide        | Image file metadata and upload state                                    |
| 10 | No connectivity when saving settings changes  | User tries to save changes in the Settings view while offline.                       | The app blocks submission of settings changes and shows an error preventing data loss or inconsistent state. The user is prompted to retry once connection is available. Input validation occurs before network calls.              | Anti-pattern #2: Silent failure or lost user input                                       | Settings changes are held locally and only submitted when connectivity is confirmed. Input changes may be saved temporarily locally but not committed remotely. | Flutter: Hive<br>Kotlin: Local cache Structure | Settings key-value pairs and submission status                          |
| 11 | No connectivity when on Calendar View  | The user navigates to the Calendar View, but the device currently has no internet connection.  |  The application tries to display the bookings it was able to store previously, if there are no stored bookings then an message indicating that no booking were found is displayed. Additionally, a notification informs the user that the information being displayed might be outdated.| Anti-pattern #2: The user might encounter a stuck in progress notification if the application does not detect the lack of connection and expects the response from the database. | The application utilizes a network falling back to cache strategy. Storing in local storage the related information to the bookings and in cache the information of the date the user searched for. | Flutter: Hive<br>Kotlin: Local Cache Structure | Booking object (with fields such as ID, court, venue, date, time, participant count). Key-value pair with the information of the last date accessed by the user. |
| 12 | No connectivity when liking a venue  | The user navigates to the venue detail and tries to like a venue, but the device currently has no internet connection.  |  A notification informs the user the current lack of connection and prevents them for executing the action. When connection is restores, they'll be able to like features as usual. | Anti-pattern #3: Non-informative message; Anti-pattern #2: Silent failure or lost user input  | The application utilizes a generic fallback strategy | This feature does not use any type of storage, since it uses a generic fallback | This feature does not use any type of storage, since it uses a generic fallback. |



# Ethics Video

Find the ethics video [here!](https://youtu.be/nhYIH4S-Wwc)