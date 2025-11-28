# Sprint 3 – App Implementation and Definition
---

## Ethics Video

- **Ethics video:** [Link to the video](https://www.youtube.com/watch?v=0glUb6Ln-3I)

---

## Value Proposition

Our application delivers a unique experience by combining **emotional self-management, personalized music recommendations, and data-driven insights**. This value proposition is grounded in our implemented features, business questions, revenue strategy, and collected data. Together, these elements differentiate our app from traditional music players and position it as an emotional wellness companion.

---

### 🎯 What We Offer (Key Features)

- Complete user authentication and profile creation.
- Emotion input via interactive knobs and sliders (current mood).
- “Constellation Emotion Selector” to choose the desired emotional state (including emotion combinations).
- Music recommendation engine that generates playlists guiding the user from their current mood to their desired one.
- Genre exploration through the visual “Planets / Genre Selector” and the “Vinyl Nebula” library.
- **Longbook**: voice or text notes linked to emotions, playlists, or sessions.
- Contextual UI on the home screen that adapts according to time, weather, and location.
- Dynamic playlist customization based on user preferences, tags, and selected genres.

These capabilities work together to deliver a **highly personalized and emotionally meaningful** user experience that goes far beyond simple music playback.

---

### 📊 What We Learn (Data + Business Questions)

Using the Business Questions from previous sprints—as well as the new Sprint 4 Business Questions—supported by our analytics pipeline, we collect valuable insights:

- Most popular music genres and distribution across users.
- User onboarding effectiveness: how many users fully complete their profile and emotional preferences.
- Consumption behavior: which playlists, moods, or emotional “signals” are played, repeated, or abandoned.
- Emotional accuracy: how well the recommended playlists match the user’s perceived emotional state.
- UI interaction patterns: adoption of knobs vs sliders, navigation flows, and friction points.
- Retention metrics: frequency of Longbook usage, emotional sessions per user, return rates, and playlist revisit behavior.
- Correlations between user profile attributes (genre preferences, demographics, interests) and emotional/music patterns.

These insights allow us to refine recommendations, reduce friction, and design a sustainable business model based on real user behavior.

---

### 💰 Revenue Model / Business Value

The implemented features and data strategy support a scalable revenue model:

- **Premium subscriptions**  
  Unlock advanced emotional recommendations, unlimited Longbook usage, enhanced history, and exclusive content.

- **Targeted advertising / sponsored recommendations**  
  With emotional and musical preference data, we can provide relevant promotions based on mood, genre, time of day, and user behavior.

- **Partnership opportunities**  
  Collaborations with wellness companies, mental-health products, lifestyle brands, or music industry partners.

- **Upsell paths**  
  Advanced emotional analytics, AI-generated reports, mood forecasts, enhanced note-taking features, and more.

This combination ensures a balance between **user-centered features** and **sustainable monetization strategies**.

---

### 🧠 Why This Value Proposition Makes Sense

- We offer more than music: we deliver **guided emotional transformation** supported by personalization, context, and data.
- The collected data allows us to understand user behavior deeply, improving engagement, retention, and monetization potential.
- Our modular and scalable architecture enables rapid growth, integration of AI-driven recommendations, and expansion of wellness-oriented features.
- Both users and potential partners benefit:  
  users get emotional support through music, while businesses gain access to rich insights and collaboration opportunities.

---

### ✅ Summary

Our app stands out by merging **emotion, music, context, and analytics**.  
It delivers a unique emotional-wellness experience for users and provides a strong foundation for long-term business value through personalization, data-driven insights, and monetization opportunities.


---

## Micro optimizations

> **Note:**  
> Images takes around 3~5 seconds to render in good quality. If you zoomed can see it clearly.


Flutter DevTools
### Before

<img width="1002" height="195" alt="image" src="https://github.com/user-attachments/assets/d5baa9ae-2fdb-4b31-86ab-64b69b0b262e" />
<img width="930" height="757" alt="image" src="https://github.com/user-attachments/assets/57ef91ea-226d-4b77-90e5-c8c5516a2679" />

<img width="2560" height="500" alt="image" src="https://github.com/user-attachments/assets/711a0076-d8c6-4221-9a49-f3d47f2e940d" />


Figure 1, 2 and 3. Baseline profiling of PlaylistScreen before micro-optimizations (Flutter DevTools – Timeline Events).

### Changes


## Micro-optimizations and Performance Profiling (PlaylistScreen)

To address the requirement of designing, implementing and justifying micro-optimizations, we focused on the `PlaylistScreen`, the view that shows the generated playlist, total duration, user feedback stars and the full track list. This screen is a good candidate for optimization because it combines data loading, a long list of tracks and several UI widgets.

We followed the required workflow: **profiling → optimization → profiling again**.

### 1. Baseline profiling (before optimization)

We ran the app in **profile mode** (`flutter run --profile`) and used **Flutter DevTools → Performance → Timeline Events** while:

- Navigating to the `PlaylistScreen`.
- Scrolling through the track list.
- Interacting with the rating stars and action buttons.

In the baseline capture (Figure 1) we observed:

- Long stretches of work in the `Frame` / `Frame Request Pending` lanes.
- Noticeable activity when building the full playlist UI and handling image loading.
- Dense blocks of events when entering the screen and scrolling through the list.

These patterns indicated that the screen was doing more work than necessary on some frames.

### 2. Implemented micro-optimizations in `PlaylistScreen`

We applied a set of small, local optimizations:

- **Keep screen alive between navigations**

  ```dart
  class _PlaylistScreenState extends State<PlaylistScreen>
      with SingleTickerProviderStateMixin, AutomaticKeepAliveClientMixin {

    @override
    bool get wantKeepAlive => true;

    @override
    Widget build(BuildContext context) {
      super.build(context);
      ...
    }
  }


This avoids rebuilding the entire PlaylistScreen from scratch every time the user navigates away and comes back, reducing redundant layout and build work.
 - Reusable text styles (less object churn on rebuilds)


```
static const TextStyle _descriptionTextStyle = TextStyle(
  fontSize: 16,
  color: Colors.white70,
);

static const TextStyle _questionTextStyle = TextStyle(
  color: Colors.white,
  fontSize: 16,
);

static const TextStyle _durationTextStyle = TextStyle(
  fontSize: 14,
  fontStyle: FontStyle.italic,
  color: Colors.greenAccent,
);
```

These styles are reused in the description, feedback question and total duration text instead of creating new TextStyle objects inside build(). This reduces small but frequent allocations on every rebuild.

- Smoother list rendering with ListView.builder and cacheExtent

```
ListView.builder(
  shrinkWrap: true,
  physics: const NeverScrollableScrollPhysics(),
  cacheExtent: 600,
  itemCount: tracks.length,
  ...
);
```

By increasing cacheExtent we pre-cache items just outside the visible area, making the scroll through the track list smoother and reducing hitches when more tracks appear.

These changes are minimal from a code-maintenance point of view, but they directly target common Flutter performance bottlenecks on list-heavy screens.

3. Profiling after optimization

We ran the app again in profile mode and repeated exactly the same interaction flow on PlaylistScreen, capturing a new timeline (Figure 2).

In the post-optimization capture we observed:
	•	More even frame times and fewer long stretches of Frame Request Pending.
	•	Shorter bursts of work when entering the playlist and scrolling.
	•	Subjectively smoother scrolling and interaction when rating the playlist and exploring the tracks.

4. Justification

The micro-optimizations on PlaylistScreen:
	•	Reduce unnecessary rebuilds when returning to the screen.
	•	Lower per-frame allocation overhead by reusing text styles.
	•	Improve perceived smoothness when scrolling the track list.

All changes were validated using Flutter DevTools before and after the implementation, satisfying the course requirement of “evaluate → optimize → re-evaluate” while keeping the codebase readable and easy to extend.


<img width="1104" height="156" alt="image" src="https://github.com/user-attachments/assets/3100c67a-6b35-4999-bfef-9020f2579eb8" />
<img width="683" height="511" alt="image" src="https://github.com/user-attachments/assets/13e9e863-0827-4d2c-a25f-0839207e2d5c" />

Figure 4 and 5. Profiling of PlaylistScreen after micro-optimizations, showing more stable frame work and smoother interaction.

---

## 1. Features list

### List of Implemented Features Sprint 2 – Emotional Music App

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

### List of Implemented Features Sprint 3 – Emotional Music App

10. **Achievements**  
    - Users can now earn badges and medals based on their listening milestones, engagement levels, and emotional interactions within the app.  

11. **Artificial Intelligence (AI)**  
    - Two AI-driven modules have been integrated: one for emotion-based recommendations and another for building adaptive playlists that evolve from each user’s listening history and mood patterns.  

12. **Sign Out Functionality**  
    - A new option allows users to securely sign out from their accounts, ensuring session privacy and proper authentication flow management.

### List of Implemented Features Sprint 4 – Emotional Music App

10. **Achievements**  
    - Users can now earn badges and medals based on their listening milestones, engagement levels, and emotional interactions within the app.  

11. **Artificial Intelligence (AI)**  
    - Two AI-driven modules have been integrated: one for emotion-based recommendations and another for building adaptive playlists that evolve from each user’s listening history and mood patterns.  

13. **New functionality**  
    - Description.

---

## 2. Business Questions


---

## 3. Strategies

