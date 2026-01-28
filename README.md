A new tool is capturing attention: Moltbot (formerly Clawdbot). It's an open-source, self-hosted AI agent with superpowers. 



Most AI agents provides you details or explanantions. Moltbot is a digital employee that lives on your server, remembers your preferences across apps, and operates even when you're offline.



So this one is really different:



Runs locally (always-on using a Mac Mini or AWS Free Tier or even your old laptop)



Connects to Telegram, WhatsApp, Discord, Notion, Slack, iMessage and many more



You can connect to any major LLM provider. You can even use free or self hosted ones



Moltbot created and saves memory on its own, so it understands your needs and what you want to achieve



Real Impact I'm Seeing (all just using Slack, WhatsApp, Discord and Telegram): 



Within an hour of setup, users report it building task-tracking kanban boards, making phone reservations, and even planning its own server migration- none of which were pre-programmed. These actions are possible because of its persistent memory, unrestricted system access, and autonomous decision-making.







I've put together a complete guide about how to get started. Let's dive in. 



Full Technical Checklist:



Sign up for AWS Free Tier (if not already)



Launch Ubuntu EC2 instance (t3.small recommended)



SSH into your instance.



Install Node.js 22+ via NodeSource.



Install Moltbot via the automated curl script.



Get API key (Anthropic, OpenAI, or MiniMax).



Run the Setup Wizard to connect your first channel (Telegram/Discord/WhatsApp).



Approve pairing for your access via channel you just configured



Verify the Background Service: The bot "Hatch" process starts the gateway automatically on Port 18789.



Send a Test Message to your bot on your chosen messaging app.



Set up Automated Backups via Git and Cron.



Enable Skills: Activate the tools your agent needs (e.g., Google Workspace - Gmail, Calendar, Drive).

Before You Start: Let's make sure you have everything ready. Required:



An AWS account (Free Tier eligible: sign up at



A computer to SSH from (Mac, Windows, or Linux)



An API key from Anthropic (Claude), OpenAI, or MiniMax



15-20 minutes of focused time



Recommended:



A phone with WhatsApp, Telegram, or Discord for channel testing



Step 1: Sign Up and Launch Your AWS EC2 Instance (Free Tier)



Maximize image

Edit image

Delete image



AWS Plans

Head to console.aws.amazon.com and log in (or sign up).



Go to All services > Under Compute go to EC2 > Launch Instance.



Name it something like "Moltbot-Server".



Under Application and OS Images (AMI): Search for "Ubuntu Server 22.04 LTS" (free tier eligible).



Instance Type: Select t3.micro (free tier-2 vCPU, 1GB RAM) or (free-tier t3.small-2 vCPU, 2GB RAM). I suggest t3.small for more use cases with Moltbot.



Key Pair: Create a new one (RSA), name it "moltbot-key", download the .pem file (keep it safe!).



Network Settings: Create security group: allow SSH (port 22) from "My IP" for security.



Storage: Default 8GB is fine (free tier).



Click Launch Instance. Wait 1 min for it to start.



In EC2 Instances list, note your Public IPv4 address (e.g., 3.123.45.67).



Step 2: Connect to Your Instance via SSH



Open your Terminal (Mac/Linux) or PowerShell (Windows). Navigate to the folder where you saved your .pem file using cd (e.g., cd C:\\Users\\YourName\\Desktop\\Moltbot).



A. Set File Permissions (Crucial)



SSH requires your private key to be "protected" so other users on the computer cannot read it.



chmod 400 moltbot-key.pem

For Windows (PowerShell): Run these two lines to satisfy the SSH security check:



icacls.exe .\\moltbot-key.pem /reset

icacls.exe .\\moltbot-key.pem /inheritance:r /grant:r "$($env:username):(R)"

B. Connect to the Server



Run the following command, replacing <your-public-ip> with the IP address from your AWS console:



ssh -i "moltbot-key.pem" ubuntu@<your-AWS-public-ip>

Type "yes" to accept fingerprint.



You're in! This is your free AWS cloud server.



Pro-tip: Managing Memory (If using t3.micro)



If you chose the t3.micro (1GB RAM), the bot might crash during npm install or when opening a browser. Run these commands to create a "Swap file" (virtual RAM) to prevent crashes:



sudo fallocate -l 2G /swapfile

sudo chmod 600 /swapfile

sudo mkswap /swapfile

sudo swapon /swapfile

echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

Step 3: Install Node.js and Moltbot



Once you are logged into your Ubuntu server, you need to install Node.js 22 (required by Moltbot) and the bot itself. Run these commands in order:



3a. Update packages on your Free server (recommended):



sudo apt update \&\& sudo apt upgrade -y



3b. Install Node.js 22



Ubuntu 22.04 comes with an older version of Node. Use the official NodeSource setup:



curl -fsSL https://deb.nodesource.com/setup\_22.x | sudo -E bash -

sudo apt-get install -y nodejs

Verify: node --version (should show v22.x.x)



Pro Tip: This takes ~2 mins; Node.js powers Moltbot's runtime.



3c. Install Moltbot



Just one command does eveything to install Moltbot



Open your terminal and paste this:



curl -fsSL https://molt.bot/install.sh | bash

Alternatively if you prefer npm:



npm install -g moltbot

Note: Here in the screenshot you would see the name clawdbot because clawdbot had to change its name to Moltbot due to Anthropic (Claude) intervention. I had installed and tested it before this clause raised by Anthropic.



Minimize image

Edit image

Delete image



Clawdbot/Moltbot Starting up

3d. Model to chose:



For everyday tasks use MiniMax M2.1: Go to Account > Coding Plan > Get API Key. Under Starter plan, they cost $10 Monthly, and $100 for yearly plan (for 100 prompts per 5 hours).



As per Moltbot, Anthropic Pro/Max (100/200) + Opus 4.5 recommended for long‑context strength and better prompt‑injection resistance.



3e. Channel Setup (Pick Your Messaging App)



Start with one: Telegram (easiest), Discord, or WhatsApp.



The wizard guides you - follow prompts.



Step 4: Connect Your First Channel



Pairing” is Moltbot’s explicit owner approval step. It is used in two places: DM pairing (who is allowed to talk to the bot), and Node pairing (which devices/nodes are allowed to join the gateway network).



In Telegram, search for search for @BotFather > Type /newbot > follow to get token. You need to approve the pairing by providing your code in the terminal: moltbot pairing approve telegram <CODE>



For WhatsApp, when the wizard prompts for WhatsApp, it will show a QR code in your terminal: Open WhatsApp on your phone > Go to Settings → Linked Devices → Link a Device > Scan the QR code



For Discord, Go to discord.com/developers/applications > Click "New Application" and give it a name > Go to the "Bot" section on the left > Click "Add Bot" and copy the token > Paste the token into the Moltbot wizard > Use the OAuth2 URL generator to invite the bot to your server



Step 5: Configure Skills and Enable hooks



Minimize image

Edit image

Delete image



Clawdbot/Moltbot Skills

As a first time user, you will be prompted that there are some missing skills. Skills for example, Github, mcporter, notion, slack, weather are already installed. You can install other skills such as spotify-player, summarize, nano-banana-pro, openai-image-gen.



You dont need to install everything now. After the setup, just chat with your bot and it would be done !



Enable hook like session-memory to save context to memory when a new command is issued. I recommend doing this now. Hooks are "event-driven" scripts that automate housekeeping tasks without manual intervention.



Other hooks are e.g. boot-md (Run BOOT.md on gateway startup) and command-logger (Log all command events to a centralized audit file).



During the setup on the AWS EC2 instance, Moltbot automatically configures two critical background features to ensure the bot remains stable and reachable:



Systemd Lingering: The installer automatically enables "lingering" for the server user. On Linux, the system typically kills all background processes when a user logs out of their terminal. Lingering tells the server to keep the bot's session alive even after the user disconnects.



Background Gateway Service: It installs a systemd user service. This ensures that the core communication hub of the bot starts automatically and runs as a professional background application.



Step 6: "Hatch" your Bot



You are at the very last step!



6a. Hatch in TUI (Recommended)



What it is: This will launch the Terminal User Interface directly in your current window.



Why choose it: It’s the fastest way to start talking to your bot. It will send a "Wake up, my friend!" message to initialize the session. You can configure your bot's personality and instructions directly here.



6b. Other Options: Accessing the Web Dashboard (Control UI)



What it is: This option provides a URL to access the Control UI, a graphical dashboard used to manage your bot’s sessions, settings, and skills visually.



Accessing from a Remote Server: By default, the installer provides a link using 127.0.0.1:18789 (localhost). Since your bot is running on a remote cloud server, this link will not work directly in your local browser.



To access it, you must:



Replace the Address: Swap 127.0.0.1 with your server’s Public IP Address (e.g.,



Open the Firewall Port: Ensure that Port 18789 is open in your server’s firewall or Security Group settings (Allowing "Custom TCP" traffic for Port 18789).



Use the Token: For security, you should use the full link provided in your terminal which includes your unique ?token=... string.



My Recommendation: Choose "Hatch in TUI". It’s the most satisfying way to finish the install because you’ll see the bot come to life immediately in your terminal.



Thats it, Congratulations. Its done ! Now start interacting with it via your channel (telegram, whatsapp, or discord). 



Step 7: Backups - Optional, but highly recommended



Use Github and create a private repo and sync your config files. Then use a Linux cron job to sync data every night.



But firstly, if you have not enabled hooks, then ask your bot about .MEMORY.md and moltbot.json files



7a. Initialize the Local Repository:



mkdir -p ~/moltbot-backup

cd ~/moltbot-backup

git init

git remote add origin https://github.com/YOUR\_USERNAME/YOUR\_PRIVATE\_REPO.git

git branch -M main

7b. Create the Automation Script



Create a bash script (backup\_moltbot.sh) in your home directory. This script acts as the "Worker" that handles the copy, the push, and the cleanup.



\# From your home directory (~)

cat << 'EOF' > ~/backup\_moltbot.sh

\#!/bin/bash

\# 1. Sync latest data from hidden system folders to backup folder

cd ~/moltbot-backup

\# Sync latest data (Checks both new and legacy folders)

cp ~/.moltbot/moltbot.json ./moltbot.json 2>/dev/null || cp ~/.clawdbot/clawdbot.json ./moltbot.json



\# The "Universal" Memory Copy

cp ~/molt/MEMORY.md ./MEMORY.md 2>/dev/null || cp ~/clawd/MEMORY.md ./MEMORY.md



\# 2. Push to GitHub

git add .

git commit -m "Automated backup"

git push origin main



\# 3. CLEANUP: Delete raw session JSONs older than 7 days 

\# We check BOTH paths to ensure no "Directory not found" errors

\[ -d ~/.moltbot/agents/main/sessions/ ] \&\& find ~/.moltbot/agents/main/sessions/ -name "\*.json" -type f -mtime +7 -delete

\[ -d ~/.clawdbot/agents/main/sessions/ ] \&\& find ~/.clawdbot/agents/main/sessions/ -name "\*.json" -type f -mtime +7 -delete

EOF



\# Make it executable

chmod +x ~/backup\_moltbot.sh

7c. Create the Automation Script



(crontab -l 2>/dev/null; echo "0 3 \* \* \* /home/ubuntu/backup\_moltbot.sh >> /home/ubuntu/backup.log 2>\&1") | crontab -

This will run a cron job every day at 3 AM to push memory to Github



SECURITY FIRST: Always ensure your GitHub repository is PRIVATE



Step 8: How to configure GMAIL, Calendar, and Drive:



Create a Project: Go to Google Cloud Console, click the "Select a Project" dropdown at the top, and click New Project. Name it something like "Moltbot".



Enable APIs: In the search bar at the top, search for and Enable these three individually: Gmail API, Google Drive API, and Google Calendar API



OAuth Consent Screen: Go to APIs \& Services > OAuth consent screen. Choose External (unless you have a Google Workspace organization). Fill in only the required fields (App name, support email, developer email). Crucial: While in "Testing" mode, add your own Gmail address as a Test User.



Now, Create the "Key" (OAuth Client ID)



Go to APIs \& Services > Credentials.



Click Create Credentials -> OAuth client ID.



Application type: Choose Desktop app.



Name it "Moltbot Key" and click Create.



A box will appear. Click Download JSON. Rename this file to client\_secret.json on your computer.



Move the Key to your AWS Server:



\# Run this from YOUR computer's terminal (not inside the AWS SSH session)

scp -i "moltbot-key.pem" client\_secret.json ubuntu@<your-AWS-public-ip>:~/

Now comes the fun part, just prompt your bot that you have configured and provide the location of your JSON file. Then see the magic. It will do everything and would prompt you in case it needs anything, and you are all set !



What's Next?



Teach it about yourself - Tell it about your preferences, so that it keeps on storing things about you in its memory.



Get more skills - Just ask it to get skills, and it will get it. e.g. Provide your Elevenlabs keys and make it talk to you !

