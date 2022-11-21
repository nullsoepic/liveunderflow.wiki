### Please read through this carefully if you do not understand something in the [config.json](https://github.com/nullsoepic/liveunderflow/blob/main/config.example.json) file.

* Token ~ `"token": "your.bot.token"` - Its pretty self explanatory, the token of the bot application you have created on https://discord.dev/
* Dev ~ `"dev": "your-id"` - Developer ID, it's just your id, needed for the /reload command - [How to get](#dev-id)
* Name ~ `"name": "LiveUnderflow"` - The name of the bot, not important, only used in one command
* IPS:
* > Main ~ `"main": "main-ip"` - The ip of the main server
* > N00b ~ `"n00b": "noob-proxy-ip"` - The ip of the noob bot proxy
* Guild:
* > ID ~ `"id": "guild-id"` - Id of the guild(server) the bot will run in - [How to get](#guild-id)
* > Channels: - [How to get IDS](#channel-id)
* > > Log Channel ~ `"logchan": "log-channel-id"` - Channel id for logging accepted applications & vouches
* > > App Category ~ `"appcat": "application-category-id"` - Category id for applications
* > > Status Channel ~ `"statchan": "status-voice-channel-id"` - Voice Channel id for main server status
* > Roles: - [How to get IDS](#role-id)
* > > RWX ~ `"rwx": "moderator-role-id"` - Moderator role ID
* > > RW ~ `"rw": "solutions-role-id"` - RW Role id ~ Solutions role / used for `apply` and `vouch`
* Auto Data:
* > Delay ~ `"delay": 30` - How often to update the server status / used for `vc status` and `bot status`
* Cooldown:
* > Enabled ~ `"enabled": true` - Should the /check command cooldown be enabled?
* > Time ~ `"time": 180` - Time in seconds for the delay
* Filter ~ `"filter": ["bannedword1", "1.1.1.1"]` - Array of words which should be blocked

# Dev Mode

How to enable developer mode:

![image](https://user-images.githubusercontent.com/83729285/203050605-90236f08-1df5-4ead-92fe-dcebb4d8e962.png)

![image](https://user-images.githubusercontent.com/83729285/203050763-8ab7ae33-b8f0-44ec-98a6-34aa61566cc6.png)

![image](https://user-images.githubusercontent.com/83729285/203050831-60c2617c-0c51-4b38-b263-fa78730ec3fc.png)


# Guild ID
Make sure [Developer mode](#dev-mode) is enabled, then rightclick on the server icon

![image](https://user-images.githubusercontent.com/83729285/203051597-47a49cdd-ee38-46bd-9466-950d54ac617d.png)

# Channel ID
Make sure [Developer mode](#dev-mode) is enabled, then rightclick on the channel

![image](https://user-images.githubusercontent.com/83729285/203052012-18c8603c-9918-467c-974e-a77bf4b27581.png)

# Role ID
Make sure [Developer mode](#dev-mode) is enabled, then rightclick on the role in the Roles menu or on a user's profile

![image](https://user-images.githubusercontent.com/83729285/203052236-8248cfc2-3b40-48b1-aca2-a111fc83a186.png)



