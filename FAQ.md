### Bot is Banned
**Q**: I get this in my log: `connect_failed_banned: the command failed to execute: connection failed, you are banned`

**A**: You can choose which option fits you better:
- Either set the `b_client_ignore_bans` permission flag for any group where the bot is in.
- Or clear the `QueryConnection::identity` config entry to generate a new identity.  
  **Warning**: if your bot is on a server where he got special permissions or was added in a special group, you will loose those.

### Install translation
**Q**: How to install translation?

**A**: Go [here](https://splamy.de/TS3AudioBot), select right language pack and download. Go to root directory (location where you have TS3AudioBot files) and copy strings.dll there. In `ts3audiobot.toml` set proper language code (according to [ISO_639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)).


### API Missing Context
**Q**: On request I get something like this result:
```json
{
    "ErrorCode": 17,
    "ErrorName": "MissingContext",
    "ErrorMessage": "Command 'CommandPlay' missing execution context 'IPlayerConnection'"
}
```

**A**: This message can have multiple causes.
- The most common problem will be that you need to switch to a bot before you can use a bot specific command.  
For example: `http://localhost:8180/api/bot/use/0/(/play/music.mp3`  
where `0` is the bot id.  
You can list all bots with `!bot list`.

- If the missing module is called `InvokerData` see the next FAQ entry.

- It might also be that the module which you are trying to use is disabled.
This is for e.g. possible with the `HistoryManager`

### API Missing Context InvokerData
**Q**: On request I get this result:
```json
{
"ErrorCode": 17,
"ErrorName": "MissingContext",
"ErrorMessage": "Command 'CommandPlay' missing execution context 'InvokerData'"
}
```

**A**: You need to authenticate the call. See [here in the wiki](https://github.com/Splamy/TS3AudioBot/wiki/WebAPI#authentication) for more information.

### License
**Q**: Is there any tl;dr on the license?

**A**:
This site gives you a quick overview what you can and must do: https://tldrlegal.com/license/open-software-licence-3.0  
If you want a better explanation to a particular section of the license, the author of the license has created a site to explain the reasoning and ideas behind the legal text: https://rosenlaw.com/OSL3.0-explained.htm

### Set the client version
**Q**: How do I set the client version of the bot to (insert version here)?

**A**:
Go to this site and pick the version of your desire: https://github.com/ReSpeak/tsdeclarations/blob/master/Versions.csv  
Go to your bot_XXX.toml config. (Where XXX is the bot template name you are connecting.)  
Now set the triplet you chose:  
```toml
[connect]
client_version = { build = "3.1.10 [Build: 1528537615]", platform = "Windows", sign = "+/BWvueikGg4YkO1v2uuZB5vtJJgUZ5bL8cRfxAstfnCVdro2ja+4a+8rGUzDx8/vvTZOUVD6U95hnWb638MCQ==" }
```
you can also write it the long table notation if you prefer. (The bot might still convert it if he wants to.)
```toml
[connect.client_version]
build = "3.1.10 [Build: 1528537615]"
platform = "Windows"
sign = "+/BWvueikGg4YkO1v2uuZB5vtJJgUZ5bL8cRfxAstfnCVdro2ja+4a+8rGUzDx8/vvTZOUVD6U95hnWb638MCQ=="
```

### Bot is not playing music
**Q**: I type `!play ./musicFile.mp3`, the image and description change, but I cannot hear anything.

**A**: By default, the bot's AudioMode is `whisper`. If you want the bot to play the sound in the room it is in, you have these options:
- Give the bot group a high enough `i_client_whisper_power`.
- Type command `!whisper off` every time after typing `!play` command. 
- Change `audio.send_mode` in your `bot_<name>.toml` to `voice`

### Missing rights
**Q**: I'm getting `You can not execute "play". You are missing the "cmd.play" right.!` when I try to execute a command.

**A**: The bot is very strict what each user can call. In this example we want to call `!play` but this applies for any other command too.  
Create or modify a rule which matches to you. The simplest matcher is by `useruid` so we will use it in this example.  
```toml
[[rule]]
# Add your uid to the matcher.
# You can add multiple uids which this rule should match on.
useruid = [ "VG90YWxseU5vdEZha2U=", "AnotherOnesUid" ]

# The "+" permissions will be added when this rule matches.
"+" = [
    # This is a list of all permissions we want to grant.
    "cmd.play",
    "cmd.some.other.command",
    "cmd.bot.commander.on",
    # You can use wildcards to add an entire command group
    "cmd.whisper.*",
    # Or even root wildcards to add all permissions (be careful with this)
    "*"
]
```
There are a lot of more matcher, you can read about them in our wiki [here](https://github.com/Splamy/TS3AudioBot/wiki/Rights#matcher).
Or take a look at the [rights documentations](https://github.com/Splamy/TS3AudioBot/wiki/Rights) in general.

### Text responses
**Q**: Where do I find string xzy?

**A**: All strings are in the [TS3AudioBot/Localization/strings.resx](https://github.com/Splamy/TS3AudioBot/blob/master/TS3AudioBot/Localization/strings.resx) file. You need to recompile the project for changes to take effect.

&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
[padding]