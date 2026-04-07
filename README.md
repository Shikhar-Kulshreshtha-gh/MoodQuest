# MoodQuest

## Overview

MoodQuest is a gamified mental health and wellbeing application designed to help users track, understand, and improve their emotional state over time. The application combines mood tracking, analytics, and interactive features with elements of gamification to encourage consistent engagement.

Built using React Native and Expo, MoodQuest provides a structured and user-friendly interface with multiple tabs for seamless navigation across core features.

---

## Key Features

* **Mood Tracking**
  Users can log their mood regularly and build a history of emotional patterns.

* **Dashboard Analytics**
  Visual insights into mood trends through graphs and historical data.

* **Gamification Elements**

  * Streak tracking for consistency
  * Badge system to reward engagement
  * Progress-based motivation

* **AI-Powered Chatbot**
  Provides conversational support and enhances user interaction.

* **Wellness Resources**
  Curated content to support mental health and personal wellbeing.

* **User Profile**
  Tracks user activity, achievements, and engagement metrics.

* **Multi-Tab Navigation**
  Structured navigation system for smooth user experience across:

  * Dashboard
  * Chat
  * Resources
  * Profile

---

## Technology Stack

* **Frontend:** React Native (Expo)
* **Language:** TypeScript
* **Architecture:** Component-based modular design
* **Routing:** Expo Router (tab-based navigation)

---

## Project Structure

```bash
MoodQuest/
│
├── app/
│   ├── (tabs)/            # Tab-based navigation screens
│   │   ├── index.tsx      # Dashboard
│   │   ├── chat.tsx       # Chatbot interface
│   │   ├── resources.tsx  # Wellness resources
│   │   ├── profile.tsx    # User profile
│   │   └── _layout.tsx
│   ├── _layout.tsx
│   └── +not-found.tsx
│
├── components/            # Reusable UI components
├── hooks/                 # Custom hooks (state management)
├── assets/                # Static assets
└── constants/             # App constants and configs
```

---

## Installation

### Prerequisites

* Node.js (v16 or higher)
* Expo CLI

### Steps

1. Clone the repository:

```bash
git clone <your-repository-link>
cd MoodQuest
```

2. Install dependencies:

```bash
npm install
```

3. Start the development server:

```bash
npx expo start
```

4. Run on device/emulator:

* Use Expo Go (mobile)
* Or Android/iOS emulator

---

## How It Works

1. Users log their mood through the dashboard
2. Data is stored and visualized as historical trends
3. Gamification features (streaks, badges) encourage consistency
4. AI chatbot provides interactive support
5. Resources tab offers curated mental wellness content

---

## Gamification Approach

MoodQuest integrates behavioral design principles to improve engagement:

* Positive reinforcement through streaks and rewards
* Visual progress tracking
* Habit-building via consistent interaction
* Motivation through achievement systems

---

## Future Enhancements

* Advanced gamification mechanics (levels, challenges, rewards)
* Personalized content recommendations based on mood patterns
* Push notifications for engagement and reminders
* Improved AI chatbot with contextual emotional support
* Backend integration for user data persistence and syncing
* Social or community-based features

---

## Applications

* Personal mental health tracking
* Habit building and self-awareness
* Emotional analytics and insights
* Digital wellness support tools
