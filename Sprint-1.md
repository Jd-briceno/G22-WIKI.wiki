# Sprint 1 ‐ Solution context and design

## 1. Selected problem

### Problem Description  
In the current digital music landscape, users are overwhelmed by the vast amount of content available across streaming platforms. Although these platforms provide features such as algorithm-based recommendations, trending playlists, and curated selections, they frequently fail to capture the user’s *real-time emotional context*. As a result, individuals who wish to engage with music not only as entertainment but also as an emotional companion often experience dissatisfaction. This gap becomes particularly evident when users seek music that can either reflect their present mood or actively influence a desired emotional shift (e.g., from sadness to relaxation or from fatigue to energy). Existing solutions rely heavily on historical listening patterns or general popularity trends, which tend to neglect the subtleties of cultural diversity, multilingual lyrics, and individual emotional needs. Consequently, there is a clear problem in aligning musical recommendations with the complex, dynamic, and highly personal dimension of human emotions.  

---

### Proposed Solution  
OrbitSounds addresses this gap by providing a mobile application designed to deliver *emotion-aware music recommendations*. The solution integrates several technical components, including sentiment analysis of multilingual lyrics, metadata-driven classification of tempo and energy, and user-provided emotional inputs. By combining these elements, the system generates adaptive playlists that respond to both the user’s current emotional state and their target mood. Furthermore, the platform incorporates analytics capabilities that allow for a deeper understanding of user behavior, enabling iterative improvements to the recommendation model. In addition to enhancing the user experience, OrbitSounds supports cultural discovery by exposing listeners to diverse genres and artists worldwide, breaking the limitations of language barriers and mainstream trends.  

To complement the recommendation system, OrbitSounds also provides a **Longbook**, a personal log that records the emotional journeys and listening patterns of each user over time. This feature allows users to revisit past experiences, observe changes in their moods, and reflect on how music has influenced their emotional well-being. At the same time, the application includes the possibility of functioning as a **traditional music player**, recognizing that not every user may initially feel comfortable embarking on such a personal and emotion-driven journey. By offering both pathways—the standard playback experience and the emotion-based exploration—OrbitSounds ensures accessibility, inclusivity, and adaptability to different user preferences. This dual approach reinforces the solution’s versatility, making it suitable for casual listeners as well as those seeking a deeper emotional connection with their music.  

---

### Revenue Model

OrbitSounds employs a **freemium model** akin to leading streaming services, providing free access with limited features such as a shortened Longbook history, reduced collaborative session capabilities, and standard playlists. Premium subscribers gain unlimited access to **emotion-adaptive playlists**, full Longbook histories, advanced mood analytics, and unrestricted collaborative sessions.  

Free-tier users are monetized via **targeted advertising**, including audio ads, interactive banners, and sponsored playlists. Advertisements are dynamically tailored using anonymized user behavior and engagement patterns to maximize effectiveness while preserving privacy. Premium revenue is generated from **monthly and annual subscriptions**, offering tiered pricing for individuals, families, or student accounts.  

Additional monetization avenues include **B2B partnerships**, such as licensing curated playlists, providing anonymized trend insights to wellness and lifestyle apps, or collaborating with artists and record labels for exclusive content. The platform also supports **regional or culturally themed sponsorships**, where brands can integrate contextually relevant music campaigns. Overall, OrbitSounds balances user experience with multiple revenue streams while ensuring privacy and compliance with global regulations.

---

### Value Proposition

OrbitSounds delivers a **highly personalized and emotionally intelligent music experience** by integrating user-provided mood inputs, playlist metadata (tempo, energy, genre), and social listening behaviors. Users can receive playlists that not only reflect their current emotional state but also guide them toward desired emotional outcomes, such as relaxation, motivation, or nostalgia.  

The **Longbook feature** enables users to track, visualize, and reflect on their emotional journeys over time, supporting personal insight and habit formation. Collaborative listening sessions enhance social engagement, allowing friends or communities to share curated emotional experiences.  

In addition, OrbitSounds facilitates **cultural discovery**, exposing users to diverse genres, multilingual lyrics, and global artists, breaking the limitations of mainstream trends and language barriers. The platform also generates **actionable insights for partners**, such as labels or wellness apps, through anonymized engagement data and playlist adoption trends.  

By combining advanced analytics, privacy-conscious data handling, social interactivity, and culturally diverse content, OrbitSounds positions itself as a **versatile, emotionally aware music platform** that addresses both user satisfaction and industry monetization opportunities.


---
## 2. Problems – Alternatives – Solutions (Diagram)

### Problems – Alternatives – Solutions (PAS)

| Problem | Alternative(s) | Proposed Solution |
|---------|----------------|-------------------|
| P1. Users cannot find music that matches their real-time emotions in existing platforms. | Rely on generic playlists, mood tags, or manually searching songs. | OrbitSounds applies **NLP-based sentiment analysis of multilingual lyrics** combined with **metadata features** (tempo, energy, complexity) to classify songs into emotion categories and generate **context-aware playlists**. |
| P2. International students face cultural and language barriers when trying to discover relatable music abroad. | Use local playlists or switch platforms depending on region. | Integrate the **Spotify API** and **multilingual lyric databases** to recommend songs across cultures, making emotional discovery independent of language or location. |
| P3. Users experience information overload when presented with millions of tracks on streaming platforms. | Follow curated playlists or trending charts, which often ignore personal needs. | Implement an **adaptive recommendation engine** that filters songs based on emotion, cultural relevance, and personal history stored in the **Longbook**. |
| P4. Current platforms fail to provide continuity or reflection on users’ emotional journeys with music. | Users manually track playlists or journals. | OrbitSounds introduces a **Longbook**, a personal log that records mood selections, playlists, and emotional shifts over time, enabling **longitudinal self-reflection and analytics**. |
| P5. Not all users are comfortable with emotion-based personalization at first. | Use standard streaming apps as traditional players. | OrbitSounds offers a **dual mode**: a standard music player for regular use and an emotion-based recommender for users who want deeper personalization. |
| P6. Users in areas with limited internet access cannot rely on streaming-only platforms. | Download songs manually or use alternative offline players. | Enable **offline mode** with **encrypted local caching of playlists**, ensuring uninterrupted access to emotion-based recommendations. |
| P7. Friends and communities lack integrated tools to share music experiences in real time. | Use third-party apps (e.g., Discord, Zoom) to share sessions. | OrbitSounds implements **“Listen Together”** and **mixed sessions** features, synchronizing playback across devices using **low-latency protocols**. |
| P8. Heavy music listeners need focus-oriented playlists that balance intensity and duration. | Build playlists manually or use limited “focus” categories. | Enhance recommendations by combining **audio features** (BPM, loudness, complexity) with **user context** (time of day, workload) to deliver **personalized focus sessions**. |
| P9. Current recommender systems are opaque (“black box”) and do not provide users with transparency. | Blind trust in algorithmic suggestions. | OrbitSounds incorporates **explainable AI techniques**, showing users why a track is recommended (e.g., “This song matches your selected emotion: energetic + progressive metal”). |
| P10. Emotion detection is often limited to pre-labeled genres or vague “mood” tags. | Platforms rely on simplistic labels like “Happy” or “Chill.” | OrbitSounds leverages a **hybrid model**: sentiment analysis of lyrics, acoustic features (tempo, key, energy), and user-tagged emotions for **precise classification**. |
| P11. Users may struggle to transition emotionally through music (e.g., from stress to calmness). | Manually switch between unrelated playlists. | OrbitSounds implements **emotional trajectory modeling**, creating playlists that **gradually shift users** from one state to another (e.g., stress → relaxation). |
| P12. Multilingual lyrics remain underutilized in recommendation engines. | Users are restricted to songs in languages they understand. | Perform **cross-lingual sentiment analysis** using NLP models trained on **multilingual corpora**, enabling recommendations independent of language barriers. |
| P13. Current platforms rarely provide advanced analytics to stakeholders (e.g., analysts, researchers). | Analysts use third-party tools with limited granularity. | OrbitSounds generates **anonymized usage dashboards** (e.g., correlations between mood and genre, cultural listening patterns) accessible to researchers and industry stakeholders. |
| P14. Users may be concerned about privacy when providing personal emotional data. | Avoid emotion-based services due to trust issues. | Ensure **data privacy and compliance** by anonymizing mood data, applying **end-to-end encryption** for logs, and allowing users full control over what is stored in their **Longbook**. |
| P15. Integration with external APIs (Spotify, lyrics DBs) may create dependency risks. | Depend solely on single APIs, leading to limitations if access changes. | OrbitSounds adopts a **modular architecture**, integrating Spotify API for tracks but maintaining **backup access to open-source datasets** and **internal metadata pipelines**. |
| P16. Users often fail to discover emerging or niche artists that align with their emotions. | Rely on mainstream recommendations, trending charts, or manually searching indie platforms. | OrbitSounds integrates **emotion-aware discovery channels** for upcoming artists, linking sentiment analysis of new releases with user emotional profiles, ensuring visibility beyond mainstream hits. |
| P17. Users feel drained after work and music apps don’t match their emotions. | Skip songs, try random playlists, or follow generic “productivity hacks.” | OrbitSounds delivers **emotion-aware playlists** that instantly adapt to the user’s mood. |
| P18. Users struggle to track emotions linked to music consistently. | Sporadic journaling, meditation apps, or scattered notes. | OrbitSounds offers the **Longbook**, auto-logging moods and listening patterns for reflection. |
| P19. Current platforms lack cross-device emotional synchronization (e.g., phone → laptop → smart speakers). | Manually rebuild playlists or use different apps on each device. | OrbitSounds enables **cross-device emotional syncing**, so playlists and mood logs are instantly available on any device through cloud integration. |
| P20. Users with specific emotional states (e.g., grief, trauma, or cultural nostalgia) find mainstream playlists insensitive or irrelevant. | Turn to niche forums, YouTube mixes, or personal archives. | OrbitSounds provides **sensitive-mode recommendations**, curating playlists with **cultural and emotional awareness** to ensure respectful and supportive experiences. |



---
## 3. Context Canvas


## Problem
Users are overwhelmed by digital music content and recommendation systems that fail to capture real-time emotional context. Those seeking music as an emotional companion often face dissatisfaction, as current platforms rely on historical listening data and popularity trends, neglecting emotional nuances, cultural diversity, and multilingual lyrics.

## Solution Statement
OrbitSounds delivers adaptive, emotion-aware playlists while enabling users to log and reflect on emotional journeys in the Longbook. OpenAI integration provides real-time sentiment analysis, predictive insights, and pattern detection. Offline support ensures accessibility, and wearable, calendar, and Bluetooth/QR interactions provide a personalized music experience for focus, stress relief, and emotional well-being.

## Personas & Features

**Jiwoo Kim Park (21, Exchange Student):** Adjusting to Bogotá, coping with homesickness and academic stress. *Feature:* Emotion-adaptive playlists for study and relaxation. *Interaction:* Tap or swipe to select mood. *Outcome:* Improved focus and emotional balance.

**Daniel Alejandro Rojas (39, Professor):** Balances teaching, research, and mentoring. *Feature:* Concentration and stress-relief playlists. *Interaction:* Schedule or select adaptive playlists. *Outcome:* Maintains productivity and emotional regulation.

**Ana (20, Engineering Student):** Faces high academic pressure. *Feature:* Rapid mood management. *Interaction:* Slider or shake for quick mood selection. *Outcome:* Efficient transition between study and relaxation.

**Axel Gilberto (28, Analyst):** Observes emotional-music interactions for research. *Feature:* Analytics & emotional journey dashboard. *Interaction:* Filter, export charts, review trends. *Outcome:* Generates insights and validates emotional UX models.

### Environmental Conditions
Libraries, dorms, classrooms, labs, commuting, home, cafés, and outdoor spaces. Variable light, noise, and network conditions. Social use: shared playlists, joint listening, mood challenges. Private use: Longbook entries, offline listening.

### Data & Periodicity
Real-time mood inputs, continuous playlist interactions, daily or per-session Longbook entries, periodic or real-time wearable data, and social interactions such as friend suggestions and constellation achievements.

### Constraints
Offline playback, local caching, low-latency performance, battery efficiency, GDPR-compliant handling of personal, emotional, and social data. Scalable friend-based interactions and playlist sharing.

## App
OrbitSounds connects with Spotify, Deezer, calendars, and uses Bluetooth/QR for friend interactions. It stores mood logs, playlist activity, Longbook entries, offline music caches, and social data locally. Queries system sensors (accelerometer, gyroscope, GPS, microphone) for interactions and context. Unlike similar apps (Spotify, Apple Music, Calm), OrbitSounds combines real-time emotion-aware recommendations, Longbook reflection, and interactive social features with offline support.

## Backend Services

**Spotify API:** Streams songs, retrieves metadata, manages playlists via REST API.  

**OpenAI API:** Performs sentiment analysis, emotion prediction, Longbook insights, and playlist optimization via REST API.  

**Cloud Database (Firebase/Supabase):** Stores moods, Longbook entries, preferences, and analytics; synchronizes offline data via REST API/SDK.  

**Analytics Dashboard:** Visualizes trends, engagement, and playlist performance via REST API/SDK.  

**Notification Service (FCM):** Sends mood-based nudges, adaptive playlist suggestions, and achievement updates via REST API.  

**Constraints:** High concurrency, GDPR-compliant storage, offline caching sync, and low-latency playlist adaptation.


<img width="2000" alt="Canvas Final" src="https://github.com/user-attachments/assets/f67047ca-2bf6-4b4f-9d05-c180b719c1dd" />







---
## 4. Personas

### Prospective
### Jiwoo Kim Park

**Description**  
Jiwoo is a 21-year-old South Korean exchange student living in Bogotá and studying International Business. Living far from home, he struggles with stress, loneliness, and the challenges of adapting to Colombian culture. He wants to succeed academically while finding his place socially and emotionally. Music, meditation, and journaling are his main coping tools, helping him maintain balance and identity. He seeks friendship, belonging, and opportunities to grow while improving his Spanish.

**Goals**  
- Succeed academically in a foreign country  
- Adapt smoothly to Colombian culture while maintaining his Korean roots  
- Build real friendships and avoid feeling isolated  
- Improve Spanish for better opportunities  

**Desires**  
- Use music playlists to regulate emotions and stay focused  
- Stay connected with both Colombian and Korean communities  
- Create reliable coping mechanisms for stress and homesickness  

**Pain Points**  
- Language barriers limit deeper connections  
- Homesickness and time-zone differences affect focus and friendships  
- Struggles with cultural differences and social anxiety  
- Overwhelmed by university workload without strong support  


<img width="1600" alt="Persona 1 (1)" src="https://github.com/user-attachments/assets/024d6cbb-59e9-46a3-a735-e38d0f09abcb" />


---



### Daniel Alejandro Rojas

**Description**  
Daniel is a 39-year-old Colombian physics professor at a major university in Bogotá. His structured academic career is filled with teaching, research, and mentoring, leaving little personal time. Music, especially Metal, is his emotional escape, a way to release stress and stay inspired. He wants to balance intellectual rigor with creativity, showing students that science and art can coexist. His motivation lies in avoiding burnout and inspiring others beyond the classroom.

**Goals**  
- Maintain harmony between work and personal passions  
- Use music as an outlet for stress and creativity  
- Inspire students academically and personally  

**Desires**  
- Demonstrate that science and art can coexist  
- Use music to channel emotions and sharpen focus  
- Find structured yet flexible ways to balance work and relaxation  

**Pain Points**  
- Long work hours reduce personal time for hobbies  
- Academic deadlines and student expectations create stress  
- Students often perceive professors as distant authority figures  
- Difficulty disconnecting from work at home  

<img width="1600" alt="Persona 2 (1)" src="https://github.com/user-attachments/assets/92c42bc5-2092-4cd0-81b8-abef0b15cb1c" />

---

### Ana Rodríguez

**Description**  
Ana is a 20-year-old Colombian student from Medellín, currently studying Systems and Computing Engineering at Universidad de los Andes in Bogotá. Having recently moved away from her family for the first time, she is highly ambitious but struggles with the fast-paced academic environment and competitive atmosphere. She feels pressure to succeed academically while adapting to Bogotá’s social and cultural scene. Music has become her safe space, helping her concentrate when coding, relax during stressful nights, and feel grounded in her independence.

**Goals**  
- Adapt to Bogotá’s academic and social environment  
- Achieve strong academic performance in engineering  
- Build independence while staying emotionally grounded  

**Desires**  
- Use music as a tool for focus and emotional regulation  
- Find balance between academic competitiveness and personal well-being  
- Create meaningful friendships and a support network  

**Pain Points**  
- Pressure to succeed creates stress and anxiety  
- Difficulty balancing ambition with personal well-being  
- Loneliness after moving away from her family  
- Challenges adjusting socially in a new city  
<img width="1600" alt="Persona 3" src="https://github.com/user-attachments/assets/76fe2b50-f382-4e09-98bc-0b8e49a4873a" />

---
### Analytics

# Axel Gilberto – Analytics Persona  

Axel Gilberto, a **28-year-old Colombian Master’s degree student in Data Science and Human-Computer Interaction**.  
Unlike direct users of OrbitSounds, Axel plays the role of an **analyst and observer**: his interest lies in how people interact emotionally with technology and music. **Bold, unconventional, and curious**, Axel questions standards and breaks molds to discover deeper insights about user behavior. His focus is on **measuring emotional impact, validating hypotheses, and improving the emotional-music journey** through evidence-based findings.  

## Goals
- Develop new models that link **data science and emotional well-being**.  
- Discover patterns in how music influences user moods.  
- Translate research into **better emotional AI experiences**.  

## Desires
- To challenge conventional UX evaluation methods.  
- To build tools that can capture **subtle emotional shifts**.  
- To merge academic research with **real-world applications**.  

## Pain Points
- Struggles with **bridging quantitative data and human emotion**.  
- Finds current tools for emotional validation **too rigid or incomplete**.  
- Needs constant balance between **academic theory and practical impact**.  

<img width="1400" alt="Axel Definitivo" src="https://github.com/user-attachments/assets/0370cffd-b5c1-439a-8bb5-0b09c98033a7" />



---
## 5. Empathy Maps

- [**Empathy Map 1**](https://github.com/Jd-briceno/G22-WIKI/wiki/Empathy-Map-‐-1)  
- [**Empathy Map 2**](https://github.com/Jd-briceno/G22-WIKI/wiki/Empathy-Map-‐2)  
- [**Empathy Map 3**](https://github.com/Jd-briceno/G22-WIKI/wiki/Empathy-Map-3.md)  
- [**Empathy Map 4**](Empathy-Map-Member4.md)  
- [**Empathy Map 5**](https://github.com/Jd-briceno/G22-WIKI/wiki/Empathy-Map-%E2%80%90-Carlos-Penuela)

---
# 6. Business Questions

For this project, we selected a total of **14 business questions** as required.  
The distribution across types is as follows:

- **Type 1 (App’s Telemetry):** 2 questions  
- **Type 2 (Direct User Experience Improvement):** 4 questions  
- **Type 3 (Features Analysis):** 4 questions  
- **Type 4 (Benefits from Data):** 2 questions  
- **Type 5 (Mixed / Strategic Insight):** 2 questions  

These questions provide a comprehensive perspective, covering app performance, user experience, feature evaluation, monetization insights, and strategic opportunities.

---

## Type 1 – App’s Telemetry

- **Question 1:** What is the average time users spend per session listening to music in the app?  
  - **Why Type 1?** This is purely about app resources and performance monitoring. It involves telemetry data like session length, which is useful for developers but not directly for end users.  

- **Question 2:** How often does the app accomplish its goal of loading playlists within 2 seconds after a mood input?  
  - **Why Type 1?** This measures latency and technical efficiency. It directly evaluates the system’s performance, based only on telemetry data.  

---

## Type 2 – Direct User Experience Improvement

- **Question 1:** How accurately do users perceive the emotion-based playlist recommendations reflect their current mood?  
  - **Why Type 2?** This is about subjective user feedback. It focuses on how users perceive recommendations, shaping their daily experience.  

- **Question 2:** How many users interact with the Longbook after receiving a reminder notification?  
  - **Why Type 2?** It evaluates how nudges affect engagement with a specific feature, directly tied to user interaction.  

- **Question 3:** Which UI elements are most frequently used to select or adjust mood inputs?  
  - **Why Type 2?** This measures usability and highlights which design elements users prefer when expressing emotions.  

- **Question 4:** How often are collaborative playlist sessions with friends completed successfully?  
  - **Why Type 2?** It directly evaluates the user’s social experience by measuring the success of interactive sessions.  

---

## Type 3 – Features Analysis

- **Question 1:** What percentage of users engage with the Longbook at least once per week during their first month of usage?  
  - **Why Type 3?** This examines the value of the Longbook as a feature, helping decide if it supports retention or needs changes.  

- **Question 2:** What fraction of playback sessions start with manual emotional input versus automatic recommendations?  
  - **Why Type 3?** This identifies the balance between user-driven vs system-driven features, shaping future development priorities.  

- **Question 3:** Which new app features (e.g., mood challenges, collaborative sessions) receive the highest adoption within 30 days of release?  
  - **Why Type 3?** It evaluates the success of newly launched features, guiding whether to invest more or discontinue them.  

- **Question 4:** How many users rely exclusively on traditional playback mode after 30 days of usage?  
  - **Why Type 3?** This checks whether adaptive features are gaining traction, helping prioritize the product roadmap.  

---

## Type 4 – Benefits from Data

- **Question 1:** What are the geographical patterns of user engagement across different cities and times?  
  - **Why Type 4?** This uses engagement data to identify regional patterns, opening opportunities for location-based monetization.  

- **Question 2:** Which demographic groups interact most with premium features, and how can this inform potential collaborations?  
  - **Why Type 4?** This focuses on identifying high-value groups, using the insights for external partnerships and monetization.  

---

## Type 5 – Mixed / Strategic Insight

- **Question 1:** Which social features (friend playlists, constellation achievements, collaborative sessions) drive the highest retention, and how can partnerships with music labels amplify this effect?  
  - **Why Type 5?** This combines feature effectiveness (Type 3) with data benefits (Type 4). It explores user retention drivers while pointing toward monetization opportunities through industry partnerships.  

- **Question 2:** How can emotion-based playlist recommendations be optimized using wearable and behavioral data to generate monetizable insights for third-party wellness or lifestyle apps?  
  - **Why Type 5?** This merges feature optimization (Type 3), UX improvement (Type 2), and external data value (Type 4). It highlights both user benefits and monetization potential in wellness and lifestyle sectors.  


---
## 7. VD Map

The VD Map is structured around **5 analytical circles**, each responsible for aggregating and transforming data into insights that answer our business questions.

- **Circle 1: Performance & Engagement Patterns**  
  Focuses on app performance and user activity patterns. Includes session durations, latency benchmarks, and regional engagement trends.

- **Circle 2: Longbook Adoption & Notifications**  
  Analyzes how users engage with the Longbook feature, adoption during the first month, and notification-driven activity.

- **Circle 3: Feature & Interaction Preferences**  
  Tracks how users interact with different playback modes and new features, identifying adoption, preferences, and resistance patterns.

- **Circle 4: Mood Input & Perceived Accuracy**  
  Evaluates the accuracy and usability of mood-based features, including mood input quality, playlist relevance, and UI element usage.

- **Circle 5: Social & Collaborative Dynamics**  
  Examines group and social behaviors, from collaborative playlist sessions to premium adoption, retention, and partnerships.

---

## Distribution of Business Questions

> **Note:**  
> A total of **14 business questions** were selected.  
> The distribution across the 5 types is as follows:
>
> - **Type 1 (App Telemetry):** 2 questions  
> - **Type 2 (Direct User Experience Improvement):** 4 questions  
> - **Type 3 (Feature Analysis):** 4 questions  
> - **Type 4 (Benefits from Data / Monetization):** 2 questions  
> - **Type 5 (Combined Insights / Multi-Purpose):** 2 questions  

---

## Type 1

**Q1:** What is the average time users spend per session listening to music in the app?  
*Explanation:* Measures session duration to monitor performance and engagement.  
*(Feeds Circle 1 – Performance & Engagement Patterns)*  

**Q2:** How often does the app accomplish its goal of loading playlists within 2 seconds after a mood input?  
*Explanation:* Evaluates responsiveness to maintain smooth user experience.  
*(Feeds Circle 1 – Performance & Engagement Patterns)*  

---

## Type 2

**Q1:** How accurately do users perceive that emotion-based playlist recommendations reflect their current mood? 
*Explanation:* Assesses user perception of recommendation accuracy.  
*(Feeds Circle 4 – Mood Input & Perceived Accuracy)*  

**Q2:** How many users interact with the Longbook after receiving a reminder notification?  
*Explanation:* Tracks Longbook re-engagement triggered by notifications.  
*(Feeds Circle 2 – Longbook Adoption & Notifications)*  

**Q3:** Which UI elements are most frequently used to select or adjust mood inputs?  
*Explanation:* Identifies the most intuitive interaction points.  
*(Feeds Circle 4 – Mood Input & Perceived Accuracy)*  

**Q4:** How often are collaborative playlist sessions with friends completed successfully?  
*Explanation:* Measures the effectiveness of shared music experiences.  
*(Feeds Circle 5 – Social & Collaborative Dynamics)*  

---

## Type 3

**Q1:** What percentage of users engage with the Longbook at least once per week during their first month of usage?  
*Explanation:* Measures early adoption and sustained use of Longbook.  
*(Feeds Circle 2 – Longbook Adoption & Notifications)*  

**Q2:** What fraction of playback sessions start with manual emotional input versus automatic recommendations?  
*Explanation:* Evaluates user control preferences over playback.  
*(Feeds Circle 3 – Feature & Interaction Preferences)*  

**Q3:** Which new app features (e.g., mood challenges, collaborative sessions) receive the highest adoption within 30 days of release?  
*Explanation:* Monitors feature success to guide development.  
*(Feeds Circle 3 – Feature & Interaction Preferences)*  

**Q4:** How many users rely exclusively on traditional playback mode after 30 days of usage?  
*Explanation:* Identifies segments resistant to emotion-based recommendations.  
*(Feeds Circle 3 – Feature & Interaction Preferences)*  

---

## Type 4

**Q1:** What are the geographical patterns of user engagement across different cities and times?  
*Explanation:* Reveals regional demand for potential partnerships.  
*(Feeds Circle 1 – Performance & Engagement Patterns)*  

**Q2:** Which demographic groups interact most with premium features, and how can this inform collaborations?  
*Explanation:* Aligns premium usage with target marketing strategies.  
*(Feeds Circle 5 – Social & Collaborative Dynamics)*  

---

## Type 5

**Q1:** Which social features (friend playlists, constellation achievements, collaborative sessions) drive the highest retention, and how can partnerships with music labels amplify this effect?  
*Explanation:* Connects social engagement with retention and monetization.  
*(Feeds Circle 5 – Social & Collaborative Dynamics)*  

**Q2:** How can emotion-based playlist recommendations be optimized using wearable and behavioral data to generate monetizable insights for third-party wellness or lifestyle apps?  
*Explanation:* Merges personalization with external partnership opportunities.  
*(Feeds Circle 3 & 5 – Feature & Interaction Preferences / Social & Collaborative Dynamics)*  


<img height="850" alt="VD Map Final" src="https://github.com/user-attachments/assets/7590db56-339d-49a4-84f0-7223ca6895fb" />


---
## 8. Functional Scenarios

**Note:**  
> These scenarios are described using the book’s framework: **User Action**, **System Response**, and **Execution Context**. They illustrate how different users interact with the system to achieve specific goals.

---

# Functional Scenarios (FS)

| ID   | User Story                                                                 | User Action                                                                 | System Response                                                                                                                                         | Execution Context                                                                 |
|------|----------------------------------------------------------------------------|------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| FS1  | As a student feeling stressed, I want to input my current and target mood, so that the app generates an adaptive playlist to help me transition emotionally. | Sofía selects **current = stressed**, **target = calm**, session 30 min, presses **Generate**. | App analyzes mood + history + metadata, creates playlist, starts playback, logs session in Longbook. | Android device, Wi-Fi → 4G switch, low battery.                                    |
| FS2  | As a multilingual music enthusiast, I want to search for uplifting songs in any language, so that I can discover diverse artists and genres. | Ravi searches *“energía positiva”*, enables “Any Language”, selects genres (Afro-Latin + Alt-Pop), taps **Discover**. | Query expands across languages, filters by tempo/energy/sentiment, displays diverse tracks with flags + lyric snippets, prefetches songs for instant play. | iPhone, strong Wi-Fi, English system language, dark mode.                          |
| FS3  | As a professional, I want to review my past emotion-based sessions, so that I can reflect on how music influenced my moods. | María opens Longbook, filters by **Calm sessions** (last 30 days), taps past session. | Loads session summary + mood trajectory graph, shows skips/likes, allows replay/annotate, syncs private notes to cloud. | iPad, Wi-Fi, Do Not Disturb, Bluetooth speakers, large text accessibility enabled. |
| FS4  | As a privacy-conscious listener, I want to disable emotion-tracking features, so that I can use the app as a plain music player. | Diego toggles OFF **Emotion Features** in Settings, plays album from local library. | App hides emotion UI, shows “Emotion Mode Disabled”, plays only local tracks, logs minimal playback data. | Android device in subway (offline mode), wired headphones, 12% battery.             |
| FS5 | As a commuter, I want a playlist that energizes me for the morning, reflecting my mood and preferred genre. | Axel selects current = tired, target = energetic, genre = Pop, presses "Generate". | App creates adaptive playlist, starts playback, logs session in Longbook with emotion inputs and optional voice note. | Android phone, low 4G signal, wired earbuds, crowded subway. |
| FS6 | As a student working on a group project, I want to start a collaborative playlist to match everyone’s moods. | Doug selects current = focused, target = motivated, genre = Electronic, taps "Start Collaborative Session", invites friends. | App synchronizes playback across devices, merges song contributions, logs each participant’s moods in Longbook with text notes. | Mixed devices, university lab, Wi-Fi + mobile networks. |
| FS7 | As a student feeling stressed, I want a focus playlist and to log my emotions for reflection. | Eleina selects current = stressed, target = calm, genre = Jazz, presses "Focus Mode", adds text note in Longbook describing stress. | App generates playlist, starts playback, logs session and text note, updates emotion trajectory visualization in Longbook. | Laptop + phone, quiet library, Wi-Fi, headphones. |
| FS8 | As a cultural explorer, I want to discover diverse music based on my mood and genre preference. | Christine selects current = relaxed, target = inspired, genre = World, taps "Explore". | App filters tracks by mood and genre, shows songs with language flags and lyric snippets, prefetches top 5 tracks, logs session and optional voice note in Longbook. | Tablet, strong Wi-Fi, dark mode, external speakers. |
| FS9 | As a user with limited internet, I want to play offline mood-based playlists while logging my emotional state. | Leland selects current = happy, target = relaxed, genre = Indie, downloads playlist, adds text note in Longbook. | App caches tracks locally, starts offline playback, logs session with limited Longbook history, displays audio ads between tracks. | Android phone, subway offline mode, wired headphones, 25% battery. |
| FS10 | As a user receiving a mood reminder, I want to quickly log emotions and generate a mini playlist. | Axel taps notification “Log your mood now”, selects current = stressed, target = calm, genre = Ambient, adds voice note. | App generates mini adaptive playlist, starts playback, logs session and voice note in Longbook, updates emotion trajectory graph. | iPhone, commuting, Wi-Fi → 4G, headphones. |
| FS11 | As a premium subscriber, I want a large collaborative playlist with full logging of moods and notes. | Christine selects current = energetic, target = focused, genre = Hip-Hop, starts Premium Collaborative Session, invites 10 friends, adds text note in Longbook. | App synchronizes playback, tracks contributions, logs full Longbook history, enables analytics of group mood trends. | Mixed devices, home, strong Wi-Fi, Bluetooth speakers. |
| FS12 | As a user reflecting on my week, I want to see my emotional journey and generate a personalized playlist. | Doug opens Longbook, reviews past week’s entries, selects recurring mood pattern = anxious → relaxed, taps "Generate Playlist". | App analyzes mood trends, creates playlist aligned with progress, logs reflection in Longbook, visualizes trajectory graph. | Tablet, evening, Wi-Fi, cozy environment, headphones. |
| FS13 | As a user wanting stress relief before sleep, I want a playlist that gradually shifts my mood. | Eleina selects current = anxious, target = calm, genre = Ambient, presses "Night Mode". | App creates playlist with gradual tempo/energy decrease, logs session and optional voice note in Longbook, sends reminder for next night. | Smartphone, bedroom, offline mode, dim light. |
| FS14 | As a social listener, I want to share my Longbook entries and playlist with a friend to compare moods. | Axel selects current = happy, target = inspired, genre = Pop, shares Longbook session with Doug. | App sends anonymized Longbook entries, creates shared playlist reflecting both moods, logs collaborative session. | Android + iOS devices, Wi-Fi, afternoon coffee shop. |
| FS15 | As a student feeling stressed, I want to input my current and target mood, so that the app generates an adaptive playlist to help me transition emotionally. | Sofía selects current = stressed, target = calm, session 30 min, presses Generate. | App analyzes mood + history + metadata, creates playlist, starts playback, logs session in Longbook. | Android device, Wi-Fi → 4G switch, low battery. |

---
## 9. Quality Scenarios

**Note:**  
> These scenarios are described using the book’s framework: **Scenario Name**, **Quality Attributes**, **App Status and Context**, **Changes in the Context**, and **System Reaction**. They illustrate how the system maintains quality under different conditions.

---

| ID   | Scenario Name                       | Quality Attributes              | App Status & Context                                                      | Context Change / Event                                          | System Reaction                                                                                  | Caching & Storage Strategy                              |
|------|------------------------------------|--------------------------------|---------------------------------------------------------------------------|----------------------------------------------------------------|-------------------------------------------------------------------------------------------------|---------------------------------------------------------|
| QS1  | Stress-to-Calm Adaptive Playlist   | Performance, Reliability, Usability | Sofía selects current = stressed, target = calm, session 30 min, Android, Wi-Fi → 4G, low battery | Network fluctuates during playlist generation                  | App prefetches tracks, generates playlist, starts playback, logs session in Longbook, displays connection warning if needed | Cache on network response (4), fallback to pre-fetched tracks |
| QS2  | Multilingual Discovery             | Usability, Performance, Reliability | Ravi searches “energía positiva”, enables Any Language, selects Afro-Latin + Alt-Pop, iPhone, strong Wi-Fi, dark mode | High latency in multi-language search query                    | App filters tracks by tempo/energy/sentiment, displays tracks with flags + lyric snippets, prefetches top songs for instant play | Cache then network (5), SQLite/User Defaults for preferences |
| QS3  | Past Emotion Session Review        | Usability, Reliability, Security | María opens Longbook, filters Calm sessions (last 30 days), iPad, Wi-Fi, Do Not Disturb, Bluetooth speakers, large text | Large session data with many annotations                       | App loads session summary, mood trajectory graph, shows skips/likes, allows replay/annotate, syncs private notes securely | Cache on network response (4), SQLite/Core Data for session storage |
| QS4  | Privacy Mode Playback              | Security, Usability, Reliability | Diego toggles OFF Emotion Features, plays album from local library, Android subway offline, wired headphones, low battery | User tries to access emotion UI                                 | App hides emotion features, shows “Emotion Mode Disabled”, plays only local tracks, logs minimal playback data | Shared Preferences/User Defaults (1), local file playback logs |
| QS5  | Morning Commute Energizer          | Performance, Reliability, Usability | Axel selects current = tired, target = energetic, genre = Pop, Android phone, low 4G signal, wired earbuds, crowded subway | Network fluctuates mid-playback                                 | App continues playback with pre-fetched tracks, creates adaptive playlist, logs session in Longbook with emotion inputs and optional voice note | Cache on network response (4), fallback to pre-fetched tracks |
| QS6  | Collaborative Mood Playlist        | Consistency, Reliability, Usability | Doug selects current = focused, target = motivated, genre = Electronic, taps "Start Collaborative Session", invites friends, mixed devices, university lab, Wi-Fi + mobile networks | One participant loses connection                                 | App maintains synchronization across devices, merges song contributions, logs each participant’s moods in Longbook with text notes, retries sync for disconnected devices | Cache then network (5), SQLite/Room for offline logging |
| QS7  | Focus Mode Emotion Logging         | Usability, Reliability, Security | Eleina selects current = stressed, target = calm, genre = Jazz, presses "Focus Mode", adds text note in Longbook, laptop + phone, quiet library, Wi-Fi, headphones | Long session with multiple notes                                | App generates playlist, starts playback, logs session and text note, updates emotion trajectory visualization in Longbook | SQLite with encryption (3), secure cache               |
| QS8  | Multicultural Exploration          | Performance, Availability       | Christine selects current = relaxed, target = inspired, genre = World, taps "Explore", tablet, strong Wi-Fi, dark mode, external speakers | User scrolls through many songs with lyric snippets            | App filters tracks by mood and genre, prefetches top 5 tracks, logs session and optional voice note in Longbook, lazy loads remaining | Cache Manager prefetch + network retrieval (1)         |
| QS9  | Offline Mood Playback              | Availability, Performance      | Leland selects current = happy, target = relaxed, genre = Indie, downloads playlist, Android phone, subway offline mode, wired headphones, 25% battery | No connectivity                                                  | App plays cached tracks, starts offline playback, logs session with limited Longbook history, queues sync when back online, displays audio ads | Network fallback to cache (3.b), SQLite/Files for offline notes |
| QS10 | Quick Mood Reminder                | Responsiveness, Usability      | Axel taps notification “Log your mood now”, selects current = stressed, target = calm, genre = Ambient, adds voice note, iPhone, commuting, Wi-Fi → 4G, headphones | Connectivity drops mid-playback                                   | App generates mini adaptive playlist, starts playback, logs session and voice note in Longbook, updates emotion trajectory graph, continues playback from pre-fetched data | Cache then network (5), SQLite for voice notes       |
| QS11 | Premium Collaborative Analytics    | Scalability, Performance, Reliability | Christine selects current = energetic, target = focused, genre = Hip-Hop, starts Premium Collaborative Session, invites 10 friends, adds text note in Longbook, mixed devices, home, strong Wi-Fi, Bluetooth speakers | One device lags behind                                           | App synchronizes playback, tracks contributions, logs full Longbook history, enables analytics of group mood trends, retries sync for lagging devices | Cache on network response (4), SQLite/Core Data/Room for session history |
| QS12 | Weekly Reflection & Personalized Playlist | Usability, Performance        | Doug opens Longbook, reviews past week’s entries, selects recurring mood pattern = anxious → relaxed, taps "Generate Playlist", tablet, evening, Wi-Fi, cozy environment, headphones | User filters multiple past sessions                                | App analyzes mood trends, generates playlist aligned with progress, logs reflection in Longbook, visualizes trajectory graph | Cached on network response (4), SQLite/Room for Longbook entries |
| QS13 | Night Mode Stress Relief           | Reliability, Usability         | Eleina selects current = anxious, target = calm, genre = Ambient, presses "Night Mode", smartphone, bedroom, offline mode, dim light | Device enters sleep mode                                         | App creates playlist with gradual tempo/energy decrease, logs session and optional voice note in Longbook, sends reminder for next night | Offline cache (4), SQLite/Files for voice note storage |
| QS14 | Social Sharing of Emotions         | Security, Reliability, Usability | Axel selects current = happy, target = inspired, genre = Pop, shares Longbook session with Doug, Android + iOS devices, Wi-Fi, afternoon coffee shop | Network interruption during sharing                                 | App retries sending anonymized Longbook entries, creates shared playlist reflecting both moods, logs collaborative session, confirms delivery | Cache then network (5), SQLite/User Defaults for session entries |
| QS15 | Stress-to-Calm Adaptive Playlist | Performance, Reliability, Usability       | Sofía selects current = stressed, target = calm, session 30 min, Android, Wi-Fi → 4G, low battery | Network fluctuates during playlist generation     | App prefetches tracks, generates playlist, starts playback, logs session in Longbook, displays connection warning if needed | Cache on network response (4), fallback to pre-fetched tracks |


---
## 10. Ethics Video

- **Ethics video:** [Link to the video](https://youtu.be/asFEdmWf7FI)