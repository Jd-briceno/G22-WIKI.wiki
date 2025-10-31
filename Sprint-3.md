## Ethics Video

- **Ethics video:** [Link to the video]()

---

# 🎯 Design Solutions with Eventual Connectivity Strategies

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

# 🟡 Slow / Intermittent Network

Uses `Future` and `Future.withTimeout()` to prevent indefinite waiting.

Handles partial results gracefully — users see partial playlists as tracks load.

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

## 🔴 Offline Mode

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

# 🟢 Reconnection Scenario – Eventual Connectivity Design

When the app regains connectivity, **all deferred and locally cached actions are synchronized** to restore full consistency between the local state and the remote services (Ares AI, Spotify API, Firebase, etc.).  
This design ensures a **smooth, transparent recovery** from offline periods, maintaining user trust and application reliability.

---

## 🔄 Synchronization Workflow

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

## 🧠 Explanation

- **syncCachedDataWithServer()** handles the replay of stored network calls, ensuring the client-side cache matches the server state.

- **sendPendingAnalyticsLogs()** flushes any locally queued events to Firebase, preserving data integrity for analytics pipelines.

# ⚙️ 4. Connectivity Strategies Summary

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

# 💾 5. Local Storage Strategies

MelodyMuse adopts a **multi-tiered local persistence model**, providing flexibility, speed, and scalability. This design ensures that every layer of storage — from quick access to relational data — is handled by the most appropriate technology.

| **Type** | **Usage** | **Technology** |
|-----------|------------|----------------|
| **Key/Value Database** | Playlist caching per genre | Hive |
| **Relational Database (future)** | User profiles, liked songs, and AI history | SQLite |
| **File Storage** | Cached playlist JSONs and album cover images | File I/O |
| **Preferences** | Lightweight user settings (e.g., dark mode, last viewed genre) | SharedPreferences |

This structure ensures **different data types** (structured, unstructured, or transient) are stored efficiently, minimizing load times and improving offline functionality.

---

### 🧩 Example: Shared Preferences Usage

A lightweight, key-value configuration system used for storing simple user data such as preferences, theme, or last accessed playlist.

```dart
final prefs = await SharedPreferences.getInstance();
prefs.setString('last_genre', 'lofi');
```
---

# 🧩 Multithreading and Caching Strategies

## 1. Overview

MelodyMuse is a Flutter-based music discovery app that maintains smooth performance under variable network conditions.  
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

This architecture ensures seamless performance, resilience under poor connectivity, and efficient background data processing — core to MelodyMuse’s smooth user experience.
