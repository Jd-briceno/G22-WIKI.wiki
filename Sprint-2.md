# Sprint 2 – App Implementation

### Rationale – High-Level Architecture

The high-level architecture diagram illustrates the logical structure of the application and how the different layers interact with each other and with external services. The primary goal is to decouple the **user interface**, **state management and business logic**, **domain models**, and **external data sources** through well-defined layers.

<img width="1800" alt="High level" src="https://github.com/user-attachments/assets/ebd4e2c3-5029-4672-9dc2-f0e8b7a3523a" />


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