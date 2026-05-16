# IPTV Desktop Application Architecture Plan

## 1. Project Overview

### Product Goal
Build a production-quality IPTV application that combines Electronic Program Guide (EPG) data with IPTV stream and channel data. The application allows users to browse, search, and watch content legally from public sources such as iptv-org or via user-provided legal M3U/M3U8 playlists. It functions primarily as a standalone native desktop app with an optional Docker backend mode for home server setups.

### User Experience Goal
- **Fast Desktop Launch:** The app must open quickly, with minimal time to interactivity.
- **Rich Interface:** Implement a modern, visually appealing UI reminiscent of premium streaming services (VOD-style discovery, grid-based TV guides).
- **Native-Quality Playback:** Seamless playback of `.m3u8` HLS streams with robust error handling.
- **Responsive Search:** Instantaneous global search results.
- **User-Controlled Sources:** Users must remain in full control of which sources appear in their interface; the app should not decide, filter, or restrict source choices on their behalf.

### Performance Goal
- **Lightweight Footprint:** Low CPU and RAM usage, prioritizing direct stream playback without server-side transcoding.
- **Process Lifecycle Management:** The Python/FastAPI backend must start alongside the application and shut down cleanly upon exit, guaranteeing no orphaned background processes.
- **Fast Queries:** Leverage SQLite (with Full-Text Search, FTS) to keep search latency under 200ms.

## 2. Architecture

### High-Level Diagram

```text
+---------------------------------------------------+
|               Tauri Desktop App                   |
|                                                   |
|  +--------------------+   +--------------------+  |
|  |     Frontend       |   |      Backend       |  |
|  |  (Next.js, React,  |   | (Python, FastAPI)  |  |
|  |  Tailwind, video.js|<=>|                    |  |
|  |  hls.js)           |   | - API Endpoints    |  |
|  +--------------------+   | - Playlist Parser  |  |
|           |               | - EPG XMLTV Parser |  |
|           |               | - Background Tasks |  |
|           v               +--------------------+  |
|  +--------------------+             |             |
|  |   Tauri Core       |             |             |
|  | (Rust Process      |             v             |
|  |  Management)       |   +--------------------+  |
|  |                    |   |  Local Database    |  |
|  | - Spawns Backend   |   | (SQLite, FTS5)     |  |
|  | - Kills Backend    |   +--------------------+  |
|  +--------------------+                           |
+---------------------------------------------------+
                            |
                     (Optional Docker)
                            v
               +---------------------------+
               |  Home Server Deployment   |
               | (docker-compose backend)  |
               +---------------------------+
```

### Component Responsibilities

#### Frontend (Next.js & React)
- **Technology:** Next.js (Static Export mode, required for Tauri), React, TypeScript, Tailwind CSS.
- **Responsibilities:**
  - Render the User Interface (Discover View, EPG Grid, Channel List, Global Search).
  - Handle client-side routing.
  - Manage video playback using `video.js` and/or `hls.js` directly in the browser environment.
  - Communicate with the local Python backend via standard HTTP REST API calls.

#### Backend (Python & FastAPI)
- **Technology:** Python, FastAPI, SQLAlchemy (or SQLModel), Uvicorn.
- **Responsibilities:**
  - Serve a local REST API for the frontend.
  - Process background ingestion tasks (fetching, downloading, and parsing iptv-org CSV/JSON data, M3U playlists, and XMLTV EPG data).
  - Feed and query the local SQLite database.
  - **Constraints:** Must be stateless regarding UI; acts purely as a local data provider and stream URL resolver.

#### Local Database (SQLite)
- **Technology:** SQLite with FTS5 extension.
- **Responsibilities:**
  - Store channel metadata, categories, countries, languages, and EPG schedules.
  - Provide extremely fast full-text search indexing for the Global Search feature.
  - Manage user preferences (e.g., recently watched, favorites).

#### Tauri Process (Rust)
- **Technology:** Tauri Core.
- **Responsibilities:**
  - Provide the native desktop window and system integration.
  - **Process Lifecycle Management:** Use Tauri's "sidecar" feature to bundle the compiled Python backend (e.g., via PyInstaller) as an executable.
  - Spawn the backend sidecar when the frontend initializes.
  - Intercept the application close event to send graceful shutdown signals and ruthlessly kill the sidecar child processes if they do not terminate, ensuring zero orphaned processes.

#### Optional Docker (Standalone Mode)
- **Technology:** Docker, Docker Compose.
- **Responsibilities:**
  - Allow users to deploy the backend and database on a home server (e.g., NAS or Raspberry Pi).
  - The frontend can be configured to point to a remote backend IP instead of spawning a local sidecar.

## 3. Core App Views

### 1. Discover / VOD-Style View
- **Concept:** A Netflix-style interface for live TV.
- **Features:**
  - Horizontal scrolling rows/categories (e.g., "Trending News", "Sports", "Movies").
  - Hero banner highlighting a currently popular live event or channel.
  - Rows for "Recently Watched" and "Favorites".

### 2. TV Guide Grid (EPG)
- **Concept:** Traditional Electronic Program Guide.
- **Features:**
  - Y-axis: Channel names and logos.
  - X-axis: Time slots (horizontal scrolling).
  - Current time indicator line.
  - Clickable program blocks that instantly launch the stream.
  - Lazy-loaded grid to handle thousands of channels without DOM bloat.

### 3. Channel List
- **Concept:** Directory for finding channels manually.
- **Features:**
  - Sidebar with filters (Country, Language, Category, Stream Status).
  - Main view displaying channel cards or list items.
  - Sortable by name or popularity.

### 4. Global Search
- **Concept:** Omnipresent search bar powered by SQLite FTS.
- **Features:**
  - Search across channel names, program titles, descriptions, and categories simultaneously.
  - Instant autocomplete and suggestions.
  - Response time target: < 200ms.

### 5. Video Player
- **Concept:** Robust, native-feeling media player.
- **Features:**
  - HLS playback handling via `video.js`/`hls.js`.
  - Custom UI controls matching the app's rich aesthetic.
  - Fullscreen toggle, volume control, and available subtitle/caption tracks.
  - Graceful error states (e.g., "Stream Offline" or "Geo-blocked") without crashing the app.
  - Direct stream playback—no middleman proxying unless absolutely necessary for CORS bypass (which Tauri typically circumvents).

## 4. Repository Structure (Monorepo)

```txt
iptv-desktop/
├── apps/
│   ├── desktop/                 # Tauri & Next.js Frontend
│   │   ├── public/              # Static assets (logos, icons)
│   │   ├── src/                 # Next.js React components and pages
│   │   │   ├── components/      # UI components (Player, EPG, Search)
│   │   │   ├── hooks/           # Custom React hooks (API fetching)
│   │   │   ├── pages/           # Next.js routes (or app/ directory)
│   │   │   └── styles/          # Tailwind CSS global styles
│   │   ├── src-tauri/           # Rust code for Tauri
│   │   │   ├── src/             # Main Rust entrypoint (process manager)
│   │   │   ├── tauri.conf.json  # Tauri configuration (sidecar setup)
│   │   │   └── Cargo.toml
│   │   ├── next.config.js       # Next.js config (output: 'export')
│   │   ├── package.json
│   │   └── tailwind.config.js
│   └── backend/                 # Python FastAPI Backend
│       ├── app/
│       │   ├── api/             # FastAPI route definitions
│       │   ├── core/            # Config, lifecycle events
│       │   ├── db/              # SQLite setup and session management
│       │   ├── models/          # SQLAlchemy/SQLModel definitions
│       │   ├── services/        # Business logic
│       │   ├── ingestion/       # M3U/XMLTV parsers and background workers
│       │   ├── search/          # SQLite FTS wrappers
│       │   └── main.py          # FastAPI application entrypoint
│       ├── scripts/             # Build scripts (e.g., PyInstaller build.sh)
│       ├── tests/               # Pytest test suite
│       ├── Dockerfile           # For home server deployment
│       ├── docker-compose.yml   # Example standalone setup
│       ├── pyproject.toml       # Poetry/Pipenv dependencies
│       └── requirements.txt
├── docs/
│   ├── PLAN.md                  # This architectural plan
│   ├── API.md                   # REST API documentation
│   └── DATA_MODEL.md            # Database schema documentation
├── package.json                 # Monorepo root package (Turborepo/npm workspaces)
└── README.md                    # Project intro and quickstart
```

## 5. Implementation Roadmap

1. **Phase 1: Foundation & Project Setup**
   - Initialize monorepo structure.
   - Set up Next.js static export project inside Tauri.
   - Set up FastAPI project with basic health check endpoint.
   - Configure Tauri to spawn/kill the Python process using Tauri's sidecar API or shell `Command` API.

2. **Phase 2: Backend Data Ingestion**
   - Define SQLite schema using SQLModel.
   - Implement M3U and XMLTV parsing scripts.
   - Set up SQLite FTS5 for channels and programs.
   - Create API endpoints for channels, EPG, and search.

3. **Phase 3: Frontend UI Development**
   - Build layout and navigation (Tailwind).
   - Implement Channel List with filtering.
   - Integrate HLS video player component.
   - Build Global Search overlay/dropdown connected to backend API.

4. **Phase 4: EPG & VOD Discovery**
   - Implement the virtualized TV Guide Grid component (crucial for performance).
   - Build the Discover view with categorized rows.
   - Ensure seamless interaction between EPG/Discover clicks and the video player.

5. **Phase 5: Refinement & Packaging**
   - Optimize SQLite queries and indices.
   - Build and bundle the Python backend into a standalone executable (PyInstaller) to eliminate user-side Python dependencies.
   - Test application startup and teardown on Windows, macOS, and Linux.
   - Prepare Dockerfile for standalone backend deployment.
