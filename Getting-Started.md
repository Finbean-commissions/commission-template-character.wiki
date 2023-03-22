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