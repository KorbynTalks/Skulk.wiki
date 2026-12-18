Skulk is a mod that aims to make Indev 20100223 a lot better by fixing bugs, changing weird behavior, and more. it doesn't aim at an "alternative timeline" kind of mod, just something to improve your experience while keeping everything else mostly the same.

Skulk also provides some stuff to help you mod in this version easier without having to go through the pain I went through.

## Current Features
_All of these features can be toggled on/off or configured using the Config File or in-game Config menu, located in the Options... menu._
### Bug Fixes
* Fixes weird Mouse behavior. It does this by getting Mouse.getDX() and getDY() from LWJGL directly without using the custom, kind of weird Mouse logic Notch made.
* Music fading out after traveling some distance. This is done by simply setting the falloff value to Float.MAXVALUE.
* Skins, and other data not being fetched, causing you to not join any world. We are using the [Betacraft Proxy](https://betacraft.uk/) for this.
### Extra/QoL
* Quit game buttons in the pause menu and title/main menu screen.
* Sensitivity Control.