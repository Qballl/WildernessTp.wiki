# Config Expained
`#####################################################################################################################################################
# The min for the x and z can be a negative number so -50000 is acceptable default is 0                                                             #
# Sound to be played when /wild is used acceptable values are as follows: enderman teleport , egg pop , dragon growl ,                              #
# enderman scream , portal travel , ghast moan , ghast scream, arrow hit , explosion BTW they are case insensitive so don’t worry about             #
# copy paste.                                                                                                                                       #
# Variables for the cost and cooldown are {rem} for remaining time on cooldown                                                                      #
# {cool} for just cooldown and then {cost} for the cost and {wait} for the delay                                                                    #
# Wait is how long before teleportation will occur after command is use in seconds                                                                  #
# Potion format is Name:Duration. Duration is in seconds.                                                                                           #
# If the config doesnt generate in that format just add the : with the duration following                                                           #
# Retry is wether you want to try to find a new location if the first one is an unsafe location ie: water or lava? Default true                     #
# No-Perm is the message for when the player doesn’t have permission to make a sign No-Break is the message for when they                           #
# don’t have permission to break a sign                                                                                                             #
# World format is: world:minx:maxX:minz:maxZ                                                                                                        #
#####################################################################################################################################################
Retry: true
Retries: 4
#What is the message for when no suitable location is found
No Suitable Location: '&4No Suitable Locations found'
#Message to be displayed on teleport 
Teleport: '&2Thrown to a random location...'
#No-Perm is for when they cant makes signs
No-Perm: '&4You do not have permission to make a wild sign'
#No-Perm is for when they cant break signs
No-Break: '&4Hey! You can not break WildTp sign!'
#Cooldoown time in seconds if you you want no cool down set it to 0
Cooldown: 5
# Do you want to play a sound true false
Play: true
Sound: 'Enderman Teleport'
#Command cost
Cost: 150
Cooldownmsg: '&4You must wait {rem} seconds until you can use the command and or sign again'
DoCostMsg: true
Costmsg: '&4&b${cost} &4 has been removed for using the command/sign'
#Worlds the command can be used in
Worlds: ['world:0:50000:0:50000']
#What potions will be applied when the command is used see Potions.txt for names the :20 is duration in seconds
Potions: ['Damage_Resistance:20','Water_breathing:20']
#"Warm up/Delay 
Wait: 5
#Warm up message
WaitMsg: '&6 Teleporting in {wait} seconds'
UsedCmd: '&4 You have already used the command now please wait to be teleported'
Towny: false
Factions: false
GriefPrevention: false
WorldGuard: false
Kingdoms: false
#Biomes that shouldnt be teleported to
Blacklisted_Biomes: []
CancelMsg: '&4You Moved!!! Teleportation cancelled!!!'
WorldMsg: "&4 Command cannot be used in this world"
BlockCommands: ['spawn','home','tp','tpa']`

# World Border Intergration
Example World Border config:
`cfg-version: 11
message: '&cYou have reached the edge of this world.'
round-border: true
debug-mode: false
whoosh-effect: true
portal-redirection: true
knock-back-dist: 3.0
timer-delay-ticks: 5
remount-delay-ticks: 0
dynmap-border-enabled: true
dynmap-border-message: The border of the world.
player-killed-bad-spawn: false
deny-enderpearl: true
fill-autosave-frequency: 30
bypass-list-uuids:
- 73726a4c-e877-48da-9750-36bd02a09274
fill-memory-tolerance: 500
prevent-block-place: false
prevent-mob-spawn: false
worlds:
  world:
    x: 2036.5
    z: 1987.5
    radiusX: 15000
    radiusZ: 15000
    wrapping: false
    shape-round: false`
If you use world border you want to set the maxX and maxZ to whatever it is in the world part ie 
`world:
    x: 2036.5
    z: 1987.5` 
For this example you would use 2036 for the x and 1987 for the z and for the min you can usually just do the negative of those.