# Introduction

Introducción aquí

# Table of Contents
1. [Implemented Business Questions](#Implemented-business-questions)
    * [Type 2 - Direct User Experience Improvement](#type-2-Direct-User-Experience-Improvement)
    * [Type 3 - Features Analysis](#type-3-Features-Analysis)
    * [Type 4 - Benefits from Data](#type-4-Benefits-from-Data)
2. [Analytics Pipeline](#analytics-pipeline)
3. [Architectural Design (AD)](#architectural-design)
    * [Flutter](#flutter)
    * [iOS](#iOS)
4. [Implemented Funcionalities](#implemented-functionalities)
5. [Views](#views)
6. [Ethics video](#ethics-video)
7. [Code](#code)



# Implemented Business Questions

This sprint focuses on addressing several business questions through an interactive Power BI dashboard for our housing app Andlet. Each question is designed to enhance our understanding of user behavior, property engagement, and overall platform performance. The implementation of these BQs provides valuable insights into both student preferences and landlord activity.

## Type 2 - Direct User Experience Improvement

* **How many days have passed since the user last contacted a landlord?**

This question monitors user engagement with landlords. It helps identify whether there is a need for notifications or reminders to re-engage users who have shown interest in a property but have not followed up. 

- **User Selection**: The dashboard provides an option to select a specific user by ID (email) to see the exact duration since their last interaction. If a landlord is selected, no information will appear, as this question is focused on student engagement.
- **Overall Engagement**: The dashboard also shows the average number of days since the last contact for all users, providing a broader perspective of user interaction on the platform.

*Utility*: Understanding this behavior helps in determining if users are losing interest after initial contact and whether intervention strategies like email reminders could improve engagement.

<img width="406" alt="image" src="https://github.com/user-attachments/assets/4dbd8c50-1bb8-4241-8daa-5ff4104c6689">

## Type 3 - Features Analysis

* **What percentage of property descriptions are left empty?**

This question evaluates the completeness of property descriptions provided by landlords. By monitoring this metric, we can assess whether landlords are providing sufficient information to potential tenants, which can influence the success of their listings.

*Visualization*: A pie chart displays the proportion of complete vs. empty descriptions, giving a quick overview of how comprehensive the property listings are.

*Utility*: This information can be used to encourage landlords to provide more detailed descriptions or even restrict publishing of listings without sufficient information.

<img width="642" alt="image" src="https://github.com/user-attachments/assets/bd05f184-d9b6-4527-955c-e808f931c4c0">

* **How often has the user used the filter section in the past week?**

This question tracks the usage frequency of the filter section, which is a critical feature in helping students find suitable housing. The ability to search and filter listings based on criteria such as price, location, and amenities directly impacts the user experience.

- **User Selection**: The dashboard allows the user to select a specific user by ID (email) to view how many times that user has used the filters.
- **Date Range**: The dashboard provides the option to select a time range for this query. By default, it is set to show data for the past week.

*Utility*: This analysis helps understand which days or times of the week the filtering feature is most utilized, allowing for targeted enhancements or promotional efforts.

<img width="838" alt="image" src="https://github.com/user-attachments/assets/54b18d20-b7c0-4e98-9373-4fc91bdbebe6">

## Type 4 - Benefits from Data

* **In which month of the year are the most offers published?**

Understanding when landlords are most active in publishing new listings can guide our marketing strategies and help balance supply and demand. It can also assist students in planning their housing searches according to availability peaks.

*Visualization*: A bar chart displays the number of offers published each month, highlighting trends in property availability throughout the year.

*Utility*: Knowing peak listing times allows us to suggest optimal times for students to start their housing search and can inform landlords when to publish listings for maximum exposure.

<img width="635" alt="image" src="https://github.com/user-attachments/assets/24020ebc-5a6e-4b8c-b41a-2feccaaec954">

* **What are the top 5 most viewed properties?**

This question identifies the most popular properties based on user views, giving insight into what types of accommodations attract the most attention.

*Visualization*: A tree map visualization is used to show the top 5 most viewed properties. Each rectangle represents a property, with the size of the rectangle indicating the number of views. The title of each property and the corresponding view count are displayed inside each rectangle, allowing for easy comparison of view counts between properties.

*Utility*: This information is valuable for landlords to understand which properties are performing well and why. Additionally, it helps refine our search algorithms to promote similar properties.

<img width="822" alt="image" src="https://github.com/user-attachments/assets/6a987577-a323-4054-9261-4fb637e6a68b">


# Analytics Pipeline

# Architectural design


## Data models


![Datamodel drawio](https://github.com/user-attachments/assets/2d42809d-7321-41c8-88b8-9e1f60d43a58)

The data model of our app is designed to efficiently manage and organize the core components of property rentals, users, and their interactions. At the heart of the model are entities such as User, Offer, Property, and User Actions, each serving a key purpose. The User model stores essential details like the user's name, email, type (landlord or student), and profile photo. The Offer model represents rental listings, including details like monthly price, number of rooms, bathrooms, and the type of rental (e.g., a room or entire place). Each offer is tied to a Property, which provides further context with details such as location, address, description, and property images. The User Actions model records user activities, such as filtering, contacting landlords, or publishing offers, along with the timestamps of each action. Additionally, the User Views model tracks the number of views related to user preferences, like preferences for offers with or without roommates. This structure ensures smooth management of interactions and listings, enabling a personalized experience for users based on their engagement and activity history.


## Components diagram

## Flutter

### Architecture Pattern

### Design Pattern

## iOS

### Architecture Pattern

### Design Pattern

#### Singleton Pattern in the LocationManager
The Singleton Pattern is a creational design pattern that restricts the instantiation of a class to one object and provides a global point of access to that instance. In the context of our app, the LocationManager class follows the Singleton Pattern. By ensuring that only one instance of the location manager exists, we guarantee that geofencing and location tracking is managed consistently across the app.

<img width="630" alt="image" src="https://github.com/user-attachments/assets/ebefa551-199b-4220-beeb-218d79a03277">

<img width="547" alt="image" src="https://github.com/user-attachments/assets/30ac4115-fed9-40d0-8be2-5928a4132ee9">


**Why use Singleton here?**\
In the case of LocationManager, we need to ensure that location services (such as geofencing around the university) are managed centrally. If there were multiple instances of LocationManager, it could lead to unnecessary memory overhead, conflicting location data, or duplicate notifications. A Singleton ensures that there is a single, consistent source of truth for location data, which simplifies management and enhances performance.





#### Observer Pattern (ObservableObject and @Published)
The Observer Pattern allows objects to be notified of changes in state without tightly coupling the observer to the subject. This pattern is a key part of SwiftUI’s architecture, especially through ObservableObject and @Published properties. The Observer Pattern is used extensively in our application to keep the UI updated based on changes in data models or view models.

<img width="559" alt="image" src="https://github.com/user-attachments/assets/56ba3408-9237-4b5a-9ce7-1029a02e0c70">


**Why use Observer here?**\
In our app, view models like OfferRentViewModel and AuthenticationViewModel use the @Published property and conform to ObservableObject, allowing the UI (i.e., SwiftUI views) to automatically react to changes in state. This is crucial for a dynamic, data-driven app where UI components need to reflect changes in real-time without manually triggering updates. This decouples the business logic (like fetching offers or managing authentication) from the UI, allowing for cleaner, more modular code.

#### Factory Pattern in View Generation
The Factory Pattern is a creational design pattern that provides an interface for creating objects in a super class but allows subclasses to alter the type of objects that will be created. In our application, we implement a version of the Factory Pattern when dynamically determining which view to navigate to based on the user's role or state.

<img width="854" alt="image" src="https://github.com/user-attachments/assets/226b3d2a-bf6f-4eaf-a8b0-355f97e1aecb">


**Why use Factory here?**\
The Factory Pattern is used when the app needs to decide which specific view to show dynamically, such as whether a user should be directed to the StudentHomeView, LandlordHomeView, or ProfilePickerView depending on their user type. This approach abstracts away the direct instantiation of views and allows for flexible view generation based on runtime conditions.




# Implemented Functionalities

# Views

# Ethics Video

# Code

## Flutter release

## Swift release

