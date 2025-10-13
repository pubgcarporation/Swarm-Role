# Swarm-Role
Automate your Gensyn Swarm role verification with a Telegram bot! This guide helps you set up and link your Telegram with Gensyn’s Discord to claim your Swarm Role easily.

# Install gSwarm
```
# Install Go:
sudo rm -rf /usr/local/go
curl -L https://go.dev/dl/go1.22.4.linux-amd64.tar.gz | sudo tar -xzf - -C /usr/local
echo 'export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin' >> $HOME/.bash_profile
echo 'export PATH=$PATH:$(go env GOPATH)/bin' >> $HOME/.bash_profile
source .bash_profile
go version
```

# Install Go
```
go install github.com/Deep-Commit/gswarm/cmd/gswarm@latest
```
--- 
## Get a BOT token on Telegram from @BotFather

## Chat with your bot, Random texts

##  Get CHAT ID > In Your Browser Run 👇 ( Replace <BOT_TOKEN> with your actual token from @BotFather
```
https://api.telegram.org/bot<BOT_TOKEN>/getUpdates
```

## Copy The Chat ID to Notepad also get Your EOA address from https://dashboard.gensyn.ai/

# Run Bot paste Details respectively
```
gswarm
```
---
# Final Step to Get Role is to Get ROLE 😒
### Link TG with DC

⚡Go to Gensyn Discord in #|swarm-link channel
⚡Type /link-telegram, Copy the Code you get
⚡Go to your TG bot, Type /verify <your_code> (replace <your_code> with the actual code you copied from discord)

DONE ✅

# 📍 Twitter: https://x.com/herepubg1


