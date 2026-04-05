Canvas Premium Moderation Bot - Render Ready Package

Included:
- bot.py
- render_start.py
- render.yaml
- requirements.txt
- config.json
- .env.example

Why render_start.py exists:
- Render free supports free WEB services.
- Discord bots are not ideal on free web services, so this package starts a tiny HTTP server for Render health checks and then starts the bot.

Before deploy:
1. Replace owner_id in config.json with your Discord user ID.
2. Do NOT upload your real token in .env to GitHub.
3. Add DISCORD_TOKEN in Render environment variables.

Deploy on Render:
Option A - Blueprint:
- Push files to GitHub
- In Render choose New + Blueprint
- Select repo
- Render reads render.yaml automatically

Option B - Manual:
- New + Web Service
- Connect repo
- Runtime: Python
- Build Command: pip install -r requirements.txt
- Start Command: python render_start.py
- Health Check Path: /

Important:
- Render free web services can spin down and are not ideal for production bots.
- This is best for testing or hobby use.
