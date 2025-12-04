# 💰 Ngerntong-bot (Phantom Blade Zero Economy)

![Project Status](https://img.shields.io/badge/Status-Production%20Ready-success)
![Docker](https://img.shields.io/badge/Docker-Enabled-blue?logo=docker)
![Node.js](https://img.shields.io/badge/Node.js-v20-green?logo=node.js)
![Prisma](https://img.shields.io/badge/ORM-Prisma-white?logo=prisma)

A comprehensive Discord bot system designed for the **Phantom Blade Zero** community. This project includes a point tracking system (Honor), an item redemption shop, and a full-stack web dashboard for administration.

---

## ✨ Features

### 🤖 Economy System (Discord App)
* **Activity Tracking:** Automatically awards "Souls" (points) to active users in chat.
* **Commands:**
    * `!start` - Register a new account with starting capital.
    * `!honor` - Check current accumulated balance.
    * `!shop` - View available rewards in a rich embed interface.
    * `!buy <ID>` - Redeem rewards (automatically deducts points & updates stock).

### 💻 Admin Console (Web Dashboard)
* **Real-time Leaderboard:** View top warriors and their wealth.
* **Item Management:** Add, edit, hide, or delete shop items via a web interface.
* **User Management:** Manually adjust user points (for events or corrections).
* **Data Persistence:** Robust SQLite database managed via Prisma ORM.

---

## 🛠️ Tech Stack

* **Runtime:** Node.js (v20 Alpine)
* **Framework:** Discord.js v14, Express.js
* **Database:** SQLite + Prisma ORM
* **Deployment:** Docker Compose (Microservices Architecture)
* **Frontend:** Vanilla HTML/CSS (Custom Phantom Blade Theme)

---

## 📂 Project Structure

```bash
ngerntong-bot/
├── docker-compose.yml       # Orchestrates Bot + DB + Web Dashboard
├── .env                     # Secrets (Token, DB URL)
├── Dockerfile               # Container definition
├── index.js                 # Bot Client + API Server entry point
├── prisma/                  # Database Schema & Migrations
└── public/                  # Web Dashboard (Frontend Assets)

```

## 🚀 Deployment Guide

### Prerequisites
* Docker & Docker Compose installed
* Git installed

### 1. Installation
Clone the repository to your server or local machine:
```bash
git clone [https://github.com/YourUsername/ngerntong-bot.git](https://github.com/YourUsername/ngerntong-bot.git)
cd ngerntong-bot
```

### 2. Configuration
Create a .env file in the root directory:
```.env
# Discord Bot Token
DISCORD_TOKEN=your_ngerntong_bot_token_here

# Database Configuration
DATABASE_URL="file:./dev.db"
```

### 3. Run with Docker
Launch the entire system with a single command:
```bash
docker compose up -d --build
```

### 4. Verification
* **Discord Bot:** Type !start in your server.
* **Admin Console:** Visit http://localhost:3001 (or your VPS IP).

---

### 📝 License
This project is open-source and available under the MIT License.
