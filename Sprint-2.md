# Sprint 2 – App Implementation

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

## Rationale – MVVM with Global AppState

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

# Data Flow Rationale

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

<img width="1800" alt="Soul Sync Flow" src="https://github.com/user-attachments/assets/67816001-b741-45cd-b74e-e57886dee170" />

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

