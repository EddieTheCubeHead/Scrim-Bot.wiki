# Introduction

This is the full list of commands for the ScrimBot. The list is last updated in version dev 1.1.0, on the sixth of april 2020.

To avoid confusion, all command text, prefixes, etx. are enclosed in single quotes and the constant part of the command is bolded. Prefix is omitted as the bot supports server-specific prefixes. The default prefix is '**/**' (slash). Required arguments are plain text and possible arguments are indicated with italics. This means that '**help** _command_' signifies the command 'help' having an optional argument that specifies a command to get help from. On the other hand '**winner** team' means the command 'winner' **must** have the winning team specified as an argument. Literal examples start with a slash and are all plain text, as well as being enclosed in double quotes instead of single quotes, for example "/scrim dota"

All command breakdowns follow the same format. Commands are divided into categories and every category has a variable number of commands in it. All categories start with some info about that functionality group of the bot. After that all commands under the category are listed. In the list the command is first written on the header, aliases are on the first line after the header and the whole formatting is the second line after the header. After that all the arguments are broken down and the arguments that take a finite amount of data have all possible variations of the argument listed, along with the most common aliases. A good rule of thumb about aliases in the bot is that everything that doesn't conflict with something else and that has a finite set of arguments has a one-letter alias. Last is a verbal breakdown of the command, its uses, restrictions, fringe cases, etc.

# Setting up and managing scrims

**General information**

The most important part of the bot is the ability to setup scrims, have easy access to info about the amount of participators and create teams effortlessly. To ensure a good, organized experience, scrims can only be created in channels that have a name starting with "scrim", what comes after that is irrelevant. Only one scrim can be in effect per channel and one person can be active in only one scrim. Messages on the channel are automatically deleted when a scrim is in effect. Idle scrims not yet in the 'locked'-phase will be deleted after 20 minutes. Only the person who set up the scrim can edit the scrim. This is to ensure two people do not send conflicting commands and cause unexpected errors. Server admins can however terminate an ongoing scrim, even if someone else created it. The embed also displays relevant information and usually has at least the next command required to proceed in the setup process.

**Joining scrims**

When a scrim is being setup you can easily join players or spectators with reactions. The game controller will add you to the list of players, while the eye will add you to the list of spectators. Note that more players can join than the current game has room for. In this case the list of players is treated as a queue and if the scrim is locked (see 'lock') the excess players who were last to join will simply get deleted from the list. Another point is that the person who set up the scrim does not necessarily need to join it at all, even as a spectator.

**Joining teams**

After a scrim is locked (see 'lock'), the reactions in the scrim change to numbers 1 and 2. If you want to manually arrange teams these can be used to move between teams. It is not possible to move straight from team 1 to team 2 or vice versa, so if you reacted '1' to join team 1 you must first remove that reaction to leave team 1 and only after that react '2' to join team 2. If you are more interested in the more automated ways to make teams see 'teams' and the category 'Integrated matchmaking and statistics'.

**For admins**

If you are a server admin and want to have automated voice channel switching, make sure all channels used for organizing scrims are in separate categories, grouped with two voice channels (one per team) and optionally a spectator channel. When starting a scrim the bot will scan the category the channel is in and if the category has at least two voice channels the teams will be moved to those two channels. As the bot should have admin permissions, you can make these channels locked to prevent accidental joining. If the category has a third channel possible spectators will get moved to that channel. I recommend keeping this channel public. At the moment the bot does not have a security measure for having two or more scrim organizing channels in the same category and so if you are careless with the category organisation two scrims might end up sharing voice channels. This might turn awkward when a Dota team is calling for two enemies being mid, completely ruining a Counter Strike team's round on mirage. The naming of the channels doesn't matter, only the order. The scan will start from the highest channel and move downwards, so the channels should preferably be in the following order:
* Team1 (locked)
* Team2 (locked)
* Spectators (optional, public)

Furthermore I recommend creating a new channel for leaderboard requests as those can easily flood a normal text channel. As scrim organizing channels don't mind sharing categories with other text channels, as long as those channels don't start with 'scrim', you can safely create this channel in the top priority scrim category.

## scrim

Aliases: 's'

Full formatting: '**scrim** game _dont_delete_'

Arguments:
* game - Takes in a game from the integrated list of games. Refer to 'help' to see how you can get all the games and aliases.
* dont_delete - Mainly for development, definitely a placeholder, but if anything at all is given as the second argument, the bot will not automatically delete the scrim even after inactivity. Will be replaced with a more robust system in the future.

The 'scrim' command is the most important functionality of the bot. It setups a scrim of the specified game on the channel it was called on, if the channel fills the requirements and no other scrims are in effect. Note that if the integrated role system is setup on the server, this can also automatically ping all members that have the role corresponding to the spesified game. This behavior can be configured with '/settings ping_created_scrims'. See the 'settings' -category for more information.

## ping

No aliases

Full formatting: '**ping**'

If the server has setup the integrated role system this pings all players that have the role corresponding to the scrim's game. Only usable every 180 seconds in the same channel.

## lock

Aliases: 'l'

Full formatting: '**lock**'

Once the player count of the scrim is high enough, the current players can be locked with this command. It removes the reactions for joining players or spectators, removes excess players and prevents current spectators or players from leaving the scrim. Locked scrims will no longer get automatically terminated when idle.

## teams

Aliases: 't', 'teams'

Full formatting: '**teams** subcommand'

Automated team creation is shared under many subcommands. Should you only invoke 'teams' the bot will prompt you to use "/help teams" to get all the subcommands. All different types of automatic creation first reset both teams and require the scrim to be locked before using them. All the subcommands are as follows:

### shuffle

Aliases: 's', 'random', 'r'

Full formatting: '**teams shuffle**'

Randomly assigns all players to the two teams.

### balanced

Aliases: 'b'

Full formatting: '**teams balanced**'

Finds the lineup where predicted winrate for team 1 is as close to 50% as possible using the bot's own elo-based rating system. See category 'Integrated matchmaking and statistics' for more information on the matchmaking algorithm.

### balancedrandom

Aliases: 'br', 'balancedrand', 'brand'

Full formatting '**teams balancedrandom** _threshold_'

Arguments:
* threshold - The winrate threshold for accepted team combinations. Defaults to 5, has to be given as a number between 0 and 50

Finds a random lineup where the estimated winrate percentage for team 1 falls within the given threshold of 50. So for example the default threshold (5) yields winrates between 45% and 55%. If no lineup matches the threshold range the bot picks randomly between the three most balanced lineups.

### pickup

Aliases: 'pug'

Full formatting: '**teams pickup** _cap order_'

Arguments:
* cap - The way captains are chosen. Defaults to "balanced" ie. two highest ranked players. Other options are "random" to choose two random players and "choose" to let players choose the captains themselves.
* order - The picking order. Defaults to "fair", or letting team 1 pick once and then teams picking 2 players each until players run out. The other option is "classic", or the classic way of both teams picking one player at a time with team 1 starting.

This command assigns two captains based on the given criteria and lets captains take automated turns picking players. For picking, see 'pick'.

### clear

Aliases: 'c', 'empty', 'e'

Full formatting: '**teams clear**'

Clears both teams of players. Basically resets the scrim to the state right after locking.

## pick

Aliases 'p'

Full formatting: '**pick** @mention'

If "/teams pickup" has been used, the captains can use 'pick' and mention the player they want to pick to pick players into their teams.

## predict

Aliases 'odds'

Full formatting: '**predict**'

Gives the estimated winrate for the team more likely to win. See category 'Integrated matchmaking and statistics' for more information on how the winrate is estimated.

## start

No aliases

Full formatting: '**start** _voice_'

Arguments:
* voice - Whether players should automatically be moved to voice channels. Defaults to "voice". Any argument that is not "voice", "withvoice" or "v" will result in players not being moved to voice channels. This will probably be rewritten to use a more logical system once I figure one out.

When both teams are full, the scrim can be started with 'start'. This will end team selection and if the default argument was left in effect, move players to voice channels.

## winner

Aliases: 'victor', 'win', 'end', 'w', 'v', 'e'

Full formatting: '**winner** team _update\_elo_'

Arguments:
* team - The team that won the scrim. Must be one of the following: "team1", "t1", "1", "team2", "t2", "2".
* update_elo - Defaults to "True". If not "True", elo-ratings and statistics will not be updated for players.

A command to declare a winner and end the scrim. If update_elo is left to default value will also update elo-ratings and other statistics for all participating players. See category 'Integrated matchmaking and statistics' for more information on the different statistics.

## terminate

No aliases

Full formatting: '**terminate**'

A command to forcefully terminate the current scrim. Only usable by the creator of the scrim and server admins.

# Integrated matchmaking and statistics

**General information**

The bot keeps track of many player statistics, including number of games, wins, losses, who a player has win or lost against and who have they won or lost with. A big part of the core systems is also the homemade elo-based matchmaking ranking system. If a player with no elo participates in a scrim they get assigned the default rating of 1800. 

**The algorithms**

The winrate estimation is copied 1 from 1 from the elo-rating system, but the way a team's rating is calculated and the way the rating change is calculated is unique to the bot, while not exactly super complicated.

A team's rating rating is calculated as a mean of a set including all players' ratings individually and the geometric mean of the highest ranked player's rating and the teams' mean rating. See the code for cog 'elo' for a perhaps cleaner explanation.

While traditional elo-rating has the rating change be directly proportional to the estimated winrate, the bot's algorithm differs here a bit. Every rating modification is based on adding/removing 50 points, then modified by 15 * (2n-1) where n is the estimated winrate. Then the rating is modified even further by (x-y)/300, where x is the average rating for the match and y is the player's rating. This way most of the time the rating lost or gained is between 45 and 55, but on extreme cases can be as low as 25 or as high as 75.

**About leaderboards and cross-server -use**

The bot can construct leaderboards for a server's members. To see syntax for this see 'leaderboard'. By default a leaderboard shows the 25 highest scorers. This can be modified with arguments and the server default and max lengths are modifiable with '/settings'. It must be noted that player ratings are not unique to a server, instead all users have one rating and same stats being updated on all the servers. This means some standardization while assigning ratings should be kept in mind. For more info on that, see the next segment, 'For admins'.

**For admins**

It is recommended that you assign custom elo values to players based on some criteria. With the group the bot was developed with, we ended up having an anonymous google forms where players evaluated each other and the we took the averages of those evaluations and used those as a base for the ratings. While I haven't done the maths for this, it feels like 2000 rating should be roughly an average player: High crusader in dota or master guardian in CS:GO.

While there aren't any ways to bulk assign or automate ratings at the moment, one method is in the idea stage and might see light of day in the future. For case-by-case assigning, see the command 'elo'.

Based on my own experience, leaderboard -commands can consume a lot of space. I recommend setting up a specific text channel to be used for them. It is possible to change default length of a leaderboard and max length of a leaderboard. These should be tweaked according to the number of users on the server.

## leaderboard

Aliases: 'lb', 'scoreboard', 'sb'

Full formatting: '**leaderboard** game _stat length_'

Arguments:
* game - Takes in a game from the integrated list of games. Refer to 'help' to see how you can get all the games and aliases.
* stat - Decides which statistic for the game should be shown. Defaults to 'elo'. Other choices include 'wins', 'losses', 'winloss', 'games' and 'plusminus' (alias '+-'). All the stats should be self-explanatory.
* length - Decides the length of the leaderboard, cuts off after the specified length. Defaults to None - which turns into the server default length. If the server has not setup settings, defaults to 25

Leaderboard displays the specified amount of players' specified stat for the specified game, sorted from highest to lowest. To display all players (or at least the specified max value), use 0 as the length argument.

## elo

No aliases

Full formatting: '**elo** user game _rating_'

Arguments:
* user - The user to set the rating of. Should be noted that at the moment this should be the **display name** of the user. This will be cleaned up in the future to be more user friendly, as I implement converters into the code. Use quotes if needed to keep as a single argument
* game - Takes in a game from the integrated list of games. Refer to 'help' to see how you can get all the games and aliases.
* rating - The numerical value to be assigned as the rating. Takes values between 0 and 4000, defaults to 1800.

Use this command to assign custom elo values to players. Only usable by admins.

# Settings

**General information**

The bot supports server-specific settings such as custom prefixes and blacklisting unwanted games. Server bot admins can access a list of all these settings with '**settings**' and change them with '**settings** setting value'.

**Permission classes**
* **Global bot admin**: Can access all commands, including commands intended only for development and global management. Not addressable through commands.
* **Server bot admin**: Can access all server-specific commands, including changing settings, terminating scrims etc. By default all users that have admin permissions on a server are granted this role, but this behavior can be changed with settings. Guild owner always has this permission level.
* **Server bot moderator**: Can setup scrims even if server has enabled checking for special permissions when setting up scrim. No other special permissions.

## settings

No aliases

Full formatting: '**settings** _subcommand_'

Command group for changing bot settings on the server. Leaving the subcommand open ("/settings") will list all settings and their value. None of the subcommands have aliases at the moment. All subcommands are as follows:

### leaderboard_default

Full formatting: '**settings leaderboard_default** value'

Set the default length of printed leaderboards on the server. Value should be a positive whole number, default value is 25.

### leaderboard_max

Full formatting: '**settings leaderboard_max** value'

Set the maximum allowed length of printed leaderboards on the server. Value should be a positive whole number, default value is 100.

### delete_timer_scrims

Full formatting: '**settings delete_timer_scrims** value'

Set the time it takes for idle scrims to be deleted. Value should be a positive whole number, default value is 20.

### scrim_permissions

Full formatting: '**settings scrim_permissions** value'

Declare whether setting up scrims on the server should take moderator or higher permissions. Value should be a boolean, default false.

### guild_bot_admin

Full formatting: '**settings guild_bot_admin** value'

Declare whether users with administrator permissions on the server should also have administrator permissions for the bot. Value should be a boolean, default true.

### delete_idle_scrims

Full formatting: '**settings delete_idle_scrims** value'

Declare whether scrims that are idle for too long should be deleted. Value should be a boolean, default true.

### scrim_delete_messages

Full formatting: '**settings scrim_delete_messages** value'

Declare  whether messages should be deleted on channels with active scrims. Value should be a boolean, default true.

### games_is_whitelist

Full formatting: '**settings games_is_whitelist** value'

Declare whether the server has a whitelist (true) or blacklist (false). Value should be a boolean, default false.

### ping_created_scrim

Full formatting: '**settings ping_created_scrim** value'

Declare whether to ping the role corresponding with the scrim's game upon scrim creation. Value should be a boolean, default false.

### prefix

Full formatting: '**settings prefix** prefix'

Give a custom prefix. It is recommended to use special characters and stick to short prefixes for ease of use, preferably one or two characters. Default '/'.

### admin

Full formatting '**settings admin** operation _members_'

Use operations 'add', 'remove' and 'clear' to manage the admins of the server. Add and remove take many users at a time if needed. Most forms of user specification are supported, but mentions are recommended. Clear doesn't take additional arguments.

### moderator

Full formatting '**settings moderator** operation _members_'

Use operations 'add', 'remove' and 'clear' to manage the moderators of the server. Add and remove take many users at a time if needed. Most forms of user specification are supported, but mentions are recommended. Clear doesn't take additional arguments.

### gamelist

Full formatting: '**settings gamelist** operation _game_'

Use operations 'add', 'remove' and 'clear' to manage the game white/blacklist. Add and remove both take one game, aliases are supported. Clear doesn't take additional arguments.

# Other functionalities and commands

**Help**

The bot has a thorough help system, where most of the information in this wiki can be accessed with the 'help' command. See 'help' for more information on all the different help pages. The help command works by sending a private message to the calling player, to conserve text space on servers. You can call all help commands from the private message channel to keep the amount of messages on a server low.

**Role system**

The bot has the ability to setup game roles for a server. This creates roles for all supported games, emojis for all supported games, and a specific channel with a signup message. You can get roles by reacting to that message with the game you want to get a role for. See command 'setup_roles' for more info.

## help

No aliases

Full formatting: '**help** _subcommand_'

Every unique command has a help subcommand. The basic help command lists all the commands and players can get more info on a specific command by calling the correct subcommand. For example, if a player wants info on the command 'teams', they can call "/help teams". The bot can also list all the supported games and all the aliases a game can be called with withthe command "/help games".

## setup_roles

No aliases

Full formatting '**setup_roles**'

Server admins can call this command to have the bot automatically setup a role system for the server. The command has prompts to make sure users aren't caught off-guard by the amount of roles or emojis created.