# ⚡ DevPilot

> macOS menu bar app to manage React / Vite / Next.js dev servers with PM2.

![macOS](https://img.shields.io/badge/macOS-13%2B-black?logo=apple)
![PM2](https://img.shields.io/badge/PM2-required-blue)
![License](https://img.shields.io/badge/license-free-green)

---

## 📥 Download

👉 **[Download latest version →](../../releases/latest)**

Unzip → drag `DevPilot.app` to `/Applications` → done.

---

## First launch

macOS will block an unnotarized app. Fix in one step:

**Right-click** `DevPilot.app` → **Open** → **Open**

*(Only needed once)*

---

## Requirements

| | Install |
|---|---|
| macOS 13+ | — |
| Node.js + npm | [nodejs.org](https://nodejs.org) |
| PM2 | `npm install -g pm2` |

---

## Setup (30 seconds)

1. Click **⚡** in your menu bar
2. Click **⚙** gear icon
3. **+ Add Directory** → select your projects folder
4. **Auto-Detect** Node path → ✅ npm ✅ pm2
5. **Done** → your projects appear instantly

---

## Features

- 🟢 Start / 🔴 Stop any project with one click
- 📊 Live status: online · errored · stopped (updates every 3s)
- ⚡ Vite · Next.js · React auto-detected from `package.json`
- 📂 Multiple project directories
- 📋 PM2 Logs & Describe in Terminal
- 🌐 Open in Browser / VS Code shortcuts
- ⚙️ Fully configurable — no code editing needed

---

*Built with SwiftUI + PM2*
