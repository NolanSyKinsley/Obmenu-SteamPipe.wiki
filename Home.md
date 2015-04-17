# **Instructions**

***

**1.**   Download Obmenu-SteamPipe and IconGrabber.sh if needed, place scripts where desired, mark as executable.  

**2.**   If you are using Obmenu-Generator open ~/.config/obmenu-generator/schema.pl and place this where you want the pipe menu to be:  

`{pipe => ["/path/to/Obmenu-SteamPipe/goes/here", "Steam", "steam"]}`

If you are not using Obmenu-Generator you can manually run the script once and the output can be placed in the default Openbox menu config file where desired.

**3.**   Run IconGrabber.sh once to populate the menu with icons. You can run it again when you download more games and need the icons.

## **Todo**

**1.**  Add check to IconGrabber.sh so it does not download icons if they already exist.

