Welcome to the RCM-Admintool-V9 wiki!


# **Stats System commands!**

!stats - Your stats.

!n - Player stats (Sample: !n 3 - where 3 is player id.

!sk or !skill - Self skill stats. Or !sk player nick - Sample - !sk [MCclan]Destroyer.

!top - top 5 players. Or. !top 34 - where 34, is for search who player has 34 place on top, or !top - for top5

!toprank - top skill rank 5 players +New

!rank - top 5 rank +New

!kills - top 5 kills

!bash - top 5 mellee killers +New

!heads - top 5 headshot killers +New

!grenades - top 5 grenade killers +New

!suicides - top 5 suicides +New

!worst - worst top players.

# **Another commands**

!cmd or !help - Command list.

!fun - fun messages list.

!num - player list with id numbers.

!kick - Kick self

!status - Your permissions :)

!geo - your geo information. Or !geo id - Sample - !geo 5

!info - recodmod information.

!help - help list, or command list.

!admin - admin information.

!ip - your ip

!time - server time, or player time.

!b - vote for player ban (sample: !b 3 - where 3 is player id.

!k - vote for player kick (sample: !k 3 - where 3 is player id.

!xmap map - mapvote (sample: !xmap harbor - where harbor is map.)

!support - support message for server administaror(s) (example: !support I want contact with you admin, my fc is kvjvsnjfs)

!report - report (for cheaters, glitches e.tc) message for server administaror(s) (example: !report Bombox use aimbot, please ban him)

# **Update [June 26, 2016]** - register & sysinfo

!register - players register for faster stats update and for chat anti flood ;)

!sys - server CPU , OS and more information (more information for linux) for WIN showing only one line.

# **Admin commands**

!map mapname (mapname - harbor carentan pavlov depot brecourt abbey standoff logging brecourt railyard ship hurtgen)

!gt gametype (gametype - osd sd tdm gun dm htf actf hq fsd rsd 4tdm ctf)

!restart - (gametype and map restart )

!list - Player list, all information about players on server.

!all - Player list, with id and status.

!status -For admin control need status Admin

!rc - control server with rcon commands (Sample: !rc g_speed 800 ,or !rc g_allowvote...and anothers)

!range ip_adress reason

EXAMPLES:

!range 230.168.1.0-230.168.1.100 reasonMESSAGEorNICKNAME

!range 230.168.. reasonMESSAGEorNICKNAME

!range 230.168.0.0/16 reasonMESSAGEorNICKNAME

!ban id reason (SAMPLE: !ban 3 WallHack - where 3 is player id and WallHack is a reason for ban)

!tban id time - (SAMPLE: !tban 3 15 - where 3 is player id and 15 is a tempban time in minutes)

!kick id (SAMPLE: !kick 3 - where 3 is player id for kick player)

!unban nick (nick - unban player)

!unban id* - FOR UNBAN PLAYER (id* - special player indificator number from !banlist sample: !unban 2)

!rlist id* - FOR UNBAN RANGE IP (id* - special player indificator number from !banlist sample: !rlist 2)

!banlist - Banned last 10 players list - (if unban - sample: !unban 12, when 12 is number from banlist)

!ulist - Unbanned last 10 player list

# **Update [June 26, 2016]** - getss
!getss - (example: !getss 5 - where 5 is player id)make and save player screenshot (Support only Punkbuster, Alba anticheat, COD4X 1.8 patch and another anticheat servers)

# **Update [June 27, 2016]** - delete ,
!delete x - delete player from stats top system (x - where is player place from !top)

!delete alladmins - reset all admins from database

!delete allstats - reset all players stats from database

!delete allbans - reset all players from ban database

# **Update [July 10, 2016]** - !on for login, and /tell for hide your command from another players [DONT WORK IN COD1 1.1patch] IN cfg/_groups.php $admin_code add your think up password
!on |your code password| - for login - (example: !on mysecurepassword) [WORK IN ALL PATCHES AND VERSIONS, but do not use, when players playing in server]

/tell |your id| !on |your code password| - for login - (example: get your id with !num, than /tell 5 !on mysecurepassword) [DONT WORK IN COD1 1.1patch]

/tell |your id| |your command| - USE IT FROM CONSOLE (~)! for hide from another players your commands (example: get your id with !num, than /tell 5 !banlist , or /tell 5 !list, or /tell 5 !cmd, or /tell 5 !ban 10 Wallhack , etc.) [DONT WORK IN COD1 1.1patch]

/tell |your id| |your command| - USE IT FROM CONSOLE (~)! for hide from another players your commands (example: get your id with !num, than /tell 5 !banlist , or /tell 5 !list, or /tell 5 !cmd, or /tell 5 !ban 10 Wallhack , etc.) [DONT WORK IN COD1 1.1patch]

# **Update [July 28, 2016]** - !on for !login for login (in _groups.php) support ip adress and guids.
!on / !login / !register

# **Update [July 30, 2016]** - Refresh top list and ban list in game and for website + in the logs.

!refresh top - refresh top

!refresh banlist - refresh with new ban for website log - banlist.html

# **Update [August 7, 2016]** - Screenshots for COD4X. and more

!getss - making all players screenshots

!kickall - kick all players

!reload - restart RCM adminmod

!lastban - last banned player!

New fun messages - gj, shit, wp, n1.

!rules - server rules

!logout - logout from your group.

!update - download last update in (ReCodMod/x_update folder) for update need unarchive and replace files from archive.

!nextmap - Show next map

# **Update [November 7, 2016]**

!ftp logs - sent logs to another server

!ftp getss - sent screenshots to another server
 
!guid - get current guid number

# **Update [March 23, 2017]**

!ftp db - sent databases to another server

!ftp bans - sent ban databases to another server

# **Update [October 02, 2019] - Stats archive, backup and archive delete.**

!reset me - reset and archive stats (archive !data for backup)

!data or !b2b - backup stats (30 days limit)
 
!afail - delete backup stats (30 days limit)

# **Update [October 23, 2019] - Find ban .**

!find name - find player in banlist , or !find nam, or !find n etc, for id get

# **Update [October 24, 2019] - Getss screenshots .**

!xgetss id - get player screenshot (5 minutes limit per screenshot)

!xget id - get player screenshot (5 minutes limit per screenshot)

!getss id - admin command(get player screenshot) [update]                    

# **Update [July 4, 2020] - Administrator commands | database location:  cfg/_groups_database.ini  .**

groups list = admin;moder;vip;donat;moderator;registered;guest;administrator; 

!group+ vip 3  - Add player for current game server in vip group, 3 is player Num, (num find with !num !list etc.)(in 3 place you can use player guid)

!group- vip 3  - Delete player from current game server in vip group, 3 is player Num, (num find with !num !list etc.)(in 3 place you can use player guid)

!group+all vip 3  - Add player for all game servers in vip group, 3 is player Num, (num find with !num !list etc.)(in 3 place you can use player guid)

!group-all vip 3  - Delete player from all game servers in vip group, 3 is player Num, (num find with !num !list etc.)(in 3 place you can use player guid)

 