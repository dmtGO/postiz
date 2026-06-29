# 🚀 Postiz One-Command Setup

**Deploy Postiz (self-hosted social media management platform) with PostgreSQL, Redis, and HTTPS using Docker Compose!**

[![YouTube Tutorial](https://img.shields.io/badge/YouTube-Watch%20Tutorial-red?style=for-the-badge&logo=youtube)](https://youtu.be/apfDHoNQAOo)

## 📹 Watch the Video Tutorial

For a complete step-by-step setup guide, watch my YouTube tutorial:

**[🎥 Self-Host Postiz with Docker Compose (Full Guide)](https://youtu.be/apfDHoNQAOo)**

## 🚀 Quick Start

```bash
git clone https://github.com/softsweb/self-hosted-postiz.git
cd self-hosted-postiz
cp .env.example .env
# edit .env (set DOMAIN, passwords, JWT_SECRET), then:
docker compose up -d
```

That's it!  
Postiz will automatically start along with PostgreSQL and Redis containers.

## ✨ Features

- ✅ **One-command setup** - Instant deployment with Docker Compose  
- ✅ **HTTPS-ready** - Works perfectly with Traefik SSL setup  
- ✅ **Self-contained stack** - Includes PostgreSQL + Redis + Temporal (required by Postiz v2.12+)  
- ✅ **Easily configurable** - Just edit `.env` before starting  
- ✅ **Production-ready** - Persistent volumes for data  

## 📋 Setup Process

1. Clone this repository  
2. Copy and edit your environment variables:
   ```bash
   cp .env.example .env
   ```
3. Start everything:
    ```bash
    docker compose up -d
    ```
Access your app at:
https://your-domain.com

🧩 Environment Variables

| Variable | Description |
|-----------|--------------|
| DOMAIN | Your main domain (e.g. postiz.softs.top) |
| POSTGRES_USER | PostgreSQL username |
| POSTGRES_PASSWORD | PostgreSQL password |
| POSTGRES_DB | PostgreSQL database name |
| JWT_SECRET | Secret key for JWT (generate a strong one) |

Edit these in `.env` before running the stack.

🛠️ Managing Your Setup
```bash
# View running containers
docker compose ps

# View logs
docker compose logs -f

# Restart services
docker compose restart
```

🌐 Works Perfectly With Traefik

If you already set up Traefik using my [Traefik One-Command Setup](https://github.com/softsweb/traefik-setup),  
just ensure your `traefik` network exists and this stack will automatically use it for HTTPS.

🗂️ Directory Structure

self-hosted-postiz/
├── docker-compose.yml
├── dynamicconfig/
│   └── development-sql.yaml   # Temporal dynamic config (required)
├── .env.example
└── README.md

🧠 What Is Postiz?

[Postiz](https://github.com/gitroomhq/postiz) is an open-source social media management platform  
that allows you to schedule, manage, and analyze posts across multiple networks.

👨‍💻 Author

**SoftsWeb**  
🎥 [YouTube Channel](https://youtube.com/@softsweb)  
🌐 [Website](https://softsweb.com)

⭐ If you find this useful, please give it a star on GitHub!  
📺 Don’t forget to watch the [video tutorial](https://youtu.be/apfDHoNQAOo) for a full walkthrough!
