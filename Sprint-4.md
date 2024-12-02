# Introduction

# Table of Contents

1. [Value Proposition](#value-proposition)
2. [Micro-Optimization Strategies](#micro-optimization-strategies)  
   * [Flutter](#flutter)  
      - [Before Micro-Optimizations](#before-micro-optimizations)  
      - [After Micro-Optimizations](#after-micro-optimizations)  
   * [Swift](#swift)  
      - [Before Micro-Optimizations](#before-micro-optimizations-1)  
      - [After Micro-Optimizations](#after-micro-optimizations-1)  
3. [Implemented Features](#implemented-features)  
4. [Eventual Connectivity Strategies](#eventual-connectivity-strategies)  
5. [Caching Strategies](#caching-strategies)  
   * [Flutter](#flutter-version-caching-with-hive)  
   * [Swift](#swift-version-caching-with-nscache)  
6. [Multi-Threading/Concurrency Strategies](#multi-threadingconcurrency-strategies)  
   * [Flutter](#flutter-1)  
   * [Swift](#swift-1)  
7. [Local Storage Strategies](#local-storage-strategies)  
   * [Flutter](#flutter-2)  
   * [Swift](#swift-2)  
8. [New Views Implemented](#new-views-implemented)  
   * [Profile View](#profile-view)  
   * [Saved Listings View](#saved-listings-view)  
   * [Landlord Notifications View](#landlord-notifications-view)  
9. [Implemented Business Questions](#implemented-business-questions)  
   * [Type 1 - App Telemetry](#type-1---apps-telemetry)  
   * [Type 2 - Direct User Improvement](#type-2---direct-user-improvement)  
   * [Type 3 - New or Deprecated/Updated Features](#type-3---new-or-deprecatedupdated-features)  
   * [Type 4 - Benefits from Data](#type-4---benefits-from-data)  
   * [Type 5 - Mixed Type Questions](#type-5---mixed-type-questions)  
10. [Ethics Video](#ethics-video)  
11. [Code and APKs](#code-and-apks)  
    * [Flutter](#flutter-3)  
    * [Swift](#swift-3)


# Value Proposition

Andlet is an innovative platform designed to revolutionize the housing search and property management experience for students and landlords near university campuses. By combining smart features, real-time analytics, and robust offline capabilities, Andlet addresses the unique needs of tenants seeking personalized housing solutions and landlords aiming to optimize their property listings. The app creates a user-centric environment that simplifies housing interactions while leveraging data-driven insights to improve decision-making.

For tenants, Andlet offers a streamlined and tailored browsing experience. Through the smart feature on the homepage, the app dynamically prioritizes listings based on user preferences, such as the number of desired roommates or specific budget ranges. This personalization ensures tenants can quickly access listings that meet their needs. The saves functionality allows users to bookmark properties they like, providing easy access to these listings even when offline. Cached data ensures that saved properties are always available, contributing to a seamless and uninterrupted user experience. Tenants also benefit from robust filtering options, enabling them to refine search results based on price, proximity to campus, and other key factors. Meanwhile, the app’s context-aware system enhances the browsing experience by sending notifications about housing opportunities when tenants are near the university, creating a location-based, real-time connection to potential properties.

For landlords, Andlet provides a powerful suite of tools designed to maximize property visibility and engagement. The app includes a dedicated landlord profile that enables users to create, edit, and manage property listings directly within the app. A standout feature is real-time saves tracking, which allows landlords to see how many tenants have favorited their listings over the past week. This insight empowers landlords to gauge tenant interest in their properties and make informed decisions about pricing or marketing strategies. Additionally, landlords can view analytics on listing views and control the publication status of their properties, ensuring that their offerings are up to date and relevant to the target audience.

A key strength of Andlet is its ability to handle eventual connectivity scenarios, ensuring a reliable experience for users both online and offline. For frequently changing data, such as property listings and tenant saves, Andlet adopts an online-first approach, ensuring users always have access to the latest updates. For more static data, such as user profiles and saved properties, the app employs an offline-first approach, storing data locally to allow uninterrupted access even without an internet connection. In addition, the app notifies users when certain features, such as bug reporting or real-time saves tracking, are temporarily limited due to connectivity issues. This hybrid strategy creates a robust user experience that adapts seamlessly to varying connectivity conditions.

The app also integrates features that foster user engagement and feedback. The bug reporting functionality, accessible from the user profile view, ensures tenants and landlords can quickly report issues. This direct line of communication enables the development team to prioritize fixes and maintain app stability. Furthermore, Andlet collects actionable data through its features to answer business questions, such as how many users have favorited a landlord's listings or which features receive the most bug reports. These insights are vital for continuously improving the app and delivering value to its users.

Andlet stands apart from competitors like generic housing platforms by offering a combination of personalization, context-aware features, and actionable insights. Unlike traditional listing platforms, Andlet focuses on university communities, tailoring its features to address the specific needs of tenants and landlords in this niche market. By enabling landlords to track tenant interest in real time and providing tenants with personalized recommendations and offline access, Andlet delivers a housing experience that is smart, efficient, and reliable. Through its unique features and focus on user needs, Andlet empowers its users to make informed decisions, creating a platform that is both valuable and engaging.

# Micro-Optimization Strategies

## Flutter
### Before Micro-Optimizations
### After Micro-Optimizations

## Swift
### Before Micro-Optimizations
### After Micro-Optimizations

# Implemented features

Here are all the features currently included in the app, including those from the previous sprints. 

* **User Authentication:** We integrated Google sign-in to allow users to log in easily and quickly. After authentication, users can choose their role within the app, either as a tenant or as a landlord.

* **Context-Aware System:** We've implemented a smart notification that triggers when the app detects that the user is near the University. This notification reminds them that they can find their ideal housing close to the University using Andlet, providing a personalized experience based on their geographical context.

* **Smart Feature:** The homepage listings for tenants are personalized based on user preferences. The app analyzes the listings they’ve liked, specifically focusing on the number of roommates. For instance, if the user has shown a preference for listings without roommates, those listings will be shown first, and vice versa.

* **Custom Query (Type 2 BQ):** To answer the question "How many days have passed since the user last contacted a landlord?" a notification will be sent to the user if more than two weeks have passed without contacting a landlord, reminding them that they can find their ideal home on Andlet.

* **Filter Options for Tenant Homepage:** Tenants can filter listings on their homepage, allowing them to find listings that meet their specific criteria such as price, proximity to campus, and more. This enhances the search experience and makes it easier for tenants to find what they’re looking for.

* **Contact Feature for Tenant:** Tenants can easily contact landlords through a direct link to their email, facilitating quick and straightforward communication between both parties.

* **Landlord Profile (Swift App):** In the Swift version of the app, there is a dedicated profile for landlords where they can create new listings. This functionality enables landlords to manage their properties directly from the app.

* **Publishing Control and View Tracking for Listings (Swift App):** Landlords in the Swift app can choose whether each listing is public or private. Additionally, they can see the number of views each listing has received, providing valuable insights into tenant interest.

* **Sensor Integration (Swift App):** We've used the device's accelerometer to enhance user interaction. If a user applies filters to the listings and wants to clear all filters quickly, they can simply shake their phone, and all applied filters will be reset.

* **External Service Integration:** Users can view and post listings on our platform. All this information is stored using an external service—Firebase Firestore—for data management. Additionally, images are hosted using Firebase Storage, ensuring secure and scalable handling of multimedia assets.

* **Saves Functionality for Tenants:** Users with a tenant profile can now mark listings as saved or favorite. This allows tenants to keep track of the listings they like and access them quickly from a dedicated view.

* **Real-Time Saves Tracking for Landlords:** Landlords can now see in real-time how many users have saved each of their listings. This provides immediate feedback about which properties are attracting more interest and helps landlords make informed decisions.

* **User Profile View:** A dedicated profile view has been added, allowing users to see personal information, access app settings, and read the app's privacy policy. This view centralizes user-related information and improves the navigation experience.

* **Bug Reporting Functionality:** A new feature in the user profile allows users to report bugs directly through the app. This feature ensures users can provide feedback easily, and the app's development team can address issues more effectively.



## Eventual Connectivity Strategies

Each feature in the app is designed to handle eventual connectivity, ensuring a smooth user experience both online and offline. When no internet connection is detected, the app displays alerts: tenants are informed that offer listings and their availability won’t be updated, while landlords are notified that they won’t be able to create new listings or modify their availability status.

For frequently changing data, such as offer listings, the app employs an online-first strategy. This ensures that the latest data is fetched from the server whenever possible, providing users with up-to-date information about properties and their availability.

Conversely, for data that changes less frequently, such as user profiles and their associated information (e.g., names and profile pictures), the app uses an offline-first strategy. This approach retrieves data from local storage, allowing users to access their profiles and related information seamlessly, even without an internet connection.

Additionally, filtering functionality remains fully operational offline. Filters are applied to cached listings instead of real-time server data, ensuring that tenants can still browse relevant listings tailored to their preferences without an active network connection. This hybrid connectivity strategy balances real-time updates with offline accessibility, providing users with a robust and reliable app experience.

## Caching Strategies

### Flutter Version: Caching with Hive

In Flutter, we utilize **Hive**, a lightweight and efficient local storage mechanism designed for high performance with simplicity in handling NoSQL databases. This approach ensures data availability and optimized app performance even in offline scenarios.

#### Initialization and Setup:
- Hive is initialized at the start of the application lifecycle, typically in the `main.dart` file. During initialization, we set up Hive databases and register custom adapters for handling complex data types that aren't natively supported.
- Separate Hive boxes are created for different entities such as **properties**, **offers**, and **user profiles**, allowing efficient segregation and management of cached data.

#### Data Storage and Retrieval:
- When data is fetched from the backend, it is immediately stored in the corresponding Hive boxes, ensuring it is available locally.
- Key data such as **properties**, **offers**, **user details**, and **saved items** are cached, enabling the app to function seamlessly even without an internet connection.

#### Updating and Maintaining Cache:
- The cache is refreshed whenever the app retrieves new data from the server. Updates or new entries are automatically stored, ensuring users have access to the most current information.
- A **cache invalidation strategy** is implemented to remove outdated or unused data from Hive boxes, maintaining both performance and relevance.

#### Offline Data Handling:
- In offline mode, the app retrieves data directly from Hive, allowing users to access features without interruption.
- Cached data includes **saved properties**, **offers**, and **user profiles**, ensuring a smooth user experience even when connectivity is unavailable.

### Sprint 4

---

### Swift Version: Caching with NSCache

In Swift, we utilize **NSCache** for caching, focusing on optimizing performance and user experience by storing critical data locally. NSCache is a lightweight and efficient solution ideal for temporary data storage.

#### Homepage Caching:
- For both **tenant** and **landlord homepages**, the app caches the top ten listings dynamically selected based on user preferences, such as the number of roommates for tenants.
- Cached listings are compared with the latest data from Firebase whenever an internet connection is available. If no changes are detected, the cache remains intact; otherwise, it is updated with the latest listings.

#### Landlord and Tenant Profiles:
- Both **landlord** and **tenant profile-specific offers** are cached locally, allowing quick access to listings even in offline mode.
- This includes cached **images** and **details of offers**, ensuring users can navigate and view listings without experiencing delays due to connectivity issues.

### Sprint 4

#### Saved Properties (Saves Feature):
- In this sprint, caching has been extended to include the **saved properties** feature. Offers marked as saved by tenants are stored in cache, ensuring users can quickly access their favorite properties even offline.
- Saved listings are regularly updated by syncing with Firebase whenever an internet connection is restored.

#### Updating and Syncing Cache:
- Both cached listings and saved properties are synchronized with Firebase whenever the app detects an active connection. 
- Changes in data, such as new offers or updates to saved properties, trigger a **cache refresh** to ensure accuracy.


## Multi-Threading/Concurrency Strategies

### Flutter
To efficiently manage tasks that involve high computational loads or I/O operations, we utilize Dart’s built-in support for concurrency with Isolates:

1. **Use of Isolates**:
   - Isolates are used to run expensive tasks in the background, such as data processing or batch updates, without blocking the main UI thread.
   - This is crucial for maintaining a smooth and responsive user interface, particularly when dealing with large datasets or operations like image processing and data synchronization.

2. **Concurrency in Data Processing**:
   - For operations that require concurrency, such as parsing large JSON payloads or performing batch operations on the database, we offload these tasks to separate isolates.
   - This approach helps in optimizing performance and ensures that the user interface remains responsive at all times.

### Sprint 4


### Swift

### Previous State of the Application
In the original setup, the process of creating a new property offer required the app to wait for several sequential tasks to complete before redirecting the user to the main view:
1. **Property ID Assignment**: Fetch the next available property ID from Firebase.
2. **Data Posting**: Save the property and offer data to Firebase.
3. **Image Uploading**: Upload images associated with the property to Firebase Storage.
4. **Completion and Redirection**: Only after all tasks were successfully completed, the app would navigate the user to `MainTabLandlordView`.

This blocking behavior forced the user to remain on the loading screen until the entire publication process was finished, leading to a delayed experience and a lack of immediate feedback.

### Strategy for Non-Blocking Background Publication with Multithreading
To enhance the user experience, we implemented an asynchronous, background-saving strategy using Swift's concurrency model and `DispatchQueue`:
1. **Separation of UI and Background Tasks**: 
   - The `savePropertyAsync` function now runs in a background thread (`DispatchQueue.global(qos: .background)`), allowing the publication tasks to occur independently of the main thread. 
   
2. **Immediate Redirection to MainTabLandlordView**:
   - When the user taps "Save" to publish a new property offer, the app immediately navigates to `MainTabLandlordView` without waiting for the publication process to finish.
   - This allows the user to continue interacting with the app without any delay.

3. **Asynchronous Tasks and Promises**:
   - We restructured the saving logic in `PropertyViewModel` to handle each step (getting the ID, posting data, and uploading images) asynchronously, chaining these tasks to execute sequentially in the background.
   - After each task completes successfully, we move to the next step without blocking the main UI thread.

4. **Notification-Based Reload on Completion**:
   - Upon successful completion of the publication process, we post a notification (`NotificationCenter`) from `PropertyViewModel` to indicate that the offer has been saved.
   - `HomepageRentView` listens for this notification. When received, it triggers a refresh of the offers list, allowing the new publication to appear in the main view.

### Key Code Modifications
- **Asynchronous Property Saving (`savePropertyAsync`)**:
  - We introduced `savePropertyAsync` in `PropertyViewModel`, which manages the entire publication flow asynchronously, using background threads and chaining asynchronous tasks.
  - The function uses a completion handler that executes on the main thread once the entire process is complete.

- **Notification and Refresh Mechanism**:
  - Added a notification (`offerSaveCompleted`) in `PropertyViewModel` to signal that the save process has finished.
  - In `HomepageRentView`, we set up a listener for this notification, so the view can refresh its data when the new offer has been successfully saved and uploaded.

### Benefits of the New Approach
- **Improved User Experience**: By redirecting the user to the main view immediately, the app provides instant feedback, making the publication process feel quicker and smoother.
- **Non-Blocking Operations**: Running the saving tasks on a background thread prevents the UI from freezing, enabling the user to interact with the app while the publication occurs in the background.
- **Dynamic Refresh**: Using notifications to reload the data ensures that the new offer appears automatically in the main view once it's available in the database.

This refactored approach not only optimizes the publication process by leveraging multithreading but also significantly enhances the responsiveness of the app, delivering a seamless experience for the user.

### Sprint 4



## Local Storage Strategies

### Flutter

The local storage mechanisms are designed to ensure data persistence across app sessions and facilitate offline functionalities:

1. **Using Path Provider**:
   - We use the `path_provider` plugin to locate the correct directories for storing files locally. This helps in managing data files that need to persist across sessions, such as downloaded images or user settings.
   - Files are stored in the application's document directory or temporary directory based on their necessity and longevity.

2. **Managing Offline Data**:
   - Critical data that affects the app’s operation, such as user authentication tokens, property details, and user preferences, are stored locally.
   - This strategy not only provides a faster access rate but also ensures that the app can operate in an offline mode where server access is unavailable.

3. **Secure Storage for Sensitive Data**:
   - For sensitive information, we leverage Flutter’s secure storage mechanisms to encrypt and securely store data such as user credentials and personal information.
   - This ensures that the data is not only available offline but also stored securely to prevent unauthorized access.

### Sprint 4

---

### Swift

In order to provide a seamless user experience, especially in scenarios of intermittent or no connectivity, several key aspects of user interaction and data are stored locally. This allows the app to continue functioning smoothly and to preserve user preferences and interactions. Below are the main strategies implemented for local data storage:

1. **Tracking Tenant Viewing Preferences**:  
   - The app stores the number of property details each tenant has viewed, specifically distinguishing between properties with roommates and those without.  
   - This ensures that the smart feature of organizing listings based on these preferences works seamlessly, even when the app is offline.

2. **Offline Property View Count**:  
   - When there’s no internet connection, the app keeps a local count of property views, categorized by properties with or without roommates.  
   - Once connectivity is restored, these counts are used to update the view totals in Firebase, ensuring that each user’s viewing data remains accurate.

3. **User Profile Caching**:  
   - The name and profile picture of each user are stored locally, allowing quick display of this information without requiring a network request.  
   - In addition, **UserDefaults** is used to persist user profile information, ensuring it is available offline for a seamless experience when navigating the profile section.

4. **Listing Publisher Details**:  
   - For each listing, the name of the user who posted the property is saved locally.  
   - This allows tenants to see the listing owner’s information without delay, regardless of connectivity status.

5. **Persistent Filter Preferences**:  
   - User-selected search filters, including start and end dates, price range, and distance from campus, are stored locally using **AppStorage**.  
   - This allows users to maintain and reuse filter settings across sessions without needing to reapply them, enhancing the experience by saving time and ensuring consistency in property searches.

   **Filter Application and Multithreading**:
   - When a user applies filters to search for properties, the app retrieves previously stored preferences through **AppStorage** and loads them into the `FilterViewModel`.  
   - To improve performance, multithreading is applied using **DispatchGroup**, ensuring efficient filtering without affecting app responsiveness.
   - Once filtering tasks are completed, the results are presented on the main thread for a smooth user experience.

6. **Offline Property Publishing for Landlords**:  
   - When a landlord attempts to publish a property without an internet connection, the app sets `publishedOffline` to `true` using **AppStorage**, marking the publication as offline. A banner notifies the landlord that the property will be published once the connection is restored.
   - **Property Data Storage**: The property data entered by the landlord in Step 3 of the form is stored temporarily using `PropertyOfferData`.  
   - **Connectivity Monitoring**: The `NetworkMonitor` listens for network status changes. Upon reconnection, it triggers an automatic upload of the offline property data to Firebase Firestore and Firebase Storage.  

### Sprint 4

7. **Notification Persistence with UserDefaults**:  
   - **UserDefaults** is used to store notifications locally when the app detects a lack of internet connectivity.  
   - This ensures that tenants and landlords can still view their notifications even in offline mode.  
   - Notifications are regularly synchronized with Firebase when the app regains connectivity to keep data consistent.

8. **Using UserDefaults for Profile Data**:  
   - To enhance offline functionality, **UserDefaults** is also utilized to store profile data such as names, profile pictures, and account settings.  
   - This allows users to access and manage their profile information seamlessly, even without an internet connection.

In the case of Swift, **UserDefaults** and **AppStorage** were strategically utilized to implement these local storage solutions, ensuring persistence across sessions and a consistent experience in both online and offline scenarios.

## New Views Implemented

### Profile view
<a href="https://github.com/user-attachments/assets/ac4b966e-e7e7-4d34-a680-6cd91ca9cbd7"> <img height="400" alt="ec-2-swift" src="https://github.com/user-attachments/assets/ac4b966e-e7e7-4d34-a680-6cd91ca9cbd7"> </a> <a href="https://github.com/user-attachments/assets/b32572f6-824c-4a76-9895-2579d214d3d0"> <img height="400" alt="ec-2-swift" src="https://github.com/user-attachments/assets/b32572f6-824c-4a76-9895-2579d214d3d0"> </a> <br> *Note: click on the images to view a larger version.* 

The Profile View is a central hub for users to access personal and app-related information. It includes four sections: **Personal Information**, which displays the user's name and profile picture; **How Andlet Works**, a guide to the app's features; **Report a Bug**, where users can submit issues (disabled when offline with a banner indicating connectivity is required); and **Privacy Policy**, which outlines data handling practices. As part of the **eventual connectivity strategy**, all information is stored locally using `UserDefaults`, ensuring access to profile details, app guides, and policies even without internet, while dynamically adjusting the bug reporting feature based on connectivity status.


### Saved listings view



### Landlord notifications view

<a href="https://github.com/user-attachments/assets/b786f461-ec00-4db9-b608-7f906f4f8b24"> <img height="400" alt="ec-2-swift" src="https://github.com/user-attachments/assets/b786f461-ec00-4db9-b608-7f906f4f8b24"> </a> <a href="https://github.com/user-attachments/assets/f8c2da3d-1fea-487e-a776-d4e0c722ae7a"> <img height="400" alt="ec-2-swift" src="https://github.com/user-attachments/assets/f8c2da3d-1fea-487e-a776-d4e0c722ae7a"> </a> <br> *Note: click on the images to view a larger version.* 

This view is specifically tailored for **landlords** to provide a clear and user-friendly interface where they can monitor the popularity of their property listings. The primary purpose of this view is to display the number of people who have saved each property within the past week. By presenting this information in a visually appealing and organized format, landlords can gain valuable insights into how well their properties are resonating with potential tenants. 

Each notification card showcases the property’s title, a preview image, the exact number of saves the property has received, and the date and time of the last update. This helps landlords stay informed and quickly assess the performance of their listings.

In addition, the view incorporates **eventual connectivity strategies** to ensure usability even in offline scenarios:  
- **Real-Time Updates**: When an internet connection is available, the app fetches and displays the most recent saves count in real time.  
- **Offline Handling**: If there is no internet connection, a banner at the top of the screen notifies landlords that the saves count cannot be updated until connectivity is restored. Despite this, the app retrieves the most recent notifications stored in **local storage** (via `UserDefaults`), allowing landlords to continue viewing previously saved data without disruption.  
- **Automatic Syncing**: Once the connection is restored, the app seamlessly updates the saved count with the latest information from Firebase, ensuring the data remains accurate and up-to-date.  

This view not only enhances the landlord experience by providing actionable insights but also ensures reliable access to information under varying connectivity conditions.




# Implemented Business Questions

## Type 1 - App's Telemetry

### How many bugs have been reported in the past week?

This business question tracks how many bugs users have reported in the past week, using data from the bug reporting feature in the user profile view. It is classified as a Type 1 Business Question (App Telemetry) because the data is directly generated from user interactions within the app. Each bug report is logged with a timestamp, enabling the app to calculate weekly totals. This information helps the development team monitor app stability, identify trends, and prioritize fixes, ensuring better performance and user satisfaction.

## Type 2 - Direct User Improvement

### How many days have passed since the user last contacted a landlord?

You can find the details of this BQ in [Sptint 2](https://github.com/ISIS3510-202420-Team23/Backend/wiki/Sprint-2%E2%80%93App-Implementation#type-2-Direct-User-Experience-Improvement)

### How many tenants have favorited the listings of a specific landlord in the last week?

This business question tracks the number of tenants who have favorited a specific landlord’s listings in the past week. It is classified as a Type 2 Business Question (Direct User Improvement) because it provides landlords with real-time insights into tenant interest, empowering them to make informed decisions about their listings. The question is answered through the landlord’s notifications view, which dynamically displays how many tenants have saved each listing in the last seven days. This feature improves user engagement by offering immediate feedback and helping landlords gauge the popularity of their properties.



<a href="https://github.com/user-attachments/assets/2df3e7c8-1839-45bf-b2d9-301b94de7f8f"> <img height="300" alt="ec-2-swift" src="https://github.com/user-attachments/assets/2df3e7c8-1839-45bf-b2d9-301b94de7f8f"> </a> <br> *Note: click on the image to view a larger version.* 


## Type 3 - New or Deprecated/Updated Features

### What percentage of property descriptions are left empty?
You can find the details of this BQ in [Sptint 2](https://github.com/ISIS3510-202420-Team23/Backend/wiki/Sprint-2%E2%80%93App-Implementation#type-3-Features-Analysis)

### How often has the user used the filter section in the past week?
You can find the details of this BQ in [Sptint 2](https://github.com/ISIS3510-202420-Team23/Backend/wiki/Sprint-2%E2%80%93App-Implementation#type-3-Features-Analysis)

### What percentage of available properties are actively listed versus the total number of properties?
You can find the detail of this BQ in [Sptint 3](https://github.com/ISIS3510-202420-Team23/Backend/wiki/Sprint-3-%E2%80%90-App-definition#type-3---Features-Analysis)


## Type 4 - Benefits from Data

### In which month of the year are the most offers published?
You can find the details of this BQ in [Sptint 2](https://github.com/ISIS3510-202420-Team23/Backend/wiki/Sprint-2%E2%80%93App-Implementation#type-4-Benefits-from-Data)
### What are the top 5 most viewed properties?
You can find the detail of this BQ in [Sptint 2](https://github.com/ISIS3510-202420-Team23/Backend/wiki/Sprint-2%E2%80%93App-Implementation#type-4-Benefits-from-Data)

## Type 5 - Mixed Type Questions

### Who are the top 3 most contacted landlords on the platform?
You can find the detail of this BQ in [Sptint 3](https://github.com/ISIS3510-202420-Team23/Backend/wiki/Sprint-3-%E2%80%90-App-definition#Type-5---Mixed-Type-Questions)

### Are there specific hours when user activity peaks on the app?
You can find the detail of this BQ in [Sptint 3](https://github.com/ISIS3510-202420-Team23/Backend/wiki/Sprint-3-%E2%80%90-App-definition#Type-5---Mixed-Type-Questions)

### What are the top 3 features with the most bug reports?

This question identifies the three features with the highest number of bug reports, using data collected through the new functionality in the user profile, which allows users to report issues directly from the app. It is a type 5 question (Mixed-Type Questions) as it combines two categories: Type 2 (Direct User Improvement), because it helps prioritize improvements in areas that directly impact the user experience, and Type 3 (New or Deprecated/Updated Features), as it evaluates the stability of new functionalities or identifies issues in recently updated or deprecated features. This enables developers to focus on critical areas and continuously enhance the app's quality.




# Ethics Video

Click [here](https://youtu.be/w1Xn7TRdoHE) to watch our Ethics Video for Sprint 4.

# Code and APKs

## Flutter 
APK
Sprint 4 swift release

## Swift
APK: Waiting for steps via email. 
Sprint 4 swift release


