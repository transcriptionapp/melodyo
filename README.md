# Melodyo 🎵

**Turn photos of toys into personalized songs for your child.**

> *Kingston AI Hackathon 2026 - ElevenLabs Track Submission*

[![Live Demo](https://img.shields.io/badge/Live_Demo-melodyo.app-coral?style=for-the-badge)](https://melodyo.app)
[![ElevenLabs](https://img.shields.io/badge/Powered_by-ElevenLabs-black?style=for-the-badge)](https://elevenlabs.io)

---

## ⚠️ Source Code Notice

**This repository contains documentation only.**

I'm keeping the source code private for now because I genuinely believe in this idea and want to explore turning it into a real product after the hackathon. I'm sharing the architecture, approach, and demo materials here for evaluation.

Happy to walk through the code with judges if needed!

---

## 🎯 What is Melodyo?

Melodyo is a mobile-first web app that transforms photos of children's toys, books, or characters into **personalized AI-generated songs** that include the child's name.

**The experience is simple:**
1. 📸 Parent takes a photo of a toy or book
2. 🧠 AI understands the scene and extracts story elements
3. 🎵 A custom song is generated and played for the child

**The result:** Children hear their favorite characters singing about *their* story, creating magical moments of delight and connection.

---

## 🎤 ElevenLabs Integration

Melodyo uses **ElevenLabs' Text-to-Song API** as the core engine for music generation.

### How I Use ElevenLabs

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Photo Input   │ ──▶ │  GPT-4o Vision  │ ──▶ │  Lyric Engine   │
│  (toy/book)     │     │  Scene Analysis │     │  (structured)   │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                        │
                                                        ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Audio Player  │ ◀── │   ElevenLabs    │ ◀── │ Song Prompt +   │
│   (child)       │     │  Text-to-Song   │     │ Style/Mood      │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

### Why ElevenLabs?

I tested a few different audio generation APIs, and ElevenLabs stood out for children's content:

1. **Natural-sounding vocals** - Robotic voices completely break the magic for kids
2. **Emotional range** - Can produce warm, gentle tones that feel safe for young listeners
3. **Fast generation** - ~45-60 seconds keeps impatient toddlers from losing interest
4. **Consistent quality** - Reliable output even with creative/unusual lyric inputs
5. **Child-safe outputs** - No risk of generating anything inappropriate

### My Approach to Audio Generation

I spent a lot of time tuning prompts to get the right feel. The key parameters:
- **Genre**: Upbeat children's music, lullabies, or adventure themes based on what's in the photo
- **Mood**: Matched to the scene (playful, calming, exciting)
- **Vocal style**: Warm, friendly, never intense or overwhelming
- **Tempo**: Moderate pace that kids can follow along to
- **Instrumentation**: Acoustic guitar, gentle percussion—nothing harsh

Example prompt structure:
```
A cheerful children's song about [character] going on an adventure.
Warm female vocals, acoustic guitar, gentle percussion.
Upbeat but not overwhelming, suitable for ages 2-7.
Include the name [child's name] naturally in the chorus.
```

---

## 🏗️ Architecture Overview

```
┌──────────────────────────────────────────────────────────────────┐
│                        FRONTEND (React + TypeScript)              │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐              │
│  │ Camera/ │  │ Review  │  │ Lyrics  │  │  Song   │              │
│  │ Upload  │─▶│ Confirm │─▶│ Preview │─▶│ Library │              │
│  └─────────┘  └─────────┘  └─────────┘  └─────────┘              │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                    BACKEND (Netlify Functions)                    │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐   │
│  │ Image Analysis  │  │ Lyric Generation│  │ Music Generation│   │
│  │ (OpenAI GPT-4o) │  │ (Prompt Engine) │  │ (ElevenLabs API)│   │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘   │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                         DATA LAYER                                │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐   │
│  │    Supabase     │  │     Clerk       │  │     Stripe      │   │
│  │  (DB + Storage) │  │ (Authentication)│  │   (Payments)    │   │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

### Tech Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| Frontend | React + TypeScript + Vite | Mobile-first PWA |
| Styling | Tailwind CSS | Warm, child-friendly UI |
| Backend | Netlify Functions | Serverless API |
| Database | Supabase (PostgreSQL) | User data, song library |
| Storage | Supabase Storage | Audio files, images |
| Auth | Clerk | Secure authentication |
| Payments | Stripe | Credit packs |
| Vision AI | OpenAI GPT-4o | Image understanding |
| Music AI | **ElevenLabs** | Text-to-song generation |

---

## 🎬 Demo

### Product Video
[![Watch the demo](https://img.youtube.com/vi/dmDjiTs8j5I/0.jpg)](https://youtube.com/shorts/dmDjiTs8j5I)

### Screenshots

| Take Photo | Review Lyrics | Play Song |
|------------|---------------|-----------|
| ![Upload](./assets/screenshots/upload.png) | ![Lyrics](./assets/screenshots/lyrics.png) | ![Play](./assets/screenshots/play.png) |

### Try It Live
👉 **[melodyo.app](https://melodyo.app)**

---

## 💡 The Story Behind Melodyo

This project started from a real moment with my kid.

I read to him every day. One evening, we made up a silly song together about his favorite superhero toy. Nothing fancy—just something off the top of my head. But what surprised me was what happened next: he wanted to hear that song *over and over*, way more than any book or Spotify playlist.

That got me thinking: **What if any parent could create a personalized song for their child—without needing to be musical?**

That question became Melodyo. I built the first version in a weekend, showed it to a few parent friends, and the reaction convinced me this could be something real.

---

## 🏆 Hackathon Track Alignment

### ElevenLabs Track Criteria

| Criterion | How Melodyo Addresses It |
|-----------|-------------------------|
| **Uses voice/audio** | ElevenLabs Text-to-Song API is the core engine |
| **Improves how people create** | Parents create personalized music without any musical skill |
| **Improves how people communicate** | Songs become shared moments between parent and child |
| **Improves access to information** | Stories become accessible through music for pre-readers |

### Judging Criteria

| Criterion | Score Focus |
|-----------|-------------|
| **Innovation (25%)** | Novel use of AI to transform photos into songs; unique parent-child use case |
| **Execution (25%)** | Polished, production-ready app; handles real-world photo quality |
| **Impact (25%)** | Addresses real need for personalized children's content |
| **Sponsor Integration (25%)** | ElevenLabs is the primary audio generation engine |

---

## 🚀 What's Next

I'm hoping to take Melodyo beyond the hackathon. My roadmap:

- Launch publicly after getting user feedback
- Add more voice and style customization
- Multi-language support (starting with Spanish and French)
- Maybe partner with children's content creators or educators

I don't know if it'll become a real business, but I'm excited to find out.

---

## 👤 About Me

**Dimitrij Nabatov**

- Student & aspiring founder
- Parent of a toddler (the original beta tester and harshest critic)
- Built this because I wanted it to exist

---

## 📬 Contact

- **Demo**: [melodyo.app](https://melodyo.app)
- **Email**: hello@melodyo.app

---

## 📄 License

This documentation is provided for hackathon evaluation.
Source code is private while I figure out where to take this project.

© 2026 Dimitrij Nabatov
