# Programs needed
To make a mod you will need all of these
* a pixel-art editing program (eg. Aseprite, paint.net)
* a text editor (eg. notepad++, VS Code)
* the .anm2 editor (which is found in `\The Binding of Isaac Rebirth\tools\IsaacAnimationEditor\`

# Files explanation
In the template are many, many files. I will go through these now
* /content/ - if you want to add your own content (characters in this context!) to the game, you will have to modify the files in this folder.
* /resources/ - if you want to add textures/graphics to the game, you will have to modify/add files in this folder's respective sub-folders.
* luarc.json - all the functions and definitions are stored here, making it work with VS Code.
* main.lua - this is where all the coding stuff goes, probably the messiest file you will find here.
* metadata.xml - this is where all the extra information is stored such as the mod's name, description and version.

# Name editing
If you want your mod to work properly with other mods that also use this template, you will have to rename a couple of things.
1. in`main.lua` rename 
```lua
local mod = RegisterMod("Commission Template - Character + Tainted", 1)
```
to
```lua
local mod = RegisterMod("YOURMOD", 1)
```
replacing `YOURMOD` with whatever you want your mod to be called.

Now rename _ALL_ instances of the stat table `mod.One_Stats` with whatever you want your character to be called, such as `mod.Bean_Stats` or `mod.Stanley_Stats`. You can do all of them quickly this by pressing `ctrl+f` on your keyboard and navigating your programs find and replace text features.
example: replacing
```lua
mod.One_Stats = characterStats("One", false, 0, 0, 0, 0, 0, 0, Color(1,1,1,1,0,0,0), false, TearFlags.TEAR_NORMAL)
```
with
```lua
mod.Bean_Stats = characterStats("Bean", false, 0, 0, 0, 0, 0, 0, Color(1,1,1,1,0,0,0), false, TearFlags.TEAR_NORMAL)
```


Then do the same for your tainted character's stat table (who is currently named `mod.Two_Stats`) rename _ALL_ instances of the stat table `mod.Two_Stats` with whatever you want your tainted character to be called.
```lua
mod.Two_Stats = characterStats("Two", true, 0, 0, 0, 0, 0, 0, Color(1,1,1,1,0,0,0), false, TearFlags.TEAR_NORMAL)
```


2. in`/content/costumes.xml` rename 
```xml
<costumes anm2root="gfx/characters/">
	<costume anm2path="One-head.anm2" type="none"/>
	<costume anm2path="Two-head.anm2" type="none"/>
</costumes>
```
to
```xml
<costumes anm2root="gfx/characters/">
	<costume anm2path="YOURCHARACTER-head.anm2" type="none"/>
	<costume anm2path="YOURTAINTEDCHARACTER-head.anm2" type="none"/>
</costumes>
```
Check [costumes.xml in the lua docs](https://wofsauge.github.io/IsaacDocs/rep/xml/costumes2.html?h=costumes) for more information.

replacing `YOURCHARACTER` with your characters name, and replacing `YOURTAINTEDCHARACTER` with your tainted characters name. These costumes will later be used as a head overlay for their respective characters. Their names must be the same as the ones you gave them in `main.lua`.

3. in`/content/players.xml` rename 
```xml
<players nameimageroot="gfx/ui/boss/" portraitroot="gfx/ui/stage/" root="gfx/characters/costumes/">
	<player hp="6" bombs="1" name="One"
	nameimage="One_nane_image.png" portrait="One_portrait_image.png" skin="One.png" skinColor="-1"
	items="" birthright="???"
	/>
	<player hp="6" bombs="1" name="Two" bSkinParent="One"
	nameimage="Two_nane_image.png" portrait="Two_portrait_image.png" skin="Two.png" skinColor="-1"
	items="" birthright="???"
	/>
</players>
```
to
```xml
<players nameimageroot="gfx/ui/boss/" portraitroot="gfx/ui/stage/" root="gfx/characters/costumes/">
	<player hp="NUMBER" name="YOURCHARACTER"
	nameimage="YOURCHARACTER_nane_image.png" portrait="YOURCHARACTER_portrait_image.png" skin="YOURCHARACTER.png" skinColor="-1"
	items="" birthright="TEXT"
	/>
	<player hp="NUMBER" name="YOURTAINTEDCHARACTER" bSkinParent="YOURCHARACTER"
	nameimage="YOURTAINTEDCHARACTER_nane_image.png" portrait="YOURTAINTEDCHARACTER_portrait_image.png" skin="YOURTAINTEDCHARACTER.png" skinColor="-1"
	items="" birthright="TEXT"
	/>
</players>
```
Check [players.xml in the lua docs](https://wofsauge.github.io/IsaacDocs/rep/xml/players.html?h=players) for information on what attributes you can set for your characters, like starting with soul hearts, items, keys and more!

Replacing `YOURCHARACTER` with your characters name, and replacing `YOURTAINTEDCHARACTER` with your tainted characters name. Their names must be the same as the ones you gave them in `main.lua`. You must also replace `NUMBER` with the amount of red health you want to give the character on start and replace `TEXT` with your characters birthright description.

4. in `/content/gfx/charactermenu.anm2`, `/content/gfx/charactermenualt.anm2`, `/content/gfx/characterportraits.anm2`, `/content/gfx/characterportraitsalt.anm2` and `/content/gfx/coop menu.anm2` rename

`One` to whatever your characters name is and rename `Two` to whatever your tainted characters name is. Again, their names must be the same as the ones you gave them in `main.lua`.

5. replace every instance of `One` and `Two` in all the files inside `/resources/gfx/` and its subfolders to your characters and tainted characters name, you know the drill!

Now you can move on to the next step, [Changing Character Attributes](https://github.com/Finbean-commissions/commission-template-character/wiki/Changing-Character-Attributes)!