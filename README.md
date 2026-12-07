# [Rhyme Music] — Full-Stack Music Streaming Prototype

A responsive music streaming web application combining modern playback controls, real-time multi-device session sync, tiered subscription access, and multi-provider checkout workflows.

> **Disclaimer:** Built strictly for educational and portfolio demonstration purposes using original branding and royalty-free/placeholder audio. Not affiliated with or endorsed by Spotify or Apple Music.

---

## Key Features

### Audio Player & Discovery
- **Persistent Player & Full-Screen Now Playing:** Play/pause, scrubbable timeline, shuffle, repeat (off/all/one), volume control, and line-by-line time-synced lyrics.
- **Library, Playlists & Queue:** Real-time search across tracks, artists, albums, and playlists; custom playlist creation/editing; drag-to-reorder *Up Next* playback queue.

### Subscription Tiers & Access Control
- **Basic (Free):** Online-only streaming over mobile data or Wi-Fi/fibre; offline downloads disabled.
- **Solo (Premium):** Single-user account with offline downloads and playback.
- **Duo (Premium):** Shared plan for up to 2 users with offline downloads.
- **Family (Premium):** Group plan supporting 3 to 7 members with offline downloads.
- **Student (Premium):** Discounted single-user plan (1 user only) for high school and university students, gated behind Student ID proof upload and expiration date validation.

### Multi-Device Playback Sync
- Supports simultaneous login across multiple devices/tabs.
- Enforces **single active audio output** on one device at a time while letting other connected devices remotely control playback, manage the queue, or claim active audio output.

### Payments & Checkout (Sandbox)
- Supports **SasaPay**, **M-Pesa**, **Airtel Money**, **Visa**, **Mastercard**, and **Apple Pay** via sandboxed checkout and webhook status callbacks.

---

## Tech Stack
- **Frontend:** [e.g., React / Next.js, TypeScript, Tailwind CSS]
- **Backend:** [e.g., Python / Django or FastAPI, WebSockets]
- **Database & Storage:** [e.g., PostgreSQL, Local / Cloudflare R2]

---

## Screenshots / Demo
*(Add 2–4 screenshots or a short GIF showing the Now Playing screen, Synced Lyrics, Multi-Device Switcher, and Subscription/Student Verification modal.)*

---

## Local Setup

1. **Clone the repository**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
   cd <your-repo-name>
