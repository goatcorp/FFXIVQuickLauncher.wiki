### Get a Discord Bot Token
(Taken shamelessly from https://thomlom.dev/create-a-discord-bot-under-15-minutes/)

If you already have a bot in a server, feel free to skip down to [Linking XIV Launcher and your bot](https://github.com/goaaats/FFXIVQuickLauncher/wiki/How-to-set-up-a-discord-bot#linking-xivlauncher-and-your-bot).

1. Head over to [Discord's developer page](https://discordapp.com/developers/applications/) and click on **Create an application**.

![](https://i.imgur.com/dFoGggU.png)

2. Fill the **NAME** field and choose an avatar if you want. In my case, I chose to name it Tommy the Bot and to make it look like Wall-E. Then click on **Save changes**. You should see a feedback message telling _"All your edits have been carefully recorded."_

![](https://i.imgur.com/iQpOT5x.png)

3. On the left panel, click on **Bot**, then click on **ADD BOT**.

![](https://i.imgur.com/ByqfZRu.png)

4. A popup should appear, click on **Yes, do it!**. Depending on the name of your app, you can see an error message telling you _"Too many users have this username, please try another."_. In that case, choose another name for your app. (I'm sorry for you if one of your fancy names was taken 😏)

![](https://i.imgur.com/h5yWHkM.png)

5. After that, you should see a success message telling you _"A wild bot has appeared!"_.

![](https://i.imgur.com/N85OvgS.png)

6. Below **TOKEN**, click on **COPY**. Voilà! You are now the happy owner of a Discord bot token.

## Add our bot to a server

Now, we are going to add the bot to a server, but for that, we need at least one server. If you don't have yet created a server, here is how to do it (I recommend you to create a test server):

1. After you logged in in Discord, click on the + icon on your servers list:

![](https://i.imgur.com/KAJIukj.png)

2. A popup should appear. Click on **Create a server**.

![](https://i.imgur.com/U19LyX6.png)

3. Fill in the **SERVER NAME** field and choose the **SERVER REGION** depending on your location (the closest, the better).

![](https://i.imgur.com/Kr7m58H.png)

Great. Now we're ready to add our bot to our server:

4. Go back to the developer portal and click on **OAuth2** in the left panel. Under **SCOPES**, select **bot**. Finally, click on **Copy**.

![](https://i.imgur.com/W9Kzd1e.png)

5. Open a new tab and paste in the URL the one you've just copied. Select your server and click on **Authorize**.

![](https://i.imgur.com/hYXsCfO.png)

6. Your bot is added! Go in the Discord app and check for your bot in the list of users.

### Linking XIVLauncher and your bot

1. Copy the token you receive from the discord website, as seen below:

![](https://i.imgur.com/V7NqRno.png)

2. Open **XIVLauncher** and click **Settings** (the gear icon), then the **In-Game** tab and scroll down to **Chat settings**. Paste your token in the **Discord Bot Token** field.

![](https://i.imgur.com/JU5ffvB.png)

## Discord bot settings

### Add chat channel

![](https://i.imgur.com/c7tP9S9.png)

1) The FFXIV chat channel you would like to monitor (Tells, Party Chat, FC, Linkshell 3, etc)

2) Whether you want the bot to send this chat to a user or a server.

3) If server is selected, the server ID. ([You can find out how to get this here](https://github.com/goaaats/FFXIVQuickLauncher/wiki/How-to-get-discord-ids))

4) The channel ID or user ID that you wish to send to. ([You can find out how to get these here](https://github.com/goaaats/FFXIVQuickLauncher/wiki/How-to-get-discord-ids))

### Set Duty Finder/Fate/Retainer Sale notification channel

![](https://i.imgur.com/p4LsivK.png)

1) Whether to send the notifications to a user or a server.

2) If server is selected, the server ID. ([You can find out how to get this here](https://github.com/goaaats/FFXIVQuickLauncher/wiki/How-to-get-discord-ids))

3) The channel ID or user ID that you wish to send to. ([You can find out how to get these here](https://github.com/goaaats/FFXIVQuickLauncher/wiki/How-to-get-discord-ids))
