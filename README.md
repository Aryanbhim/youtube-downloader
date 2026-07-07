# Tubedrop 🚀

Tubedrop is a premium, self-hosted web application and local desktop server built to make downloading YouTube videos and extracting high-quality audio formats effortless, reliable, and private. 

Running entirely on `localhost`, Tubedrop serves a sleek web interface that communicates with a local FastAPI backend to manage and run download operations.

---

## User Interface Screenshots

### 1. Home Dashboard
The home page lets you analyze any YouTube URL, view video formats/qualities, and manage download progress.
![Tubedrop Home Dashboard](screenshots/homepage.png)

### 2. Settings & Connection Manager (Light Mode)
Configure download directories and manage connection credentials (like browser cookies) to bypass YouTube bot detection.
![Tubedrop Settings Manager Light Mode](screenshots/settings.png)

### 3. Settings & Connection Manager (Dark Mode)
Sleek, eye-friendly dark mode interface that respects system settings or can be toggled manually.
![Tubedrop Settings Manager Dark Mode](screenshots/darkmode.png)

---

## What is Tubedrop About?

Tubedrop provides a local-first interface that combines the power of open-source CLI media utilities (like `yt-dlp` and `FFmpeg`) with a polished, modern React single-page application.

### Key Capabilities:
* **Rich Resolution Options**: Download videos in resolutions ranging from 360p up to full 4K (Ultra HD).
* **Multi-Format Audio Extraction**: Extract and convert audio tracks directly to high-fidelity formats like MP3, WAV, M4A, AAC, and Opus.
* **Auto-Resilient Downloading**: Features built-in retries, speed indicators, ETAs, and automatic progress updates.
* **Smart Browser Cookie Import**: Bypass aggressive YouTube bot detection challenges (like HTTP 429 errors or *"Sign in to confirm you're not a bot"*) with a single click.

---

## Quick Start Guide

### 1. Download & Extract
* Download the **`Tubedrop.zip`** package from the main branch of this repository.
* **Important**: Make sure to **fully extract** the ZIP package to a folder on your system before launching. Do not run it from inside the ZIP explorer.

### 2. Run the Application
* In the extracted folder, double-click **`Start Tubedrop.bat`** (or execute `Tubedrop.exe`).
* The startup script will initialize the local server and automatically open the application in your browser:
  👉 **`http://localhost:8420/`**

---

## Bypassing "Could not extract video metadata"

If you encounter rate-limiting errors or a bot-confirmation requirement from YouTube, you can easily bypass this using Tubedrop's cookie importer:

1. Open **Settings** from the sidebar.
2. Find the **YouTube Connection (Cookies)** section.
3. Select the browser you are logged into YouTube with (e.g., *Google Chrome*, *Firefox*, *Microsoft Edge*, *Brave*, *Opera*, *Safari*, *Vivaldi*).
4. Click **Save**.

The local Tubedrop backend will securely import cookies from your active browser session to authenticate requests, allowing you to bypass the block.

---

## Architecture & Tech Stack
* **Frontend**: React, TypeScript, Tailwind CSS, Vite, Radix UI (Lucide Icons)
* **Backend**: Python 3, FastAPI, SQLite (persistence), SQLAlchemy, Uvicorn
* **Core Engines**: yt-dlp (standalone build), FFmpeg / FFprobe
