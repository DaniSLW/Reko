<h2 align="center">Reko - Modular Discord Bot</h2>
<p align="center">
  <img src="https://img.shields.io/badge/license-All%20Rights%20Reserved-red?style=for-the-badge" /> 
  <img src="https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Discord.js-v14-5865F2?style=for-the-badge&logo=discord&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white" /> 
  <img src="https://img.shields.io/badge/status-Active-success?style=for-the-badge" />
</p>

<p align="center">Made on 🟢 December 15, 2026</p>

---

## 🖼 Project Preview

<p align="center">
  <img src="Reko-bot/assets/reko-banner.jpeg" width="700" />
</p>

*A proprietary modular Discord bot engine engineered for scalability, clean server configuration, and dual-layer audit logging.*

---

## 🧠 Project Details

This project represents a **Modular Discord Bot Engine**, designed as a scalable and proprietary community management system with a clean administrative flow.

It focuses on plug-and-play module architecture, persistent cloud configuration, and transparent server monitoring through a modern Discord UI.

---

### 🤖 Overview

- Modular architecture with **plug-and-play feature loading** (`src/modules/`)
- Interactive `/settings` panel to **enable or disable modules per server**
- Dual-layer audit logging system tracking **chat messages, slash commands, and guild events**
- Custom dark-navy & cyan HUD banners integrated directly into module embeds

---

### 📦 Bot Modules

#### ⚙️ Core & Settings (`core-settings`)
<p align="center">
  <img src="Reko-bot/assets/reko-settings.jpeg" width="600" />
</p>

- Interactive `/settings` control panel powered by Discord Select Menus and Buttons
- Per-guild module toggling and parameter configuration synced with **MongoDB Atlas**
- In-memory guild configuration cache with automatic invalidation when the bot leaves a server

---

#### 📊 Dual-Layer Audit Logging (`logging`)
<p align="center">
  <img src="Reko-bot/assets/reko-logging.jpeg" width="600" />
</p>

- Automatically records **chat messages** (create, edit, delete), **slash commands** (executor, channel, options), and **server events** (member join/leave, bans, voice activity, channel updates)
- Writes real-time human-readable `.log` streams (`chat.log`, `commands.log`, `events.log`) per guild under `Logs/<guildId>/`
- Mirrors structured audit records to MongoDB Atlas with a built-in **30-day TTL auto-cleanup index**

---

#### 🎫 Support Tickets (`tickets`)
<p align="center">
  <img src="Reko-bot/assets/reko-tickets.jpeg" width="600" />
</p>

- Panel-based ticket creation system for structured user support
- Staff claiming, ticket numbering (`ticketCount`), and private channel permission handling
- Automatic conversation transcripts saved upon ticket closure

---

#### 🛡️ Moderation & Security (`moderation`)
<p align="center">
  <img src="Reko-bot/assets/reko-moderation.jpeg" width="600" />
</p>

- Configurable **anti-raid threshold** protection and automated security alerts
- Auto-moderation filters and staff punishment commands (warn, mute, kick, ban)
- Integrated security logging for full moderation accountability

---

#### 📈 Leveling & Economy (`leveling` & `economy`)
<p align="center">
  <img src="Reko-bot/assets/reko-leveling.jpeg" width="600" />
</p>

- **Leveling**: Activity-based XP progression, customizable XP multipliers, and ignored channel lists
- **Economy**: Virtual server currency, configurable daily rewards (`dailyAmount`), and member balances

---

### 🛠️ Technologies Used

- 🔷 TypeScript
- 🤖 Discord.js v14
- 🟢 Node.js (`util.styleText` native CLI styling)
- 🍃 MongoDB Atlas & Mongoose

👉 Architecture, codebase, and custom HUD branding fully designed and owned by **danislw**.

---

## 📄 License

**Proprietary - All Rights Reserved**

Copyright © 2026 **DaniSLW**.  
This project is proprietary software. No permission is granted to copy, modify, distribute, host, or use any part of the source code, architecture, or visual assets without explicit written permission from the author. See the [LICENSE](LICENSE) file for full terms.

---

<p align="center">
Designed and engineered as a proprietary Discord bot platform.
</p>
