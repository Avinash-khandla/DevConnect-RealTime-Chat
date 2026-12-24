# DevConnect — Real-Time Developer Chat Platform

[![Live Website](https://img.shields.io/badge/Live%20Demo-Vercel-0ea5e9?style=for-the-badge)](https://devconnect-realtime-chat.vercel.app/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Avinash%20Khandla-0f172a?style=for-the-badge)](https://avinash-khandla.vercel.app/)

> **Live Website:** https://devconnect-realtime-chat.vercel.app/  
> **Author Portfolio:** https://avinash-khandla.vercel.app/  
> **Showcase Repository:** This public repository showcases the live DevConnect application, its real-time architecture, and verified UI screenshots. *(Full source code is maintained in a private repository.)*

---

## Overview

**DevConnect** is a real-time developer collaboration platform where engineers communicate across topic channels and direct messages, track live online presence, and exchange syntax-highlighted code snippets without refreshing the browser.

## Key Features

- **Real-Time Messaging (Socket.io)**: Instant message delivery, live typing indicators, unread message counters, join/leave channel system events, and connection status indicators.
- **Public/Private Channels & Direct Messages**: Create channels, browse and join public channels, enforce invite-only access on private channels, and open 1-on-1 direct message threads.
- **Syntax-Highlighted Code Snippet Sharing**: Dedicated snippet composer supporting **JavaScript, Python, Java, C, SQL, TypeScript, JSON, and Bash** rendered with `highlight.js` and a one-click copy button (read-only formatting without server-side code execution).
- **Authentication & Authorization**: JWT verification on both REST endpoints and Socket.io WebSocket handshakes, `bcrypt` password hashing, channel membership validation, and author-only message deletion.
- **Persistent History & Search**: Messages and unread timestamps persist in PostgreSQL with full message search across channels and direct conversations.
- **Developer-Focused UI**: Three-column desktop workspace (channels/DMs, message feed, online/offline member list & channel info) with dark primary theme, light mode option, and mobile slide-over drawers.

## Technology Stack

- **Frontend**: React 19, Vite, React Router DOM, `socket.io-client`, `highlight.js`, Lucide React, CSS3 (hosted on **Vercel**)
- **Backend**: Node.js, Express.js, Socket.io 4.8, Zod validation, `bcrypt`, `jsonwebtoken`, `helmet`, `cors`, `express-rate-limit` (hosted on **Render**)
- **Database**: PostgreSQL with Prisma ORM (hosted on **Neon**)

## Architecture Summary

```text
User Browsers (HTTPS + WSS)
   │
   ▼
Vercel CDN — React + Vite + Socket.io Client (https://devconnect-realtime-chat.vercel.app/)
   │  REST History/Auth + Persistent Socket.io WebSockets
   ▼
Render Web Service — Express + Socket.io Server (Shared HTTP Server)
   │  JWT Handshake Auth + Room Membership Checks + Prisma ORM (SSL)
   ▼
Neon Serverless PostgreSQL (users, channels, memberships, DMs, messages)
```

1. **Unified Auth & WebSocket Layer**: Express and Socket.io share one Node HTTP server. Every WebSocket connection verifies its JWT inside `io.use()` before joining authorized `channel:<id>` and `dm:<id>` rooms.
2. **Persistence Before Broadcast**: Incoming text and code messages are validated with Zod, saved in PostgreSQL via Prisma, and then broadcast to room members in real time via `io.to(room).emit('message:new', message)`.
3. **Database Design**: Six relational tables (`users`, `channels`, `channel_memberships`, `direct_conversations`, `direct_participants`, `messages`) track `lastReadAt` timestamps for accurate unread counts across devices.

---

## Screenshots

### Landing Page
![DevConnect Landing Page](./screenshots/01-landing.png)

### Real-Time Workspace (Dark & Light Themes)
![DevConnect Workspace Dark Theme](./screenshots/02-workspace-dark.png)
![DevConnect Workspace Light Theme](./screenshots/03-workspace-light.png)

### Direct Messages & Mobile Responsive View
![DevConnect Direct Messages](./screenshots/04-direct-message.png)
![DevConnect Mobile Workspace](./screenshots/05-mobile-workspace.png)

---

## Links

- **Live Application:** https://devconnect-realtime-chat.vercel.app/
- **Developer Portfolio:** https://avinash-khandla.vercel.app/
- **GitHub Profile:** https://github.com/Avinash-khandla
