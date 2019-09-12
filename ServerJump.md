# Server Jump Plugin
## History:
Im dreamed about this thing from SE alpha. Im played on transtend servers a little bit and Tyrsis idea is great!
After 4 years im end school, learning C# and code some prototype, and wait half-year because im cant spawn ship without lag.. And then rexxar release his ServerLink mod. And im continue coding.And have a success %)
## Plugin created date: 20.12.17
## Plugin first release date: 20.12.18
## Plugin last release date: 11.09.19 1.2.0-beta
## Features
* Transfer combined grids to other servers. 
* Sync factions(all data), (without peace and join requests - todo)
* Sync players(player id's and data)
## Details
This system works thought MySql DB(local or remote)
There is no main server, all server connected to DB have same rights and if faction deletes on one server then faction deletes everywhere.
Grids also transfer through DB, and can be saved.
## Limitations
Sync not instant or reliability, sync is a pretty crazy thing. But it works in 99% cases.
Sync "delay" is about (UrPingToDB*2)+100ms.
## Jump process
Player must build a warp drive(from my mod), then arrive to the Jump Gate(like in mass effect),then get charge and press a button in block interface. If other ppl seated in cockpits/seats they jump too. Players just disconnect and auto connect to server ip what u setup in gate cfg. After load they spawn in cockpits (no seen respawn screen).
## Cost
50 euro once, and 15 euro monthly for fixing bugs and continuing development.

## License 
My code is my code, not resell it or share.
This plugin provided "as is".
They can break ur server/corrupt save.
Current version can have bugs.
Im not live in PC, then cant fix faster as wind if keen change something.

## Install 
Im help u with it, thats not easy.
1. Ideal way wipe all servers and setup will be ideal.
2. Mid way wipe all servers without main one, then im do some magic, upload all players and factions to DB then u can start other servers and get sync.
3. Worst way if u cant wipe servers, then u cant use plugin at all.

How to install by hand:
1)u need MySQL server, import my db file.
2) fill plugin config.
3) All server must have >> NO ENTITIES << players and factions 
(or use debug buttons for load players, then factions to DB (unsafe))
4) start first server, create faction, see in DB u should have 1 player and 1 faction. 
5) start second/3/4/5 after start server must create faction without issues. Join and check it.
6) save all server and restart.
//gate configuration
7) Create *Gate* grid, wit my beacon fill custom data config.Save and restart.
8) for all servers, if u want many link create many gate(different colors).
9) Save and restart, u should see at start *active gates count: 1/2/3/4/5*. Min distance for gates SyncDistance*2 !!!
10)  Save and restart all, delete faction. In db u should see deleted = 0, on other servers faction should dissapear.
11) done.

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
(need remote api port open)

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
2) swap warp to vanilla jump drive. and del vanila.
3) swap warp gate model. 