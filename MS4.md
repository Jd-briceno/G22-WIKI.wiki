# MS4 – Detailed Description  

## 1. Short Descriptions  

### Problem Description  
In the current digital music landscape, users are overwhelmed by the vast amount of content available across streaming platforms. Although these platforms provide features such as algorithm-based recommendations, trending playlists, and curated selections, they frequently fail to capture the user’s *real-time emotional context*. As a result, individuals who wish to engage with music not only as entertainment but also as an emotional companion often experience dissatisfaction. This gap becomes particularly evident when users seek music that can either reflect their present mood or actively influence a desired emotional shift (e.g., from sadness to relaxation or from fatigue to energy). Existing solutions rely heavily on historical listening patterns or general popularity trends, which tend to neglect the subtleties of cultural diversity, multilingual lyrics, and individual emotional needs. Consequently, there is a clear problem in aligning musical recommendations with the complex, dynamic, and highly personal dimension of human emotions.  

### Proposed Solution  
OrbitSounds addresses this gap by providing a mobile application designed to deliver *emotion-aware music recommendations*. The solution integrates several technical components, including sentiment analysis of multilingual lyrics, metadata-driven classification of tempo and energy, and user-provided emotional inputs. By combining these elements, the system generates adaptive playlists that respond to both the user’s current emotional state and their target mood. Furthermore, the platform incorporates analytics capabilities that allow for a deeper understanding of user behavior, enabling iterative improvements to the recommendation model. In addition to enhancing the user experience, OrbitSounds supports cultural discovery by exposing listeners to diverse genres and artists worldwide, breaking the limitations of language barriers and mainstream trends.  

To complement the recommendation system, OrbitSounds also provides a **Longbook**, a personal log that records the emotional journeys and listening patterns of each user over time. This feature allows users to revisit past experiences, observe changes in their moods, and reflect on how music has influenced their emotional well-being. At the same time, the application includes the possibility of functioning as a **traditional music player**, recognizing that not every user may initially feel comfortable embarking on such a personal and emotion-driven journey. By offering both pathways—the standard playback experience and the emotion-based exploration—OrbitSounds ensures accessibility, inclusivity, and adaptability to different user preferences. This dual approach reinforces the solution’s versatility, making it suitable for casual listeners as well as those seeking a deeper emotional connection with their music.  
 


---

## 2. Extra Persona (Analytics Persona)  


<img width="1000" alt="Axel" src="https://github.com/user-attachments/assets/9afcfbdd-bab3-4079-bb29-c56603dc106e" />

## Basic Info
- **Name:** Axel Gilberto  
- **Age:** 28  
- **Location:** Colombia  
- **Occupation:** Master’s student in Data Science and Human-Computer Interaction, Part-time Teaching Assistant  
- **Devices:** OPPO Find X6 Pro, ASUS TUF Gaming 15, Sony WH-1000XM5 headphones  

## Persona Description
Axel Gilberto, a 28-year-old Colombian Master’s degree student in **Data Science and Human-Computer Interaction**. Unlike direct users of OrbitSounds, Axel plays the role of an **analyst and observer**: his interest is in how people interact emotionally with technology and music. **Bold, unconventional, and curious**, Axel questions standards and breaks molds in order to discover deeper insights about user behavior. His focus is on **measuring emotional impact, validating hypotheses, and improving the emotional-music journey** through evidence-based findings.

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


---

## 3. Problems–Alternatives–Solutions (PAS Diagram)  

# Problems – Alternatives – Solutions (PAS)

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


---

## 4. Context Canvas  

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



<img width="1000"  alt="ContextCanvas" src="https://github.com/user-attachments/assets/8094bd61-1848-40f4-a1f8-2e57d2b2a31a" />


---

## 5. Business Questions  

# 5. Business Questions

## Type 1 – App's Telemetry

- **Question 1:** What is the average time users spend per session listening to music in the app?  
  - **Why Type 1?** This focuses on usage metrics (session duration), which are part of the technical telemetry of the app and help understand engagement at a quantitative level.

- **Question 2:** How long does it take on average for the app to load and recommend a playlist after the user inputs their current emotion?  
  - **Why Type 1?** This is a performance measurement question (latency/load time), directly related to technical efficiency and responsiveness of the app.

- **Question 3:** How often does the app experience crashes or unexpected stops during peak usage hours?  
  - **Why Type 1?** Monitoring crash frequency helps the development team understand stability issues and identify areas for technical improvements.

- **Question 4:** What percentage of users encounter slow streaming or buffering issues in offline mode?  
  - **Why Type 1?** This measures system performance under offline caching constraints, helping developers optimize local storage and playback efficiency.

---

## Type 2 – Direct User Experience Improvement

- **Question 1:** How accurately do users perceive that emotion-based playlist recommendations reflect their current mood?  
  - **Why Type 2?** Understanding the perceived accuracy of emotion-based recommendations allows the team to align the app’s suggestions with real user emotions. This feedback is essential for refining recommendation algorithms and ensuring the app provides a satisfying and emotionally resonant experience.

- **Question 2:** How many users interact with the Longbook after receiving a reminder notification?  
  - **Why Type 2?** Tracking engagement after notifications informs whether reminder timing, content, and presentation effectively encourage users to explore the Longbook, helping to increase feature adoption and retention.

- **Question 3:** Which UI elements are most frequently used to select or adjust mood inputs?  
  - **Why Type 2?** Analyzing user interactions with UI components provides insight into usability and intuitiveness. This information guides design improvements to make mood selection seamless and enjoyable.

- **Question 4:** How often do users complete collaborative playlist sessions with friends?  
  - **Why Type 2?** Measuring social interactions highlights the importance of collaborative features. Frequent usage indicates strong social engagement, while low participation signals potential for redesigning or better promoting these features.

- **Question 5:** How satisfied are users with playlist transitions between focus and relaxation modes?  
  - **Why Type 2?** Satisfaction with mood transitions reflects the quality of the user experience. Feedback helps the team fine-tune algorithmic adjustments and ensures the app supports smooth emotional journeys for users.

---

## Type 3 – Features Analysis

- **Question 1:** What percentage of users engage with the Longbook at least once per week during their first month of usage?  
  - **Why Type 3?** Measuring early engagement with the Longbook is critical to determine whether the feature delivers initial value. If weekly adoption is low, this may indicate the need to redesign its onboarding flow, improve integration with the main experience, or even reconsider its presence in the product roadmap.

- **Question 2:** What fraction of playback sessions start with a manual emotional state selection versus automatic recommendations?  
  - **Why Type 3?** This metric identifies whether users prefer to explicitly control their emotional input or rely on the system’s automation. Understanding this balance helps prioritize development efforts—either improving the user interface for manual input or investing further in the accuracy of automatic emotion detection.

- **Question 3:** How many users rely exclusively on the traditional player mode after 30 days of usage?  
  - **Why Type 3?** By measuring the proportion of users who never interact with the emotion-based features, OrbitSounds can evaluate whether maintaining the dual approach (traditional playback + emotion-aware experience) is justified. If the percentage is high, it validates the coexistence of both modes; if low, simplification may be considered.

- **Question 4:** Which genres or artists discovered through emotion-based recommendations are replayed within the following 7 days?  
  - **Why Type 3?** This question validates the effectiveness of the cultural discovery feature. If recommendations drive repeated engagement with new music, it confirms the feature’s value in user retention and differentiation. Conversely, if replay rates are minimal, adjustments to recommendation algorithms or feature relevance should be evaluated.

- **Question 5:** What is the rate of users consulting their emotional history in the Longbook after receiving a weekly summary notification?  
  - **Why Type 3?** This analysis measures the impact of notifications in driving interaction with the Longbook. High consultation rates justify keeping or enhancing notifications, while low engagement may suggest revisiting their frequency, format, or necessity.

- **Question 6:** Which new app features (e.g., mood challenges, collaborative sessions) receive the highest adoption within 30 days of release?  
  - **Why Type 3?** Early adoption metrics indicate whether newly introduced features resonate with users. High adoption suggests strong interest and justifies further development, while low adoption can guide feature refinement or removal to focus resources efficiently.

- **Question 7:** How does wearable integration (heart rate/activity) affect engagement with emotion-adaptive playlists?  
  - **Why Type 3?** Tracking engagement with wearable-linked features shows whether these integrations enhance the emotional personalization of playlists. Insights from this analysis guide both feature expansion and marketing strategies for connected device users.

---

## Type 4 – Benefits from Data

- **Question 1:** What are the geographical patterns of user engagement across cities and times?  
  - **Why Type 4?** Understanding where and when users are most active allows the team to tailor content, plan targeted campaigns, and identify emerging markets. These insights can support monetization, regional promotions, or infrastructure optimization to handle peak loads effectively.

- **Question 2:** Which demographic groups interact most with premium features, and how can this inform strategic collaborations?  
  - **Why Type 4?** Identifying which user segments are most engaged with paid features helps the business prioritize partnerships and marketing. For example, collaborations with brands or lifestyle apps can be designed to appeal to the most profitable demographics, maximizing ROI and long-term retention.

---

## Type 5 – Mixed / Strategic Insight

- **Question 1:** Which social features (friend playlists, constellation achievements, collaborative sessions) drive the highest user retention, and how can partnerships with music labels amplify this effect?  
  - **Why Type 5?** This combines analysis of feature effectiveness (Type 3) with strategic data benefits (Type 4). By understanding which social interactions keep users engaged, and then leveraging partnerships with music labels, the app can create more compelling experiences while opening opportunities for co-branded promotions or exclusive content.

- **Question 2:** How can emotion-based playlist recommendations be optimized using wearable and behavioral data to generate monetizable insights for third-party wellness or lifestyle apps?  
  - **Why Type 5?** Integrating behavioral and wearable data with emotion-based features enables highly personalized recommendations. This not only improves the user experience but also creates valuable insights that can be offered to partners in wellness, lifestyle, or mental health sectors, generating revenue opportunities while maintaining user privacy.

- **Question 3:** What is the correlation between notification-triggered Longbook visits, the frequency of emotional history consultation, and potential revenue opportunities from mindfulness or journaling partnerships?
  - **Why Type 5?** This combines direct user experience improvement (Type 2) by checking if notifications drive Longbook use, feature analysis (Type 3) by measuring how often emotional history is revisited, and benefits from data (Type 4) by identifying opportunities to monetize journaling behavior via partnerships. It shows whether notifications are effective, whether the Longbook delivers real engagement value, and whether that behavior can support external partnerships, strengthening both retention and revenue streams.

- **Question 4:** Which demographic groups show the strongest engagement with emotion trajectory modeling, and how does this impact average session stability and crash frequency, shaping where to allocate engineering resources?
  - **Why Type 5?** This links demographic insights (Type 4) with feature engagement (Type 3) and technical telemetry (Type 1). It asks not just who uses emotion trajectory modeling, but how their usage impacts app performance. Helps the team prioritize engineering resources by understanding which demographic-feature combinations create the heaviest technical demands. Strategically, it aligns product optimization with profitable user groups.

- **Question 5:** Which cultural discovery playlists have the highest replay rate within 7 days, and how does streaming performance across regions influence opportunities for regional partnerships?
  - **Why Type 5?** This ties feature success (Type 3) with user experience signals (Type 2), adds in technical performance by geography (Type 1), and extends to partnership opportunities (Type 4). Provides a data-driven path to expand cultural discovery by identifying both strong user interest (high replay) and regional technical readiness (performance). This creates a foundation for regional label or festival partnerships.

- **Question 6:** How does collaborative listening session stability (latency/crash rates) influence completion rates, and what role do these sessions play in driving retention that can support label partnerships?
  - **Why Type 5?** It combines telemetry (Type 1) for session stability, user experience (Type 2) for completion, feature analysis (Type 3) for retention, and data benefits (Type 4) for potential industry collaborations. Shows whether collaborative listening is technically robust, whether users finish sessions, and whether the feature keeps people coming back. This insight can justify investment in better infrastructure and pitch collaborations to music labels.

- **Question 7:** How does session length vary depending on whether users are in traditional playback mode or emotion-adaptive mode, and how can this insight guide premium feature promotion strategies?
  - **Why Type 5?** This connects telemetry (Type 1) on session duration with feature preference (Type 3), then uses that insight to shape business strategy (Type 4) for promoting premium features. If emotion-adaptive mode drives longer sessions, it’s a clear signal to market premium subscriptions around that feature. If traditional mode dominates, it suggests refining adaptive recommendations or positioning them differently.

---

## 6. VD Map  

> **Note:**  
> For this exercise, we selected a total of **10 business questions** as recommended.  
> The distribution of questions per type is as follows:
> 
> - **Type 1 (App Telemetry):** 1 question  
> - **Type 2 (Direct User Experience Improvement):** 4 questions  
> - **Type 3 (Feature Analysis):** 3 questions  
> - **Type 4 (Benefits from Data / Monetization):** 1 question  
> - **Type 5 (Combined Insights / Multi-Purpose):** 1 question  
> 
> These questions were chosen to provide a comprehensive overview of app performance, user experience, feature utilization, and potential monetization opportunities. Each question is mapped to the VD Map to show its corresponding **input databases, transformations (aggregates), and visualizations**.

---


## Type 1
**Q1:** What is the average time users spend per session listening to music in the app?  
*Explanation:* Measures app session duration to monitor performance and user engagement. (Feeds Circle 1 – App Session Analysis)

## Type 2
**Q1:** Do users feel the emotion-based playlist recommendations accurately reflect their current mood?  
*Explanation:* Evaluates user perception of playlist relevance, improving daily interaction with the app. (Feeds Circle 4 – Mood & Context Analysis)

**Q2:** How many users interact with the Longbook after receiving a reminder notification?  
*Explanation:* Tracks engagement with reminders to optimize notification strategy and user experience. (Feeds Circle 2 – Longbook Engagement)

**Q3:** Which UI elements are most frequently used to select or adjust mood inputs?  
*Explanation:* Helps refine the interface for smoother, more intuitive daily interactions. (Feeds Circle 4 – Mood & Context Analysis)

**Q4:** Are users completing collaborative playlist sessions with friends, and how often?  
*Explanation:* Observes social interaction to enhance shared playlist features and engagement. (Feeds Circle 5 – Social & Mood Correlation)

## Type 3
**Q1:** What percentage of users engage with the Longbook at least once per week during their first month of usage?  
*Explanation:* Evaluates early adoption and value of the Longbook feature. (Feeds Circle 2 – Longbook Engagement)

**Q2:** What fraction of playback sessions start with a manual emotional state selection versus automatic recommendations?  
*Explanation:* Determines user preference for manual vs automatic playlist selection. (Feeds Circle 3 – Playlist Usage & Selection)

**Q3:** Which new app features (e.g., mood challenges, collaborative sessions) receive the highest adoption within 30 days of release?  
*Explanation:* Assesses success of new features to guide future updates. (Feeds Circle 3 – Playlist Usage & Selection)

## Type 4
**Q1:** What are the geographical patterns of user engagement across different cities and times?  
*Explanation:* Identifies high-demand markets for potential monetization or strategic partnerships. (Feeds Circle 1 – App Session Analysis)

## Type 5
**Q1:** How can emotion-based playlist recommendations be optimized using wearable and behavioral data to generate monetizable insights for third-party wellness or lifestyle apps?  
*Explanation:* Combines feature improvement with revenue opportunities from aggregated insights. (Feeds Circle 3 & 5 – Playlist Usage & Selection / Social & Mood Correlation)

---
<img width="1891" alt="VDMap (1)" src="https://github.com/user-attachments/assets/2a07438f-7b30-4520-a637-1099412477fe" />




---
