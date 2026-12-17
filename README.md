# 🎵 Music Player

<p align="center">
<img src="public/Hero.png" alt="Music Player screenshot" />
</p>

<div align="center">

  <img src="https://img.shields.io/badge/-Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/-React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/-React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white" alt="React Router" />
  <img src="https://img.shields.io/badge/-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/-CSS-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS" />
  <img src="https://img.shields.io/badge/-ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white" alt="ESLint" />

</div>

---

# 🎵 Music Player

## 📖 Overview

Music Player is a responsive, browser-based audio application built with React and Vite. It provides a simple, polished listening experience with an eight-track built-in library and a persistent playlist system that runs entirely on the client.

Users can browse available songs, select tracks, control playback, seek within an audio track, adjust volume, and move between previous or next songs. The app also includes a dedicated playlist view where users can create named playlists, search the song library, add tracks, and delete playlists. Playlist data is stored in the browser with `localStorage`, so custom playlists remain available after a page refresh or browser session.

The project does not require a backend or external music service. All demo tracks are served locally from the `public/songs` directory, and playback is handled by the browser's native HTML5 Audio API.

## ✨ Features

- Browse eight built-in songs
- Play, pause, skip forward, and skip backward
- Seek through a track and adjust the volume
- Search for songs while building a playlist
- Create and delete custom playlists
- Persist playlists in browser `localStorage`
- Responsive desktop and mobile layout
- Client-side navigation for the song library and playlist views

## 🛠️ Tech Stack

- React 19
- React Router 7
- Vite 7
- HTML5 Audio API
- CSS
- ESLint

## 🚀 Getting Started

### 📋 Prerequisites

- Node.js 18 or newer
- npm

### 📦 Installation

```bash
npm install
```

### ▶️ Run the Development Server

```bash
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

### 🏗️ Build for Production

```bash
npm run build
```

The production files are generated in the `dist` directory.

### 👀 Preview the Production Build

```bash
npm run preview
```

### 🧹 Run Lint Checks

```bash
npm run lint
```

## 🔗 Available Routes

| Route | Description |
| --- | --- |
| `/` | Displays the complete song library |
| `/playlists` | Creates, manages, and opens playlists |

## 📁 Project Structure

```text
music-player/
├── public/
│   └── songs/          # Built-in WAV audio files
├── src/
│   ├── components/     # Player, navigation, song list, and playlist UI
│   ├── contexts/       # Shared music and playlist state
│   ├── App.jsx         # Application routes and layout
│   ├── index.css       # Application styles
│   └── main.jsx        # React application entry point
├── index.html
├── package.json
└── vite.config.js
```

## 💾 Audio and Playlist Storage

The demo tracks are stored in `public/songs` and are loaded directly by the browser. Playlists are saved under the `musicPlayerPlaylists` key in `localStorage`, so they remain available after refreshing or reopening the app in the same browser.

## 📝 Development Notes

- Playback state and playlist actions are managed by `MusicContext`.
- The current song and playback position are handled by the HTML5 audio element.
- A new track automatically starts the next track in the library when the current track ends.
- Playlist names and song selections are maintained entirely in the browser; no backend or account system is required.