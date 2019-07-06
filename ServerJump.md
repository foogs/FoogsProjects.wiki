# Server Jump Plugin
## History:
Im dreamed about this thing from SE alpha. Im played on transtend servers a little bit and Tyrsis idea is great!
After 4 years im end school, learning C# and code some prototype, and wait half-year because im cant spawn ship without lag.. And then rexxar release his ServerLink mod. And im continue coding.And have a success %)
## Plugin created date: 20.12.17
## Plugin first release date: 20.12.18
## Plugin last release date: 10.03.19
## Features
* Transfer combined grids to other servers. 
* Sync factions(all data)without peace and join requests //todo
* Sync players(player id's and data)
## Details
This system works thought MySql DB(local or remote)
There is no main server, all server connected to DB have same rights and if faction deletes on one server then faction deletes everywhere.
Grids also transfer through DB, and can be saved.
## Limitations
Sync not instant or reliability, sync is a pretty crazy thing. But it works in 99% cases.
Sync "delay" is about (UrPingToDB*2)+100ms.If players playing on separate servers modify their faction, they not receive updated info until they reconnect(this this need patch or something).
## Jump process
Player must build a warp drive(from my mod), then arrive to the Jump Gate(like in mass effect),then get charge and press a button in block interface.If other ppl seated in cockpits/seats they jump too. Players just disconect and auto connect to server ip what u cfg in gate.and spawn in cockpits (no respawn screen)
## Cost
45 euro once, and 15 euro monthly for fixing bugs and continuing development.
## Install 
Im help u with it, not easy.
1. Ideal way wipe all servers and setup will be ideal.
2. Mid way wipe all servers without main one, then im do some magic, upload all players and factions to DB then u can start other servers and get sync.
3. Worst way if u cant wipe servers, then u cant use plugin at all.
## Gate config
IP:5.19.233.230              //target server IP

PORT:27019                   //target server port

APIPORT:3032                 //target server port for remote api

RESET_SPEED:True             //reset speed when spawn

COLOR:Red                    //gate color

MINROLE:1                    //min role for use, 1 - players,2-scripters,3-moderators...etc

COPYONLY:True                //u will jump but ship will not be deleted

DEPARTDISTANCE:500           //distance for init jump

WORTHTAXENABLE:False         //enable worth tax

WORTHTAXPERCENT:1            //tax percent 

PAYTOJUMPENABLE:False        //enable fixed cost for jump

JUMPCOST:1                   //cost in main currency (frontier)

DMG_DRIVE_PERSENT:55         //damage applied to drive after jump

DISCHARGE_DRIVE_PERSENT:55   //discharge drive percent

CREATESAVEZONE:False         //create savezone when ship arrived

SAVEZONERADIUS:555           //savezoneradius

SAVEZONETIME:555             //selfdelete timer

JUMPOUT_MSG:junpout!         //message when ship jumpout

JUMPIN_MSG:jumpin!           //message when ship arrived to this server

CHARGE_DIST:1000             //distance for boost charging drive

MINARRIVAL_DIST:1            //min

MAXARRIVAL_DIST:1000         //max random arrive distance from gate

CHARGE_MULTIPLIER:1          //boost multiplier

LOCAL_LIMIT_CHECK:True       //check current overlimiting 

REMOTE_LIMIT_CHECK:True      //check fit for target server

SUBTYPEBLACKLIST:Rotor,Piston //with this blocks subtype player cant jump

ITEMS_SUBTYPEBLACKLIST:Ice    //with this items by subtype in any inventory  player cant jump

MINTIER:1                     //min drive tier

TURN_OFF_DRIVE:True           //turn off drive after jump


## FAQ
1. Did ServerLink can transfer PCU limits?
Yes! and check it before jump!

## Pics

Faction info in DB:

![](https://media.discordapp.net/attachments/460794164993589248/552240932934909987/2019-03-05_00-29-44.png)

User info in DB(some columns is for my site):

![](https://media.discordapp.net/attachments/460794164993589248/552241556933967887/2019-03-05_00-32-14.png)

Plugin interface:

![](https://media.discordapp.net/attachments/460794164993589248/552242173119299607/2019-03-05_00-34-47.png)

Plugin interface:

![](https://media.discordapp.net/attachments/460794164993589248/552242433656881152/2019-03-05_00-35-44.png)

##TODO
for fowl todo:
1) option: synh jumping rather than async. (and cause lag)
2) swap warp to vanilla jump drive. and del vanila.
3) swap warp gate model. 
4) found way for send safezone request to safezone mod.
5) option: set velosity 0.

my TODO:
1)=+=: Tax for Warp in % from Worth Price of Grid(Frontier)
2)Ufdream:  It will be great add an option to 'copy' the ship to another server for something like PVP mode. Just make the jump and not delete the orgin ship ,sth like 1.2.3.4:Red:Copy
3)add settings for instant spawning ships (without player login)in loop
5) try jump fail sound
6) try jump fail if enemy around/add setting
7)automated lock of all available connectors after jump
8)fix payjump
10)try things with toolbar settings
this message for me *