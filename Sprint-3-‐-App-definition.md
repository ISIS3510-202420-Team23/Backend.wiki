# Introduction

# Table of Contents
1. [Eventual connectivity scenarios](#eventual-connectivity-scenarios)
2. [Implemented Business Questions](#Implemented-business-questions)
    * [Type 3 - Features Analysis](#type-3---Features-Analysis)
    * [Type 4 - Benefits from Data](#type-4---Benefits-from-Data)
3. [Implemented Funcionalities](#implemented-functionalities)
    * [Eventual Connectivity Strategies](#Eventual-Connectivity-Strategies)
    * [Caching Strategies](#caching-strategies)
    * [Multi-Threading/Concurrency Strategies](#Multi-ThreadingConcurrency-Strategies)
    * [Local Storage Strategies](#Local-Storage-Strategies)
4. [Ethics video](#ethics-video)
5. [Code and APKs](#Code-and-APKs)


# Eventual Connectivity Scenarios


| Title                          | Banner indicating loss of connection on the tenant's homepage                                                                                                 |
|-----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| **Event Description**             | While a tenant is browsing the homepage and loses internet connection, offers will not be updated if an offer is created or its status is modified. |
| **System Response**               | The system should respond by displaying a banner at the top of the screen while the user is offline, indicating that offers will not be updated. However, the user can continue browsing normally, accessing offer details or filtering offers. |
| **Possible Antipatterns**         | Content loss, inability to view available offers, inability to access offer details, missing images. |
| **Caching and retrieving strategy** | Offers are cached in memory (NSCache) for offline access. Images are cached in memory (NSCache) and saved on disk. |
| **Storage type**                  | Local > Private > Storage > Cache (NSCache for memory cache, disk for persistent image storage) |
| **Stored data type**              | Offers: Array of Offers. <br> Images: JPEG data (stored on disk, with memory cache) |
| **Screenshots**                   | <a href="https://github.com/user-attachments/assets/22a36c95-9b2a-46de-90f7-f936315d8868"> <img height="400" alt="ec-1-swift" src="https://github.com/user-attachments/assets/22a36c95-9b2a-46de-90f7-f936315d8868"> </a> <br> *Note: click on the images to view a larger version.* |
| **Notes**                         | Both the text of the offers and their corresponding images are cached; however, they are stored differently. Cached images are used both online and offline. |


| Title                          | Banner indicating loss of connection on the landlord's homepage                                                                                                 |
|-----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| **Event Description**             | While a landlord is browsing their offers and loses internet connection, new offers cannot be created, nor can the status of an existing offer be changed (e.g., from available to leased). |
| **System Response**               | The system should respond by displaying a banner at the top of the screen while the user is offline, indicating that new offers cannot be created, nor can the status of offers be updated. However, landlords can still view their existing offers on the homepage, along with images and specific details. The status change option is disabled to avoid inconsistencies since changes cannot be updated in the database, which would lead online users to see the outdated status. |
| **Possible Antipatterns**         | Content loss, inability to view offers, missing images, failure of "publish offer" or "change status" buttons to reappear when the connection returns. |
| **Caching and retrieving strategy** | Offers are cached in memory (NSCache) for offline access. Images are cached in memory (NSCache) and also saved on disk. |
| **Storage type**                  | Local > Private > Storage > Cache (NSCache for in-memory caching, disk for persistent image storage) |
| **Stored data type**              | Offers: Array of offers. <br> Images: JPEG data (stored on disk, with a memory cache). |
| **Screenshots**                   | <a href="https://github.com/user-attachments/assets/1afb1b40-d932-4934-8611-ae2b5909b634"> <img height="400" alt="ec-2-swift" src="https://github.com/user-attachments/assets/1afb1b40-d932-4934-8611-ae2b5909b634"> </a> <a href="https://github.com/user-attachments/assets/0267e6f1-bf10-412f-99fb-16237ce5f383"> <img height="400" alt="ec-3-swift" src="https://github.com/user-attachments/assets/0267e6f1-bf10-412f-99fb-16237ce5f383"> </a>  <br> *Note: click on the images to view a larger version.* |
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

### **What percentage of property descriptions are left empty?**


### **How often has the user used the filter section in the past week?**


## Type 4 - Benefits from Data

### **In which month of the year are the most offers published?**

### **What are the top 5 most viewed properties?**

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

As a caching strategy, the app caches the top ten listings on each user’s homepage. These listings are dynamically selected based on each user's specific preferences regarding the number of roommates, so they may differ from one user to another. The cached listings are compared with the latest data from Firebase whenever an internet connection is reestablished. If the listings remain unchanged, the cache is preserved; if there are updates, the cached listings are refreshed. Both listing images and details are stored in cache, ensuring quick access even without connectivity. This functionality is implemented for both landlord and tenant homepages.

In the Flutter version...
In the Swift version of the app, we used NSCache for caching.

## Multi-Threading/Concurrency Strategies

### Flutter

### Swift

## Local Storage Strategies

### Flutter

### Swift

In order to provide a seamless user experience, especially in scenarios of intermittent or no connectivity, several key aspects of user interaction and data are stored locally. This allows the app to continue functioning smoothly and to preserve user preferences and interactions. Below are the main strategies implemented for local data storage:

1. **Tracking Tenant Viewing Preferences**: The app stores the number of property details each tenant has viewed, specifically distinguishing between properties with roommates and those without. This ensures that the smart feature of organizing listings based on these preferences works seamlessly, even when the app is offline.

2. **Offline Property View Count**: When there’s no internet connection, the app keeps a local count of property views, categorized by properties with or without roommates. Once connectivity is restored, these counts are used to update the view totals in Firebase, ensuring that each user’s viewing data remains accurate.

3. **User Profile Caching**: The name and profile picture of each user are stored locally, allowing quick display of this information without requiring a network request.

4. **Listing Publisher Details**: For each listing, the name of the user who posted the property is saved locally. This allows tenants to see the listing owner’s information without delay, regardless of connectivity status.

5. **Offline Property Publishing for Landlords**: When a landlord attempts to publish a property without internet connection, the app sets `publishedOffline` to `true` using `AppStorage`, marking the publication as offline. A banner displays a message stating that the property will be published once the connection is restored. Additionally:
   - **Property Data Storage**: The property data entered by the landlord in Step 3 of the form (including details such as address, description, and images) is stored temporarily in memory via `PropertyOfferData`.
   - **Connectivity Monitoring**: The `NetworkMonitor` class listens for network status changes. Upon reconnection, it triggers a check in the `HomepageRentView`, where a refresh operation is initiated if `publishedOffline` is `true`.
   - **Automatic Upload to Firebase**: Once online, `savePropertyAsync` in `PropertyViewModel` is invoked. This function retrieves the temporarily stored `PropertyOfferData`, generates a unique property ID, and saves the property data to Firebase Firestore. Images are uploaded to Firebase Storage as separate asynchronous tasks. When completed, the upload triggers the `offerSaveCompleted` notification, refreshing the offers in `HomepageRentView` and displaying a success banner. Finally, `publishedOffline` is reset to prevent repeat uploads.

In the case of Swift, **UserDefaults** and **AppStorage** were used to implement these local storage strategies, ensuring persistence across sessions.

# Ethics Video


# Code and APKs

## Flutter 


## Swift 


