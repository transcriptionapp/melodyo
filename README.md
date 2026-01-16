# Melodyo 🎵

**Turn photos of toys into personalized songs for your child.**

> *Kingston AI Hackathon 2026 - ElevenLabs Track Submission*

[![Live Demo](https://img.shields.io/badge/Live_Demo-melodyo.app-coral?style=for-the-badge)](https://melodyo.app)
[![ElevenLabs](https://img.shields.io/badge/Powered_by-ElevenLabs-black?style=for-the-badge)](https://elevenlabs.io)

---

## ⚠️ Source Code Notice

**This repository contains documentation only.**

The full source code is not publicly available because **Melodyo is being developed as a commercial product** with plans to launch as a startup. We're sharing our architecture, approach, and demo materials for hackathon evaluation purposes.

We're happy to discuss technical implementation details with judges upon request.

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

### How We Use ElevenLabs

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

1. **Natural-sounding vocals** - Critical for children's content; robotic voices break the magic
2. **Emotional range** - Warm, gentle tones appropriate for young listeners
3. **Fast generation** - ~45-60 seconds keeps impatient little listeners engaged
4. **Consistent quality** - Reliable output across diverse lyric inputs
5. **Child-safe outputs** - No risk of inappropriate content generation

### Our Approach to Audio Generation

We craft prompts that specify:
- **Genre**: Upbeat children's music, lullabies, or adventure themes based on scene analysis
- **Mood**: Matched to the emotional context (playful, calming, exciting)
- **Vocal style**: Warm, friendly, age-appropriate delivery
- **Tempo**: Moderate pace suitable for young children
- **Instrumentation**: Gentle acoustic elements, no harsh sounds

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
[Watch the demo video](./assets/ProductPreview.mp4)

### Screenshots

| Take Photo | Review Lyrics | Play Song |
|------------|---------------|-----------|
| ![Upload](./assets/screenshots/upload.png) | ![Lyrics](./assets/screenshots/lyrics.png) | ![Play](./assets/screenshots/play.png) |

### Try It Live
👉 **[melodyo.app](https://melodyo.app)**

---

## 💡 The Story Behind Melodyo

Melodyo started from a personal moment.

As a parent, I read to my child every day. One day, we made up a simple song together about his favorite superhero. What surprised me was what happened next: he listened to that song *again and again*, far more than any book or store-bought music.

That sparked a question: **What if any parent could turn their child's favorite toy into a personalized song—without having to write it themselves?**

That question became Melodyo.

---

## 🏆 Hackathon Track Alignment

### ElevenLabs Track Criteria

| Criterion | How Melodyo Addresses It |
|-----------|-------------------------|
| **Uses voice/audio** | ElevenLabs Text-to-Song API is the core product engine |
| **Improves how people create** | Parents create personalized music without musical skill |
| **Improves how people communicate** | Songs become shared moments between parent and child |
| **Improves access to information** | Stories become accessible through music for pre-readers |

### Judging Criteria

| Criterion | Score Focus |
|-----------|-------------|
| **Innovation (25%)** | Novel use of AI to transform photos into songs; unique parent-child use case |
| **Execution (25%)** | Polished, production-ready app; handles real-world photo quality |
| **Impact (25%)** | Addresses real need for personalized children's content; scalable SaaS model |
| **Sponsor Integration (25%)** | ElevenLabs is the primary audio generation engine |

---

## 🚀 What's Next

Melodyo is being developed as a **commercial product** with plans to:

- Launch publicly in Q1 2026
- Expand voice customization options
- Add multi-language support
- Partner with children's content creators
- Explore licensing with toy/book publishers

---

## 👤 Team

**Dimitrij Nabatov**
Solo founder & developer

- Building Melodyo as a startup
- Background in software engineering
- Parent of a toddler (the original beta tester)

---

## 📬 Contact

For hackathon judges or interested parties:

- **Demo**: [melodyo.app](https://melodyo.app)
- **Email**: hello@melodyo.app

---

## 📄 License

This documentation is provided for hackathon evaluation purposes.
The Melodyo product and its source code are proprietary.

© 2026 Melodyo. All rights reserved.
