# Performance Optimization Plan: Caching, Offline & Multi-threading

## Analysis of Current State

**Strengths:**

- SpotifyService already implements Singleton pattern with token caching (lines 49-53, 72-78)
- LibraryViewModel uses parallel async calls (4 simultaneous Spotify searches, lines 211-222)
- DataStore infrastructure exists (UserPreferencesRepository)

**Weaknesses:**

- No network connectivity detection
- No caching of Spotify data (searches/sections lost on app close)
- No retry logic for failed requests
- No offline fallback
- Limited error handling in SpotifyService

**Chosen Strategy (Difficulty-Benefit Balance):**

1. **Persistence:** DataStore (already available, extend it)
2. **Priority:** Performance/Speed (typical for music apps)
3. **Cache Scope:** Essential data only (recent searches, current Library sections)
4. **Offline:** Show cached data when no connection (better UX)

---

## Strategy 1: Caching with DataStore

### 1.1 Create Music Cache Repository

**File:** `app/src/main/java/com/g22/orbitsoundkotlin/data/MusicCacheRepository.kt` (NEW)

```kotlin
class MusicCacheRepository(private val dataStore: DataStore<Preferences>) {
    
    companion object {
        private val LIBRARY_SECTIONS_KEY = stringPreferencesKey("library_sections_cache")
        private val LIBRARY_TIMESTAMP_KEY = longPreferencesKey("library_sections_timestamp")
        private val SEARCH_HISTORY_KEY = stringPreferencesKey("search_history")
        private const val CACHE_VALIDITY_MS = 3600000L // 1 hour
    }
    
    // Cache Library sections (4 sections with tracks)
    suspend fun cacheLibrarySections(sections: List<PlaylistSectionData>)
    suspend fun getCachedLibrarySections(): List<PlaylistSectionData>?
    fun isCacheValid(): Flow<Boolean>
    
    // Cache search history (last 10 searches)
    suspend fun addSearchToHistory(query: String, tracks: List<Track>)
    suspend fun getSearchHistory(): List<Pair<String, List<Track>>>
    suspend fun clearOldCache()
}
```

**Why:** DataStore is perfect for this size of data (~100KB), faster than Room, no SQL overhead.

**Integration:**

- LibraryViewModel saves sections after loading (line 247-252 area)
- Load from cache first, then refresh from Spotify

---

### 1.2 Update LibraryViewModel Caching Logic

**File:** `app/src/main/java/com/g22/orbitsoundkotlin/ui/screens/library/LibraryViewModel.kt`

**Changes in `loadPersonalizedPlaylists()` (line 174):**

```kotlin
private fun loadPersonalizedPlaylists(...) {
    viewModelScope.launch {
        _uiState.update { it.copy(playlistsLoading = true) }
        
        // 1. Load from cache immediately (fast initial load)
        val cached = musicCacheRepository.getCachedLibrarySections()
        if (cached != null) {
            _uiState.update { 
                it.copy(
                    section1 = cached[0], section2 = cached[1],
                    section3 = cached[2], section4 = cached[3],
                    playlistsLoading = false,
                    isFromCache = true
                )
            }
        }
        
        // 2. Then fetch fresh data in background
        try {
            val sections = MusicRecommendationEngine.generatePlaylistSections(...)
            // ... parallel async calls ...
            
            // 3. Save to cache for next time
            musicCacheRepository.cacheLibrarySections(loadedSections)
            
            _uiState.update { ... isFromCache = false }
        } catch (e: Exception) {
            // Keep cached data visible, show error toast
            if (cached == null) {
                _uiState.update { it.copy(error = e.message) }
            }
        }
    }
}
```

**Benefit:** Instant load from cache (~50ms), then seamless refresh.

---

### 1.3 Cache Search Results

**Changes in `searchTracks()` (line 45):**

```kotlin
fun searchTracks(query: String) {
    if (query.isEmpty()) return
    
    viewModelScope.launch {
        // Check cache first
        val cachedResult = musicCacheRepository.getSearchFromHistory(query)
        if (cachedResult != null && isCacheValid(cachedResult.timestamp)) {
            _uiState.update { it.copy(searchResults = cachedResult.tracks) }
            return@launch
        }
        
        // Fetch from Spotify
        val tracks = spotifyService.searchTracks(query)
        musicCacheRepository.addSearchToHistory(query, tracks)
        _uiState.update { it.copy(searchResults = tracks) }
    }
}
```

---

## Strategy 2: Offline Support & Network Detection

### 2.1 Create Network Monitor

**File:** `app/src/main/java/com/g22/orbitsoundkotlin/utils/NetworkMonitor.kt` (NEW)

```kotlin
class NetworkMonitor(context: Context) {
    private val connectivityManager = context.getSystemService(Context.CONNECTIVITY_SERVICE) 
        as ConnectivityManager
    
    val isOnline: Flow<Boolean> = callbackFlow {
        val callback = object : ConnectivityManager.NetworkCallback() {
            override fun onAvailable(network: Network) {
                trySend(true)
            }
            override fun onLost(network: Network) {
                trySend(false)
            }
        }
        
        connectivityManager.registerDefaultNetworkCallback(callback)
        
        // Initial state
        trySend(isCurrentlyConnected())
        
        awaitClose { connectivityManager.unregisterNetworkCallback(callback) }
    }
    
    fun isCurrentlyConnected(): Boolean {
        val network = connectivityManager.activeNetwork ?: return false
        val capabilities = connectivityManager.getNetworkCapabilities(network)
        return capabilities?.hasCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET) == true
    }
}
```

**Manifest permission:** Already has `INTERNET` (line 6 in AndroidManifest.xml)

Add: `<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>`

---

### 2.2 Update SpotifyService with Offline Detection

**File:** `app/src/main/java/com/g22/orbitsoundkotlin/services/SpotifyService.kt`

**Add to class:**

```kotlin
private var networkMonitor: NetworkMonitor? = null

fun setNetworkMonitor(monitor: NetworkMonitor) {
    networkMonitor = monitor
}

private suspend fun <T> executeWithOfflineSupport(
    request: suspend () -> T,
    cachedFallback: suspend () -> T?
): T? {
    return if (networkMonitor?.isCurrentlyConnected() == false) {
        Log.d(TAG, "Offline mode: using cached data")
        cachedFallback()
    } else {
        try {
            request()
        } catch (e: Exception) {
            Log.e(TAG, "Network error, trying cache", e)
            cachedFallback() ?: throw e
        }
    }
}
```

**Update `searchTracks()` (line 213):**

```kotlin
suspend fun searchTracks(query: String, ...): List<Track> {
    return executeWithOfflineSupport(
        request = { performSpotifySearch(query, market) },
        cachedFallback = { cacheRepo?.getSearchFromHistory(query)?.tracks }
    ) ?: emptyList()
}
```

---

### 2.3 Add Retry Logic with Exponential Backoff

**File:** `app/src/main/java/com/g22/orbitsoundkotlin/utils/RetryPolicy.kt` (NEW)

```kotlin
suspend fun <T> retryWithExponentialBackoff(
    maxRetries: Int = 3,
    initialDelayMs: Long = 1000,
    maxDelayMs: Long = 10000,
    factor: Double = 2.0,
    block: suspend () -> T
): T {
    var currentDelay = initialDelayMs
    repeat(maxRetries - 1) { attempt ->
        try {
            return block()
        } catch (e: Exception) {
            Log.d("RetryPolicy", "Attempt ${attempt + 1} failed, retrying in ${currentDelay}ms")
        }
        delay(currentDelay)
        currentDelay = (currentDelay * factor).toLong().coerceAtMost(maxDelayMs)
    }
    return block() // Last attempt, throw if fails
}
```

**Integration in SpotifyService `getAccessToken()` (line 72):**

```kotlin
suspend fun getAccessToken(): String? = withContext(Dispatchers.IO) {
    // Check cache first...
    
    return@withContext retryWithExponentialBackoff(maxRetries = 3) {
        // Existing token request logic
    }
}
```

---

## Strategy 3: Multi-threading Optimization

### 3.1 Optimize Dispatcher Usage

**Current:** LibraryViewModel uses default dispatcher for async (line 211-222)

**Problem:** Blocks UI thread pool

**Solution:** Use `Dispatchers.IO` explicitly

**File:** `app/src/main/java/com/g22/orbitsoundkotlin/ui/screens/library/LibraryViewModel.kt`

```kotlin
// Line 210 area - change:
val section1Deferred = async(Dispatchers.IO) { 
    spotifyService.searchTracks(sections[0].query)
}
// Repeat for section2, 3, 4
```

**Why:** Spotify calls are I/O bound, should use IO dispatcher (128 thread pool vs 4 in Default)

---

### 3.2 Add Parallel Execution Pool Limit

**Current issue:** If user navigates fast, could spawn 100+ coroutines

**Solution:** Use Semaphore to limit concurrent Spotify calls

**File:** `app/src/main/java/com/g22/orbitsoundkotlin/services/SpotifyService.kt`

```kotlin
companion object {
    private val apiCallSemaphore = Semaphore(6) // Max 6 concurrent API calls
}

suspend fun searchTracks(...): List<Track> = withContext(Dispatchers.IO) {
    apiCallSemaphore.withPermit {
        // Existing search logic
    }
}
```

**Benefit:** Prevents API rate limiting, reduces memory usage

---

### 3.3 Implement Request Cancellation

**File:** `app/src/main/java/com/g22/orbitsoundkotlin/ui/screens/library/LibraryViewModel.kt`

```kotlin
private var loadPlaylistsJob: Job? = null

private fun loadPersonalizedPlaylists(...) {
    loadPlaylistsJob?.cancel() // Cancel previous load
    loadPlaylistsJob = viewModelScope.launch {
        // ... existing logic
    }
}
```

**Why:** If user navigates away or refreshes, don't waste resources on old requests

---

## Strategy 4: UI State Improvements

### 4.1 Add Cache Indicators to UI State

**File:** `app/src/main/java/com/g22/orbitsoundkotlin/ui/screens/library/LibraryViewModel.kt` (line 275)

```kotlin
data class LibraryUiState(
    // ... existing fields
    val isFromCache: Boolean = false,
    val isOffline: Boolean = false,
    val lastCacheUpdate: Long? = null
)
```

**Display in LibraryScreen:**

```kotlin
if (uiState.isFromCache) {
    Text("Showing cached data", color = Color.Gray, fontSize = 12.sp)
}
```

---

## Implementation Order & Testing

### Phase 1: Caching (Priority: High, ~2-3 hours)

1. Create `MusicCacheRepository.kt`
2. Update `LibraryViewModel` to save/load cache
3. Test: Close app, reopen -> sections load instantly

### Phase 2: Network Detection (Priority: High, ~1 hour)

1. Create `NetworkMonitor.kt`
2. Update `AndroidManifest.xml` permission
3. Integrate in `SpotifyService`
4. Test: Enable airplane mode -> shows cached data

### Phase 3: Retry Logic (Priority: Medium, ~1 hour)

1. Create `RetryPolicy.kt`
2. Wrap `getAccessToken()` and critical calls
3. Test: Simulate flaky network -> auto-retries

### Phase 4: Multi-threading (Priority: Medium, ~30 min)

1. Add `Dispatchers.IO` to async calls
2. Add Semaphore to SpotifyService
3. Implement job cancellation
4. Test: Navigate rapidly -> no memory leaks

### Phase 5: UI Polish (Priority: Low, ~30 min)

1. Add cache indicators
2. Show "Offline mode" banner
3. Add pull-to-refresh gesture

---

## Performance Metrics (Expected)

| Metric | Before | After |

|--------|--------|-------|

| Initial load time | 2-3s (Spotify API) | 50-100ms (cache) |

| Offline functionality | Broken | Full (cached data) |

| Failed request recovery | Manual retry | Auto-retry 3x |

| Memory usage | Unbounded coroutines | Limited (6 max) |

| Data persistence | None | 1 hour cache |

---

## Files to Create/Modify

**New Files:**

- `data/MusicCacheRepository.kt`
- `utils/NetworkMonitor.kt`
- `utils/RetryPolicy.kt`

**Modified Files:**

- `ui/screens/library/LibraryViewModel.kt` (caching, dispatchers, cancellation)
- `services/SpotifyService.kt` (offline support, semaphore, retry)
- `AndroidManifest.xml` (network state permission)
- `MainActivity.kt` (initialize NetworkMonitor)

**Dependencies:** None (DataStore already present)

---

## Risk Mitigation

**Risk 1:** Cache data becomes stale

- **Solution:** 1-hour TTL, background refresh on app open

**Risk 2:** DataStore size limit (10MB)

- **Solution:** Limit to 10 recent searches + 4 sections (~200KB total)

**Risk 3:** Network detection flakiness

- **Solution:** Always attempt request, use cache only on confirmed failure

**Risk 4:** Over-caching drains storage

- **Solution:** Auto-cleanup of searches older than 24h