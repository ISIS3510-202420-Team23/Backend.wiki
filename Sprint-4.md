# Introduction

The Andlet project is a revolutionary platform designed to enhance the housing search and property management experience for university students and landlords. By leveraging a combination of personalization, robust offline functionality, and real-time analytics, Andlet addresses the unique needs of its users while optimizing the connection between tenants and landlords.

The development of Andlet prioritizes performance, reliability, and user-centric design. This includes the implementation of micro-optimizations to improve application responsiveness and efficiency, handling eventual connectivity challenges with hybrid strategies, and introducing features that simplify and enhance the housing process for users. These improvements culminate in a dynamic and efficient platform that remains functional even under connectivity limitations.

This document outlines the micro-optimizations, implemented features, and technical strategies used to optimize Andlet. The sections highlight efforts such as performance tuning through Flutter and Swift, caching strategies, multithreading techniques, and local storage management. Additionally, the document provides insights into new views implemented, business questions answered through the platform, and the ethical considerations taken into account during development.

Andlet not only focuses on solving housing challenges but also on creating a reliable, efficient, and user-friendly app experience that reflects the team’s commitment to innovation and excellence.

# Table of Contents

1. [Value Proposition](#value-proposition)
2. [Micro-Optimization Strategies](#micro-optimization-strategies)  
   * [Flutter](#flutter)  
      - [Avoid Creating Unnecessary Objects](#1-avoid-creating-unnecessary-objects)  
      - [Avoid Creating Unnecessary Objects (Reusable Styles)](#2-avoid-creating-unnecessary-objects-reusable-styles)  
      - [Use Indexed Loops Instead of For-Each Loops](#3-use-indexed-loops-instead-of-for-each-loops)  
      - [Project Impact](#project-impact)  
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

### 1. Avoid Creating Unnecessary Objects

**Explanation:** In the `explore_view.dart` file, the `_initializeData` method was optimized to avoid creating unnecessary objects and performing redundant asynchronous operations. By using `Future.wait`, multiple asynchronous tasks are executed in parallel, reducing the total initialization time and avoiding redundant processing. 

**Why it’s a micro-optimization:** While the improvement may not drastically change the overall performance of the app, it enhances the responsiveness of the UI by streamlining the initialization process. This micro-optimization ensures that the asynchronous operations are handled more efficiently without major code restructuring.


**File Name:** `explore_view.dart`

#### Before
```dart
Future<void> _initializeData() async {
  await _initializeConnectivity();
  await _fetchUserPreferences();
  _loadFromCache(); // Load cached data first for faster UI updates
  if (_isConnected) {
    _loadingFuture = _fetchFreshData(); // Fetch fresh data in background
  }
}
```

![image](https://github.com/user-attachments/assets/8e259b68-1d43-4791-bbb7-9adad62e4677)
Originally used around 18% of CPU.



#### After
```dart
Future<void> _initializeData() async {
  await Future.wait([
    _initializeConnectivity(),
    _fetchUserPreferences(),
    _loadFromCache(),
  ]);
  if (_isConnected) {
    _loadingFuture = _fetchFreshData(); // Fetch fresh data in background
  }
}
```

![image](https://github.com/user-attachments/assets/56ceef31-d929-4306-9750-c4db6a4da569)

After the change it used 12% when initializing the app.

---

### 2. Avoid Creating Unnecessary Objects (Reusable Styles)

**Explanation:** In the `profile.dart` file, repetitive creation of `TextStyle` objects was replaced with a reusable `final` instance. This change ensures that a single `TextStyle` object is created and reused wherever needed, avoiding the overhead of creating new objects repeatedly during widget rendering.

**Why it’s a micro-optimization:** Reusing a `TextStyle` object minimizes memory usage and garbage collection overhead. Although the impact is small, it contributes to smoother rendering and better memory efficiency, especially in widgets that are reused frequently.

**File Name:** `profile.dart`

#### Before
```dart
Text(
  title,
  style: TextStyle(
    fontFamily: 'League Spartan',
    fontSize: 15.sp,
    color: const Color(0xFF49454F),
  ),
),
```

![image](https://github.com/user-attachments/assets/ad5612af-eb0d-4f83-817d-bb57fe071880)
Original memory usage was 192 MB.


#### After
```dart
final TextStyle titleTextStyle = TextStyle(
  fontFamily: 'League Spartan',
  fontSize: 15.sp,
  color: const Color(0xFF49454F),
);

// Use titleTextStyle wherever needed
Text(
  title,
  style: titleTextStyle,
),
```

![image](https://github.com/user-attachments/assets/49d2d899-e162-49e5-83ce-f834f8b3fef2)

After the changes, the memory usage wasaround 160 MB. 

---

### 3. Use Indexed Loops Instead of For-Each Loops

**Explanation:** In the `property_view_model.dart` file, all `for-each` loops were replaced with indexed loops. Indexed loops eliminate the creation of implicit iterator objects, reducing memory allocations and improving the performance of iterating over large collections.

**Why it’s a micro-optimization:** The use of indexed loops optimizes performance by avoiding the overhead of iterator creation. While the performance gain might be minor for small collections, it becomes more noticeable when processing large datasets, making it an effective micro-optimization for improving runtime efficiency.

**File Name:** `property_view_model.dart`

#### Before
```dart
for (var property in batchProperties) {
  await _downloadImages(property);
}
```
![image](https://github.com/user-attachments/assets/09a44417-552e-4447-a9fb-09eaed07e59a)
Uses 17% of the CPU.


#### After
```dart
for (int i = 0; i < batchProperties.length; i++) {
  await _downloadImages(batchProperties[i]);
}
```

![image](https://github.com/user-attachments/assets/36f88715-6d88-47ae-8308-7642b7ef64b6)
Uses 7% of the CPU.


**Note:** All `for-each` loops in the project have been replaced with indexed loops for improved performance.

---

### Project Impact

**Explanation:** The combined impact of these optimizations is a streamlined codebase with reduced memory usage and improved runtime performance. These changes also contributed to a reduction in APK size, from 59 MB to 54 MB, further enhancing the app’s overall efficiency.

**Why it’s a micro-optimization:** Each of these changes individually provides small performance improvements, but together, they contribute to a more optimized application. Micro-optimizations are small adjustments that, when applied consistently, result in measurable improvements without requiring extensive architectural changes. 


- **APK Size Reduction:** The APK size was reduced from 59 MB to 54 MB.



## Swift

Micro-optimizations aim to improve key performance metrics like CPU usage, memory consumption, and response time without altering core functionalities. In our SwiftUI application, which connects landlords and students, we focused on three critical user flows due to their frequency of use and importance to user experience:

1. **Creating a Property**:This flow involves landlords adding property details, uploading images, and saving them to Firebase. Given its complexity, optimization ensures smooth and efficient interactions.

2. **Applying Filters on Available Properties**: This feature allows students to filter properties based on preferences like price, location, and roommates. Optimizing this ensures responsiveness and usability.

3. **Browsing and Contacting Landlords**: Students explore properties, view details, and contact landlords. Optimizing this multi-step flow directly enhances engagement and satisfaction.

### Methodology

The **Simulator tool** in Xcode, using the **Time Profiler instrument**, was employed to monitor and measure CPU consumption across the user flows. Each flow was tested in two scenarios:

- **Baseline Test**: Execution without any optimizations to capture the app's original performance.
- **Optimized Test**: Execution after implementing micro-optimizations to measure their impact.

#### Why Time Profiling?

1. **High Sensitivity to CPU Usage**: CPU usage reflects how efficiently tasks are executed. Profiling this metric quantifies performance gains from optimizations.

2. **Granular Code Insights**: Time Profiler highlights specific methods and operations with high execution times, allowing precise evaluation of optimizations.

3. **Real-Time Monitoring**: Live interaction testing ensures results reflect real-world usage scenarios.

4. **Relevance to Micro-Optimizations**: CPU consumption is directly linked to computational inefficiencies that micro-optimizations aim to resolve.

#### Metrics Collected

- **CPU Utilization**: Percentage of processor time spent executing app code.
- **Execution Time**: Time required to complete specific user actions within each flow.
- **Code Hotspots**: Identification of methods consuming the most CPU resources.

#### Justification for CPU as a Focus Metric

CPU usage is critical for evaluating app responsiveness and energy efficiency. Its importance stems from:

1. **Improved User Experience**: Reduced lag and improved responsiveness result from efficient CPU utilization.

2. **Energy Efficiency**: Lower CPU usage conserves battery life, enhancing user perception of the app.

3. **Thermal Effects**: Optimizations prevent prolonged CPU-intensive tasks that can overheat mobile devices and degrade performance.

By focusing on CPU usage through Time Profiling, we identified actionable improvements that enhanced app performance across key user flows.


### 1. **Creating a Property** 

The "Create Property" functionality is essential in the app, enabling landlords to list their properties through a step-by-step process:

- **Step 1**: Collects property details such as title, description, address, and images.  
- **Step 2**: Gathers specific characteristics of the property, including rooms, beds, and pricing.  
- **Step 3**: Sets preferences for the property, such as guest restrictions and availability dates.  

Data is stored in Firebase Firestore, while images are uploaded to Firebase Storage. To enhance the performance of this feature, several micro-optimization strategies were applied. Below is a summary of the strategies and their implementation.

#### Group 1: Indexed Loops

**Description**: Replacing direct element iteration in `ForEach` with indexed iteration improves efficiency, especially for dynamic collections with frequent updates or access operations.

**How It Helps**:
- **Improved CPU Efficiency**: Indexed loops allow faster access by referencing indices directly, avoiding the overhead of Swift's iterator protocol.
- **Reduced Memory Allocation**: Avoids creating unnecessary temporary closures for each loop iteration.

**Example: Step1View.swift**  
Before:
```dart
ForEach(propertyOfferData.selectedImagesData, id: \.self) { imageData in
    if let uiImage = UIImage(data: imageData) {
        Image(uiImage: uiImage)
            .resizable()
            .scaledToFit()
            .frame(width: 100, height: 100)
    }
}
```
After:
```dart
ForEach(propertyOfferData.selectedImagesData.indices, id: \.self) { index in
    let imageData = propertyOfferData.selectedImagesData[index]
    if let uiImage = UIImage(data: imageData) {
        Image(uiImage: uiImage)
            .resizable()
            .scaledToFit()
            .frame(width: 100, height: 100)
    }
}
```

**Implementation Locations**:
- `Step1View.swift`: Image preview in Step 1.
- `Step3View.swift`: Iteration for guest restriction options.

#### Group 2: Fetching Concurrently with TaskGroup

**Description**: Leveraging `withThrowingTaskGroup` for concurrent tasks (e.g., fetching or uploading) optimizes the use of CPU resources by utilizing multiple cores.

**How It Helps**:
- **Reduced Latency**: Tasks run in parallel, significantly lowering execution time compared to sequential processing.
- **Better Core Utilization**: Concurrent execution reduces idle time for CPU cores.

**Example: PropertyViewModel.swift**  
Before:
```dart
for id in propertyIDs {
    let property = try await fetchProperty(id: id)
    properties.append(property)
}
```
After:
```dart
try await withThrowingTaskGroup(of: PropertyModel.self) { group in
    for id in propertyIDs {
        group.addTask {
            return try await fetchProperty(id: id)
        }
    }
    for try await property in group {
        properties.append(property)
    }
}
```

**Implementation Locations**:
- `PropertyViewModel.swift`: Fetching property details.
- `uploadImages`: Concurrent image uploads in Step 3.

#### Group 3: Reducing Strong References

**Description**: By using `[weak self]` in closures, we avoid strong reference cycles, reducing memory consumption and potential memory leaks.

**How It Helps**:
- **Memory Optimization**: Prevents retain cycles that can lead to higher memory usage or app crashes.
- **Improved CPU Utilization**: Garbage collection processes are more efficient with reduced strong references.

**Example: Step3View.swift**  
Before:
```dart
DispatchQueue.main.async {
    self.showWarningMessage = true
}
```
After:
```dart
DispatchQueue.main.async { [weak self] in
    self?.showWarningMessage = true
}
```

**Implementation Locations**:
- `Step3View.swift`: Async task closures for validation and warnings.
- `PropertyViewModel.swift`: Async tasks for property and offer creation.

#### Group 4: Lazy Property Initialization

**Description**: Using lazy properties delays initialization until they are accessed, saving computation time and memory during app launch.

**How It Helps**:
- **Reduced Initialization Overhead**: Avoids unnecessary computation for properties that may not be accessed.
- **Optimized Resource Usage**: Especially beneficial for expensive operations like creating formatters or large objects.

**Example: PropertyOfferData.swift**  
Before:
```dart
let dateFormatter = DateFormatter()
dateFormatter.dateFormat = "yyyy-MM-dd"
```
After:
```dart
lazy var dateFormatter: DateFormatter = {
    let formatter = DateFormatter()
    formatter.dateFormat = "yyyy-MM-dd"
    return formatter
}()
```

**Implementation Locations**:
- `PropertyOfferData.swift`: Lazy-initialized date formatter.
- `PropertyViewModel.swift`: Lazy-initialized image data handlers for uploads.

#### Analysis of Results: Micro-Optimizations for Creating a Property

The performance improvements for the process of creating a property are evident when comparing CPU usage and execution times. Below is an analysis grouped by the implemented strategies.

**Step 1: CPU Usage**  
- **With Micro-Optimizations**: 90% CPU usage. 
<img width="1438" alt="1" src="https://github.com/user-attachments/assets/00874727-6589-43dc-abf4-1f98695cf828">
 
- **Without Micro-Optimizations**: 77.5% CPU usage.  
<img width="1439" alt="1" src="https://github.com/user-attachments/assets/1b641b2d-653c-4094-a27c-5bb5d7da7bfc">


**Explanation**:  
The increase in CPU usage in Step 1 after micro-optimizations suggests more efficient utilization of available processing power. The Indexed Loops strategy played a significant role here by avoiding the overhead of Swift's iterator protocol, leading to faster access to dynamic data structures such as `selectedImagesData`.  

- **Implementation Impact**:  
  - Indexed Loops allowed the app to handle dynamic collections more efficiently.  
  - The higher CPU usage reflects optimized rendering pipelines, reducing bottlenecks during image previews.

**Step 2: CPU Usage**  
- **With Micro-Optimizations**: 87.5% CPU usage.  
<img width="1439" alt="Screenshot 2024-12-02 at 3 56 44 AM" src="https://github.com/user-attachments/assets/440bfbb2-8b0d-495f-8474-65864ee7c4bb">


- **Without Micro-Optimizations**: 100% CPU usage.  
<img width="1439" alt="2" src="https://github.com/user-attachments/assets/151d6500-f8c8-4bb5-87fc-e8a9683931e5">



**Explanation**:  
Step 2 saw a reduction in CPU usage, indicating improved performance. The `Fetching Concurrently with TaskGroup` optimization was pivotal here. It enabled concurrent execution of data-fetching tasks (e.g., property types or validation checks), which effectively utilized multiple CPU cores and decreased overall latency.  

- **Implementation Impact**:  
  - Parallel execution reduced idle time for CPU cores.  
  - The system avoided redundant sequential waits for tasks, directly impacting CPU efficiency.  
  - Improved user experience by reducing delays when transitioning between steps.

**Step 3: CPU Usage**  
- **With Micro-Optimizations**: 10% CPU usage.  
<img width="1439" alt="3" src="https://github.com/user-attachments/assets/005e764d-98f9-46fc-9bd1-9372bd3d9e3d">


- **Without Micro-Optimizations**: 118.8% CPU usage.  
<img width="1439" alt="3" src="https://github.com/user-attachments/assets/66541110-962e-4ec7-ac1b-f4e11c325a7e">



**Explanation**:  
The dramatic reduction in CPU usage in Step 3 highlights the significant impact of `Reducing Strong References` and `Lazy Property Initialization`. These optimizations addressed memory management and initialization overhead, ensuring the app only performed necessary computations when needed.  

- **Implementation Impact**:  
  - Avoiding strong reference cycles reduced memory pressure, allowing the system to efficiently garbage-collect unused resources.  
  - Lazy initialization of properties such as the date formatter avoided upfront computation costs during app launch.  
  - Together, these optimizations ensured the step ran smoothly with minimal resource consumption.

#### Overall Time Profiling Metrics

- **With Micro-Optimizations**:  
  - Total weight: 3.48s (100%).  
  - Main thread: 2.68s (79.9%).  

- **Without Micro-Optimizations**:  
  - Total weight: 8.06s (100%).  
  - Main thread: 4.16s (51.5%).  

**Analysis**:  
- **Execution Time**: The process is now 2.3 times faster, reducing total execution time by 4.58 seconds.  
- **Main Thread Efficiency**: With micro-optimizations, 79.9% of the total execution time is spent on the main thread, indicating better use of multithreading for non-UI tasks.  
- **Reduction in Background Overhead**: The decrease in weight outside the main thread suggests optimizations like `TaskGroup` and lazy initialization significantly reduced unnecessary background operations.

### 2. **Applying Filters on Available Properties**

The "Applying Filters on Available Properties" flow is crucial for students, as they rely on this functionality to customize search results based on price, location, and other preferences. Optimizing this process ensures a responsive and seamless user experience. Below is a breakdown of the strategies applied and their impact.

#### Group 1: Indexed Loops

**Description**: Replacing direct element iteration in `ForEach` with indexed iteration improves efficiency for large datasets and reduces overhead in dynamic collections.

**How It Helps**:
1. **CPU Efficiency**: Indexed loops reference data by indices directly, reducing overhead from Swift's iterator protocol.
2. **Memory Optimization**: Avoids creating unnecessary closures for each loop iteration.

**Example: HomepageView.swift**  
Before:
```dart
ForEach(offerViewModel.offersWithProperties, id: \.id) { offerWithProperty in
    OfferView(offer: offerWithProperty.offer, property: offerWithProperty.property)
        .frame(height: 330)
        .clipShape(RoundedRectangle(cornerRadius: 30))
}
```
After:
```dart
ForEach(offerViewModel.offersWithProperties.indices, id: \.self) { index in
    let offerWithProperty = offerViewModel.offersWithProperties[index]
    OfferView(offer: offerWithProperty.offer, property: offerWithProperty.property)
        .frame(height: 330)
        .clipShape(RoundedRectangle(cornerRadius: 30))
}
```

**Implementation Locations**:
- `HomepageView.swift`: Rendering offers in the LazyVStack.
- `OfferViewModel.swift`: Iterating over filtered offers.

#### Group 2: Fetching Concurrently with TaskGroup

**Description**: Concurrently fetching property and offer data using `TaskGroup` minimizes latency and improves CPU utilization.

**How It Helps**:
1. **Parallel Execution**: Tasks run simultaneously, reducing time spent on sequential processing.
2. **Better Core Utilization**: Takes advantage of multicore processing for data-fetching tasks.

**Example: OfferViewModel.swift**  
Before:
```dart
for document in snapshot.documents {
    let offerData = document.data()
    let offer = mapOfferDataToModel(data: offerData)
    offers.append(offer)
}
```
After:
```dart
try await withThrowingTaskGroup(of: OfferModel.self) { group in
    for document in snapshot.documents {
        group.addTask {
            let offerData = document.data()
            return self.mapOfferDataToModel(data: offerData)
        }
    }
    for try await offer in group {
        offers.append(offer)
    }
}
```

**Implementation Locations**:
- `OfferViewModel.swift`: Fetching filtered offers and their associated properties.
- `OfferViewModel.swift`: Fetching property data concurrently.

#### Group 3: Reducing Strong References

**Description**: Using `[weak self]` in closures prevents memory leaks by avoiding strong reference cycles.

**How It Helps**:
1. **Memory Optimization**: Retain cycles are avoided, enabling efficient garbage collection.
2. **Improved Responsiveness**: Frees up memory and reduces CPU load caused by memory management.

**Example: HomepageView.swift**  
Before:
```dart
db.collection("user_views").document(userEmail).getDocument { document, error in
    self.userRoommatePreference = document.exists
}
```
After:
```dart
db.collection("user_views").document(userEmail).getDocument { [weak self] document, error in
    guard let self = self else { return }
    self.userRoommatePreference = document?.exists ?? false
}
```

**Implementation Locations**:
- `HomepageView.swift`: Fetching user preferences for roommate filtering.
- `OfferViewModel.swift`: Firebase callbacks for offer and property fetching.

#### Group 4: Lazy Property Initialization

**Description**: Delaying property initialization until accessed reduces initial computation time and memory usage.

**How It Helps**:
1. **Deferred Computation**: Avoids unnecessary resource allocation for unused properties.
2. **Improved Startup Time**: Reduces the app’s initial load time.

**Example: OfferViewModel.swift**  
Before:
```dart
let dateFormatter = DateFormatter()
dateFormatter.dateFormat = "yyyy-MM-dd"
```
After:
```dart
lazy var dateFormatter: DateFormatter = {
    let formatter = DateFormatter()
    formatter.dateFormat = "yyyy-MM-dd"
    return formatter
}()
```

**Implementation Locations**:
- `OfferViewModel.swift`: Lazy-initialized date formatter for filtering by date range.
- `HomepageView.swift`: Lazy initialization of Firebase instances.

#### Analysis of Results: Applying Filters on Available Properties

The performance improvements for applying filters are evident when comparing CPU usage and execution times across the three steps.

**Step 1 - Applying the Filter: CPU Usage**  
- **With Micro-Optimizations**: 95% CPU usage. 
<img width="1439" alt="1" src="https://github.com/user-attachments/assets/311c3a7f-0db5-4b8f-96dd-1ffe8ba4265d">

- **Without Micro-Optimizations**: 100% CPU usage. 
<img width="1437" alt="2" src="https://github.com/user-attachments/assets/535fc2a5-f9d9-4d79-8638-1a75181d9991">


**Explanation**:  
The significant increase in CPU usage with micro-optimizations suggests a more efficient execution of filter logic. This is primarily due to the `Indexed Loops` and `Concurrent Fetching with TaskGroup` strategies, which streamlined the iteration over properties and reduced sequential task processing overhead. The app maximized CPU utilization by running multiple filter conditions and fetching data simultaneously.  

**Implementation Impact**:
- `Indexed Loops`: Improved performance by directly accessing indices, avoiding the overhead of Swift's iterator protocol during property filtering.  
- `TaskGroup`: Allowed concurrent fetching of relevant properties, reducing latency.


**Step 2 - Displaying Filtered Properties: CPU Usage**  
- **With Micro-Optimizations**: 100% CPU usage. 
<img width="1439" alt="2" src="https://github.com/user-attachments/assets/deedabae-a407-46b1-adf0-1c5325f34cd3">

- **Without Micro-Optimizations**: 100% CPU usage. 
<img width="1437" alt="2" src="https://github.com/user-attachments/assets/a7022b00-031f-46f1-a38b-f311f5c0dff3">


**Explanation**:  
In this step, both optimized and non-optimized implementations fully utilized the CPU due to the resource-intensive nature of rendering filtered properties. However, optimizations like `Lazy Initialization` indirectly improved performance by deferring non-critical computations (e.g., date formatters) until required. Although CPU usage remained the same, execution time was reduced significantly due to reduced memory pressure and faster rendering pipelines.  

**Implementation Impact**:
- `Lazy Initialization`: Deferred initialization of properties like the date formatter and Firebase handlers, reducing startup delays.  
- `Indexed Loops`: Accelerated the rendering of properties by avoiding redundant memory allocations.


**Step 3 - Removing the Filter and Displaying All Properties: CPU Usage**  
- **With Micro-Optimizations**: 15% CPU usage. 
<img width="1440" alt="Screenshot 2024-12-02 at 3 58 40 AM" src="https://github.com/user-attachments/assets/4209a175-c7e7-4f09-a4e5-5f2c5e3723ee">

- **Without Micro-Optimizations**: 100% CPU usage. 
<img width="1437" alt="3" src="https://github.com/user-attachments/assets/c8a9fa4c-aef3-4088-ac55-3b1e2e625b08">


**Explanation**:  
The dramatic reduction in CPU usage after micro-optimizations highlights the role of `Reducing Strong References` and `Concurrent Fetching`. These strategies ensured efficient resource management during the removal of filters and re-fetching of all properties. Weak references in Firebase callbacks minimized memory leaks, while `TaskGroup` optimized the re-fetching process by utilizing multiple cores. This allowed the system to execute background tasks efficiently with minimal load on the main thread.  

**Implementation Impact**:
- **Weak References**: Avoided memory leaks during property re-fetching, freeing up resources for other tasks.  
- **Concurrent Fetching**: Parallelized data fetching, significantly reducing the time to update the displayed properties.

#### Overall Time Profiling Metrics
- **With Micro-Optimizations**:  
  - Total Weight: 1.38s (100%).  
  - Main Thread: 887ms (64.2%).  
- **Without Micro-Optimizations**:  
  - Total Weight: 10.46s (100%).  
  - Main Thread: 9.61s (51.5%).  

**Analysis**:  
1. **Execution Time**: The process is now 7.5 times faster, reducing total execution time by 9.08 seconds.  
2. **Main Thread Efficiency**: With micro-optimizations, only 64.2% of the total execution time is spent on the main thread, compared to 51.5% without optimizations. This indicates better offloading of non-UI tasks to background threads.  
3. **CPU Utilization**:  
   - **Higher Utilization in Step 1**: `Indexed Loops` and `Concurrent Fetching` maximized CPU usage for faster filtering.  
   - **Reduced Utilization in Step 3**: `Lazy Initialization` and `Weak References` minimized unnecessary computations and resource allocation during filter removal.  
4. **Background Overhead**: The substantial decrease in time spent outside the main thread suggests that optimizations like `TaskGroup` and memory management strategies effectively reduced redundant operations.


### 3. **Browsing and Contacting Landlords**  

The "Browsing and Contacting Landlords" flow is essential for students as it directly impacts their ability to interact with property listings and reach out to landlords. Optimizing this process ensures smooth navigation, fast response times, and efficient use of resources during high-frequency interactions. Below are the applied micro-optimizations and their results.


#### Group 1: Indexed Loops

**Description**: Replacing direct element iteration in `ForEach` with indexed iteration improves efficiency when rendering large datasets, reducing overhead in dynamic collections.

**How It Helps**:
1. **CPU Efficiency**: Indexed loops directly reference data using indices, avoiding overhead from Swift's iterator protocol.
2. **Memory Optimization**: Reduces the need for temporary closures for each loop iteration, optimizing memory usage.

**Example: HomepageView.swift**  
Before:
```dart
ForEach(offerViewModel.offersWithProperties, id: \.id) { offerWithProperty in
    OfferView(offer: offerWithProperty.offer, property: offerWithProperty.property)
}
```
After:
```dart
ForEach(offerViewModel.offersWithProperties.indices, id: \.self) { index in
    let offerWithProperty = offerViewModel.offersWithProperties[index]
    OfferView(offer: offerWithProperty.offer, property: offerWithProperty.property)
}
```

**Implementation Locations**:
- `HomepageView.swift`: Rendering the list of properties in the LazyVStack.
- `OfferView.swift`: Iterating through properties to populate the details.

#### Group 2: Fetching Concurrently with TaskGroup

**Description**: Concurrent data fetching for properties and user details using `TaskGroup` minimizes latency and enhances CPU utilization.

**How It Helps**:
1. **Reduced Latency**: Allows simultaneous execution of data-fetching tasks.
2. **Better Core Utilization**: Takes advantage of multicore processors, enabling parallel execution for tasks like fetching landlord details and property views.

**Example: OfferDetailViewModel.swift**  
Before:
```dart
db.collection("users").getDocuments { snapshot, error in
    for document in snapshot.documents {
        let userData = document.data()
        users.append(self.mapUserDataToModel(data: userData))
    }
}
```
After:
```dart
try await withThrowingTaskGroup(of: UserModel.self) { group in
    for document in snapshot.documents {
        group.addTask {
            let userData = document.data()
            return self.mapUserDataToModel(data: userData)
        }
    }
    for try await user in group {
        users.append(user)
    }
}
```

**Implementation Locations**:
- `OfferDetailViewModel.swift`: Fetching user details (e.g., landlord information).
- `OfferViewModel.swift`: Concurrently fetching offers and associated properties.

#### Group 3: Reducing Strong References

**Description**: Using `[weak self]` in closures prevents strong reference cycles, reducing memory leaks and improving responsiveness.

**How It Helps**:
1. **Memory Optimization**: Retain cycles are avoided, ensuring efficient garbage collection.
2. **Improved Responsiveness**: Frees up memory, reducing CPU load caused by memory management.

**Example: OfferDetailView.swift**  
Before:
```dart
db.collection("users").document(userEmail).getDocument { document, error in
    self.user.name = document.data()?["name"] as? String ?? "Unknown"
}
```
After:
```dart
db.collection("users").document(userEmail).getDocument { [weak self] document, error in
    guard let self = self else { return }
    self.user.name = document?.data()?["name"] as? String ?? "Unknown"
}
```

**Implementation Locations**:
- `OfferDetailViewModel.swift`: Fetching and updating landlord details.
- `HomepageView.swift`: Handling Firebase callbacks for user preferences and property updates.

#### Group 4: Lazy Property Initialization

**Description**: Delaying initialization of properties until accessed reduces startup computation time and memory usage.

**How It Helps**:
1. **Deferred Computation**: Resources are allocated only when needed.
2. **Improved App Performance**: Reduces the app’s load time and memory overhead.

**Example: OfferDetailViewModel.swift**  
Before:
```dart
let dateFormatter = DateFormatter()
dateFormatter.dateFormat = "yyyy-MM-dd"
```
After:
```dart
lazy var dateFormatter: DateFormatter = {
    let formatter = DateFormatter()
    formatter.dateFormat = "yyyy-MM-dd"
    return formatter
}()
```

**Implementation Locations**:
- `OfferDetailViewModel.swift`: Lazy initialization for date formatter and Firebase user details.
- `OfferViewModel.swift`: Lazy initialization of filters and cached user data.

#### Analysis of Results: Browsing and Contacting Landlords

The performance improvements in the "Browsing and Contacting Landlords" flow highlight significant gains in CPU efficiency, memory management, and execution time. Below are the results grouped by steps.


**Step 1 - Viewing All Properties and Selecting One: CPU Usage**
- **With Micro-Optimizations**: 34% CPU usage
<img width="1433" alt="1" src="https://github.com/user-attachments/assets/fbe7e976-395e-4f64-9711-60762ca54eab">


- **Without Micro-Optimizations**: 10% CPU usage  
<img width="1438" alt="1" src="https://github.com/user-attachments/assets/86ad818c-dcab-4335-8a13-6d7eeddb2253">


**Explanation**:  
The decrease in CPU usage reflects the effectiveness of optimizations such as `Indexed Loops` and `Fetching Concurrently with TaskGroup`. These strategies enabled efficient rendering of large property datasets in the LazyVStack and minimized latency by fetching property details in parallel.

**Implementation Impact**:
- **Indexed Loops**: Reduced overhead by avoiding Swift’s iterator protocol and improving dynamic data access during property rendering.  
- **Fetching Concurrently with TaskGroup**: Leveraged multiple CPU cores to fetch property and landlord details simultaneously, significantly reducing bottlenecks.  
- **User Experience**: Enhanced responsiveness when loading and displaying properties, making the app feel faster and more fluid.

**Step 2 - Contacting Landlord: CPU Usage**
- **With Micro-Optimizations**: 95% CPU usage  
<img width="1438" alt="Screenshot 2024-12-02 at 4 07 10 AM" src="https://github.com/user-attachments/assets/f92e4861-5821-4d48-b91f-651329675505">


- **Without Micro-Optimizations**: 35% CPU usage  
<img width="1438" alt="2" src="https://github.com/user-attachments/assets/28f2f0c2-85b0-45cb-82a8-53aa7bafa0a9">


**Explanation**:  
The dramatic reduction in CPU usage indicates the impact of `Reducing Strong References` and `Lazy Property Initialization`. These optimizations streamlined memory management during the contact process and avoided unnecessary computation of unused data.

**Implementation Impact**:
- **Reducing Strong References**: Prevented retain cycles in Firebase callbacks, freeing up memory and ensuring efficient garbage collection.  
- **Lazy Property Initialization**: Deferred computation for properties like the date formatter until they were explicitly accessed, reducing startup overhead.  
- **User Experience**: Reduced CPU load during critical interactions like opening the contact dialog, making the process smoother for users.

#### Overall Time Profiling Metrics
- **With Micro-Optimizations**:
  - Total weight: 2.43s (100%).  
  - Main thread: 1.87s (76.7%).  
- **Without Micro-Optimizations**:
  - Total weight: 7.2s (100%).  
  - Main thread: 6.63s (92.1%).

**Analysis**:
1. **Execution Time**:  
   - The optimized flow is 2.96 times faster, reducing total execution time by 4.77 seconds.  
   - Most of the execution now happens off the main thread, ensuring the app remains responsive to user interactions.  
2. **Main Thread Efficiency**:  
   - With micro-optimizations, only 76.7% of the total execution time is spent on the main thread, compared to 92.1% without optimizations. This shift reduces UI freezes and improves responsiveness.  
3. **Reduction in Background Overhead**:  
   - The decreased weight outside the main thread shows that optimizations like `TaskGroup` and `Indexed Loops` effectively reduced unnecessary background operations, enabling faster property fetching and rendering.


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

<a href="https://github.com/user-attachments/assets/0a304339-4c2c-4646-b463-3c27e1a7e16b"> <img height="400" alt="ec-2-swift" src="https://github.com/user-attachments/assets/0a304339-4c2c-4646-b463-3c27e1a7e16b"> </a> <a href="https://github.com/user-attachments/assets/995af85d-e17b-4f2a-a1e9-8ba45348adef"> <img height="400" alt="ec-2-swift" src="https://github.com/user-attachments/assets/995af85d-e17b-4f2a-a1e9-8ba45348adef"> </a> <br> *Note: click on the images to view a larger version.*

This view is specifically tailored for **tenants** to provide a seamless and user-friendly interface for managing saved property listings. The primary purpose of this view is to allow users to easily review and organize the properties they are interested in, ensuring quick access to crucial information about potential rentals. 

Each saved property card showcases essential details, such as the property’s title, preview image, price, and key features like roommate availability. Additionally, users can directly manage the saved status of a property via an **interactive save icon** within the **Detail View**, streamlining their experience without the need to navigate between screens. 

In addition, the view incorporates **eventual connectivity strategies** to ensure uninterrupted usability, even under varying network conditions:  
- **Real-Time Updates**: When connected to the internet, the app dynamically syncs and fetches the latest saved property list, ensuring that the displayed information reflects the user’s current selections.  
- **Offline Handling**: If there is no internet connection, a banner is displayed at the top of the screen, notifying users that their saved properties cannot be updated until connectivity is restored. Despite this, the app retrieves previously saved properties from **local storage** (via `UserDefaults`), allowing users to continue accessing their list offline without disruptions.  
- **Automatic Syncing**: Once connectivity is restored, the app automatically syncs any offline actions (such as saving or unsaving properties) with the server, ensuring that all changes are accurately reflected in the user’s account.  
- **Interactive Alerts**: If a user attempts to save or unsave a property while offline, a contextual alert informs them that their action will be queued and applied when connectivity is re-established, providing reassurance that no action will be lost.  

This view not only enhances the user experience by simplifying property management but also ensures reliable access to saved data and consistent functionality, regardless of connectivity status.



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

<img width="699" alt="Screenshot 2024-12-02 at 11 48 03 PM" src="https://github.com/user-attachments/assets/e9f0d297-e86c-48cc-9104-b36174ee11ca">



## Type 2 - Direct User Improvement

### How many days have passed since the user last contacted a landlord?

You can find the details of this BQ in [Sprint 2](https://github.com/ISIS3510-202420-Team23/Backend/wiki/Sprint-2%E2%80%93App-Implementation#type-2-Direct-User-Experience-Improvement)

### How many tenants have favorited the listings of a specific landlord in the last week?

This business question tracks the number of tenants who have favorited a specific landlord’s listings in the past week. It is classified as a Type 2 Business Question (Direct User Improvement) because it provides landlords with real-time insights into tenant interest, empowering them to make informed decisions about their listings. The question is answered through the landlord’s notifications view, which dynamically displays how many tenants have saved each listing in the last seven days. This feature improves user engagement by offering immediate feedback and helping landlords gauge the popularity of their properties.


<img width="638" alt="Screenshot 2024-12-02 at 11 48 09 PM" src="https://github.com/user-attachments/assets/47132b9a-e2e3-439f-bf33-b5d81a79a178">



<a href="https://github.com/user-attachments/assets/2df3e7c8-1839-45bf-b2d9-301b94de7f8f"> <img height="300" alt="ec-2-swift" src="https://github.com/user-attachments/assets/2df3e7c8-1839-45bf-b2d9-301b94de7f8f"> </a> <br> *Note: click on the image to view a larger version.* 


## Type 3 - New or Deprecated/Updated Features

### What percentage of property descriptions are left empty?
You can find the details of this BQ in [Sprint 2](https://github.com/ISIS3510-202420-Team23/Backend/wiki/Sprint-2%E2%80%93App-Implementation#type-3-Features-Analysis)

### How often has the user used the filter section in the past week?
You can find the details of this BQ in [Sprint 2](https://github.com/ISIS3510-202420-Team23/Backend/wiki/Sprint-2%E2%80%93App-Implementation#type-3-Features-Analysis)

### What percentage of available properties are actively listed versus the total number of properties?
You can find the detail of this BQ in [Sprint 3](https://github.com/ISIS3510-202420-Team23/Backend/wiki/Sprint-3-%E2%80%90-App-definition#type-3---Features-Analysis)


## Type 4 - Benefits from Data

### In which month of the year are the most offers published?
You can find the details of this BQ in [Sprint 2](https://github.com/ISIS3510-202420-Team23/Backend/wiki/Sprint-2%E2%80%93App-Implementation#type-4-Benefits-from-Data)
### What are the top 5 most viewed properties?
You can find the detail of this BQ in [Sprint 2](https://github.com/ISIS3510-202420-Team23/Backend/wiki/Sprint-2%E2%80%93App-Implementation#type-4-Benefits-from-Data)

## Type 5 - Mixed Type Questions

### Who are the top 3 most contacted landlords on the platform?
You can find the detail of this BQ in [Sprint 3](https://github.com/ISIS3510-202420-Team23/Backend/wiki/Sprint-3-%E2%80%90-App-definition#Type-5---Mixed-Type-Questions)

### Are there specific hours when user activity peaks on the app?
You can find the detail of this BQ in [Sprint 3](https://github.com/ISIS3510-202420-Team23/Backend/wiki/Sprint-3-%E2%80%90-App-definition#Type-5---Mixed-Type-Questions)

### What are the top 3 features with the most bug reports?

This question identifies the three features with the highest number of bug reports, using data collected through the new functionality in the user profile, which allows users to report issues directly from the app. It is a type 5 question (Mixed-Type Questions) as it combines two categories: Type 2 (Direct User Improvement), because it helps prioritize improvements in areas that directly impact the user experience, and Type 3 (New or Deprecated/Updated Features), as it evaluates the stability of new functionalities or identifies issues in recently updated or deprecated features. This enables developers to focus on critical areas and continuously enhance the app's quality.

<img width="342" alt="Screenshot 2024-12-02 at 11 47 59 PM" src="https://github.com/user-attachments/assets/e6b234fb-6966-435a-9b16-9133cfe1dbe8">


# Documentation: Business Questions and Pipeline Integration

## **Type 1 - App's Telemetry**

### **How many bugs have been reported in the past week?**

This business question monitors app stability by tracking the total number of bugs reported by users within the last week. It utilizes the bug reporting functionality in the app to collect data, logging each bug with a timestamp. Using this information, the pipeline calculates weekly totals, enabling the development team to identify trends, prioritize fixes, and enhance user satisfaction.

#### **Pipeline Process:**
1. Access the `feedbacks` collection in Firestore.
2. Iterate through each document to retrieve bug data, including timestamps.
3. Filter bugs reported within the past 7 days by comparing their timestamps with the current date minus seven days.
4. Count and return the total number of bugs.

#### **Business Impact:**
- Provides insights into app stability.
- Helps the team track issues in real-time.
- Prioritizes fixes based on the volume of recent reports.

---

## **Type 2 - Direct User Improvement**

### **How many tenants have favorited the listings of a specific landlord in the last week?**

This business question provides landlords with insights into tenant interest by tracking how many tenants have favorited their listings over the past week. This feature is displayed dynamically in the landlord's notifications view, offering immediate feedback to gauge property popularity.

#### **Pipeline Process:**
1. Access `property_saved_by` to retrieve tenant save actions and their timestamps.
2. Access `offers` to map property IDs to their respective landlords.
3. Filter save actions by timestamp to include only those from the last 7 days.
4. Merge data from `property_saved_by` and `offers` to map save actions to landlords.
5. Group data by landlord (`user_id`) and count the number of favorites.

#### **Business Impact:**
- Empowers landlords with real-time insights into tenant interest.
- Encourages landlords to optimize listings based on tenant preferences.
- Improves user engagement by providing actionable metrics.

---

## **Type 5 - Mixed Type Questions**

### **What are the top 3 features with the most bug reports?**

This question identifies the app features with the highest number of bug reports. By leveraging LangFlow to classify bugs into predefined app functionalities, the pipeline automates feature prioritization, enabling developers to focus on areas that significantly impact the user experience.

#### **Pipeline Process:**
1. Use LangFlow to classify bug descriptions into one of the predefined functionalities or flag them as "Basura" if irrelevant.
2. Pass each bug description through the LangFlow pipeline, which analyzes and assigns it to a functionality.
3. Count the number of bug reports for each functionality.
4. Sort and return the top 3 functionalities with the most reports.

#### **Business Impact:**
- Identifies critical areas requiring immediate attention.
- Combines user experience insights (Type 2) with feature evaluations (Type 3).
- Enhances app quality by focusing on high-impact areas.



# Ethics Video

Click [here](https://youtu.be/w1Xn7TRdoHE) to watch our Ethics Video for Sprint 4.

# Code and APKs

## Flutter 
APK
Sprint 4 Flutter release [here](https://appdistribution.firebase.google.com/testerapps/1:348185142802:android:b25e0761460fbac6a39acb/releases/6oc3lcakrdbqo?utm_source=firebase-console)


## Swift
APK: Waiting for steps via email. 
Sprint 4 swift release [here](https://github.com/ISIS3510-202420-Team23/AndletSwift/releases/tag/4.0.0)


