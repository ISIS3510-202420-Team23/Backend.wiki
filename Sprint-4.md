# Introduction

# Table of Contents
1. [Eventual connectivity scenarios](#eventual-connectivity-scenarios)
2. [Implemented Business Questions](#Implemented-business-questions)
    * [Type 3 - Features Analysis](#type-3---Features-Analysis)
    * [Type 5 - Mixed Type Questions](#Type-5---Mixed-Type-Questions)
    * [Type 5 - Mixed Type Questions](#Type-5---Mixed-Type-Questions)
3. [Analytics Pipeline](#analytics-pipeline)
    * [Pipeline Design and Process](#pipeline-design-and-process)
    * [New Business Questions](#new-business-questions)
4. [Implemented Funcionalities](#implemented-functionalities)
    * [Eventual Connectivity Strategies](#Eventual-Connectivity-Strategies)
    * [Caching Strategies](#caching-strategies)
    * [Multi-Threading/Concurrency Strategies](#Multi-ThreadingConcurrency-Strategies)
    * [Local Storage Strategies](#Local-Storage-Strategies)
5. [Ethics Video](#ethics-video)
6. [Code and APKs](#Code-and-APKs)

# Eventual Connectivity Scenarios


| Title                          | Banner indicating loss of connection on the tenant's homepage                                                                                                 |
|-----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| **Event Description**             | While a tenant is browsing the homepage and loses internet connection, offers will not be updated if an offer is created or its status is modified. |
| **System Response**               | The system should respond by displaying a banner at the top of the screen while the user is offline, indicating that offers will not be updated. However, the user can continue browsing normally, accessing offer details or filtering offers. |
| **Possible Antipatterns**         | Content loss, inability to view available offers, inability to access offer details, missing images. |
| **Caching and retrieving strategy** | Offers are cached in memory (NSCache) for offline access. Images are cached in memory (NSCache) and saved on disk. |
| **Storage type**                  | Local > Private > Storage > Cache (NSCache for memory cache, disk for persistent image storage) |
| **Stored data type**              | Offers: Array of Offers. <br> Images: JPEG data (stored on disk, with memory cache) |
| **Screenshots**                   | <a href="https://github.com/user-attachments/assets/22a36c95-9b2a-46de-90f7-f936315d8868"> <img height="400" alt="ec-1-swift" src="https://github.com/user-attachments/assets/22a36c95-9b2a-46de-90f7-f936315d8868"></a> <a href="https://github.com/user-attachments/assets/e4d41285-bfc7-4ce9-b7b8-edb512f3bb6a"> <img height="400" alt="ec-1-swift" src="https://github.com/user-attachments/assets/e4d41285-bfc7-4ce9-b7b8-edb512f3bb6a"></a> <br> *Note: click on the images to view a larger version.* )
|
| **Notes**                         | Both the text of the offers and their corresponding images are cached; however, they are stored differently. Cached images are used both online and offline. |


| Title                          | Banner indicating loss of connection on the landlord's homepage                                                                                                 |
|-----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| **Event Description**             | While a landlord is browsing their offers and loses internet connection, new offers cannot be created, nor can the status of an existing offer be changed (e.g., from available to leased). |
| **System Response**               | The system should respond by displaying a banner at the top of the screen while the user is offline, indicating that new offers cannot be created, nor can the status of offers be updated. However, landlords can still view their existing offers on the homepage, along with images and specific details. The status change option is disabled to avoid inconsistencies since changes cannot be updated in the database, which would lead online users to see the outdated status. |
| **Possible Antipatterns**         | Content loss, inability to view offers, missing images, failure of "publish offer" or "change status" buttons to reappear when the connection returns. |
| **Caching and retrieving strategy** | Offers are cached in memory (NSCache) for offline access. Images are cached in memory (NSCache) and also saved on disk. |
| **Storage type**                  | Local > Private > Storage > Cache (NSCache for in-memory caching, disk for persistent image storage) |
| **Stored data type**              | Offers: Array of offers. <br> Images: JPEG data (stored on disk, with a memory cache). |
| **Screenshots**                   | <a href="https://github.com/user-attachments/assets/1afb1b40-d932-4934-8611-ae2b5909b634"> <img height="400" alt="ec-2-swift" src="https://github.com/user-attachments/assets/1afb1b40-d932-4934-8611-ae2b5909b634"> </a> <a href="https://github.com/user-attachments/assets/a904e2f4-9cb6-45cb-8b2d-a280a7255381"> <img height="400" alt="ec-3-swift" src="https://github.com/user-attachments/assets/a904e2f4-9cb6-45cb-8b2d-a280a7255381"> </a>  <br> *Note: click on the images to view a larger version.* 
|
| **Notes**                         | Both the text of the offers and their corresponding images are cached, though they are stored differently. Cached images are available for both online and offline use. Status changes are disabled offline, as they cannot be immediately reflected in the database, which could lead online users to see the original status. |


| Title                          | Publishing property offline - Loss of connection during "Save" action                                                                                                 |
|-----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| **Event Description**             | When a landlord is filling out the form to publish a new property and loses internet connection before or during the "Save" action. |
| **System Response**               | Upon pressing "Save," the system displays a banner message for 5 seconds informing the user, "⚠️ Your listing will be published once internet is restored." The user remains on Step 3 without additional action required. The app then stores the listing locally and waits for an internet reconnection to publish the listing. |
| **Publishing upon Reconnection** | When internet connectivity is restored, the app automatically publishes the saved listing to Firebase. Once published, the landlord’s homepage is refreshed to display the new listing with a success notification at the top: "Your property has been published successfully." |
| **Possible Antipatterns**         | The property might remain unpublished if reconnection fails or if the system fails to detect restored connectivity. |
| **Caching and retrieving strategy** | The listing data is temporarily cached in local storage. Once the internet is reestablished, the listing is transferred to Firebase, and the local cache for this listing is cleared. |
| **Storage type**                  | Local Storage (for temporary caching) > Firebase Storage (for final publication) |
| **Stored data type**              | Listing Details: Text data and image files |
| **Screenshots**                   | <a href="https://github.com/user-attachments/assets/bad1bf00-dca0-40c1-9ee5-1542977b68e6"> <img height="400" alt="ec-3-swift" src="https://github.com/user-attachments/assets/bad1bf00-dca0-40c1-9ee5-1542977b68e6"> </a> <a href="https://github.com/user-attachments/assets/c1255302-a804-4ac1-b567-1a7554b7a1d1"> <img height="400" alt="ec-3-swift" src="https://github.com/user-attachments/assets/c1255302-a804-4ac1-b567-1a7554b7a1d1"> </a> <a href="https://github.com/user-attachments/assets/ecb7cc92-bead-494e-823f-aa614bbb076e"> <img height="400" alt="ec-3-swift" src="https://github.com/user-attachments/assets/ecb7cc92-bead-494e-823f-aa614bbb076e"> </a> <br> *Note: click on the images to view a larger version.* |
| **Notes**                         | The temporary cache ensures listing data persistence until it is published to Firebase. The success notification upon publication only appears if the listing was saved offline and published after reconnection. |


# Implemented Business Questions


## Type 3 - Features Analysis

### **What percentage of available properties are actively listed versus the total number of properties?**

This metric helps assess the ratio of currently available properties against the total properties listed on the platform, giving insights into how much of the supply is open for new tenants. A higher percentage of available properties may indicate ample options for tenants, whereas a lower percentage could reflect high demand or limited availability.

This information is displayed in a pie chart, where each segment represents either "Available Properties" or "Occupied Properties." This visualization provides an immediate understanding of the current state of availability across all properties, helping landlords and tenants gauge the demand.

<img width="493" alt="image" src="https://github.com/user-attachments/assets/fa5afa30-3940-4e4c-9b8c-ddc562bd8aaa">

## Type 5 - Mixed Type Questions

### **Who are the top 3 most contacted landlords on the platform?**

Identifying the most contacted landlords could help enhance user experience by featuring highly sought-after listings or improving communication tools for these interactions. This insight also helps Andlet assess landlord engagement and potentially refine the platform by providing these popular landlords with incentives or additional features.

The data is represented as a bar chart, where each bar shows the number of contacts for each of the top three landlords. By highlighting the most engaged landlords, we can explore potential platform improvements or recognition programs to enhance their experience and retain high-value users.

<img width="524" alt="image" src="https://github.com/user-attachments/assets/a8d9abff-3c6e-4f3e-92eb-d7f1db07d2b0">


## Type 5 - Mixed Type Questions

### **Are there specific hours when user activity peaks on the app?**

Understanding the peak activity hours allows us to determine when users are most engaged with the platform, helping to inform notification timings, optimize server load, and schedule property postings to maximize exposure. This question tracks user interactions throughout the day to reveal any time-specific trends in engagement.

The data is visualized in a line chart showing user activity per hour. This allows us to identify specific time frames where user engagement is highest and focus marketing and support efforts accordingly.

<img width="635" alt="image" src="https://github.com/user-attachments/assets/c7004a0a-f090-472e-b4b1-fc0b84c618e3">



# Analytics Pipeline

Our analytics pipeline is designed to extract data from Firestore collections, process it with Pandas dataframes, and store it in Google Sheets for easy integration with Google Looker. The pipeline extracts data from three key Firestore collections: `user_actions`, `properties`, and `offers`, transforming it into structured tables that are used to answer specific business questions (BQs) for the **Andlet** application.

For a full overview of how previous BQs were addressed, refer to the documentation for [Sprint 2](https://github.com/ISIS3510-202420-Team23/Backend/wiki/Sprint-2–App-Implementation).

![Sitemap Whiteboard in Green Purple Basic Style-3](https://github.com/user-attachments/assets/ad96ffe2-ad81-4fb1-97e3-e7c5b773f177)

## Pipeline Design and Process

The pipeline begins by querying the `user_actions` collection, which logs user interactions within the app. Each action represents an event, such as contacting a landlord, applying filters, or publishing a property. This data is processed and organized to address the BQs outlined below.

### New Business Questions

The new questions for this sprint involve analyzing peak user activity hours, identifying the top contacted landlords, and determining the percentage of properties that are actively listed. Each section below details the transformations and analysis used to answer these questions.

## Type * - User Engagement Insights

### **Are there specific hours when user activity peaks on the app?**

This question analyzes user activity patterns by examining the time of day when users are most active. By identifying these peak hours, the platform can optimize notifications, support availability, and marketing efforts.

#### Process
1. **Filter User Actions**: From the `user_actions` collection, filter records where the `action` is `peak`, representing activity logs where user engagement is highest.
2. **Extract Hour Information**: Convert the `date` column to retain only the hour (e.g., "17:00" for 5 PM) from the original datetime format.
3. **Aggregate by Hour**: Count the number of peak actions occurring at each hour and store this in a new dataframe `df_horas`.
4. **Store Results**: Save the `df_horas` dataframe, which will be displayed in Looker for visualization of activity patterns.

#### Output Table Example

The final table allows us to identify peak engagement hours, formatted as:

| date | count |
|------|-------|
| 5:00 | 4     |
| 8:00 | 5     |
| 12:00| 1     |
| 17:00| 1     |
| 18:00| 1     |
| 20:00| 2     |
| 23:00| 1     |

## Type * - Key Landlord Engagement

### **Who are the top 3 most contacted landlords on the platform?**

This BQ aims to identify the most frequently contacted landlords, providing insights into which landlords and properties attract the most attention from potential tenants. This can inform feature improvements or targeted support for high-value landlords.

#### Process
1. **Filter by Contact Action**: From `user_actions`, select records where `action` is `landlordContacted`, indicating instances when a user reached out to a landlord.
2. **Aggregate Contacts**: Group the data by `user_id` (landlord) and count the number of `landlordContacted` actions for each landlord.
3. **Identify Top Contacts**: Sort the counts in descending order and select the top 3 landlords.
4. **Store Results**: The aggregated data is then uploaded to Google Sheets for visualization in Looker.

#### Output Table Example

The resulting table displays the most contacted landlords, which can be viewed as:

| landlord                  | contacts |
|---------------------------|----------|
| sofitor45@gmail.com       | 23       |
| tamaiothais@gmail.com     | 19       |
| arancru@gmail.com         | 15       |

## Type 3 - Features Analysis

### **What percentage of available properties are actively listed?**

This BQ helps gauge the ratio of properties that are currently available for rent versus the total properties listed on the platform, offering insights into property availability and potential demand levels.

#### Process
1. **Filter Properties by Status**: Extract data from the `offers` collection, which includes the `is_active` field, representing the availability status of each property.
2. **Calculate Percentage**: Count the total number of properties and the number marked as "Active" in the `is_active` column.
3. **Determine Active Ratio**: Divide the number of active properties by the total number of properties to obtain the percentage of properties that are actively listed.
4. **Store Results**: The calculated percentage is saved in Google Sheets and visualized in Looker.

#### Output Table Example

The final table showing active versus inactive properties is structured as:

| Status   | Count  |
|----------|--------|
| Active   | 78     |
| Inactive | 22     |

This breakdown helps us track availability trends on the platform.

## Summary of Data Transformation and Storage

The final datasets are saved as CSV files and uploaded to Google Sheets, ensuring compatibility with Looker for dashboard visualization. Each CSV corresponds to a specific BQ:
- `user_actions.csv`: Stores user interaction logs for tracking `days_since_contact` and `landlordContacted` actions.
- `ofertas.csv`: Holds property and offer data, allowing for analysis of active listings and other property attributes.
- `peak_hours.csv`: Contains hourly activity data for peak engagement analysis.

The data in Google Sheets is structured for seamless connection with Looker, allowing for real-time insights and visualizations that answer our key business questions.


## Final Documentation Links

- [Pipeline Repository](https://github.com/ISIS3510-202420-Team23/Analytics?tab=readme-ov-file)
- [Looker Dashboard](https://lookerstudio.google.com/u/0/reporting/2a1b4818-3834-425e-b33c-1d4339e47f91/page/OSmDE)


# Implemented Funcionalities

Here are all the features currently included in the app, including those from the previous sprint.Since the features implemented in Sprint 2 already provided connectivity handling and multithreading capabilities, the Swift team did not need to add new functionalities in these areas. However, for the Flutter team, it was necessary to implement the Favorite Listings feature in this sprint.

* **User Authentication:** We integrated Google sign-in to allow users to log in easily and quickly. After authentication, users can choose their role within the app, either as a tenant or as a landlord.

* **Context-Aware System:** We've implemented a smart notification that triggers when the app detects that the user is near the University. This notification reminds them that they can find their ideal housing close to the University using Andlet, providing a personalized experience based on their geographical context.

* **Smart Feature:** The homepage listings for tenants are personalized based on user preferences. The app analyzes the listings they’ve liked, specifically focusing on the number of roommates. For instance, if the user has shown a preference for listings without roommates, those listings will be shown first, and vice versa.

* **Custom Query (Type 2 BQ):** To answer the question "How many days have passed since the user last contacted a landlord?" a notification will be sent to the user if more than two weeks have passed without contacting a landlord, reminding them that they can find their ideal home on Andlet.

* **Filter Options for Tenant Homepage:** Tenants can filter listings on their homepage, allowing them to find listings that meet their specific criteria such as price, proximity to campus, and more. This enhances the search experience and makes it easier for tenants to find what they’re looking for.

* **Contact Feature for Tenant:** Tenants can easily contact landlords through a direct link to their email, facilitating quick and straightforward communication between both parties.

* **Landlord Profile (Swift App):** In the Swift version of the app, there is a dedicated profile for landlords where they can create new listings. This functionality enables landlords to manage their properties directly from the app.

* **Publishing Control and View Tracking for Listings (Swift App):** Landlords in the Swift app can choose whether each listing is public or private. Additionally, they can see the number of views each listing has received, providing valuable insights into tenant interest.

* **Favorite Listings (Flutter App):** In the Flutter version of the app, tenants have a dedicated section in their profile for favorite listings. This feature allows users to save and easily revisit listings they’re interested in, enhancing their user experience and engagement.

* **Sensor Integration (Swift App):** We've used the device's accelerometer to enhance user interaction. If a user applies filters to the listings and wants to clear all filters quickly, they can simply shake their phone, and all applied filters will be reset.

* **External Service Integration:** Users can view and post listings on our platform. All this information is stored using an external service—Firebase Firestore—for data management. Additionally, images are hosted using Firebase Storage, ensuring secure and scalable handling of multimedia assets.

## Eventual Connectivity Strategies

Each feature in the app is designed to handle eventual connectivity, either by continuing to function offline or by notifying users of modified feature availability. When the app detects no internet connection, alerts are displayed: tenants are informed that offer listings and their availability won’t be updated, while landlords are notified that they won’t be able to create new listings or change their availability status.

For displaying listings on the homepage (for both tenant and landlord views), we implemented an online-first strategy, ensuring that the app tries to fetch the latest data from the server whenever possible. However, for user names and profile pictures, an offline-first strategy is used, retrieving this data from local storage to provide a seamless experience even when the network is unavailable.

Filtering functionality remains fully operational offline, with filters applied to cached listings instead of real-time server data, ensuring tenants can still browse relevant listings without an active internet connection.


## Caching Strategies

In the Flutter version of the app, we implement caching to enhance performance and ensure data availability during offline scenarios. Our caching strategies utilize Hive, a lightweight and efficient local storage mechanism designed for high performance with simplicity in handling NoSQL databases. Here's a detailed look at our approach:

1. **Initialization and Setup**:
   - Hive is initialized at the start of the application lifecycle. This is typically done in the main.dart file where we set up our Hive databases and register the custom adapters needed for complex types that aren't natively supported.
   - We open Hive boxes for different data types such as properties, offers, and user profiles which help in segregating and managing the data efficiently.

2. **Data Storage and Retrieval**:
   - Upon fetching data from our backend services, data is stored in respective Hive boxes. This allows the application to serve data from local storage when there is no network connectivity.
   - Properties, offers, and user details are stored as soon as they are fetched, with each entity having its Hive box for quick read and write operations.

3. **Updating and Maintaining Cache**:
   - The cache is updated regularly when the app fetches new data from the server. If there are updates or new entries, the cache is refreshed to keep the data current.
   - We implement a cache invalidation strategy where outdated or unused data is purged from Hive boxes to free up space and maintain cache relevance.

4. **Offline Data Handling**:
   - In offline mode, the app continues to function seamlessly by retrieving data from Hive. This ensures that users can access features without disruption.
   - Cached data includes essential details necessary for the app’s functionality, reducing the need for constant internet access.

In the Swift version of the app, we used NSCache for caching. As a caching strategy, the app caches the top ten listings on each user’s homepage. These listings are dynamically selected based on each user's specific preferences regarding the number of roommates, so they may differ from one user to another. The cached listings are compared with the latest data from Firebase whenever an internet connection is reestablished. If the listings remain unchanged, the cache is preserved; if there are updates, the cached listings are refreshed. Both listing images and details are stored in cache, ensuring quick access even without connectivity. This functionality is implemented for both landlord and tenant homepages.

## Multi-Threading/Concurrency Strategies

### Flutter
To efficiently manage tasks that involve high computational loads or I/O operations, we utilize Dart’s built-in support for concurrency with Isolates:

1. **Use of Isolates**:
   - Isolates are used to run expensive tasks in the background, such as data processing or batch updates, without blocking the main UI thread.
   - This is crucial for maintaining a smooth and responsive user interface, particularly when dealing with large datasets or operations like image processing and data synchronization.

2. **Concurrency in Data Processing**:
   - For operations that require concurrency, such as parsing large JSON payloads or performing batch operations on the database, we offload these tasks to separate isolates.
   - This approach helps in optimizing performance and ensures that the user interface remains responsive at all times.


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


### Swift

In order to provide a seamless user experience, especially in scenarios of intermittent or no connectivity, several key aspects of user interaction and data are stored locally. This allows the app to continue functioning smoothly and to preserve user preferences and interactions. Below are the main strategies implemented for local data storage:

1. **Tracking Tenant Viewing Preferences**: The app stores the number of property details each tenant has viewed, specifically distinguishing between properties with roommates and those without. This ensures that the smart feature of organizing listings based on these preferences works seamlessly, even when the app is offline.

2. **Offline Property View Count**: When there’s no internet connection, the app keeps a local count of property views, categorized by properties with or without roommates. Once connectivity is restored, these counts are used to update the view totals in Firebase, ensuring that each user’s viewing data remains accurate.

3. **User Profile Caching**: The name and profile picture of each user are stored locally, allowing quick display of this information without requiring a network request.

4. **Listing Publisher Details**: For each listing, the name of the user who posted the property is saved locally. This allows tenants to see the listing owner’s information without delay, regardless of connectivity status.

5. **Persistent Filter Preferences**: User-selected search filters, including start and end dates, price range, and distance from campus, are stored locally using `AppStorage`. This allows users to maintain and reuse filter settings across sessions without needing to reapply them, enhancing the experience by saving time and ensuring consistency in property searches. Filter preferences are easily retrievable and can be modified or reset by the user as desired.

   **Filter Application and Multithreading**: 
   - When a user applies filters to search for properties, the app retrieves previously stored preferences through `AppStorage` and loads them into the `FilterViewModel`. The user can adjust criteria such as start and end dates, price limits, and campus proximity, which are stored as timestamps and numerical values.
   - To improve the performance of the filtering process, multithreading is applied using `DispatchGroup`. This approach manages multiple filter operations concurrently, ensuring that each filter criteria is checked in parallel rather than sequentially. The use of `DispatchGroup` allows the app to efficiently process each property listing against the selected criteria without affecting the app’s responsiveness.
   - Once all filtering tasks are completed, the app merges and presents the results on the main thread, offering users a smooth and optimized experience when viewing filtered property listings.

6. **Offline Property Publishing for Landlords**: When a landlord attempts to publish a property without internet connection, the app sets `publishedOffline` to `true` using `AppStorage`, marking the publication as offline. A banner displays a message stating that the property will be published once the connection is restored. Additionally:
   - **Property Data Storage**: The property data entered by the landlord in Step 3 of the form (including details such as address, description, and images) is stored temporarily in memory via `PropertyOfferData`.
   - **Connectivity Monitoring**: The `NetworkMonitor` class listens for network status changes. Upon reconnection, it triggers a check in the `HomepageRentView`, where a refresh operation is initiated if `publishedOffline` is `true`.
   - **Automatic Upload to Firebase**: Once online, `savePropertyAsync` in `PropertyViewModel` is invoked. This function retrieves the temporarily stored `PropertyOfferData`, generates a unique property ID, and saves the property data to Firebase Firestore. Images are uploaded to Firebase Storage as separate asynchronous tasks. When completed, the upload triggers the `offerSaveCompleted` notification, refreshing the offers in `HomepageRentView` and displaying a success banner. Finally, `publishedOffline` is reset to prevent repeat uploads.

In the case of Swift, **UserDefaults** and **AppStorage** were used to implement these local storage strategies, ensuring persistence across sessions.

# Ethics Video

Click [here](https://youtu.be/YCsmu_bTvWk) to watch our Ethics Video for Sprint 3.

# Code and APKs

## Flutter 
[APK](https://github.com/ISIS3510-202420-Team23/FlutterApp/blob/main/build/app/outputs/flutter-apk/app-release.apk)

## Swift 
[Sprint 3 swift release](https://github.com/ISIS3510-202420-Team23/AndletSwift/releases/tag/3.0.0)


