# Sprint 2 – App Implementation

## 1. Business Questions (BQ)

### 1. User engagement with genres
- **Type:** 1  
- **Question:** What are the most selected music genres by users?  
- **Relation with the app:** The files `genre_selector.dart` and `complete_profile_page.dart` store the initial user preferences. This allows us to measure which genres are most popular and how the audience is distributed.  

---

### 2. User profile completeness
- **Type:** 1  
- **Question:** How many users complete their profiles and set their mood/genre preferences?  
- **Relation with the app:** In `profile.dart` and `complete_profile_page.dart`, we can check whether users finish setting up their profile. This gives insights into friction during the onboarding process.  

---

### 3. Content consumption behavior
- **Type:** 2  
- **Question:** Which types of playlists or celestial signals are most played or revisited by users?  
- **Relation with the app:** The files `celestial_signal.dart` and `final_detail_page.dart` show how users access specific playlists or emotions. This makes it possible to correlate moods with music consumption.  

### FinalDetailsPage – Emotion Input (Knobs + Slider)

1. Accuracy of emotion-based playlist recommendations  
- **Type:** 2  
- **Question:** How accurately do users perceive the emotion-based playlist recommendations reflect their current mood?  
- **Relation with the app:** The FinalDetailsPage allows users to register their current emotion using two knobs and a slider. This data lets us measure if playlist recommendations match the user’s actual mood.  

2. UI element usage for mood input  
- **Type:** 2  
- **Question:** Which UI elements are most frequently used to select or adjust mood inputs?  
- **Relation with the app:** Tracking whether users interact more with the knobs or the slider helps optimize UI/UX design.  

3. Preferred input method  
- **Type:** 2  
- **Question:** Which input method (knobs vs. slider) do users prefer for registering their mood?  
- **Relation with the app:** By measuring the frequency of use for each input method, we can highlight or simplify the preferred option.  

4. Manual vs. automatic playback sessions  
- **Type:** 3  
- **Question:** What fraction of playback sessions start with manual emotional input versus automatic recommendations?  
- **Relation with the app:** The data from FinalDetailsPage allows us to see how often users manually select their mood, shaping future feature priorities.  

5. Mood adjustments before playback  
- **Type:** 3  
- **Question:** How often do users adjust their mood input multiple times before starting playback?  
- **Relation with the app:** This shows the level of interaction and engagement with the mood registration feature.  

6. Correlation of mood input and playlist selection  
- **Type:** 3  
- **Question:** Are mood inputs correlated with specific playlist selections?  
- **Relation with the app:** Helps analyze if registering an emotion actually influences the music playback experience.  

7. Social features and retention  
- **Type:** 5  
- **Question:** Which social features (friend playlists, shared sessions) drive the highest retention?  
- **Relation with the app:** By combining profile data with social interactions, we can identify segments of users who stay engaged due to social features.  

8. Optimizing emotion-based recommendations  
- **Type:** 5  
- **Question:** How can emotion-based playlist recommendations be optimized using user profile and mood input data?  
- **Relation with the app:** Cross-referencing profile attributes (gender, country, interests) with mood data enables personalized recommendations and potential monetization through wellness or lifestyle apps.  

---

### Longbook Page – User Engagement (New Feature)

1. Interaction after reminder notification  
- **Type:** 2  
- **Question:** How many users interact with the Longbook after receiving a reminder notification?  
- **Relation with the app:** By tracking when notifications are sent and whether users open the Longbook page afterward, we can measure the effectiveness of nudges and improve engagement.  

2. Weekly engagement in the first month  
- **Type:** 3  
- **Question:** What percentage of users engage with the Longbook at least once per week during their first month of usage?  
- **Relation with the app:** Each Longbook visit is recorded, allowing us to calculate weekly engagement and perceived value of the feature.  

3. Adoption of new features  
- **Type:** 3  
- **Question:** Which new app features (e.g., mood challenges, collaborative sessions) receive the highest adoption within 30 days of release?  
- **Relation with the app:** Since Longbook is a new feature, we can track early adoption rates compared to other new features to evaluate success.  


## 2. Functionalities

### List of Implemented Features (IF) – Emotional Music App

1. **Login & Registration**  
   - Users can securely log in or register to the app using authentication features. Authentication flows are fully functional.

2. **Emotion Selection – Current Mood**  
   - Users select their current emotions using interactive knobs and a slider. Multiple emotions can be selected simultaneously, and the input accurately records user mood.  

3. **Emotion Selection – Desired Mood**  
   - Users select the mood they want to achieve using the Constellation Emotion Selector. Selecting multiple constellations can combine emotions to generate a new one.  

4. **Mood-to-Music Engine**  
   - Generates playlists that guide users from their current mood to their desired mood. The playlist adapts dynamically based on selected genre.  

5. **Planetary Genre Navigation**  
   - Users choose music genres by exploring planets representing each genre. The visual style and ambient sounds reflect the selected genre.  

6. **Vinyl Nebula Library**  
   - Users browse a floating collection of vinyl records to select tracks or albums. Search functionality is implemented and works correctly.  

7. **Longbook – Audio & Text Notes**  
   - Users can record voice notes and add text notes associated with their emotions or playlists. All recording and playback functionality works.    

8. **Context-Based Home Screen**  
    - Home screen adapts visuals based on time, weather, and location. For example, star colors change dynamically to enhance user experience.  

9. **Playlist Adaptation & Tags**  
    - Playlists adjust based on selected genres and any relevant tags. The adaptation works and is reflected in the user interface.  


## 3. Analytics Stack / Pipeline

| Layer                   | Function                                                  | Selected Tools                             |
|--------------------------|-----------------------------------------------------------|--------------------------------------------|
| **Data Collection**      | Capture app events and user interactions.                 | Firebase Analytics (Google Analytics for Firebase) |
| **Operational Database** | Store real-time app data (playlists, Longbook notes, etc).| Cloud Firestore                            |
| **Ingestion / ETL**      | Export events and Firestore data to the warehouse.        | Native Firebase → BigQuery connector        |
| **Storage**              | Centralized data warehouse for analytics.                 | BigQuery                                   |
| **Transformation**       | Clean, standardize, and prepare metrics for dashboards.   | dbt (BigQuery adapter) / SQL Views         |
| **Visualization (BI)**   | Build dashboards to analyze user behavior & KPIs.         | Looker Studio (Google Data Studio)         |
| **Machine Learning**     | Train recommendation or mood-prediction models.           | Vertex AI + BigQuery ML (future extension) |

---

## 2. Data Pipeline Flow

1. **Mobile app (OrbitSounds)** generates events (e.g., `mood_logged`, `playlist_generated`, `track_skipped`).  
2. **Firebase Analytics** automatically tracks events.  
3. **Firestore** stores operational data like playlists and Longbook notes.  
4. Both Analytics and Firestore export data directly to **BigQuery**.  
5. In **BigQuery**, transformations are applied using **dbt** or SQL views.  
6. **Looker Studio** connects to BigQuery and visualizes KPIs on dashboards.  

---

### Diagrama del Pipeline


<img width="3000" height="1000" alt="pipelineDiagram" src="https://github.com/user-attachments/assets/2d92dcd0-2e41-4def-8d2d-fa755bc5f21e" />


## 4. Architecture of the Solution And Rationale for Architectural Design Choices

### High-Level Architecture

The high-level architecture diagram illustrates the logical structure of the application and how the different layers interact with each other and with external services. The primary goal is to decouple the **user interface**, **state management and business logic**, **domain models**, and **external data sources** through well-defined layers.

<img width="2000" alt="High level" src="https://github.com/user-attachments/assets/ebd4e2c3-5029-4672-9dc2-f0e8b7a3523a" />


1. **UI Layer (Pages and Reusable Components)**  
   This layer contains all the main screens (e.g., Home, Login, Playlist) as well as reusable components (widgets like Navbar, SearchBar, TrackTile).  
   - Its main responsibility is to **render the user interface** and capture user interactions.  
   - The UI layer does not include complex business logic. Instead, it **delegates data retrieval and manipulation to the Services layer**.  
   - This ensures strict **separation of concerns**, making the presentation layer independent from the underlying logic.

2. **Services / Repository Layer**  
   This layer acts as an **intermediary** between the UI and the external data sources or domain models.  
   - Each service encapsulates a specific functionality:  
     - **AuthService** handles user authentication via Firebase (Google Sign-In, Auth, Firestore).  
     - **SpotifyService** manages integration with the Spotify API (search, playlists, music metadata).  
     - **GeminiService** interacts with an AI/Recommendation API for personalized suggestions.  
     - **WeatherService** consumes the OpenWeather API to provide real-time weather information.  
   - The **Repository Pattern** is implicitly applied here, hiding implementation details from the UI.  
   - This layer is also responsible for **reliability tactics** (retry logic, error handling, timeouts) and may include **caching mechanisms** to improve performance.

3. **Domain Models**  
   Models represent the business entities and define how information is structured throughout the system.  
   - **TrackModel** encapsulates metadata about songs (ID, title, artist, duration, etc.).  
   - **UserModel** stores user profile information, preferences, and persistent data.  
   - **GeminiModel** structures responses received from the AI service.  
   - **WeatherModel** represents forecast data from OpenWeather.  
   - By separating models from data sources, the system gains **independence and portability**, since the same model can be populated by different services or APIs.

4. **External APIs & Cloud Services**  
   This layer represents all external services consumed by the application.  
   - **Firebase** provides authentication, Firestore database, cloud storage, and scalable cloud infrastructure.  
   - **Spotify API** exposes endpoints for music search, playlist management, and recommendations.  
   - **Gemini API** enables integration with AI-driven features like mood analysis or personalized recommendations.  
   - **OpenWeather API** provides real-time weather data.  
   - Communication between Services and this layer occurs via **secure HTTP/REST protocols**, often protected with API keys or OAuth2.  
   - Here, **security tactics (authentication, encrypted communication)** and **scalability tactics (managed cloud services)** are applied.

---

### Key Benefits
- Promotes **high modularity** and clear **separation of concerns**.  
- Facilitates **scalability**, as new services or APIs can be integrated at the Services layer without impacting the UI.  
- Improves **maintainability and testability**, since each layer can be independently tested and extended.  
- Enhances **resilience**, as each service is responsible for managing its own communication with external APIs.  

---

### Note
The current diagram abstracts the core structure, but the design can be further extended by breaking down:  
- **Views/Pages**: to show the flow between individual screens (e.g., Login → Home → Playlist).  
- **Services**: to represent submodules, retry logic, or caching layers.  
- **Models**: to include relationships between entities (e.g., User has Playlists, Playlist has Tracks).  

This flexibility ensures that the architecture documentation can grow alongside the application’s complexity and provide a detailed roadmap for developers and stakeholders.

## MVVM with Global AppState

The MVVM architecture implemented in this project follows a **centralized state management pattern** through a global `AppState` object, which functions as the **ViewModel Layer**. This design ensures a single source of truth for application state, avoiding redundancy and minimizing synchronization issues between screens. Below is the rationale for each layer and interaction:

<img width="1800" alt="MVVM" src="https://github.com/user-attachments/assets/4e362200-b9da-497b-a69d-18b864f10761" />



### 1. UI Layer (Views & Components)
- **Pages (Home, Login, Signup, Profile, Library, Playlist, Genre, Social Vinyl, Soul Sync Terminal)** represent the **View** in MVVM.  
- They are **stateless** in nature and rely exclusively on the `AppState` to fetch, update, or listen to state changes.  
- **Reusable components (Navbar, Search Bar, Player, Radar, TrackTile, etc.)** are designed as modular widgets, ensuring code reusability and reducing UI duplication across screens.  
- The UI layer **never directly communicates with external APIs or domain models**; it only binds to observable state from the `AppState`.

### 2. ViewModel Layer (AppState)
- The `AppState` acts as a **centralized ViewModel** that encapsulates all business logic and state transitions.  
- It uses Flutter’s **state notifier / provider mechanism** to propagate changes reactively to the UI layer.  
- Responsibilities include:
  - Authentication state (logged-in user, session validity).  
  - Music playback state (current track, queue, player progress).  
  - Integration with external services (Spotify, Gemini, OpenWeather, Firebase).  
  - Orchestration of multiple asynchronous flows (API calls, Firestore streams).  
- This avoids creating multiple ViewModels per screen, reducing overhead and complexity, while ensuring **consistent global state** across the app.

### 3. Services Layer
- The services are **adapters/repositories** that abstract away infrastructure concerns:
  - `AuthService` handles authentication through Firebase Google Sign-In and Email, as well as simulated Spotify login.  
  - `SpotifyService` manages music metadata retrieval and streaming integration.  
  - `WeatherService` fetches contextual environmental data (OpenWeather).  
  - `GeminiService` acts as an AI-powered recommendation engine (context-aware playlist building, sentiment-based suggestions).  
- Within this layer, **Firebase submodules** (`Auth`, `Firestore`, `Storage`) act as persistence and user management providers.  
- Services **never directly expose external APIs to the UI**. Instead, they transform raw responses into domain models.

### 4. Domain Models
- **Domain Models** (`TrackModel`, `UserModel`, `GeminiModel`, `WeatherModel`) act as **data transfer and transformation objects**.  
- They guarantee a **strongly typed and decoupled representation of external data**.  
- The UI and `AppState` **only interact with models**, ensuring that external API schema changes do not propagate to the UI layer.  
- This creates a **clear separation of concerns** between business logic and presentation.

### 5. Communication Flow
1. **UI triggers state changes** → via user interactions (e.g., login, search, playlist selection).  
2. **AppState orchestrates logic** → delegates requests to appropriate services.  
3. **Services query external APIs or Firebase** → returning strongly typed models.  
4. **AppState updates the models** → propagates reactive state updates to the UI.  
5. **UI re-renders declaratively** based on new state without direct API handling.

---

### Architectural Tactics
- **Centralized State Management:** guarantees consistency and avoids race conditions between multiple screens.  
- **Repository Pattern in Services:** abstracts infrastructure (APIs, Firebase) behind clean interfaces.  
- **Model Encapsulation:** isolates external schema evolution from business logic and presentation.  
- **Reactive Updates (Provider/Notifier):** ensures low-latency synchronization between state changes and UI rendering.  
- **Loose Coupling:** UI is fully decoupled from data sources, improving maintainability and testability.

---

### Note
While the current design uses a **single global `AppState`**, the architecture is **extensible**:
- It can evolve into **multiple ViewModels per screen** if more fine-grained control or modularization becomes necessary.  
- Additional services (e.g., recommendation engines, payment gateways, analytics) can be integrated into the **Services Layer** without modifying the `UI` or `AppState` contracts.  
- Future scaling may include **local caching services** or **offline-first tactics** within Firebase or a dedicated repository.  

This approach strikes a balance between **simplicity (one global ViewModel)** and **scalability (extensible services and models)**, providing both maintainability and adaptability for future project growth.

# Data Flow

## 1️⃣ Login → Home Flow

This flow represents the authentication and onboarding process from app launch to Home Screen.

<img width="2000" alt="Data flow_login" src="https://github.com/user-attachments/assets/5d61faaf-d396-442c-9eb4-a4ce22fb8859" />

- **User Node (`🧑 User`)**: End user interacting with the mobile app.
- **Firebase Authentication (`🔑 AuthStateChanges Stream`)**: Reactive listener for authentication state changes. Enables automatic redirection for already logged-in users or triggers login flow.
- **Check User Document (`📂 Firestore users/{uid}`)**: Verifies existence and state of the user document. Ensures user-specific data is initialized.
- **Firestore Users Collection (`🗄️ Firestore`)**: Source of truth for user data, ensuring consistency across devices.
- **Validate Profile State (`⚖️ Validate Profile State`)**: Business logic layer checking profile completeness. Branches into:
  - **No Profile (`📄 CompleteProfilePage`)**: First-time user onboarding.
  - **Incomplete (`📄 FinalDetailsPage`)**: Users who started onboarding but didn’t complete all fields.
  - **Complete (`🏠 HomeScreen`)**: Fully onboarded users.

**Important Notes:**
- Reactive design via `AuthStateChanges` stream allows seamless session management.
- Clear separation of concerns: Authentication, data validation, and profile state are distinct nodes.
- Branching ensures personalized user flow depending on profile completion.

---

## 2️⃣ Soul Sync → Playlist Flow

This flow covers the emotion-driven music recommendation pipeline, from emotion selection to playlist generation.

<img width="300" alt="Soul Sync Flow" src="https://github.com/user-attachments/assets/67816001-b741-45cd-b74e-e57886dee170" />

- **User Node (`🧑 User`)**: End user interacting with the emotion-based recommendation system.
- **Soul Sync Terminal (`✨ Select Current Emotion`)**: Initial input where user specifies current emotional state.
- **Celestial Signal (`🌌 Desired Emotion Selection`)**: User specifies the target emotion they wish to achieve.
- **Emotion Rules DB (`🗄️ Firestore emotions/{uid}`)**: Stores mappings between current and desired emotions; enforces transition rules.
- **Validate Emotion State (`⚖️ Validate Emotion State`)**: Checks if previous steps are completed and guides branching:
  - **No Genre Selected (`📄 Prompt Genre Selection`)**: User must select music genre/planet.
  - **Genre Selector (`🪐 Planetary UI`)**: Interactive planetary UI for musical preferences.
  - **Complete → Playlist Generator (`🎵 Recommendation Engine`)**: Generates playlist based on current + desired emotions and genre.
- **Playlist Player (`🎶 Home/Now Playing`)**: Delivers final music content to the user.

**Important Notes:**
- Multi-stage input validation prevents empty or incomplete selections.
- Firestore acts as a dynamic rule engine for emotion transitions.
- Modular branching allows independent updates to any node without affecting upstream flow.
- Color coding in diagrams enhances readability and helps identify user actions, DB access, and validation logic.

# Component Diagram Rationale

The component diagram represents the modular structure of the application, highlighting the interactions between UI components, the global ViewModel (AppState), service adapters, and domain models. The rationale provided here explains the architectural decisions, design patterns, and important technical considerations.
<img width="2000" alt="Components" src="https://github.com/user-attachments/assets/40c9f367-160b-4e13-97f5-d9e6bb2a8db1" />



---

## 1. UI Components (Green: `#00C853`)

**Elements:**  
`LoginPage`, `SignupPage`, `HomeScreen`, `ProfilePage`, `PlaylistScreen`, `GenreSelectorPage`, `SoulSyncTerminal`, `CelestialSignalPage`, `SocialVinylPage`

**Rationale:**

- The UI components are stateless and only interact with the `AppState` for data and state changes. This ensures a **clear separation of concerns**, where the UI layer does not handle business logic or service communication.
- Stateless UI improves **testability** and **reusability**, as components can be rendered with mock state for unit testing without side effects.
- All user interactions (button presses, selections, swipes) are propagated to the ViewModel, adhering to the **MVVM design pattern**.
- The green color visually differentiates the presentation layer from the ViewModel (blue) and services (orange), aiding clarity in architectural documentation.

**Important Notes:**
- UI layer never directly communicates with external APIs.
- All asynchronous operations and persistence logic are delegated to services through the AppState.

---

## 2. ViewModel (`AppState`) (Blue: `#2962FF`)

**Element:**  
`AppState (Global ViewModel)`

**Rationale:**

- Serves as the **single source of truth** for the entire application state, encompassing authentication, music playback, user preferences, and interaction state with external APIs.
- Implements **centralized state management** using reactive patterns (e.g., Flutter Provider / Notifier) to propagate changes efficiently to UI components.
- Encapsulates all business logic and orchestrates service calls, maintaining **low coupling** between the UI and service layers.
- Acts as the orchestrator for asynchronous flows, error handling, and retries, ensuring **robustness**.
- The global ViewModel simplifies state synchronization across multiple screens, preventing race conditions and duplicated state management.

**Important Notes:**
- Avoids multiple per-screen ViewModels for simplicity, but design remains extensible.
- Ensures UI updates are **declarative and reactive**, consistent with modern Flutter architectures.

---

## 3. Services (Orange: `#FF6D00`)

**Elements:**  
`AuthService`, `SpotifyService`, `GeminiService`, `WeatherService`, `FirestoreService`

**Rationale:**

- Each service acts as a **repository/adapter**, encapsulating all external API interactions.
- **Repository Pattern** hides implementation details from the ViewModel, returning domain models instead of raw API responses.
- Services manage **reliability tactics**, including:
  - Retry logic for transient failures.
  - Error handling for API and network failures.
  - Data transformation and validation.
- Services provide a **layer of abstraction**, decoupling external schemas (Firebase, Spotify, AI engine, OpenWeather) from application logic.
- Orange color visually distinguishes services as infrastructure adapters between the ViewModel and data layer.

**Important Notes:**
- UI never accesses services directly; all service calls are orchestrated by AppState.
- Design allows **swapping or extending services** (e.g., replacing SpotifyService with another music provider) without modifying UI logic.

---

## 4. Domain Models (Purple: `#6A1B9A`)

**Elements:**  
`UserModel`, `TrackModel`, `GeminiModel`, `WeatherModel`

**Rationale:**

- Domain models encapsulate data returned by services into **strongly typed objects**.
- Decouples external API schemas from the application, providing **type safety** and **data consistency**.
- Ensures that changes in third-party APIs do not propagate to the UI, adhering to **clean architecture principles**.
- Supports **data transformation and enrichment**, allowing services to pre-process raw API data before it reaches the ViewModel.

**Important Notes:**
- Models are immutable where appropriate to ensure state consistency.
- All interaction with models occurs via AppState, avoiding direct mutation by the UI or other services.

---

## 5. Data Flow Overview

1. UI components observe `AppState` for reactive updates.
2. User interactions trigger methods on `AppState`.
3. `AppState` delegates requests to the appropriate service(s).
4. Services fetch/process data from external APIs (Firebase, Spotify, AI, OpenWeather) and return domain models.
5. `AppState` updates models and propagates changes to the UI components.

**Key Benefits:**
- High **modularity** and **separation of concerns**.
- Extensible architecture allows new services, UI components, or models without refactoring existing layers.
- Clear **responsibility boundaries** enhance maintainability, testability, and reliability.

---

## 6. Notes at the left (white: `#FFFF`)

- `UI layer only observes AppState; never accesses Services directly`
- `AppState orchestrates all service calls; acts as single source of truth`
- `Services abstract external APIs; use Repository Pattern and return Domain Models`
- `Domain Models decouple UI from API schemas; ensure type safety`

# Architectural Design Choices

The architectural design choices for this application are based on modern mobile development best practices, aiming for **high modularity, scalability, maintainability, resilience, and testability**. These decisions are reflected in the **high-level architecture, MVVM pattern, data flows, component design, and service abstractions**.

---

## 1. Layered Architecture
**Rationale:**
- The application follows a **layered architecture** separating the UI, ViewModel, Services/Repositories, and Domain Models.
- Each layer has **well-defined responsibilities**:
  - **UI Layer:** Presentation and user interaction; stateless, binds only to AppState.
  - **ViewModel (AppState):** Centralized state management, orchestrates all business logic and service calls.
  - **Services/Repositories:** Encapsulate external APIs, implement reliability and transformation logic.
  - **Domain Models:** Strongly typed data representations decoupled from API schemas.
- **Benefits:**
  - Improves **separation of concerns**, allowing independent development and testing of each layer.
  - Enhances **maintainability**, since changes in external APIs do not impact UI components directly.
  - Facilitates **scalability**, as new services or components can be added without refactoring existing layers.
  - Supports **reactive updates**, ensuring UI automatically reflects state changes without manual intervention.

---

## 2. MVVM (Model-View-ViewModel)
**Rationale:**
- Implements **centralized global state** via `AppState`, acting as the single source of truth.
- UI components (Views) are **stateless** and bind only to observable state from AppState.
- AppState orchestrates all interactions with Services and updates Domain Models.
- **Benefits:**
  - Enables **reactive and declarative UI updates**, consistent with Flutter’s Provider / Notifier pattern.
  - Reduces **duplication of state management logic** across screens.
  - Simplifies **unit testing**, as Views can be tested with mock AppState.
  - Ensures **consistency** and avoids race conditions between screens.

---

## 3. Repository Pattern in Services
**Rationale:**
- Each service acts as a **repository/adapter** for external APIs (Firebase, Spotify, Gemini AI, OpenWeather).
- AppState communicates only with services, which transform raw API responses into Domain Models.
- Services implement **reliability tactics** such as retry logic, error handling, caching, and failover strategies.
- **Benefits:**
  - Abstracts infrastructure and API details from the rest of the app.
  - Allows **swapping or upgrading APIs** without affecting UI or AppState.
  - Improves **resilience**, ensuring the application continues operating smoothly despite external API failures.
  - Facilitates **scalability**, making it simple to add new services or APIs.

---

## 4. Domain Models
**Rationale:**
- Domain Models encapsulate API data in **strongly typed, immutable objects**.
- Decouple external schema changes from business logic and UI.
- Ensure **data consistency, validation, and transformation** before propagation.
- **Benefits:**
  - Enhances **type safety**, reducing runtime errors due to unexpected API responses.
  - Supports **clean architecture principles**, maintaining separation between infrastructure and application logic.
  - Improves **modularity**, as the same models can be reused across different services or UI components.

---

## 5. Architectural Tactics and Design Patterns
- **Centralized State Management (MVVM / AppState):** Ensures a single source of truth, preventing race conditions and redundant state.
- **Reactive Updates (Provider / Notifier):** UI updates automatically in response to state changes.
- **Repository Pattern:** Abstracts services, hides API details, and returns Domain Models.
- **Loose Coupling:** UI components never directly interact with services or models.
- **Resilience & Reliability:** Services implement retries, error handling, timeouts, and optional caching.
- **Extensibility:** Supports adding new services, components, or APIs without refactoring existing layers.
- **Type Safety & Decoupling:** Domain models isolate UI from external schema changes.
- **Modularity / Separation of Concerns:** Each layer has a clear responsibility, enhancing maintainability, testability, and readability.
- **Scalability:** Architecture supports integration of additional APIs, features, and AI-driven recommendation engines without impacting existing functionality.

---

## 6. Data Flow and Component Integration
- **UI → ViewModel → Services → Domain Models → UI**
- Each layer interacts **only with the adjacent layer**, preserving modularity and clean separation of concerns.
- Reactive propagation ensures **synchronous UI state** without direct service access.
- **Implementation Notes:**
  - User interactions trigger AppState methods.
  - AppState delegates operations to the appropriate services.
  - Services return Domain Models, which AppState uses to update UI reactively.
  - UI components never directly manipulate data or call APIs.

---

**Summary:**  
This architecture emphasizes **modularity, reactive updates, type safety, scalability, and resilience**. By combining **MVVM, Repository Pattern, centralized state, domain models, and reactive propagation**, the system achieves a **robust, maintainable, and extensible foundation** for a complex music and emotion-driven recommendation application.



---
## Ethics Video

- **Ethics video:** [Link to the video](https://youtu.be/Zx_eKlTgbp4)