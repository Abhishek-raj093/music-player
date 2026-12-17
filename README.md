# 🎵 Music Player

<p align="center">
  <img src="public/vite.svg" alt="Music Player screenshot" />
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

## 🌟 Overview

Music Player is a responsive browser-based audio application built with React 19 and Vite 7. It provides a polished listening experience with a built-in eight-track song library, playback controls, playlist management, track searching, and browser-based data persistence.

The app opens with a featured music player and a complete song list. Select any song to load it into the player, then use the controls to play, pause, seek, change volume, or skip to the previous or next track. The HTML5 Audio API manages playback, while React context maintains the shared playback and playlist state throughout the interface.

The Playlists view allows users to create named playlists, search the available songs, add tracks, open songs from a playlist, and delete playlists. Custom playlist data is saved in the browser's `localStorage`, so playlists remain available after refreshing or reopening the app in the same browser session.

The project is entirely client-side. It does not require a backend, authentication service, API key, or database. All demonstration audio is stored locally in `public/songs` and is served directly by Vite.

Key features include:

- Eight built-in WAV tracks
- Play and pause controls
- Previous and next track navigation
- Interactive playback progress bar
- Volume adjustment
- Automatic advance after a track ends
- Searchable song list
- Custom playlist creation
- Playlist song management
- Browser persistence with `localStorage`
- Responsive desktop and mobile layout

---

## 📑 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Available Scripts](#-available-scripts)
- [Available Routes](#-available-routes)
- [Customization](#-customization)
- [Deployment](#-deployment)

---

## ✨ Features

- Browse eight songs in a responsive card grid
- Select a song to load it into the player
- Play and pause the current track
- Move to the previous or next track
- Seek to a specific point in the track
- Adjust the playback volume
- Automatically play the next track when one ends
- Create named playlists
- Search songs by title or artist before adding them
- Prevent duplicate songs from appearing in a playlist search
- Play tracks directly from a playlist
- Delete playlists with confirmation
- Preserve playlists in browser storage
- Navigate between All Songs and Playlists views
- Use the interface on desktop, tablet, or mobile screens

---

## 🛠️ Tech Stack

- **React 19** - Component-based user interface
- **React Router 7** - Client-side application routes
- **JavaScript** - Application behavior and state management
- **Vite 7** - Development server and production bundler
- **HTML5 Audio** - Native audio playback and progress events
- **CSS** - Responsive layouts and player styling
- **ESLint** - JavaScript and React code quality checks

---

## 📁 Project Structure

```text
music-player/
├── public/
│   ├── songs/          # Built-in WAV audio files
│   └── vite.svg        # Default Vite image
├── src/
│   ├── components/
│   │   ├── AllSongs.jsx
│   │   ├── MusicPlayer.jsx
│   │   ├── Navbar.jsx
│   │   └── Playlists.jsx
│   ├── contexts/
│   │   └── MusicContext.jsx
│   ├── App.jsx         # Application routes and layout
│   ├── index.css       # Application styles
│   └── main.jsx        # React application entry point
├── index.html
├── package.json
└── vite.config.js
```

---

## ⚡ Getting Started

### 📋 Prerequisites

- Node.js 18 or newer
- npm

### 🔧 Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd music-player
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open the local URL shown by Vite, usually:

   [http://localhost:5173](http://localhost:5173)

No environment variables or external services are required.

---

## 📜 Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create an optimized production build |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview the production build locally |

---

## 🔗 Available Routes

| Route | Description |
| --- | --- |
| `/` | Displays the complete song library |
| `/playlists` | Creates and manages custom playlists |

---

## 💾 Audio and Playlist Storage

The demo tracks are loaded from `public/songs` using URLs such as `/songs/Keep%20You%20Away.wav`. Audio metadata and playback progress are read directly from the browser's audio element.

Playlists are saved under the `musicPlayerPlaylists` key in `localStorage` in JSON format. The app restores saved playlists when `MusicProvider` mounts. When no playlists remain, the stored key is removed.

---

## 🎨 Customization

- Update the built-in song list in `src/contexts/MusicContext.jsx`.
- Replace or add tracks in `public/songs/`.
- Adjust playback controls and progress UI in `src/components/MusicPlayer.jsx`.
- Modify song cards in `src/components/AllSongs.jsx`.
- Change playlist behavior in `src/components/Playlists.jsx`.
- Update shared state and playlist actions in `src/contexts/MusicContext.jsx`.
- Modify navigation and application routes in `src/components/Navbar.jsx` and `src/App.jsx`.
- Change colors, layout, and responsive styles in `src/index.css`.

---

## 🚀 Deployment

1. Create the optimized production build:

   ```bash
   npm run build
   ```

2. Deploy the generated `dist/` directory to Vercel, Netlify, GitHub Pages, or another static host.

Because the app uses client-side routes, configure the hosting service to rewrite unknown routes to `index.html`.

---

**Music Player** - Browse, play, and organize your favorite tracks.
