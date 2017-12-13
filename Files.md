This is the place where all template files are placed.

### Config.yml
```
# -----------------------------
# | BanManager by PaulTDD     |
# | config file, please read  |
# | carefully                 |
# | report any bugs at my     |
# | spigot account or PM me on|
# | discord: @PaulTDD#0933    |
# -----------------------------

settings:
  # Punish hierachy
  # format: <banreason>,<duration>
  #
  # banreasons: kick,mute,tempmute,ban,tempban
  # duration: Y:years, M:month, D:days, h:hours, m:minutes
  punish:
    1: 
    - kick
    2: 
    - tempmute,1h
    3: 
    - mute
    4:
    - tempban,1D
    5:
    - ban
    
  # Set the interval between file/database loading
  sync-interval: 300
  
  # Set the interval between the gui updating
  gui-inteval: 300

gui:
  # Settings for the main gui
  main:
    title: "&8Main page"
    items:
      bans:
        name: "&7Banned players"
        lore:
        - "&7Click to open the &cbanned"
        - "&7players gui"
        material: BOOK_AND_QUILL
        damage: 0
        amount: 1
        slot: 24
      mutes:
        name: "&7Muted players"
        lore:
        - "&7Click to open the &cmuted"
        - "&7players gui"
        material: BOOK_AND_QUILL
        damage: 0
        amount: 1
        slot: 20
      users:
        name: "&7List all users"
        lore:
        - "&7Click to open the"
        - "&7users gui"
        material: SKULL_ITEM
        damage: 3
        amount: 1
        slot: 22
        
  # Settings for the users gui
  users:
    title: "&8Users"
        
  # Settings for the bans gui
  bans:
    title: "&8Banned players"
        
  # Settings for the mutes gui
  mutes:
    title: "&8Muted players"
        
  # Settings for optional gui items
  items:
    previous:
      name: "&8Prev"
      lore:
      - "&7Click to go to the"
      - "&7previous page"
    next:
      name: "&8Next"
      lore:
      - "&7Click to go to the"
      - "&7next page"
  
# Settings for the database
database:
  # Set to true if you want to use a MySQL database
  # as data storage instead of a file
  enabled: false
  host: localhost
  port: 3306
  user: root
  password: password
  database: pluginsdb
```


### Messages.yml
```
no-permission: "&cNo permission"
insufficient-arguments: "&cInsufficient arguments"
command-not-found: "&cThis command cannot be found"
player-not-found: "&cPlayer %target% not found"
default-ban: "&cYou have been banned from this server"
default-tempban: "&cYou have been tempbanned"
default-kick: "&cYou have been kicked for bad behaviour"
default-mute: "&cYou have been muted for bad behaviour"
default-tempmute: "&cYou have been tempmuted"
not-allowed-to-chat: "&cYou are not allowed to chat"
banlist-empty: "&cThere are not banned players"
mutelist-empty: "&cThere are no muted players"

ban-message:
- "&4&l[Ban Manager]"
- " "
- "&cYou have been banned from this server"
- " "
- "&cReason: &7%reason%"
- "&cExpires: &7%till%"
- " "
- "&cWant to get unbanned? Contact us here &nhttp://yourlink.com/"
kick-message:
- "&4&l[Ban Manager]"
- " "
- "&cYou have been kicked from this server"
- "&cReason: &7%reason%"

help:
   1:
   - " "
   - "&7&m--------&7[&b&lBanManager &4(1/3)&7]&7&m--------"
   - "&b/bm help <page> &8- &7Help menu"
   - "&b/bm userinfo <player> &8- &7Show info about the user"    
   - "&b/bm reset <player> &8- &7Reset all player's data"   
   - "&b/bm banlist &8- &7Show all banned players"   
   - "&b/bm mutelist &8- &7Show all muted players"   
   2:
   - " "
   - "&7&m--------&7[&b&lBanManager &4(2/3)&7]&7&m--------"
   - "&b/bm gui &8- &7Open the banmanager gui"   
   - "&b/ban <player> [reason] &8- &7Ban a player with a optional reason"
   - "&b/tempban <player> <duration> [reason] &8- &7Tempban a player with a optional reason"
   - "&b/unban <player> &8- &7Unban a player"
   - "&b/kick <player> [reason] &8- &7Kick a player with a optional reason"
   3: 
   - "&7&m--------&7[&b&lBanManager &4(3/3)&7]&7&m--------"
   - "&b/mute <player> [reason] &8- &7Mute a player with a optional reason"
   - "&b/tempmute <player> <duration> [reason] &8- &7Tempmute a player with a optional reason"
   - "&b/unmute <player> &8- &7Unmute a player"
   - "&b/punish <player> [reason] &8- &7Punish a player with a optional reason"
```