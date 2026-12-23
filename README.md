NixVisuals

A client-side visual mod for Minecraft 1.21.4 (Fabric) with a glass-style HUD, smooth animations and a customizable click GUI.

Features

Visuals

Box ESP for visible entities: box shapes, fill, gradient, pulse
China Hat, Jump Circle, Trails, Orbs, Aspect Ratio, Free Look, Trajectories,
Item Physics & NameTags, Cooldowns & Pearl Timer, Custom Hand / Viewmodel
Block Chams: a translucent block overlay that glides between blocks

Combat effects

No Hurt Cam
Target HUD with health and equipment
Target ESP: Ghosts and Rhombus modes
Glowing star particles on hit and on kill
Rounded, translucent arrows pointing to nearby visible players

HUD

Watermark, clock, coordinates, keystrokes with CPS, armor, potions
Movable HUD elements (open the chat and drag)
Custom crosshair

World and utility

Custom sky tint, FullBright, evening mode
ViewModel settings and swing animations

Customization

Client color theme and individual colors for most effects
Adjustable menu scale
Config profiles
Requirements
Minecraft 1.21.4
Fabric Loader
Fabric API
Installation
Install Fabric Loader for Minecraft 1.21.4.
Put Fabric API and the NixVisuals .jar into .minecraft/mods.
Start the game with the Fabric profile.
Controls
Key	Action
Right Shift	Open or close the menu
Ctrl + K	Search modules
T (chat)	Move HUD elements with the mouse
Config commands
Command	Action
.cfg save <name>	Save the current settings
.cfg load <name>	Load a config
.cfg del <name>	Delete a config
.cfg list	List all configs
.cfg dir	Open the config folder
Building from source

The build needs JDK 25 for Gradle.

.\gradlew.bat build

The finished .jar is in build/libs (use the one without -sources).

Disclaimer

Many servers prohibit ESP, target highlighting and similar features. Check the server rules before using the mod: you are responsible for any bans.

This project is not affiliated with Mojang or Microsoft.
