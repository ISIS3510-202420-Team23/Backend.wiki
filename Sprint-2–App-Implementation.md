# Introduction

The goal of this phase in the **Andlet** project was to advance the mobile application development, bringing our design to life following the prototype stage of the design thinking methodology. Our focus centered on implementing the app's core features while making well-justified architectural decisions. Throughout this process, we concentrated on developing intelligent functionalities, integrating context-aware features, using device sensors, and connecting with backend services such as Firebase. In this sprint, we aimed to tackle key business questions, build an efficient analytics pipeline, and structure a robust, scalable architecture to ensure the app can adapt to future requirements. Our development was guided by best practices in version control, using a structured Git Workflow. Lastly, we carefully considered the ethical implications of our work, addressing them in our ethics video and making sure that user data handling and interactions are done responsibly.

# Table of Contents
1. [Implemented Business Questions](#Implemented-business-questions)
    * [Type 2 - Direct User Experience Improvement](#type-2-Direct-User-Experience-Improvement)
    * [Type 3 - Features Analysis](#type-3-Features-Analysis)
    * [Type 4 - Benefits from Data](#type-4-Benefits-from-Data)
2. [Analytics Pipeline](#analytics-pipeline)
3. [Architectural Design (AD)](#architectural-design)
    * [Flutter](#flutter)
    * [iOS](#iOS)
4. [Views](#views)
5. [Implemented Funcionalities](#implemented-functionalities)
6. [Ethics video](#ethics-video)
7. [Code](#code)



# Implemented Business Questions

This sprint focuses on addressing several business questions through an interactive Power BI dashboard for our housing app Andlet. Each question is designed to enhance our understanding of user behavior, property engagement, and overall platform performance. The implementation of these BQs provides valuable insights into both student preferences and landlord activity.

## Type 2 - Direct User Experience Improvement

### **How many days have passed since the user last contacted a landlord?**
This question is answered directly by the app in an automated manner. Every time a user retrieves the contact information of a landlord, that action is logged. If the system detects that two weeks or more have passed since the user last contacted a landlord, a notification will be sent reminding them that they can find their ideal home on Andlet.

The notifications will appear as follows:

**Swift App:**

![WhatsApp Image 2024-10-01 at 9 26 49 PM](https://github.com/user-attachments/assets/31fdf739-ee1f-4676-984c-dbcb19673a0d)

**Flutter App:**

![a07f2ce8-5f35-49ab-ba40-6b251fc030b9](https://github.com/user-attachments/assets/3c8500bd-9b0f-4760-9731-ee6c85a20c5c)



This question helps monitor how frequently students are reaching out to landlords. It provides insights into whether students are following up on initial interests or if they are losing interest over time. 

- The dashboard includes the option to filter by a specific user ID (email) to view the exact duration since the last interaction for that user. However, when a landlord’s email is selected, no data will be displayed, as this metric is tailored specifically to student activity.
- Additionally, the average number of days since last contact is shown for all users, offering an overall view of engagement and allowing us to spot general trends in interaction patterns.

This information can help determine if reminders or follow-ups are necessary to keep students engaged in their housing search process.

<img width="406" alt="image" src="https://github.com/user-attachments/assets/4dbd8c50-1bb8-4241-8daa-5ff4104c6689">

## Type 3 - Features Analysis

### **What percentage of property descriptions are left empty?**

Tracking the completeness of property descriptions is key to ensuring that listings are detailed enough to attract potential tenants. Incomplete descriptions may lead to lower engagement and missed opportunities for landlords.

The data is represented through a pie chart, highlighting the proportion of complete and empty descriptions. This allows us to quickly understand how well landlords are filling out their property details, and take steps to encourage them to provide more comprehensive information.

<img width="642" alt="image" src="https://github.com/user-attachments/assets/bd05f184-d9b6-4527-955c-e808f931c4c0">

### **How often has the user used the filter section in the past week?**

This metric focuses on understanding how frequently the filtering feature is utilized by students, which is crucial in helping them narrow down their search to relevant properties. 

- The dashboard allows us to select a specific user ID (email) to observe how many times that user has applied filters during their searches. 
- There’s also an option to choose the time range for analysis, though by default, the dashboard displays data for the past week.

This information is useful to see how the filter functionality is being adopted, and whether there are certain days when students are more active in their searches.

<img width="838" alt="image" src="https://github.com/user-attachments/assets/54b18d20-b7c0-4e98-9373-4fc91bdbebe6">

## Type 4 - Benefits from Data

### **In which month of the year are the most offers published?**

Understanding seasonal trends in property listings can help both students and landlords plan better. This question helps pinpoint the months with the highest number of new listings, which can influence marketing strategies and the timing of property postings.

The bar chart showing the number of published offers by month helps identify peak listing periods, guiding students on when to start looking for housing and landlords on when to publish their listings for maximum exposure.

<img width="635" alt="image" src="https://github.com/user-attachments/assets/24020ebc-5a6e-4b8c-b41a-2feccaaec954">

### **What are the top 5 most viewed properties?**

This question highlights the most popular properties based on user views. A tree map representation is used to showcase the top 5 most viewed properties, where each rectangle represents a property. The size of the rectangle is proportional to the number of views the property has received, making it easy to compare view counts between properties. The title of each property and the corresponding number of views are shown inside each rectangle.

This helps us understand which types of properties are attracting the most attention and what features or locations might be driving this interest.

<img width="822" alt="image" src="https://github.com/user-attachments/assets/6a987577-a323-4054-9261-4fb637e6a68b">


# Analytics Pipeline

Our analytics pipeline is designed to extract data from Firestore collections, process it with Pandas dataframes, and store it in Google Sheets for easy integration with Google Looker. The pipeline extracts data from three key Firestore collections: `user_actions`, `properties`, and `offers`, transforming it into structured tables that are used to answer specific business questions (BQs) for the **Andlet** application.

![Sitemap Whiteboard in Green Purple Basic Style-3](https://github.com/user-attachments/assets/ad96ffe2-ad81-4fb1-97e3-e7c5b773f177)


## Pipeline Design and Process

The pipeline begins by querying the `user_actions` collection, which logs user interactions within the app. Each action represents an event, such as contacting a landlord, applying filters, or publishing a property. The data extracted from `user_actions` initially looks like this:

### User Actions Collection

| app     | date                       | user_id                  | action  |
|---------|----------------------------|--------------------------|---------|
| swift   | 2024-09-10 05:00:00.001000 | s.torresr20@gmail.com    | contact |
| swift   | 2024-09-30 18:17:18.409000 | arancru@gmail.com        | filter  |
| swift   | 2024-10-02 20:17:18.591994 | arancru@gmail.com        | filter  |
| flutter | 2024-09-29 22:28:23.366000 | pauladaza600@gmail.com   | filter  |

Each attribute represents:

- `app`: The application version used (`swift` or `flutter`).
- `date`: The timestamp of the action.
- `user_id`: The unique email identifier of the user performing the action.
- `action`: The type of action taken by the user, such as `contact`, `filter`, or `publish`.

**Key Transformations**:

1. Calculate the days since the last `contact` action for each user to help trigger notifications if a long time has passed since their last interaction.
2. Keep only the most recent `contact` action for each user and add a `days_since_contact` field to track how much time has passed since then.
3. Fill missing values in `days_since_contact` with "NA" if no `contact` action has been logged for the user.

Next, we extract data from the `properties` and `offers` collections. These collections are linked by the `property_id`, allowing us to join them for a more comprehensive analysis.

### Properties and Offers Collections

#### Properties Collection

| description                                           | title                     | property_id |
|-------------------------------------------------------|--------------------------|-------------|
| I’m going on vacations so I want to sublet my ...     | Big apartment in city U  | 3           |
| I want to sublet a bedroom in a little apartment...   | A Bedroom in the spot    | 4           |
|                                                       | Bed in CentralX          | 5           |
| This spacious apartment in City U is shared wi...     | Apartment - T2 - 1102    | 1           |

Each attribute represents:

- `description`: A textual description of the property.
- `title`: The title of the property.
- `property_id`: Unique identifier for each property.

#### Offers Collection

| price_per_month | views | property_id | user_id               | offer_id |
|-----------------|-------|-------------|-----------------------|----------|
| 2500000.0       | 0     | 3           | sofitor45@gmail.com   | 4        |
| 1000000.0       | 0     | 5           | sofitor45@gmail.com   | 6        |
| 1800000.0       | 1     | 4           | sofitor45@gmail.com   | 5        |
| 3000000.0       | 45    | 2           | sofitor45@gmail.com   | 2        |

Each attribute represents:

- `price_per_month`: Monthly rent for the property.
- `views`: Number of times the property has been viewed.
- `property_id`: Unique identifier linking to the `properties` collection.
- `user_id`: Email of the landlord posting the offer.
- `offer_id`: Unique identifier for each offer.

### Data Merging and Transformation

The pipeline joins the `offers` and `properties` collections on the `property_id` attribute. This ensures that each offer has a corresponding property description and title. The resulting dataframe is then used to answer several business questions that require data from both collections, such as the number of views each property has or which properties have incomplete descriptions.

### Final Merged Table

The final merged dataframe used for analysis contains the following structure:

| price_per_month | views | property_id | user_id               | offer_id | description                                           | title                       |
|-----------------|-------|-------------|-----------------------|----------|-------------------------------------------------------|----------------------------|
| 2500000.0       | 0     | 3           | sofitor45@gmail.com   | 4        | I’m going on vacations so I want to sublet my ...     | Big apartment in city U    |
| 1000000.0       | 0     | 5           | sofitor45@gmail.com   | 6        |                                                       | Bed in CentralX            |
| 1800000.0       | 1     | 4           | sofitor45@gmail.com   | 5        | I want to sublet a bedroom in a little apartment...   | A Bedroom in the spot      |
| 3000000.0       | 45    | 2           | sofitor45@gmail.com   | 2        |                                                       | House 5BR 1B               |
| 1500000.0       | 13    | 1           | arancru@gmail.com     | 1        | This spacious apartment in City U is shared wi...     | Apartment - T2 - 1102      |

### Analysis and Visualization

After processing, the final datasets are uploaded to Google Sheets. This enables easy connectivity with Looker for interactive dashboards, which provide answers to the following key business questions:

1. **How many days have passed since the user last contacted a landlord?**
   - Calculated directly from the `days_since_contact` field in the `user_actions` table.
2. **What percentage of property descriptions are left empty?**
   - The `description` field from the `properties` table is used to determine completeness.
3. **How often has the user used the filter section in the past week?**
   - Analyzes the `filter` actions in the `user_actions` table to track engagement.
4. **In which month of the year are the most offers published?**
   - The `initial_date` field in the `offers` table is used to identify publishing trends.
5. **What are the top 5 most viewed properties?**
   - Based on the `views` field in the `offers` table.

### Final Documentation Links

- [Pipeline Repository](https://github.com/ISIS3510-202420-Team23/Analytics?tab=readme-ov-file)
- [Looker Dashboard](https://lookerstudio.google.com/u/0/reporting/2a1b4818-3834-425e-b33c-1d4339e47f91/page/OSmDE)

# Architectural design


## Data models


![Datamodel drawio](https://github.com/user-attachments/assets/2d42809d-7321-41c8-88b8-9e1f60d43a58)

The data model of our app is designed to efficiently manage and organize the core components of property rentals, users, and their interactions. At the heart of the model are entities such as User, Offer, Property, and User Actions, each serving a key purpose. The User model stores essential details like the user's name, email, type (landlord or student), and profile photo. The Offer model represents rental listings, including details like monthly price, number of rooms, bathrooms, and the type of rental (e.g., a room or entire place). Each offer is tied to a Property, which provides further context with details such as location, address, description, and property images. The User Actions model records user activities, such as filtering, contacting landlords, or publishing offers, along with the timestamps of each action. Additionally, the User Views model tracks the number of views related to user preferences, like preferences for offers with or without roommates. This structure ensures smooth management of interactions and listings, enabling a personalized experience for users based on their engagement and activity history.


## Components diagram


![AndletSwift](https://github.com/user-attachments/assets/fb8b7fc2-f824-459f-9f76-44019f1eb1ab)


This component diagram illustrates the architecture of the app using the MVVM (Model-View-ViewModel) design pattern. At the top, the View layer contains the user interfaces such as WelcomePageView, ProfileView, HomePageView, and OfferDetailView, which are responsible for displaying content and handling user interactions. The ViewModel layer in the middle acts as a bridge, managing the logic and business rules, with components like AuthenticationViewModel for user authentication and OfferViewModel for handling property data. At the bottom, the Model layer manages data models such as UserModel and OfferModel, pulling information from external services like Firebase Auth and Firestore for data persistence and storage. This separation ensures a clean structure and modularity across the app.

## Flutter

### Architecture Pattern

![Sprint 2 drawio](https://github.com/user-attachments/assets/6837c8ec-1351-48f6-8869-ea967b716d48)


The **Flutter Andlet app** primarily follows the **MVVM (Model-View-ViewModel)** architecture pattern, with some usage of the **BLoC (Business Logic Component)** pattern for specific features like authentication. This combination ensures that the codebase remains modular, scalable, and easy to maintain.

#### MVVM (Model-View-ViewModel) Pattern

#### 1. **Model**
- The **Model** represents the data and business logic of the application.
- The Model is responsible for handling data retrieval and storage, often interacting with services such as Firebase Firestore or other APIs.

##### Example:
```dart
class Offer {
  final String offerId;
  final double price_per_month;
  final DateTime initial_date;
  final DateTime final_date;
  final int num_rooms;
  final int num_baths;
  final int roommates;
  final String user_id;

  Offer({
    required this.offerId,
    required this.price_per_month,
    required this.initial_date,
    required this.final_date,
    required this.num_rooms,
    required this.num_baths,
    required this.roommates,
    required this.user_id,
  });
}
```

#### 2. **View**
- The **View** represents the user interface (UI) of the application.
- The View is responsible for displaying data from the ViewModel and handling user interactions.
- Examples: `ExploreView`, which is a widget that displays property offers and allows users to filter and search.

##### Example:
```dart
class ExploreView extends StatefulWidget {
  final String displayName;
  final String photoUrl;
  final String userEmail;

  const ExploreView({
    super.key,
    required this.displayName,
    required this.photoUrl,
    required this.userEmail,
  });

  @override
  State<ExploreView> createState() => _ExploreViewState();
}

class _ExploreViewState extends State<ExploreView> {
  @override
  Widget build(BuildContext context) {
    final offerViewModel = Provider.of<OfferViewModel>(context);
    // UI code here
  }
}
```

#### 3. **ViewModel**
- The **ViewModel** serves as a bridge between the **Model** and the **View**. It processes the data, manages application state, and prepares data for display in the UI.
- Examples: `OfferViewModel`, `PropertyViewModel`, `UserViewModel`.
- It uses the `Provider` package for state management and dependency injection and updates the View using `notifyListeners()` when data changes.

##### Example:
```dart
class OfferViewModel extends ChangeNotifier {
  List<OfferWithProperty> _offersWithProperties = [];
  bool _isLoading = false;

  List<OfferWithProperty> get offersWithProperties => _offersWithProperties;
  bool get isLoading => _isLoading;

  Future<void> fetchOffersWithFilters({double? maxPrice, double? maxMinutes, DateTimeRange? dateRange}) async {
    _setLoading(true);
    try {
      // Fetch and filter offers
      notifyListeners();
    } finally {
      _setLoading(false);
    }
  }

  void _setLoading(bool loading) {
    _isLoading = loading;
    notifyListeners();
  }
}
```

#### BLoC (Business Logic Component) Pattern

In addition to MVVM, **Andlet** also uses the **BLoC Pattern** for managing more complex state transitions, especially in areas like user authentication.

##### 1. **Events**
- **Events** are dispatched by the UI when the user interacts with the app (e.g., logging in or out).
- These events trigger changes in the application's state.

##### 2. **States**
- **States** represent the different states the BLoC can be in.
- Example states for authentication: `AuthInitial`, `AuthLoading`, `AuthAuthenticated`, `AuthUnauthenticated`, and `AuthFailure`.

##### 3. **BLoC**
- The **BLoC** is responsible for handling the business logic based on the dispatched events.
- The BLoC processes events, updates the state, and emits new states to the UI, making the BLoC a central part of managing application logic.

### Design Pattern

In the **Flutter App**, the architecture leverages several design patterns to maintain a modular, scalable, and maintainable codebase. Below are the key design patterns utilized and why they were chosen:

#### 1. **Provider Pattern**
The Provider Pattern is commonly used for state management and dependency injection in Flutter. In the **Andlet** project, this pattern is implemented using the `Provider` package to supply instances of `OfferViewModel`, `PropertyViewModel`, and `UserViewModel` to the widget tree. These ViewModels manage the application state and handle business logic.

For example, when a user interacts with a widget that needs to display property offers, the corresponding ViewModel, such as `OfferViewModel`, is provided to the widget using `Provider.of<OfferViewModel>(context)`. This allows the widget to access the state and methods within `OfferViewModel`, creating a clean separation between the UI and business logic.

- **Why**: We used the Provider Pattern to allow easy state management across multiple widgets without manually passing down data through widget constructors. This approach ensures better modularity and ease of testing since the ViewModels are injected only where needed.

####  2. **Singleton Pattern**
The Singleton Pattern ensures that only one instance of a class exists throughout the application lifecycle. In **Andlet**, this is used for services such as `NotificationService` and `AnalyticsEngine`, where only one instance is required to manage notifications or analytics for the entire app.

For example, the `NotificationService` is instantiated once and reused across the app to handle user notifications. This avoids duplicating resources and ensures consistent behavior.

- **Why**: Using the Singleton pattern ensures that there are no redundant instances of services like `NotificationService`, which would otherwise lead to inefficiency and memory overhead. It also makes it easier to manage the application's state globally.

####  3. **Factory Pattern**
The Factory Pattern is used when constructing complex objects, abstracting away the creation logic. In **Andlet**, this pattern is seen in the `_mapSnapshotToProperties` method, where Firestore snapshots are transformed into `Property` model objects. Instead of directly instantiating properties in the widget tree or ViewModels, the Factory method is responsible for parsing the Firestore data and constructing the corresponding models.

```dart
Property property = Property(
    id: propertyId,
    address: propertyData['address'],
    ...
);
```
- **Why**: The Factory Pattern simplifies the process of creating `Property` objects. The snapshot-to-model conversion logic is encapsulated in one place, improving modularity and allowing easy changes to object construction without altering the core application logic.

####  4. **Observer Pattern**
The Observer Pattern is used to notify subscribers (observers) when there are changes in the state of an object. In **Andlet**, this pattern is utilized via the `notifyListeners()` method provided by the `ChangeNotifier` class in Flutter.

For example, `OfferViewModel`, `PropertyViewModel`, and `UserViewModel` all extend `ChangeNotifier`, which allows them to notify widgets (observers) of changes in state. Whenever the data in a ViewModel changes (such as fetching new offers), `notifyListeners()` is called, and any widget that is observing that ViewModel is automatically rebuilt with the new data.

- **Why**: The Observer Pattern enables efficient UI updates by notifying observers only when necessary. This keeps the UI in sync with the underlying data without requiring manual updates or full rebuilds.

## iOS

### Architecture Pattern

![The-Model-View-ViewModel-MVVM-architectural-pattern-In-MVVM-the-View-layer-is](https://github.com/user-attachments/assets/1106321d-1df3-4baf-b604-973a5b3aa6dd)
https://www.researchgate.net/figure/The-Model-View-ViewModel-MVVM-architectural-pattern-In-MVVM-the-View-layer-is_fig3_275258051

<img width="380" alt="image" src="https://github.com/user-attachments/assets/ded16855-0f51-4d25-a1ec-df7771e50f1a">


In our application, we follow the **MVVM (Model-View-ViewModel)** pattern, which is the standard architecture for SwiftUI applications. This pattern allows for a clean separation of concerns, enhances code maintainability, and ensures that each layer of the app performs a distinct role. Below is a description of how we utilize each layer in the app:

* Model: Our model layer consists of data structures like OfferModel, PropertyModel, and UserModel that define the shape and behavior of our application's data. These structs represent real-world entities such as property offers or user details. Since our app interacts with Firebase, these models ensure data integrity and consistency across the application, encapsulating the business rules and logic. This layer also abstracts the raw data from the database, ensuring that our app remains coherent even when Firebase does not enforce strict data rules.

* ViewModel: The ViewModel layer, such as OfferRentViewModel and AuthenticationViewModel, acts as an intermediary between the Model and the View. It contains all the presentation logic, handling data formatting and managing user interactions. These ViewModels fetch data from Firebase Firestore or Realtime Database, process it, and expose it in a format that the View can bind to. For example, the OfferRentViewModel retrieves offers and properties from Firebase, processes them, and keeps the HomepageView updated with the latest data. The ViewModel also handles state management, ensuring that changes in the data are automatically reflected in the UI.

* View: Our Views, like HomepageView, WelcomeIndividualPageView, and ProfileView, are SwiftUI components that define the user interface. These views observe the ViewModels using property wrappers such as @ObservedObject or @StateObject, making them responsive to data changes. When the data in a ViewModel is updated, the Views automatically reflect those changes, ensuring a reactive user interface. This also allows the app to update UI elements like buttons, lists, and text fields based on user interactions or real-time data changes from Firebase.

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



# Views

Before diving into the implemented features, it's important to note that the Flutter group consists of only two members, which limits the number of views and functionalities implemented:

1. **Login and Sign-In View**
2. **Role Selection** within the app (landlord or tenant)
3. **Homepage View** (both for landlords and tenants)
4. **Detail View** for each property listing
5. **Filter View**
6. **Forms View** to create new property listings



# Implemented Functionalities

The features we implemented for this sprint are:

1. **User Authentication:** We integrated Google sign-in to allow users to log in easily and quickly. After authentication, users can choose their role within the app, either as a tenant or as a landlord.

2. **Context-Aware System:** We've implemented a smart notification that triggers when the app detects that the user is near the University. This notification reminds them that they can find their ideal housing close to the University using Andlet, providing a personalized experience based on their geographical context.

3. **Smart Feature:** The homepage listings for tenants are personalized based on user preferences. The app analyzes the listings they’ve liked, specifically focusing on the number of roommates. For instance, if the user has shown a preference for listings without roommates, those listings will be shown first, and vice versa.

4. **Custom Query (Type 2 BQ):** To answer the question "How many days have passed since the user last contacted a landlord?" a notification will be sent to the user if more than two weeks have passed without contacting a landlord, reminding them that they can find their ideal home on Andlet.

5. **Sensor Integration:** We've used the device's accelerometer to enhance user interaction. If a user applies filters to the listings and wants to clear all filters quickly, they can simply shake their phone, and all applied filters will be reset.

6. **External Service Integration:** Users can view and post listings on our platform. All this information is stored using an external service—Firebase Firestore—for data management. Additionally, images are hosted using Firebase Storage, ensuring secure and scalable handling of multimedia assets.



# Ethics Video

Click [here](https://youtu.be/uUBQhZWVBwQ) to watch our Ethics Video for Sprint 2.

# Code

## Flutter release
[Sprint 2 flutter release](https://github.com/ISIS3510-202420-Team23/FlutterApp/releases/tag/v1.0.0)
Here you can find a video demo to look how the flutter app works: https://youtu.be/xcaLC3pHiEg

## Swift release
[Sprint 2 swift release](https://github.com/ISIS3510-202420-Team23/AndletSwift/releases/tag/v2.0.0)

Here you can find a video demo to look how the app works: https://youtu.be/--UP3fndUdY

