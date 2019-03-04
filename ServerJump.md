# Server Jump Plugin
## History:
Im dreamed about this thing from SE alpha. Im played on transtend servers a little bit and Tyrsis idea is great!
After 4 years im end school, learning C# and code some prototype, and wait half-year because im cant spawn ship without lag. And then rexxar release his ServerLink mod. And im continue coding.And have a success %)
## Plugin release date: 20.12.18
## Features
* Transfer combined grids to other servers. 
* Sync factions
* Sync players(not ready)
## Details
This system works thought MySql DB(local or remote)
There is no main server, all server connected to DB have same rights and if faction deletes on one server then faction deletes everywhere.
Grids also transfer through DB, and can be saved.
## Limitations
Currently players not spawn in seat after jump im working on it will be available in next release.
Sync not instant or reliability, sync is a pretty crazy thing. But it works in 90% cases.
Sync "delay" is about (UrPingToDB*2)+500ms.If players playing on separate servers modify their factions, they not receive updated info until they reconnect(this this need patch or something).
## Jump process
Player must build a warp drive(from my mod), then arrive to the Jump Gate(like in mass effect),then get charge and press a button in block interface. Grid will transfer ownership to this player. If other ppl seated in cockpits/seats they jump too. Combi grids with rotors, pistons jump too if maingrid bounding sphere a bigger than protruding parts. Players just disconect and insta connect to server ip what u cfg in gate.
## Cost
45 euro once, and 10 euro mouthy for fixing bugs and continue developing.
## Install 
if u need only jumping, no problems here.
But if u need sync...
1. Ideal way wipe all servers and setup will be ideal.
2. Mid way wipe all servers without main one, then im do some magic, upload all players and factions to DB then u can start other servers and get sync.
3. Worst way if u cant wipe servers, u cant use sync at all.
## Gate configs
//TODO
## FAQ
1. Did ServerLink can transfer PCU limits?
No. Im cant find a correct way to do this.

## Pics

Faction info in DB:

![](https://media.discordapp.net/attachments/460794164993589248/552240932934909987/2019-03-05_00-29-44.png)

User info in DB(some columns is for my site):

![](https://media.discordapp.net/attachments/460794164993589248/552241556933967887/2019-03-05_00-32-14.png)

Plugin interface:

![](https://media.discordapp.net/attachments/460794164993589248/552242173119299607/2019-03-05_00-34-47.png)

Plugin interface:

![](https://media.discordapp.net/attachments/460794164993589248/552242433656881152/2019-03-05_00-35-44.png)
