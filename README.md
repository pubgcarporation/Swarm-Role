# 🐝 Gensyn Swarm Role Automation

Automate your Gensyn Swarm role verification using a Telegram bot! This comprehensive guide walks you through setting up a bot and linking it with Gensyn's Discord to claim your Swarm Role effortlessly.

---

## 📋 Prerequisites

Before you begin, ensure you have:
- A Telegram account
- Access to Gensyn Discord server
- A Linux environment with sudo privileges

---

## 🚀 Installation Process

### Step 1: Install Go Programming Language

First, we need to install Go (version 1.22.4). Run the following commands in your terminal:

```bash
# Remove any existing Go installation
sudo rm -rf /usr/local/go

# Download and extract Go
curl -L https://go.dev/dl/go1.22.4.linux-amd64.tar.gz | sudo tar -xzf - -C /usr/local

# Add Go to your PATH
echo 'export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin' >> $HOME/.bash_profile
echo 'export PATH=$PATH:$(go env GOPATH)/bin' >> $HOME/.bash_profile

# Apply the changes
source .bash_profile

# Verify installation
go version
```

You should see output showing Go version 1.22.4.

### Step 2: Install gSwarm

Once Go is installed, install the gSwarm tool:

```bash
go install github.com/Deep-Commit/gswarm/cmd/gswarm@latest
```

---

## 🤖 Telegram Bot Setup

### Step 3: Create Your Bot

1. Open Telegram and search for `@BotFather`
2. Start a chat and send `/newbot`
3. Follow the prompts to name your bot
4. **Save the bot token** you receive - you'll need this later

### Step 4: Initialize Your Bot

1. Find your newly created bot in Telegram
2. Start a conversation with it
3. Send any random message (e.g., "Hello")

### Step 5: Get Your Chat ID

1. Open your web browser
2. Navigate to the following URL (replace `<BOT_TOKEN>` with your actual token):

```
https://api.telegram.org/bot<BOT_TOKEN>/getUpdates
```

3. Look for the `"chat":{"id":` field in the response
4. **Copy your Chat ID** and save it to a notepad

### Step 6: Get Your EOA Address

Visit [Gensyn Dashboard](https://dashboard.gensyn.ai/) and copy your EOA (Externally Owned Account) address.

---

## ⚙️ Running the Bot

### Step 7: Launch gSwarm

Execute the following command in your terminal:

```bash
gswarm
```

When prompted, enter:
- Your **Bot Token** (from Step 3)
- Your **Chat ID** (from Step 5)
- Your **EOA Address** (from Step 6)

---

## 🔗 Link Telegram with Discord

### Step 8: Get Your Verification Code

1. Open Gensyn Discord server
2. Navigate to the `#swarm-link` channel
3. Type `/link-telegram` and press Enter
4. **Copy the verification code** you receive

### Step 9: Complete Verification

1. Go back to your Telegram bot
2. Send the following message (replace `<your_code>` with the code from Discord):

```
/verify <your_code>
```

3. Wait for confirmation

---

## ✅ Success!

Congratulations! You've successfully linked your Telegram bot with Gensyn Discord and claimed your Swarm Role.

---

## 📱 Connect & Support

**Follow for updates:** [@herepubg1](https://x.com/herepubg1)

---

## 🆘 Troubleshooting

**Bot not responding?**
- Verify your bot token is correct
- Ensure you've sent at least one message to your bot
- Check that your Chat ID matches the one from getUpdates

**gSwarm command not found?**
- Verify Go is properly installed: `go version`
- Check your PATH includes Go binaries: `echo $PATH`
- Try restarting your terminal or running `source ~/.bash_profile`

**Verification failed on Discord?**
- Ensure you copied the complete verification code
- Make sure there are no extra spaces in your command
- Try generating a new code with `/link-telegram`

---

*Made with 🐝 for the Gensyn Swarm community*
