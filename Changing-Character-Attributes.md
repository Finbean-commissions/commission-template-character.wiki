# players.xml
Simple things can be changed with the [players.xml](https://wofsauge.github.io/IsaacDocs/rep/xml/players.html?h=players) file in `/content/`!
heres a list of all the things you can change! (updated 23/03/2023)
<html>
<body>
<!--StartFragment-->

Variable-Name | Possible Values | Description
-- | -- | --
name | string | Name of the character (has to match the one in CharacterMenu.anm2)
skin | string | Path of the character spritesheet
skinColor | int | Default skin color of the character (-1 = all, 0 = white, 1 = black, 2 = blue, 3 = red, 4 = green, 5 = grey)
nameimage | string | Name for vs. screen
portrait | string | Portrait for the vs. screen
extraportrait | string | .anm2 file that will be displayed on the vs. screen alongside the defined image in the "portrait" attribute
hp | int | Starting red health (1 = half heart)
armor | int | Starting soul hearts (1 = half soul heart)
black | int | Starting black hearts (1 = half black heart)
items | int | Starting item ID (can separate with a comma to add more than one)
trinket | int | Starting trinket ID
costume | int |  
costumeSuffix | string | Equal to the suffix of a directory to use for character-specific costumes. For example, The Forgotten's costumeSuffix is _forgotten, which means that his corresponding directory is located at C:\Program Files (x86)\Steam\steamapps\common\The Binding of Isaac Rebirth\resources-dlc3\gfx\characters\costumes_forgotten.
bombs | int | Starting bombs
keys | coins | Starting keys
coins | int | Starting coins
card | int | Starting card ID
pill | int |  
canShoot | bool | False = blindfolded
achievement | int | Tie the character to a vanilla achievement
broken | int | Starting broken hearts
pocketActive | int | Starting pocket active item ID
birthright | string | Message when picking up Birthright
bSkinParent | string | Name of the normal version of your tainted character
hidden | bool | True = the character won't appear in the selection screen

<!--EndFragment-->
</body>
</html>

# main.lua
This is where all the starting stats can be changed.
```lua
mod.Test = characterStats(NAME, isTainted, SPEED, FIREDELAY, DAMAGE, RANGE, SHOTSPEED, LUCK, TEARCOLOR, FLYING, TEARFLAG)
```
These are the arguments in order that you must put in to change the stats, _**the stats you input are ADDED to ISAAC'S base stats!!!**_

The code below will add a character named "Kelsey", she is a tainted character who starts with 2.00 speed, 4.73 tears, 5.50 damage and black tears which always slow enemies!
```lua
mod.Kelsey_Stats = characterStats("Kelsey", true, 1, 2, 2, 0, 0, 0, Color(0,0,0,1,0,0,0), false, TearFlags.TEAR_SLOWING)
```