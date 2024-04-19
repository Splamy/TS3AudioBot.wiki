The rights system is your way to permit (or deny) users calling botcommands and much more.

# The Rights File
The rights file is stored in a format called TOML. You can look up the syntax specifications at the [official TOML Repository](https://github.com/toml-lang/toml)

# Rules
Each rule declares what a user can and cannot do.  
A user can match to multiple rules when making a request.

Each rule is build up like that:
```toml
[[rule]]
    # stuff for first rule

[[rule]]
    # stuff for second rule

# ... further rules
```
You can have as many seperate rules as you want this way.

## Declarations
A rule can add and revoke permissions like that:
```toml
[[rule]]
    # permissions added to the "+" attribute are granted
    "+" = ["A", "B"]

    # permissions added to the "-" attribute are revoked when merged with other rules
    "-" = [ "C" ]
```
Note that permissions which are in both, `"+"` and `"-"`, are immediatly overwritten by the `"-"` and therefore revoked.  

You can also have the `"+"` and `"-"` declrarations before the first rule. They are added to the 'top level rule'. This rule will applied to everyone (as long as you dont add a matcher).

## Matcher
A matcher decides when a rule applies to a user.
A rule without any matcher will always apply to each user.
So be careful when creating important rules not to forget to add at least one matcher.  
We recommend you to add declarations you want to give everyone to the top level rule.  
Adding matcher to the top level rule is possible but discouraged as it is the only rule you will not be warned when leaving without matcher.  
You will be warned when you create other rules without matcher.  
Warnings can be ignored, but at your own risk.

Matcher can be declared like `"+"` and `"-"` anywhere in a rule, but preferably at the top.
```toml
[[rule]]
    # example matcher
    groupid = [ 42, 44 ]
    useruid = [ "VG90YWxseU5vdEZha2U=" ]

    "+" = ["A", "B"]
```

All matcher within one rule work like a big OR-Statement. A user can also meet multiple matcher (so it's not exlusive).  
In this example this rule applies when a user is in the server group 42, 44 or has the specified uid.

Currently available matcher are
- `groupid`: matches a server group id
- `useruid`: matches a users uid
- `host`: matches when the requested bot is connected to the specified host address. (Note that this compares the address in the *config*; *not* the final resolved ip.)
- `channelgroupid`: matches a channel group id
- `perm`: matches when user has a certain ts3 permission. This is an expression, so for e.g. you can write "i_client_talk_power>10" when the reqired right has to be higher than 10. Vaild comparators are `>`, `>=`, `<`, `<=`, `=`, `!=`. Boolean permissions can be compared with `true`/`false` or `1`/`0` as you like.
- `visibility`: Matches when a user writes with a given visibility. Possible options are: 
  - `Private` = Direct message with the bot
  - `Channel` = Channel tab message
  - `Server` = Server tab message
- `isapi`: `true` when the call is from the web-api, `false` otherwise.
- `apitoken` matches a specific api token from a user. This only matches when the call is from the web-api.
- `bot` matches when the request goes to a Bot instance with the given template name.

## Nesting Rules
You have seen that multiple matcher in the same rule work like OR, with nested rules you will now get AND-statements

```toml
# first level rule
[[rule]]
    # stuff for first level rule...
    groupid = [ 42, 44 ]
    "+" = ["A", "B"]

    # second level rule
    [[rule.rule]]
        useruid = [ "VG90YWxseU5vdEZha2U=" ]
        "+" = ["C"]
        "-" = ["B"]
```

Ok, there a multiple things happening here.
1. _The new matching order_: The first rule will match when a user is in group 42 or 44.
The second group will additionally match _only_ when the user also has the specified uid.  
1. _Nested permission calculation_: When only the first rule matches permissions are granted just as we already know.
When the second group additionally matches, all its `"-"` declarations will revoke `"+"` declarations of all parent rules in this hierachy.  
In this example the user would be left with "A" and "C".
You can nest rules as deep as you want.

## Merging rules
When a user gets matched two or more rules at a call all those rules will be merged.
This process is pretty straight forward. After all nesting calculations have been done all remaining `"+"` declarations are simply added up.

Example:
```toml
[[rule]]
    "+" = [ "A", "B" ]
    # "-" declarations without parent declaratons are useless

    [[rule.rule]]
        "+" = [ "C", "D" ]
        "-" = [ "A" ]

[[rule]]
    "+" = [ "E" ]

    [[rule.rule]]
        "-" = [ "B" ]
```
Let's assume all rules including their nested rules match.  
The first rule together with its nested rule will result in [ "B", "C", "D" ].  
The second rule will result in [ "E" ]. Note that the `-B` has no effect since there are no `+B` declarations on its parent path.  
Finally all rules will be added and the result is [ "B", "C", "D", "E" ].

# Groups
Groups are a convenient way to group a set of permissions together.

Group names have to start with an `$`. They are declared like this
```toml
["$name"]
    "+" = [ "A" ]
```
Same as rules, groups can also be nested with the same permission calculations as rules.  
Groups must always have a unique name within their scope. The scope is always defined as the current rule the group is defined on or nested deeper.

You can then include groups in other rules or even in other groups with an `include` statement;
```toml
[[rule]]
    include = [ "$name" ]

    "+" = [ "B" ]
```
The calculation order is as following:  
At first the group is calculated completely.  
Then the groups `"+"` is added to the rule.
Then the groups `"-"` is applied over the resulting `"+"`.  
(Same goes for group in group include)

# Rights and the Commandsystem
By default all commands from the bot have their own matching permission automatically generated. This also applies to loaded plugins.
The required permission for each call is `cmd` + `calling path` with dots instead of spaces.
So for e.g. `!rights reload` will require `cmd.rights.reload`

When you want to grant a permission with all its subpermission you can use a `.*`
So for e.g `cmd.api.*` whould match on `cmd.api`, `cmd.api.token`, `cmd.api.nonce`, ...

## Special rights
Additional permissions currently are:
- `ts3ab.admin.volume`: Required to set the volume above the `AudioFramework::maxUserVolume` config value.
- `ts3ab.admin.list`: Required to delete or modify playlist from other users

# Tips 'n Tricks
## Short declaration form
All matcher, includes, "+", "-" have a short form for when you only have one value on the right.
```toml
# So instead of
"+" = [ "A" ]
# you can simply write
"+" = "A"
```

## Reload the File
When you made changes to the rights setup you can reload the configuration with `!rights reload`. No restart needed!

# Examples
*Note*: As everywhere in toml, indentation is completely optional and only added for clarification.

## Example 1
Lets say you want to give a certain user *all* permissions for two specific bot templates (instances)
```toml
# This rule matches when we use the bots with themplate name "default" or "mycoolbot1"
[[rule]]
bot = [ "default", "mycoolbot1" ]

    # This childrule only gets reached when the parent matches.
    [[rule.rule]]
    # This rule self only matches when the requesting user has the given uid
    useruid = "uA0U7t4PBxdJ5TLnarsOHQh4/tY="
    # give him everything!
    "+" = "*"
```

## Example 2
Lets say you want to give all users playing permissions which are in a special servergroup on your server
```toml
# This rule matches when we use any bot which is connected to 'splamy.de'
[[rule]]
host = "splamy.de"

    [[rule.rule]]
    # Match for all users in the server group '6'
    groupid = 6
    # we could also write:
    # groupid = [ 6 ]
    # That way you can add more groups like [ 6, 7, 10, 42, ... ]

    # The permissions for !play and !add
    "+" = [ "cmd.play", "cmd.add" ]
```

## Example 3
Lets say you want to deny all users to use playing commands in private chat so no one can secretly tell the bot to stop.
```toml
[[rule]]
    # This rule matches whenever the chat where the command was recieved is a private chat
    visibility = "Private"
    "-" = [
        "cmd.play", "cmd.pause", "cmd.stop", "cmd.seek",
        "cmd.volume",
        "cmd.history.play", "cmd.history.last", "cmd.list.play",
        "cmd.kickme", # We also don't want the user to kick himself while he is not in the same channel
    ]
```



## All Commands
This was made with ChatGPT, so I can't guarantee it's accurate. Refer to [this !help list](https://github.com/Splamy/TS3AudioBot/blob/4c6be03646d78cdbfe007ecc697596256ec23617/TS3AudioBot/Localization/strings.resx).

| Command            | Description                                                                     | Required Permission     |
|--------------------|---------------------------------------------------------------------------------|--------------------------|
| !add               | Adds a new song to the queue.                                                   | cmd.add                  |
| !api token         | Generates an api token.                                                         | cmd.api.token            |
| !bot commander     | Gets the status of the channel commander mode.                                  | cmd.bot.commander        |
| !bot commander on  | Enables channel commander.                                                      | cmd.bot.commander.on     |
| !bot commander off | Disables channel commander.                                                     | cmd.bot.commander.off    |
| !bot come          | Moves the bot to your channel.                                                   | cmd.bot.come             |
| !bot info          | Gets various information about the bot.                                          | cmd.bot.info             |
| !bot info id       | Gets the id of the current bot.                                                  | cmd.bot.info.id          |
| !bot list          | Gets a list of all active bots.                                                  | cmd.bot.list             |
| !bot move          | Moves the bot to you or a specified channel.                                     | cmd.bot.move             |
| !bot name          | Gives the bot a new name.                                                        | cmd.bot.name             |
| !bot badges        | Set your bot a badge. The badges string starts with 'overwolf=0:badges='         | cmd.bot.badges           |
| !bot setup         | Sets all teamspeak rights for the bot to be fully functional.                     | cmd.bot.setup            |
| !bot use           | Switches the context to the requested bot.                                       | cmd.bot.use              |
| !clear             | Removes all songs from the current playlist.                                     | cmd.clear                |
| !bot disconnect    | Stop this bot instance.                                                          | cmd.bot.disconnect       |
| !eval              | Executes a given command or string                                               | cmd.eval                 |
| !getmy id          | Gets your id.                                                                    | cmd.getmy.id             |
| !getmy uid         | Gets your unique id.                                                             | cmd.getmy.uid            |
| !getmy name        | Gets your nickname.                                                              | cmd.getmy.name           |
| !getmy dbid        | Gets your database id.                                                            | cmd.getmy.dbid           |
| !getmy channel     | Gets your channel id you are currently in.                                       | cmd.getmy.channel        |
| !getmy all         | Gets all information about you.                                                  | cmd.getmy.all            |
| !getuser uid byid | Gets the unique id of a user, searching with his id.                              | cmd.getuser.uid.byid     |
| !getuser name byid| Gets the nickname of a user, searching with his id.                               | cmd.getuser.name.byid    |
| !getuser dbid byid| Gets the database id of a user, searching with his id.                             | cmd.getuser.dbid.byid    |
| !getuser channel byid | Gets the channel id a user is currently in, searching with his id.              | cmd.getuser.channel.byid |
| !getuser all byid | Gets all information about a user, searching with his id.                         | cmd.getuser.all.byid     |
| !getuser id byname | Gets the id of a user, searching with his name.                                   | cmd.getuser.id.byname    |
| !getuser all byname | Gets all information of a user, searching with his name.                         | cmd.getuser.all.byname   |
| !getuser name bydbid | Gets the user name by dbid, searching with his database id.                        | cmd.getuser.name.bydbid  |
| !getuser uid bydbid | Gets the unique id of a user, searching with his database id.                      | cmd.getuser.uid.bydbid   |
| !help              | Shows all commands or detailed help about a specific command.                    | cmd.help                 |
| !history add       | Adds the song with id to the queue.                                              | cmd.history.add          |
| !history clean     | Cleans up the history file for better startup performance.                       | cmd.history.clean        |
| !history delete    | Removes the entry with id from the history.                                      | cmd.history.delete       |
| !history from      | Gets the last count songs from the user with the given user-dbid.                 | cmd.history.from         |
| !history id uint   | Displays all saved informations about the song with id.                           | cmd.history.id.uint      |
| !history id string | Gets the highest next song id.                                                    |                          |
| !history last int  | Gets the last count played songs.                                                | cmd.history.last.int     |
| !history last      | Plays the last song again.                                                        | cmd.history.last         |
| !history play      | Plays the song with id.                                                           | cmd.history.play         |
| !history rename    | Sets the name of the song with id to name.                                        | cmd.history.rename       |
| !history till DateTime | Gets all songs played until date.                                               | cmd.history.till.DateTime|
| !history till string | Any of those descriptors: (hour today                                            |                          |
| !history title     | Gets all songs which title contains string.                                       | cmd.history.title        |
| !json merge        | Allows you to combine multiple JsonResults into one.                              | cmd.json.merge           |
| !kickme            | Guess what?                                                                      | cmd.kickme               |
| !link              | Gets a link to the origin of the current song.                                    | cmd.link                 |
| !list add          | Adds a link to your private playlist from the history by id.                      | cmd.list.add             |
| !list clear        | Clears a playlist.                                                               | cmd.list.clear           |
| !list delete       | Deletes the playlist with the name name. You can only delete playlists which you also have created. Admins can delete every playlist.| cmd.list.delete |
| !list get          | Imports a playlist form an other platform like youtube etc.                       | cmd.list.get             |
| !list item move    | Moves a item in a playlist from to position.                                      | cmd.list.item.move      |
| !list item delete  | Removes the item at index.                                                        | cmd.list.item.delete    |
| !list list         | Displays all available playlists from all users.                                  | cmd.list.list            |
| !list load         | Opens a playlist to be editable for you. This replaces your current worklist with the opened playlist.| cmd.list.load |
| !list merge        | Appends another playlist to yours.                                                | cmd.list.merge           |
| !list name         | Displays the name of the playlist you are currently working on.                   | cmd.list.name            |
| !list play         | Replaces the current freelist with your workinglist and plays from the beginning.| cmd.list.play            |
| !list queue        | Appends your playlist to the freelist.                                            | cmd.list.queue           |
| !list save         | Stores your current workinglist to disk.                                          | cmd.list.save            |
| !list show         | Displays all songs currently in the playlists with the name name.                 | cmd.list.show            |
 !next                | Plays the next song in the playlist.                                                            | cmd.next               |
| !pm                  | Requests a private session with the ServerBot so you can be intimate.                            | cmd.pm                 |
| !parse command       | Displays the AST of the requested command.                                                       | cmd.parse.command      |
| !pause               | Well, pauses the song. Undo with !play.                                                         | cmd.pause              |
| !play                | Automatically tries to decide whether the link is a special resource (like youtube) or a direct resource (like ./hello.mp3) and starts it. | cmd.play               |
| !plugin list         | Lists all found plugins.                                                                        | cmd.plugin.list        |
| !plugin unload       | Unloads a plugin.                                                                               | cmd.plugin.unload      |
| !plugin load         | Unloads a plugin.                                                                               | cmd.plugin.load        |
| !previous            | Plays the previous song in the playlist.                                                        | cmd.previous           |
| !print               | Lets you format multiple parameter to one.                                                       | cmd.print              |
| !quit                | Closes the TS3AudioBot application.                                                             | cmd.quit               |
| !quiz                | Shows the quizmode status.                                                                      | cmd.quiz               |
| !quiz on             | Enable to hide the songnames and let your friends guess the title.                               | cmd.quiz.on            |
| !quiz off            | Disable to show the songnames again.                                                             | cmd.quiz.off           |
| !random              | Gets whether or not to play playlists in random order.                                           | cmd.random             |
| !random on           | Enables random playlist playback.                                                                | cmd.random.on          |
| !random off          | Disables random playlist playback.                                                               | cmd.random.off         |
| !random seed         | Gets the unique seed for a certain playback order.                                               | cmd.random.seed        |
| !random seed string  | Sets the unique seed for a certain playback order.                                               | cmd.random.seed.string |
| !random seed int     | Sets the unique seed for a certain playback order.                                               | cmd.random.seed.int    |
| !repeat              | Gets the current repeat mode.                                                                    | cmd.repeat             |
| !repeat one          | Repeats a single song.                                                                          | cmd.repeat.one         |
| !repeat off          | Disables repeating.                                                                             | cmd.repeat.off         |
| !rights can          | Returns the subset of allowed commands the caller (you) can execute.                             | cmd.rights.can         |
| !rights reload       | Reloads the rights configuration from file.                                                      | cmd.rights.reload      |
| !rng                 | Gets a random number.                                                                           | cmd.rng                |
| !seek                | Jumps to a timemark within the current song.                                                     | cmd.seek               |
| !song                | Tells you the name of the current song.                                                          | cmd.song               |
| !stop                | Stops the current song.                                                                         | cmd.stop               |
| !subscribe           | Lets you hear the music independent from the channel you are in.                                  | cmd.subscribe          |
| !subscribe tempchannel | Adds your current channel to the music playback.                                                 | cmd.subscribe.tempchannel |
| !subscribe channel   | Adds your current channel to the music playback.                                                 | cmd.subscribe.channel  |
| !take                | Take a substring from a string.                                                                  | cmd.take               |
| !unsubscribe         | Only lets you hear the music in active channels again.                                            | cmd.unsubscribe        |
| !unsubscribe channel | Removes your current channel from the music playback.                                             | cmd.unsubscribe.channel |
| !unsubscribe temporary | Clears all temporary targets.                                                                    | cmd.unsubscribe.temporary |
| !version             | Gets the current build version.                                                                  | cmd.version            |
| !volume              | Sets the volume level of the music.                                                              | cmd.volume             |
| !whisper all         | Set how to send music.                                                                           | cmd.whisper.all        |
| !whisper group       | Set a specific teamspeak whisper group.                                                          | cmd.whisper.group      |
| !whisper list        | Set how to send music.                                                                           | cmd.whisper.list       |
| !whisper off         | Enables normal voice mode.                                                                       | cmd.whisper.off        |
| !whisper subscription | Enables default whisper subscription mode.                                                       | cmd.whisper.subscription |
| !xecute              | Evaluates all parameter.                                                                          | cmd.xecute             |
