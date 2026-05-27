# Flutter Music App — Master Blueprint

## Project Overview

A premium cross-platform music player application built with Flutter.

Primary target:
- Android (main priority)

Secondary targets:
- iOS
- Windows
- macOS
- Linux

The application supports:
- Background audio playback
- Offline playback
- Music video playback
- Spotify playlist import
- YouTube Music import
- Karaoke synced lyrics
- Smart cache system
- Download manager
- Android Auto
- Headset controls
- Notification controls
- Local device music scanning
- Hybrid streaming + offline architecture

The app is inspired by:
- Apple Music
- Spotify
- YouTube Music
- Poweramp

But uses:
- Custom backend
- YouTube extraction
- Offline-first architecture
- Karaoke system
- Advanced media management

---

# Core Technical Decisions

## Frontend

### Framework
Flutter

### State Management
Riverpod

### Audio Stack
- just_audio
- audio_service
- just_audio_background

### Video Playback
media_kit

### Local Database
Isar Database

### Animation
flutter_animate

### Artwork Color Extraction
palette_generator

---

# Backend Architecture

## Language
Golang

## Framework
Gin

## Extractor
yt-dlp

## Backend Responsibilities
- Extract YouTube audio/video streams
- Search equivalent songs
- Stream proxy
- Playlist parsing
- Metadata aggregation
- Lyrics aggregation
- Download support
- Queue support
- Future recommendation engine

---

# App Architecture

```text
Flutter App
│
├── Presentation Layer
├── Audio Engine
├── Video Engine
├── Lyrics Engine
├── Queue Manager
├── Download Manager
├── Cache Manager
├── Playlist Manager
├── Local Database
├── File System Manager
└── API Client

Backend API
│
├── yt-dlp wrapper
├── stream extractor
├── search engine
├── lyrics service
├── metadata parser
└── download service
```

---

# Offline-First Architecture

## Streaming Cache
Temporary cache for streamed songs.

Purpose:
- Faster replay
- Reduce bandwidth
- Improve performance

Cache may be cleaned automatically.

---

## Permanent Offline Downloads
Downloaded songs must work completely offline.

Offline playback supports:
- Audio playback
- Video playback
- Lyrics
- Karaoke sync
- Playlist queue
- Shuffle
- Background playback
- Android Auto
- Notification controls

No internet required.

---

# Storage Structure

```text
/storage/music_app/
   /cache/
   /downloads/
   /lyrics/
   /artworks/
   /videos/
```

Downloaded track structure:

```text
/downloads/
   /track-id/
      audio.m4a
      video.mp4
      artwork.jpg
      lyrics.lrc
      metadata.json
```

---

# Supported Features

## Audio Features
- Background playback
- Queue system
- Shuffle
- Repeat
- Seek
- Crossfade (future)
- Gapless playback (future)
- Headset controls
- Bluetooth controls
- Android Auto
- Lock screen controls
- Notification controls

---

## Video Features
- Music video playback
- Fullscreen mode
- Mini player
- Picture-in-picture (future)
- Offline video playback

---

## Lyrics Features

### Initial Version
Enhanced synced LRC lyrics.

### Karaoke System
- Active line highlighting
- Smooth auto scrolling
- Animated transitions
- Centered active lyric
- Blur inactive lyrics

Future:
- Per-word karaoke sync

---

# Playlist Import Strategy

## Spotify Import

Flow:

```text
Spotify Playlist URL
↓
Extract metadata
↓
Search equivalent on YouTube
↓
Map results
↓
Save locally
```

---

## YouTube Music Import

Flow:

```text
YouTube Music Playlist
↓
Extract metadata
↓
Save mapping
↓
Play or download
```

---

# UI Direction

## Style
Apple Music inspired with modern AMOLED design.

## Characteristics
- Smooth animation
- Dynamic gradients
- Blurred artwork backgrounds
- AMOLED dark mode
- Floating mini player
- Large typography
- Gesture navigation
- Premium transitions
- Dynamic accent colors from artwork

---

# Clean Architecture Structure

```text
/lib
│
├── core
├── config
├── services
├── shared
├── features
│   ├── home
│   ├── player
│   ├── lyrics
│   ├── downloads
│   ├── playlists
│   ├── search
│   ├── library
│   ├── settings
│   └── offline
│
├── models
├── repositories
├── providers
└── main.dart
```

---

# Backend Structure

```text
/backend
│
├── cmd
├── internal
│   ├── extractor
│   ├── stream
│   ├── playlist
│   ├── lyrics
│   ├── metadata
│   ├── downloader
│   └── api
│
├── configs
├── scripts
└── main.go
```

---

# Database Recommendation

Use Isar collections:

- tracks
- playlists
- downloads
- lyrics
- playback_history
- queue
- favorites
- cache_entries

---

# API Design Recommendation

## Example Endpoints

### Search
```http
GET /api/search?q=
```

### Stream
```http
GET /api/stream/:id
```

### Lyrics
```http
GET /api/lyrics/:id
```

### Playlist Parse
```http
POST /api/playlist/import
```

### Download Metadata
```http
GET /api/download/:id
```

---

# Performance Goals

## Audio
- Smooth background playback
- Minimal buffering
- Fast seek
- Stable queue handling

## UI
- 60fps minimum
- 120fps target on flagship devices
- Minimal rebuilds
- Reactive architecture

## Storage
- Efficient cache cleanup
- Smart metadata indexing
- Lazy loading

---

# AI Development Memory

This section is important for maintaining continuity when using AI coding assistants.

## Project Identity

Project type:
Premium Flutter music player with hybrid streaming and offline support.

Primary platform:
Android.

Secondary platforms:
iOS and Desktop.

Architecture:
Offline-first hybrid streaming architecture.

Backend:
Golang + yt-dlp.

---

# AI Persistent Development Instructions

Always follow these rules:

1. Prioritize Android stability first.
2. Maintain clean architecture.
3. Use Riverpod for state management.
4. Use Isar Database for local storage.
5. Use just_audio + audio_service for playback.
6. Use media_kit for video playback.
7. Optimize for smooth animations.
8. Avoid unnecessary rebuilds.
9. Prefer modular scalable architecture.
10. Design everything offline-first.
11. Every downloaded song must work without internet.
12. Keep audio playback stable in background.
13. Maintain queue persistence.
14. Optimize memory usage.
15. Avoid tightly coupled services.
16. Keep extractor logic on backend.
17. Use repository pattern.
18. Support future desktop compatibility.
19. Prioritize premium UX.
20. Avoid quick hacks that break scalability.

---

# AI Coding Style Rules

When generating Flutter code:

- Use feature-first architecture.
- Separate UI, logic, repositories, and services.
- Avoid giant widget files.
- Prefer stateless widgets when possible.
- Use immutable models.
- Use async-safe patterns.
- Avoid unnecessary global state.
- Use typed models.
- Add error handling.
- Use clean naming.
- Use extension methods carefully.

---

# AI Backend Rules

When generating Golang backend code:

- Use clean modular packages.
- Separate handlers/services/repositories.
- Avoid monolithic main.go.
- Use structured logging.
- Add timeout handling.
- Handle yt-dlp errors gracefully.
- Avoid blocking operations.
- Use concurrency safely.
- Add retry support.
- Prepare for rate limiting.

---

# AI UI Design Rules

Always maintain:
- Apple Music inspired premium design
- AMOLED dark mode
- Smooth transitions
- Soft gradients
- Blur effects
- Large typography
- Minimal clutter
- Premium spacing
- Fluid motion
- Gesture-friendly interactions

---

# AI Future Roadmap Awareness

Potential future features:
- Recommendation engine
- Smart playlist generation
- Equalizer
- Crossfade
- Gapless playback
- Chromecast
- WearOS support
- Lyrics translation
- AI playlist assistant
- Smart caching
- Local network streaming
- Cloud sync

---

# Development Phases

## Phase 1
Core architecture.

## Phase 2
Audio engine.

## Phase 3
Background playback.

## Phase 4
Offline downloads.

## Phase 5
Spotify/YTM imports.

## Phase 6
Lyrics karaoke engine.

## Phase 7
Premium UI polish.

## Phase 8
Video support.

## Phase 9
Desktop support.

## Phase 10
Optimization and scaling.

---

# Important Constraints

- Spotify does not provide official audio streams.
- Audio/video comes from YouTube extraction.
- yt-dlp maintenance is expected.
- App Store policies may restrict extraction behavior.
- Android is the primary deployment target.

---

# Final Goal

Build a premium modern music ecosystem that combines:
- streaming
- offline playback
- video music
- karaoke
- playlist imports
- local music
- premium animations
- stable background playback

with a scalable production-grade architecture.

