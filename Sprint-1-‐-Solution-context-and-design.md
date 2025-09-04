# Sprint 1 ‐ Solution context and design

## 1. Selected problem

### Problem Description  
In the current digital music landscape, users are overwhelmed by the vast amount of content available across streaming platforms. Although these platforms provide features such as algorithm-based recommendations, trending playlists, and curated selections, they frequently fail to capture the user’s *real-time emotional context*. As a result, individuals who wish to engage with music not only as entertainment but also as an emotional companion often experience dissatisfaction. This gap becomes particularly evident when users seek music that can either reflect their present mood or actively influence a desired emotional shift (e.g., from sadness to relaxation or from fatigue to energy). Existing solutions rely heavily on historical listening patterns or general popularity trends, which tend to neglect the subtleties of cultural diversity, multilingual lyrics, and individual emotional needs. Consequently, there is a clear problem in aligning musical recommendations with the complex, dynamic, and highly personal dimension of human emotions.  

### Proposed Solution  
OrbitSounds addresses this gap by providing a mobile application designed to deliver *emotion-aware music recommendations*. The solution integrates several technical components, including sentiment analysis of multilingual lyrics, metadata-driven classification of tempo and energy, and user-provided emotional inputs. By combining these elements, the system generates adaptive playlists that respond to both the user’s current emotional state and their target mood. Furthermore, the platform incorporates analytics capabilities that allow for a deeper understanding of user behavior, enabling iterative improvements to the recommendation model. In addition to enhancing the user experience, OrbitSounds supports cultural discovery by exposing listeners to diverse genres and artists worldwide, breaking the limitations of language barriers and mainstream trends.  

To complement the recommendation system, OrbitSounds also provides a **Longbook**, a personal log that records the emotional journeys and listening patterns of each user over time. This feature allows users to revisit past experiences, observe changes in their moods, and reflect on how music has influenced their emotional well-being. At the same time, the application includes the possibility of functioning as a **traditional music player**, recognizing that not every user may initially feel comfortable embarking on such a personal and emotion-driven journey. By offering both pathways—the standard playback experience and the emotion-based exploration—OrbitSounds ensures accessibility, inclusivity, and adaptability to different user preferences. This dual approach reinforces the solution’s versatility, making it suitable for casual listeners as well as those seeking a deeper emotional connection with their music.  

---
## 2. PAS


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



<img width="1000"  alt="ContextCanvas" src="https://github.com/user-attachments/assets/8094bd61-1848-40f4-a1f8-2e57d2b2a31a" />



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

<img width="1600" alt="Persona 1 (1)" src="https://github.com/user-attachments/assets/f904e669-a49d-4a35-928a-c5cfaa00a79a" />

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
<img height="1600" alt="Persona 3" src="https://github.com/user-attachments/assets/76fe2b50-f382-4e09-98bc-0b8e49a4873a" />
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

<img width="1600" alt="Axel Definitivo" src="https://github.com/user-attachments/assets/0370cffd-b5c1-439a-8bb5-0b09c98033a7" />



---
## 5. Empathy Maps

- [**Empathy Map 1**](https://github.com/Jd-briceno/G22-WIKI/wiki/Empathy-Map-‐-1)  
- [**Empathy Map 2**](https://github.com/Jd-briceno/G22-WIKI/wiki/Empathy-Map-‐2)  
- [**Empathy Map 3**](https://github.com/Jd-briceno/G22-WIKI/wiki/Empathy-Map-3.md)  
- [**Empathy Map 4**](Empathy-Map-Member4.md)  
- [**Empathy Map 5**](https://github.com/Jd-briceno/G22-WIKI/wiki/Empathy-Map-%E2%80%90-Carlos-Penuela)

---
## 6. Business Questions

---
## 7. VD Map

---
## 8. Functional Scenarios

---
## 9. Quality Scenarios

---
## 10. Ethics Video

