# TubeStamp

> Your personal knowledge base for YouTube content.

TubeStamp is a local-first bookmark manager for YouTube videos. It allows you to curate a personal library of videos, annotate specific timestamps with notes, and organize your learning journey without needing a backend server or an account.

## Tech Stack

- **Framework:** React + Vite
- **Styling:** Tailwind CSS + shadcn/ui
- **Persistence:** LocalStorage (Client-side only)
- **Video Engine:** YouTube Iframe API
- **Validation:** Zod

## Features

- 📌 **Timestamp Bookmarking:** Save specific moments in a video with custom notes.
- 📝 **Rich Annotations:** Add context to your bookmarks.
- 🎥 **Embedded Player:** Watch and seek instantly within the app.
- 🏷️ **Tagging & Filtering:** Organize content by topic.
- 🔒 **Privacy First:** All data lives in your browser's LocalStorage.

## Getting Started

1.  **Clone the repository**
    ```bash
    git clone <repository-url>
    cd tubestamp
    ```

2.  **Install dependencies**
    ```bash
    npm install
    ```

3.  **Start the development server**
    ```bash
    npm run dev
    ```

4.  **Open your browser**
    Navigate to `http://localhost:5173` to start stamping!

## Documentation

- [TASKLIST.md](./TASKLIST.md) - Project roadmap and status.
- [LEARNINGS.md](./LEARNINGS.md) - Technical decisions and lessons learned.
- [.dev0/RULES.md](./.dev0/RULES.md) - AI coding agent guidelines.