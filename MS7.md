# Table of Contents
1. [Value Proposition](#value-proposition)
2. [UI/UX Design](#uiux-design)
   - [Color palette and its rationale](#color-palette-and-its-rationale)
   - [Fonts](#fonts)
   - [Icons and images](#icons-and-images)
   - [UI prototype](#ui-prototype)
   - [Navigational Patterns](#navigational-patterns)
3. [Video demos](#video-demos)
4. [Implementation](#implementation)

## Value Proposition

1. **Tailored Experience:**
   Andlet is uniquely designed to meet the specific housing needs of Los Andes University students, differentiating it from other generic housing platforms. This tailored approach ensures that all listings and features are relevant to the user’s life as a student, such as proximity to campus, affordability, and suitability for student lifestyles.

2. **Trust and Security:**
   Given the vetting of listings and users, Andlet provides a safer, more reliable platform for housing transactions. This builds trust among users, crucial for students and their families looking for housing in a new city.

3. **Convenience:**
   With features like the Context-Aware System and real-time notifications, Andlet removes much of the hassle associated with the traditional housing search. The app’s ability to connect students with potential roommates and to filter listings by specific needs (e.g., proximity, price, room type) streamlines the process and makes it significantly more user-friendly.

4. **Community Engagement:**
   By focusing exclusively on the Uniandes community, Andlet fosters a sense of belonging and community among its users. This not only improves the user experience but also enhances the platform’s value through a network effect as more students and landlords in the Uniandes community use and recommend the app.

- **How do the smart features help me to generate value?:**
These features enhance user experience by tailoring notifications based on the user's demonstrated preference for either shared or private housing. If a student has frequently viewed shared housing listings, they will be notified whenever a new shared housing option is posted. Similarly, if they have shown more interest in private housing, they’ll receive notifications for that category. This ensures that users receive only the most relevant updates, making the search process more efficient and convenient. By focusing solely on this distinction, Andlet effectively connects students with housing options that match their preferences, thereby increasing engagement and the likelihood of finding a suitable home.

- **How do the CAS features help me to generate value?:**
The Context-Aware System generates value by leveraging the student's location to provide timely reminders when they are near the university. When a student is close to campus, the app sends a notification saying, "Do not forget to find your ideal home near the university, check Andlet to find the perfect home for you." This serves as a gentle nudge, reminding the student of the importance of finding accommodation nearby. It increases the chances of them engaging with the app at a moment when it’s most relevant, enhancing the overall user experience and reinforcing Andlet’s role as a helpful tool for finding housing.


## UI/UX Design
### Color palette and its rationale
<img src="https://github.com/user-attachments/assets/235a128a-4348-49a2-8207-86cb5b400551" alt="Andlet color palette" width="500"/>

### **Primary Colors:**
- **#0C356A (Dark Blue):**
  - This color serves as the primary, dominant color for the app. Dark blue conveys trust, reliability, and professionalism—essential qualities for a housing platform where students and landlords need to feel confident and secure about their interactions. It’s also a color associated with stability and responsibility, which is crucial when dealing with student housing arrangements.
  
### **Secondary Colors:**
- **#C5DDFF (Light Blue):**
  - This soft, light blue complements the dark blue and is used to create a welcoming and approachable environment. Light blue has calming and friendly qualities, which can reduce the anxiety students may feel during the stressful process of searching for housing. It also works well as a background or for less dominant UI elements, offering a clean and simple visual experience.
  
- **#FFB200 (Bright Yellow):**
  - Yellow is often associated with positivity and optimism, and this bright yellow brings energy and warmth to the app. It is used for call-to-action buttons or notifications, drawing users' attention in a way that feels engaging rather than overwhelming. This color also helps foster a sense of community and friendliness, which is vital for student-centered platforms.

### **Contrast Colors:**
- **#FFC842 (Soft Gold):**
  - This slightly softer yellow works well as a contrast to the bright yellow, making it ideal for secondary action buttons or subtle highlights. It’s less aggressive than the bright yellow, but still vibrant enough to maintain attention. It is used for items like secondary CTAs (Call to Actions), hover effects, or information that’s important but not urgent.
  
- **#FFF4CF (Cream):**
  - Cream is a neutral and light color, perfect for contrast backgrounds and dividing sections of the app. It provides balance to the more intense blues and yellows, offering an accessible and easy-on-the-eyes space for reading text, especially in sections with forms or longer information. It is also used to soften the visual intensity and ensure legibility.

---

### Fonts

#### **Logo and Headlines: League Spartan**
- **Why it works:**
  - **Bold and Impactful:** League Spartan is a geometric sans-serif typeface that is bold, modern, and impactful. This makes it perfect for the logo and headlines, as it immediately draws attention and gives the brand a strong, recognizable presence. 
  - **Clean and Legible:** The large, blocky letterforms ensure that headlines and titles are easily legible even at smaller sizes, making it user-friendly for mobile formats.
  - **Trustworthy and Friendly:** The solid, straightforward design of the font conveys reliability, which is critical for a housing app where trust between students and landlords is essential. At the same time, the rounded edges give it a slightly playful feel, keeping the app approachable for the student audience.

#### **Body Text: Montserrat**
- **Why it works:**
  - **Clean and Readable:** Montserrat is a popular sans-serif typeface that is known for its clarity and readability. It is highly versatile, making it ideal for longer blocks of text, such as body copy, form inputs, and instructions. Its clean lines ensure that text remains easy to read on both small and large screens.
  - **Modern and Professional:** Montserrat brings a professional yet friendly vibe to the app. Its modern style complements the boldness of League Spartan without overwhelming the overall design. This ensures that the interface feels cohesive and polished while still remaining inviting.
  - **Neutral and Adaptable:** Since Montserrat is a highly adaptable font, it works well for a variety of applications within the app, from form fields to descriptions. Its neutral design also ensures that it doesn’t detract from the visual impact of the logo and headlines, allowing them to shine.

---
### Icons and images

The icons used are the iOS and Android native Symbols. Some of the icons used are shown below:
![image](https://github.com/user-attachments/assets/a847c567-9478-4cd6-b19e-eafe88b259a6)

---
### UI prototype
We developed a prototype in Figma which can be seen [here](https://www.figma.com/design/JSoeGCbnKyYaeDaL7RV7LW/Prototype-Andlet---Sprint1?node-id=0-1&node-type=canvas&t=U7jDjmLmP86W7AzK-0) and can be tested in the following [link](https://www.figma.com/proto/JSoeGCbnKyYaeDaL7RV7LW/Prototype-Andlet---Sprint1?node-id=8-201&node-type=canvas&t=U7jDjmLmP86W7AzK-0&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=8%3A201&show-proto-sidebar=1)

---
### Navigational Patterns

The app employs a Bottom Navigation Bar to facilitate seamless navigation between the main views, which dynamically change based on the user type.

For **tenants**, the Bottom Navigation Bar includes the following views:

![image](https://github.com/user-attachments/assets/1065f88a-f42c-4988-8324-16cbd2239605)

* **Explore:** Allows users to discover new rental offers, providing filters and location-based suggestions to enhance the search experience.

For **landlords**, the Bottom Navigation Bar provides access to: 

![image](https://github.com/user-attachments/assets/0d35bbfd-8eb8-4f4c-a5c5-1f2241e31116)

* **Listings:** Displays the properties the user has published for rent, along with management tools such as editing, renewing, or removing listings.


At this stage of development, the Bottom Navigation Bar features only one icon for each user type. This minimalistic approach is intentional, as it sets the foundation for a scalable design. Over the course of the next sprints, additional functionalities will be added progressively, filling the Bottom Navigation Bar with more features tailored to both tenants and landlords, enhancing their experience and engagement within the app.

## Video Demos
We started to develop the 2 native UI, one in Flutter and the other one in Swift. The video demos with the UI navigable are shown in the following links:
- [Swift | iOS](https://youtu.be/qrWy4tJNqUQ)
- [Flutter | Android](https://www.youtube.com/watch?v=drAu407xvvo)


## Implementation
Here are the links to the releases for each application:

- [Swift | iOS](https://github.com/ISIS3510-202420-Team23/AndletSwift/releases/tag/1.0.0)
- [Flutter | Android](https://github.com/ISIS3510-202420-Team23/FlutterApp/releases/tag/v0.1.0)

The following is a diagram showing the implemented navigation.
![Diseño sin título pdf_page_1](https://github.com/user-attachments/assets/3da031bd-52e6-42b2-bf39-f1e73f42985b)
