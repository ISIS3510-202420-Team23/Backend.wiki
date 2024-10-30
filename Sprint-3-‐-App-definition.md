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

### Flutter

### Swift

## Caching Strategies

### Flutter

### Swift

## Multi-Threading/Concurrency Strategies

### Flutter

### Swift

## Local Storage Strategies

### Flutter

### Swift

# Ethics Video


# Code and APKs

## Flutter 


## Swift 


