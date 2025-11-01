# Sprint 3 – App Implementation and Definition
---

## Ethics Video

- **Ethics video:** [Link to the video](https://youtu.be/OKre52YCbV0)

---

## 1. Features list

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

10. **Achievements**  
    - Users can now earn badges and medals based on their listening milestones, engagement levels, and emotional interactions within the app.  

11. **Artificial Intelligence (AI)**  
    - Two AI-driven modules have been integrated: one for emotion-based recommendations and another for building adaptive playlists that evolve from each user’s listening history and mood patterns.  

12. **Sign Out Functionality**  
    - A new option allows users to securely sign out from their accounts, ensuring session privacy and proper authentication flow management.

---
## 2. Business Questions

## Type 2 – Direct User Experience Improvement  

- **Question 1:** Which interests are most frequently selected by new users during onboarding?  
  - **Why Type 2?** This focuses on improving the user experience by identifying which moods or contexts (e.g., “Workout”, “Relax”, “Study”) users select most often. These insights help refine onboarding defaults and personalize the recommendation flow, enhancing engagement and satisfaction rather than performance or monetization.

- **Question 2:** Which current emotions were the most selected by the user in the last week?  
  - **Why Type 2?** This focuses on improving the user experience by identifying the most recurring emotions in the past week. These insights could help identify and even predict patterns, which could be reflected in more targeted and accurate notifications, reminders or recommendations.

## Type 3 – Features Analysis

- **Question 1:** What percentage of users engage with the Longbook at least once per week during their first month of usage?  
  - **Why Type 3?** This examines the value of the Longbook as a feature, helping decide if it supports retention or needs changes.  

- **Question 2:** How often do users register current emotions with each type of selector?  
  - **Why Type 3?** With the introduction of emotion detection using the camera, it becomes even more valuable to identify users' usage pattern. This could help identify useful patterns like for example users not finding certain selectors valuable or convenient, or using certain types of selectors more than others depending on their mood/energy/time of the day, etc. This way, we can make strategic decisions regarding these features.

## Type 4 – Benefits from Data

- **Question 1:** What are the geographical patterns of user engagement across different cities and times?  
  - **Why Type 4?** This uses engagement data to identify regional patterns, opening opportunities for location-based monetization.




---
## 3. Eventual connectivity

This section focuses on the **Sign Out** feature, ensuring secure and consistent user session management even when connectivity is lost during the logout process.

The app adopts an **eventual consistency model** that guarantees user session termination and data cleanup, even under unstable or delayed network conditions.  
If a logout request occurs while offline, it is queued locally and executed automatically once the network is restored.

### Overview
- Logout events are registered locally when the network is unavailable.  
- The system uses `connectivity_plus` to detect reconnection events.  
- Cached session flags and tokens are invalidated once synchronization is complete.  
- Firebase Authentication handles final remote sign-out confirmation.

### Managed Scenarios

| Id | Event Description | System Response | Caching + Retrieval | Storage Type |
|----|--------------------|------------------|----------------------|---------------|
| SO-1 | User attempts sign out while offline | Mark session as “pending logout” and clear local credentials | Queue logout → retry on reconnect | SharedPreferences |
| SO-2 | Connection lost mid-logout | Save token invalidation state locally | Resume process when back online | SharedPreferences |
| SO-3 | Connectivity restored | Execute pending sign-out on Firebase and clear session | Update Firestore + local cache | Firebase / SharedPreferences |

### Why This Design?
- Prevents incomplete logout or residual sessions after connection loss.  
- Maintains user privacy by locally invalidating credentials immediately.  
- Guarantees eventual synchronization with Firebase Authentication.




--
## 4. Local storage

This section details how the **Achievements (Medals)** feature uses a layered storage model to maintain persistence, fast loading, and data reliability.

Local storage allows the medals screen to display progress instantly, even without internet access.  
While offline, the user’s medals, goals, and progress are safely stored in local databases until they are synchronized.

### Storage Layers

| Layer | Purpose | Technology |
|--------|----------|-------------|
| SharedPreferences | Temporary medal unlocks and goal progress | cached_achievements / cached_goals |
| Hive | Persistent cache for medal icons and metadata | settings / trackCache boxes |
| SQLite | Structured user data and goal tracking | local_db (user_profile) |

### Why This Design?
- Enables **instant offline display** of earned medals.  
- Protects progress against data loss during app restarts.  
- Optimizes data access by separating temporary and persistent layers.






--
## 5. Multi-threading

This section explains how **Ares AI** uses concurrency to deliver real-time intelligent recommendations and playlist generation without impacting app performance.

Both the **AresRecommendationScreen** and **AresPlaylistGeneratorService** leverage Flutter’s asynchronous tools (`Isolates`, `StreamControllers`, and `Futures`) to manage heavy computations and API calls efficiently.

### Core Design
- `AresPlaylistGeneratorService` runs playlist construction in background isolates using `compute()`.  
- `AresRecommendationScreen` uses `StreamControllers` to deliver live progress and smooth UI updates.  
- `async/await` ensures deterministic async flow and error handling.

### Why This Design?
- Prevents UI freezing during playlist generation and Ares AI data fusion.  
- Keeps the recommendation interface responsive under variable latency.  
- Enables real-time progress feedback and adaptive recommendation building.

--

In Kotlin, we’ll apply structured concurrency to keep background work predictable and lifecycle-aware.

a) Image Analysis (StellarEmotionsViewModel): Launch image processing on Dispatchers.Default due to being a potentionally slow process. Use withTimeoutOrNull for long tasks. Avoids ANRs/OOM, stable performance, cancelable work.
b) Parallel Queries (LibraryViewModel): Launch searches with async inside coroutineScope/supervisorScope. Handle each failure individually and set short timeouts with local fallbacks. Use a Semaphore or limited pool to control concurrent API calls. Faster results, robust against partial errors.
c) Firebase / Constellations (ConstellationsViewModel): Wrap Firebase callbacks with suspendCancellableCoroutine. Emit cached data first, then fetch updates on IO (flowOn(IO)). Run timestamp parsing on Default and limit concurrency for large datasets. Responsive UI, efficient background work, fewer reads.


## 6. Caching 

This section explains how the **Achievements (Medals)** feature uses caching to ensure fast data access and consistent offline performance.

When a medal is unlocked, it is immediately cached locally for display.  
Medal icons, descriptions, and goal metadata are preloaded and stored persistently to guarantee that the Achievements screen loads even when offline.

### Caching Strategy

| Data | Cache Layer | Purpose |
|-------|--------------|----------|
| Earned medals | SharedPreferences | Temporary offline storage until sync |
| Badge icons and metadata | Hive | Persistent visual cache |
| Goal progress | SQLite | Persistent progress recovery |

### Behavior
1. The app caches new medals locally as they are earned.  
2. If offline, medals remain visible and are queued for sync.  
3. Upon reconnection, cached medals are uploaded to Firestore, and the local queue is cleared.

### Why This Design?
- Guarantees continuous access to medals and progress.  
- Reduces latency by loading from cache first.  
- Reinforces motivation by maintaining visual feedback offline.





---

# Design Solutions with Eventual Connectivity Strategies

## 1. Overview

**Orbitsounds** is an AI-driven music discovery app that integrates with **Ares AI** and **Spotify APIs** to generate personalized playlists.  
Since users often experience variable connectivity (slow Wi-Fi, unstable mobile data, or full offline states), the app was designed with **eventual connectivity resilience** in mind.

We implemented a **multi-layer connectivity strategy** combining:

- Local caching (Hive database)
- Offline persistence
- Background synchronization
- Retry and recovery mechanisms
- Isolate-based background processing

These design choices ensure **seamless UX continuity** even when connectivity is limited or temporarily unavailable.

---

## 2. Eventual Connectivity Scenarios Managed

The app anticipates and manages the following **realistic network scenarios**:

| Scenario | Description | App Behavior |
|-----------|--------------|---------------|
| 🟢 **A. Online - Full Connectivity** | Stable internet connection available. | Fetches data in real time from Ares and Spotify APIs. Syncs local cache and Firebase analytics. |
| 🟡 **B. Slow / Intermittent Network** | High latency or temporary API failures. | Shows real-time progress updates; retries failed API calls; caches partial results locally. |
| 🔴 **C. Offline Mode (No Connectivity)** | Device loses internet completely. | Switches automatically to local cache mode (Hive). Displays saved playlists and defers new API calls. |
| 🟢 **D. Reconnection Scenario** | Internet connection is restored. | Pending API calls, analytics logs, and cache synchronization tasks are retried automatically. |

---

## 3. Behavior on Each Scenario

### 🟢 **Full Connectivity**
- Fetches playlists and tracks in real-time using `SpotifyService` and `AresService`.
- Uses `StreamController<double>` to emit progress updates.
- Updates UI dynamically in the `AresRecommendationsScreen`.
- Logs performance data (playlist generation duration, track count, etc.) to **Firebase Analytics**.

```dart
// Example: Stream-based progress during playlist generation
_progressController.add(completed / futures.length);

```

### 🟡 Slow / Intermittent Network

Uses `Future` and `Future.withTimeout()` to prevent indefinite waiting.

Handles partial results gracefully, users see partial playlists as tracks load.

Employs retry logic with exponential backoff for failed API calls.

Caches all successfully retrieved tracks for later use.

```dart
try {
  final results = await _spotify.searchTracks(query).timeout(const Duration(seconds: 10));
} catch (e) {
  debugPrint("⚠️ Timeout or network issue: $e");
  // Retry or fallback to cache
}

```

### 🔴 Offline Mode

When connectivity is lost, the app automatically falls back to **cached data** stored locally using the **Hive** key-value database.

- Playlists, genres, and track metadata are **retrieved from local Hive boxes**.  
- Users can still **navigate**, **browse playlists**, and **listen to locally stored tracks**.  
- The system gracefully enters a **soft offline mode**, avoiding abrupt disconnections.

### Code Snippet (Offline Fallback)
```dart
final box = await Hive.openBox('cached_playlists');
final cached = box.get('tracks', defaultValue: []);

if (cached.isNotEmpty) {
  // Display cached playlists
  return cached.map((json) => Track.fromJson(json)).toList();
}
```

### 🟢 Reconnection Scenario – Eventual Connectivity Design

When the app regains connectivity, **all deferred and locally cached actions are synchronized** to restore full consistency between the local state and the remote services (Ares AI, Spotify API, Firebase, etc.).  
This design ensures a **smooth, transparent recovery** from offline periods, maintaining user trust and application reliability.

---

## Synchronization Workflow

Once the device detects an active internet connection:

1. **Locally queued analytics events** (e.g., user actions, track plays) are automatically sent to Firebase.  
2. **Playlists and metadata** are refreshed from the Ares AI and Spotify APIs.  
3. **Queued API calls**, such as pending recommendation requests, are re-executed.  
4. The **local Hive cache** is updated in the background using **isolates**, so the user interface remains responsive.  

This strategy prevents blocking the main thread, ensuring the user experience remains fluid during data synchronization.

### Code Snippet (Reconnection Handler)
```dart
if (isOnline) {
  await syncCachedDataWithServer();
  await sendPendingAnalyticsLogs();
}
```

## Explanation

- **syncCachedDataWithServer()** handles the replay of stored network calls, ensuring the client-side cache matches the server state.

- **sendPendingAnalyticsLogs()** flushes any locally queued events to Firebase, preserving data integrity for analytics pipelines.

# 4. Connectivity Strategies Summary

The following table summarizes the **core design strategies** implemented in **MelodyMuse** to ensure seamless performance under variable connectivity conditions and to maintain **eventual consistency** across app states.

| **Strategy** | **Implementation** | **Purpose** |
|---------------|--------------------|--------------|
| **Stream-based Progress Updates** | `StreamController<double>` in `AresPlaylistGeneratorService` | Provides real-time progress feedback during AI playlist generation. |
| **Offline Caching** | Hive local database | Ensures access to previously loaded playlists when offline. |
| **Retry Logic & Local Fallbacks** | `try/catch` + cache fallback | Prevents data loss or broken UX during API errors or temporary disconnections. |
| **Async Task Execution** | `async/await`, `Future`, `compute()` isolates | Keeps UI responsive under heavy network or processing load. |
| **Isolate-based Background Work** | `_buildPlaylistInBackground()` | Performs heavy playlist construction off the main thread to prevent UI lag. |
| **Deferred Firebase Logging** | Offline event queuing | Ensures analytics events are sent automatically when connectivity returns. |

These combined strategies enable **eventual consistency**, ensuring the system **recovers gracefully** after connectivity loss without disrupting the user experience.

---

# 5. Local Storage Strategies

Adopts a **multi-tiered local persistence model**, providing flexibility, speed, and scalability. This design ensures that every layer of storage, from quick access to relational data, is handled by the most appropriate technology.

| **Type** | **Usage** | **Technology** |
|-----------|------------|----------------|
| **Key/Value Database** | Playlist caching per genre | Hive |
| **Relational Database (future)** | User profiles, liked songs, and AI history | SQLite |
| **File Storage** | Cached playlist JSONs and album cover images | File I/O |
| **Preferences** | Lightweight user settings (e.g., dark mode, last viewed genre) | SharedPreferences |

This structure ensures **different data types** (structured, unstructured, or transient) are stored efficiently, minimizing load times and improving offline functionality.

---

### Example: Shared Preferences Usage

A lightweight, key-value configuration system used for storing simple user data such as preferences, theme, or last accessed playlist.

```dart
final prefs = await SharedPreferences.getInstance();
prefs.setString('last_genre', 'lofi');
```
---

# Multithreading and Caching Strategies

## 1. Overview

Our app is a music discovery app that needs to maintain smooth performance under variable network conditions.  
It leverages isolates, StreamControllers, and asynchronous operations to keep the UI responsive even when the network is unstable.

We implemented a multi-layer concurrency and caching strategy combining:

- Background processing using isolates  
- Real-time UI updates via StreamControllers  
- Async/await logic with graceful recovery  
- Local caching with Hive  
- Eventual synchronization when connectivity returns  

---

## 2. Isolates (compute)

Used for heavy background processing tasks, such as assembling playlist data objects.

```dart
return await compute(_buildPlaylistInBackground, {
  'id': _uuid.v4(),
  'tracks': finalTracks,
  'title': "ARES Sound Lab",
  'description': "AI-generated playlist based on your taste 🎧",
});
```

---

## 3. StreamControllers

Enable real-time, event-driven UI updates (e.g., progress indicators or dynamic loading).

```dart
_progressController.add(completed / totalSongs);
```

---

## 4. Futures + async/await

Maintain readable asynchronous logic while handling:
- Timeouts  
- Retries  
- Error recovery  

This ensures predictable async workflows and smooth navigation.

---

## 5. Caching Strategies

Layer | Type | Implementation
------|------|----------------
Image Caching | Network-level | cached_network_image  
Playlist Data | Local key/value | Hive boxes per genre  
Memory Cache (planned) | In-memory LRU map | Custom  
Offline Consistency | Eventual synchronization | Cache updated on next online session  

**Example (Cache Update):**

```dart
await Hive.box('playlists').put('last_updated', DateTime.now().toString());
```

---

## 6. Example of Eventual Connectivity Flow

1. User opens PlaylistScreen → app fetches data from Ares & Spotify APIs  
2. Tracks and playlists are stored in Hive cache  
3. User loses connection → app loads cached playlists  
4. User continues browsing offline  
5. Connection restored → cached data syncs silently in the background  

---

## 7. Why This Design

We adopted eventual consistency instead of strict consistency because:
- Music data can tolerate small sync delays  
- User experience continuity is prioritized  
- Offline-first ensures usability anytime  
- Async + isolates keep navigation and playback lag-free  

---

## 8. Summary

This architecture ensures seamless performance, resilience under poor connectivity, and efficient background data processing, core to smooth user experience.
