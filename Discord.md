# Setting up environment variables for Discord
To activate the `/discord` endpoint, you will have to create a Discord application. Here are the steps:

## Steps
### Create a Discord Application + Bot
Head over to https://discord.com/developers/applications and click "New Application". Give it a name, and click "Create".
<br>
Click the "Bot" tab, and click "Add Bot"
<br>
Under Privileged Gateway Intents, enable "PRESENCE INTENT".
<br>
Under "Token", click the "Copy" button. This is your Discord bot token.
<br>
You can now paste it into your .env file:
```
DISCORD_BOT_TOKEN=your_bot_token
```
### Getting your Discord User ID
In your Discord client, head over to the Advanced tab in Settings, and enable "Developer Mode".
<br>
Now, right click your user on any message and click "Copy User ID".
<br>
Then, paste it into your .env file as follows:
```
DISCORD_USER_ID=your_user_id
```

That's it! The `/discord` endpoint should be enabled the next time you restart the server, and should display your current activity and user info.