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



---

## 4. Context Canvas  

| Section       | Content |
|---------------|---------|
| **Problem**   |         |
| **Stakeholders** |      |
| **Actors**    |         |
| **Opportunities** |     |
| **Challenges** |       |
| **Context Elements** | |

---

## 5. Business Questions  

### Type 1

- **Question 1:** What is the average time users spend per session listening to music in the app?
  - **Why Type 1?** This focuses on usage metrics (session duration), which are part of the technical telemetry of the app and help understand engagement at a quantitative level.  

- **Question 2:** How long does it take on average for the app to load and recommend a playlist after the user inputs their current emotion?  
  - **Why Type 1?** This is a performance measurement question (latency/load time), directly related to technical efficiency and responsiveness of the app.  

- Type 2: 4 questions  
- Type 3: 3 questions  
- Type 4: 1 question  
- Type 5: 1 question  

**Format (fill in below):**  

1. **Type 1 (Descriptive):** …  
2. **Type 2 (Diagnostic):** …  
3. **Type 2 (Diagnostic):** …  
4. **Type 2 (Diagnostic):** …  
5. **Type 2 (Diagnostic):** …  
6. **Type 3 (Predictive):** …  
7. **Type 3 (Predictive):** …  
8. **Type 3 (Predictive):** …  
9. **Type 4 (Prescriptive):** …  
10. **Type 5 (Strategic):** …  

---

## 6. VD Map  

*(Map the Business Questions to Data Sources. Fill the table below.)*  

| Business Question | Data Source(s) |
|-------------------|----------------|
| Q1                |                |
| Q2                |                |
| Q3                |                |
| Q4                |                |
| Q5                |                |
| Q6                |                |
| Q7                |                |
| Q8                |                |
| Q9                |                |
| Q10               |                |

---
