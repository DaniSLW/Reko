# Privacy Policy — Reko

**Last Updated:** December 14, 2026

This Privacy Policy explains what data **Reko** ("the Bot", "we", "us") collects, how it is stored and used, and how server administrators or users can request its deletion.

---

## 1. Data We Collect
Reko is designed with data minimization in mind and only stores identifiers and settings necessary for its modules to function across multiple Discord servers:

* **Server (Guild) Data:**
  * Discord Guild ID (`guildId`)
  * Module toggle states (enabled/disabled) and configuration parameters (e.g., log channel IDs, ticket category IDs, staff role IDs, XP multipliers).
* **User & Member Data (Scoped per Server):**
  * Discord User ID (`userId`)
  * Progression and economy statistics (XP, level, virtual balance, inventory items, daily claim timestamps).
* **Operational & Moderation Records:**
  * Support ticket metadata (ticket ID, creator ID, assigned staff ID, timestamps, and generated transcripts when configured by server admins).
  * Moderation infraction records (target user ID, moderator ID, reason, warning points, and expiration timestamps).

**What We Do NOT Collect:**
* We do **not** permanently log or store general chat message contents outside of active support tickets or explicit server audit-log events configured by server administrators.
* We do **not** collect passwords, email addresses, IP addresses, or payment information.

## 2. How We Use Collected Data
Collected data is used strictly to:
* Execute commands, interactive buttons, modals, and automated moderation rules configured per server.
* Maintain isolated leaderboards, leveling progress, and virtual economy balances per server.
* Prevent spam and abuse via temporary in-memory rate-limiting locks.

## 3. Data Storage & Security
* Persistent data is stored in a secured **MongoDB** database with access restricted exclusively to the Bot's backend services.
* Temporary cache data (such as active cooldowns and server configurations) is held in volatile memory (RAM) to ensure low-latency responses.
* We do **not** sell, rent, trade, or share any user or server data with third parties.

## 4. Data Retention & Deletion Rights
* **Automatic Guild Cleanup:** When Reko is removed (kicked/banned) from a Discord server, associated server configurations and module records are scheduled for removal.
* **Manual Deletion Requests:** Users or server owners may request complete deletion of their stored data (`userId` or `guildId` records) at any time by opening an issue or contacting the developer at [github.com/DaniSLW/Reko](https://github.com/DaniSLW/Reko). Requests are processed within 7 days.

## 5. Changes to This Policy
We may update this Privacy Policy as new modules are introduced to Reko. Continued use of the Bot after updates constitutes acceptance of the revised policy.