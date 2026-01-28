Moltbot: The Self-Hosted AI Digital Employee

A new tool is capturing attention: Moltbot (formerly Clawdbot). It's an open-source, self-hosted AI agent with superpowers.

Unlike most AI agents that simply provide details or explanations, Moltbot is a digital employee that lives on your server, remembers your preferences across apps, and operates even when you're offline.

Key Differences

Runs Locally: Always-on using a Mac Mini, AWS Free Tier, or even an old laptop.

Deep Connectivity: Connects to Telegram, WhatsApp, Discord, Notion, Slack, iMessage, and more.

LLM Agnostic: Connect to any major LLM provider, including free or self-hosted models.

Persistent Memory: Automatically creates and saves memory to understand your long-term goals.

Real-World Impact

Within an hour of setup, users have reported Moltbot:

Building task-tracking Kanban boards.

Making phone reservations.

Planning its own server migration.

These actions are possible due to its persistent memory, unrestricted system access, and autonomous decision-making.

📋 Full Technical Checklist

[ ] Sign up for AWS Free Tier.

[ ] Launch Ubuntu EC2 instance (t3.small recommended).

[ ] SSH into your instance.

[ ] Install Node.js 22+ via NodeSource.

[ ] Install Moltbot via the automated curl script.

[ ] Get an API key (Anthropic, OpenAI, or MiniMax).

[ ] Run the Setup Wizard to connect your first channel.

[ ] Approve pairing for access via your chosen channel.

[ ] Verify the Background Service (Port 18789).

[ ] Send a test message.

[ ] Set up automated backups via Git and Cron.

[ ] Enable Skills (Google Workspace, etc.).

Before You Start

AWS Account: Sign up here.

SSH Client: Mac, Windows (PowerShell), or Linux.

API Key: Anthropic (Claude), OpenAI, or MiniMax.

Time: 15-20 minutes.

Recommended: A phone with WhatsApp, Telegram, or Discord for testing.

🚀 Step 1: Launch Your AWS EC2 Instance

Log in to the AWS Console.

Navigate to EC2 > Launch Instance.

Name: "Moltbot-Server".

AMI: Search for "Ubuntu Server 22.04 LTS" (Free Tier eligible).

Instance Type: Select t3.micro or t3.small (t3.small is recommended for better performance).

Key Pair: Create a new RSA key pair named "moltbot-key" and download the .pem file.

Network Settings: Allow SSH (port 22) from "My IP".

Storage: 8GB (Default).

Launch and note your Public IPv4 address.

🔑 Step 2: Connect via SSH

Open your terminal and navigate to your .pem file folder.

A. Set File Permissions

Mac/Linux:

chmod 400 moltbot-key.pem


Windows (PowerShell):

icacls.exe .\moltbot-key.pem /reset
icacls.exe .\moltbot-key.pem /inheritance:r /grant:r "$($env:username):(R)"


B. Connect to Server

ssh -i "moltbot-key.pem" ubuntu@<your-AWS-public-ip>


Pro-tip: Managing Memory (For t3.micro users)

If you are using a 1GB RAM instance, create a Swap file to prevent crashes:

sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab


🛠️ Step 3: Install Node.js and Moltbot

Run these commands in order:

3a. Update Packages

sudo apt update && sudo apt upgrade -y


3b. Install Node.js 22

curl -fsSL [https://deb.nodesource.com/setup_22.x](https://deb.nodesource.com/setup_22.x) | sudo -E bash -
sudo apt-get install -y nodejs
# Verify with: node --version


3c. Install Moltbot

curl -fsSL [https://molt.bot/install.sh](https://molt.bot/install.sh) | bash
# Alternatively: npm install -g moltbot


3d. Model Selection

Everyday tasks: MiniMax M2.1 ($10/mo Starter plan).

Complex tasks: Anthropic Claude 3.5 Sonnet or Opus 4.5 recommended for long-context strength.

💬 Step 4: Connect Your First Channel

"Pairing" is the owner approval step.

Telegram: Search for @BotFather, create a /newbot, and get the token.

Approve in terminal: moltbot pairing approve telegram <CODE>

WhatsApp: When prompted, a QR code will appear in your terminal. Scan it using WhatsApp > Settings > Linked Devices.

Discord: Create an app at the Discord Developer Portal, get the Bot Token, and use the OAuth2 URL to invite it.

🧩 Step 5: Configure Skills and Hooks

Moltbot comes with built-in skills (GitHub, Notion, Slack, Weather). You can add more like spotify-player or openai-image-gen.

Recommended Hooks:

session-memory: Saves context automatically.

boot-md: Runs BOOT.md on startup.

command-logger: Logs events for auditing.

The installer automatically configures Systemd Lingering to keep the bot running after you log out.

🐣 Step 6: "Hatch" Your Bot

Hatch in TUI (Recommended): Type moltbot hatch. This launches the terminal interface immediately. It will send a "Wake up, my friend!" message to start the session.

Web Dashboard: Accessible at http://<YOUR-IP>:18789.

Ensure Port 18789 is open in your AWS Security Group (Custom TCP).

Use the full URL with the ?token=... provided in the terminal for security.

💾 Step 7: Automated Backups (Highly Recommended)

Create a private GitHub repo to store your moltbot.json and MEMORY.md.

7a. Setup Script

Create ~/backup_moltbot.sh:

#!/bin/bash
cd ~/moltbot-backup
# Sync latest data
cp ~/.moltbot/moltbot.json ./moltbot.json 2>/dev/null || cp ~/.clawdbot/clawdbot.json ./moltbot.json
cp ~/molt/MEMORY.md ./MEMORY.md 2>/dev/null || cp ~/clawd/MEMORY.md ./MEMORY.md

# Push to GitHub
git add .
git commit -m "Automated backup"
git push origin main

# Cleanup old session logs (>7 days)
[ -d ~/.moltbot/agents/main/sessions/ ] && find ~/.moltbot/agents/main/sessions/ -name "*.json" -type f -mtime +7 -delete


7b. Schedule with Cron

Run crontab -e and add this line to backup every day at 3 AM:

0 3 * * * /home/ubuntu/backup_moltbot.sh >> /home/ubuntu/backup.log 2>&1


📧 Step 8: Configure Google Workspace (Gmail, Calendar, Drive)

Google Cloud Console: Create a project named "Moltbot".

APIs: Enable Gmail API, Google Drive API, and Google Calendar API.

OAuth Consent: Set to "External" and add your email as a Test User.

Credentials: Create "OAuth client ID" (Desktop app).

Download JSON: Save as client_secret.json.

Transfer to Server:

scp -i "moltbot-key.pem" client_secret.json ubuntu@<your-public-ip>:~/


Activate: Tell Moltbot: "I have uploaded client_secret.json, please configure my Google Workspace skills."

What's Next?

Teach it: Tell the bot about your preferences so it populates its memory.

Voice: Add Elevenlabs keys to make it talk to you!

Expand: Ask it to "get skills" whenever you need new functionality.