**This guide was written for macOS Monterey. The instructions below should still work for other versions of macOS, but there may be some slight differences.**

Note that while the images refer to Subnautica, this is just because I am too lazy to take new screenshots. Just pretend that the screenshots refer to Subnautica: Below Zero.

If you run into any unexpected issues while following this guide, please feel free to send a DM on discord to `toebean` explaining the issue and I'll reply when I remember to check my message requests.

***

**IMPORTANT NOTE:** This installation method is a workaround. Currently the best way to use BepInEx and mods for Subnautica: Below Zero on macOS is to own Subnautica: Below Zero on Steam and follow the instructions for Steam installation in [the idiot's guide to macOS installation](Idiot's-guide-to-macOS-installation). However, it is possible to run most of the latest mods by following this guide.

QModManager is not supported via this installation method, nor are any mods which require it:

- QModManager requires the use of BepInEx patchers, and this installation method only supports BepInEx plugins.

***

Please only follow these instructions if you do not own the game via Steam. If you own the game via Steam, it is recommended to instead follow the instructions in [the idiot's guide to macOS installation](Idiot's-guide-to-macOS-installation).

**YOU WILL NEED TO FOLLOW THESE INSTRUCTIONS AGAIN WHENEVER SUBNAUTICA: BELOW ZERO UPDATES, SO YOU SHOULD PROBABLY BOOKMARK THIS PAGE**

1. First, you will need to find the folder where Subnautica: Below Zero is installed in your Terminal.
   
   Example for Epic Games Launcher:
      
   1. Find Subnautica: Below Zero in your game library and then click the three dots and choose `Manage`. In the window which opens, look for the line `Installation`. There will be an option to uninstall Subnautica: Below Zero, but beside that there is a folder icon. Click this icon and it will open a Finder window where Subnautica: Below Zero is installed.
      
      ![image](https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/ba08f822-8cd4-4ac8-9f86-444917119678)
      
   1. Now, hold the `Option` key to reveal the path bar at the bottom of the Finder window, and right-click on the final folder of the path bar (should be "SubnauticaZero") and click `Open in Terminal` from the menu.
      
      ![image](https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/9f570263-094f-4ee8-b082-be7c3b073573)
      
      Assuming you have a terminal window open, you can now skip ahead to step 2 of this guide.
      
      **Note:** On some macOS versions you may not see the option to `Open in Terminal`. In this case, follow these steps:
      
      1. Right-click on the final folder of the path bar and click `Copy "SubnauticaZero" as Pathname`.
      
      1. Then, open Terminal from the Launchpad.
      
      1. In the Terminal window, type the following command, replacing <PASTE THE PATHNAME HERE> with the pathname you just copied, and then press enter:
         ```sh
         cd "<PASTE THE PATHNAME HERE>"
         ```
         
         **Note:** Make sure to remove the <>, but leave in the ""! It should look something like this once pasted properly:
         
         ![image](https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/f26cfda3-6334-48e1-9177-f8de9e66b9cb)
         
         You can now continue to step 2 of this guide.
         
   If you don't own Subnautica: Below Zero on Epic Games and are unable to determine how to find your Subnautica: Below Zero installation folder, you will need to follow these steps:
   
   1. Open Terminal from the Launchpad.
   
   1. Copy and paste the following command into the Terminal and run it:
   
      ```sh
      "/System/Library/Frameworks/CoreServices.framework/Versions/A/Frameworks/LaunchServices.framework/Versions/A/Support/lsregister" -dump | grep -E "/SubnauticaZero.app" | rev | cut -d '/' -f2- | rev | cut -d '/' -f2- | cut -d '(' -f 1 | sed 's/^/\//'
      ```
   
      ![image](https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/8c3cb798-6858-42ce-b774-89d8bce8450c)
      
      In my case, I have Subnautica: Below Zero installed with Steam, and it prints possible locations where Subnautica: Below Zero might be installed in the Terminal.
      
      To determine which one is correct:
      
      1. Copy the path you want to check from the Terminal, then from the Finder menu bar click `Go` -> `Go to Folder...` and paste in the path you copied.
      
      1. In the Finder window which opens, locate `SubnauticaZero.app` (you probably won't see the `.app` part), right-click it and choose `Show Package Contents`.
         
         ![image](https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/7ee762af-dd97-4f01-88cf-f0114a8c819a)
         
      1. Now, if you view the contents as a list (if you don't know how, you can right-click in the folder and choose `View` -> `as List`), and click the little arrow to expand the `Contents` folder, you should see something like this (note I also expanded the `Frameworks` folder inside `Contents`):
         
         ![image](https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/9fc6daa3-7557-4b2a-a137-befd5de42641)
         
         What you're looking for here are these two key things that highlight this is the right folder:
         
         1. The `SNAppData` folder at the bottom - this is where Subnautica: Below Zero stores your save games. 
         1. The `UnityPlayer.dylib` file within `Frameworks` - this is the backbone of the Unity game engine which Subnautica: Below Zero runs on.
         
         If you don't see these, _you are not in the right place_ and need to try again with another path.
         
      1. Next, simply go back to your Terminal window and type the following command:
         
         ```sh
         cd "<PASTE THE PATH HERE>"
         ```
         
         **Note:** Make sure to remove the <>, but leave in the ""! It should look something like this once pasted properly:
         
         ![image](https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/f26cfda3-6334-48e1-9177-f8de9e66b9cb)
         
         You can now continue to step 2 of this guide.
         
   If you were still unable to determine how to find your Subnautica: Below Zero installation folder, there is one last thing you can try:
   
   1. Open Terminal from the Launchpad if it's not already open.
   
   1. Copy and paste the following command into the Terminal and run it:
   
   ```sh
   sudo find / -iname SubnauticaZero.app 2>/dev/null | grep '^/' | rev | cut -d '/' -f2- | rev
   ```
   
   This command will require you to enter your password. It will also take a long time to complete as it will search every possible location on your Mac for Subnautica: Below Zero, and you will see nothing happening in the Terminal while it is running. You will likely be prompted multiple times to give permission to Terminal to access certain folders. You will want to click `Allow` for all of these, to make sure the command is able to check every location on your Mac.
   
   Once it has completed, you will see a list of possible paths where Subnautica: Below Zero might be installed printed in the Terminal. Use the instructions above to check if any of these folders are correct and navigate your Terminal to the correct folder, then continue on with step 2.
   
1. Hopefully it wasn't too arduous for you to get to this step. The rest is pretty simple.
   
   1. Open this website in a new tab: [https://tobey.me/mods/bepinex/hardpatcher/](https://tobey.me/mods/bepinex/hardpatcher/)
      
   1. Copy the command under the heading [`macOS/Linux`](https://tobey.me/mods/bepinex/hardpatcher/#macos-and-linux), paste it into your Terminal window (which MUST be navigated to your Subnautica: Below Zero installation folder), and run it.
      
      It will take a while to complete as it needs to download and execute some code I wrote to patch your game. Until it has finished downloading the necessary requirements, you won't see anything happening in the Terminal - just wait. Once it has finished, you should see the line `Hardpatched successfully!` at the end.
      
      ![image](https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/edad3213-b5fb-4af8-b5ed-717b0fe4235e)
      
1. Finally we are ready to install the BepInEx Pack.
   
   1. Download [Tobey's BepInEx Pack for Subnautica: Below Zero](https://www.nexusmods.com/subnauticabelowzero/mods/344). You can get this either [from the Files tab on Nexus Mods](https://www.nexusmods.com/subnauticabelowzero/mods/344?tab=files), or [here on GitHub](https://github.com/toebeann/BepInEx.SubnauticaZero/releases/latest), whichever you prefer.
   
   1. Open your Subnautica: Below Zero installation folder in Finder (where the `SubnauticaZero.app` is). If you already closed it but still have Terminal open from running the hardpatcher, you can simply paste and run the following command in Terminal:
      
      ```sh
      open .
      ```
      
      ![image](https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/4b52ceeb-e6fd-441e-ae83-f3e3e89d8d8d)
      
   1. Move the contents of the BepInEx pack archive you previously downloaded into this folder.
      
      ![image](https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/0f0ba9e4-7de3-4531-bccc-62ad392ca3f5)

1. Now let's check BepInEx is working. One of the best ways to do this is to install a simple BepInEx plugin such as [Configuration Manager](https://www.nexusmods.com/subnautica/mods/1112):
   
   1. Download the latest version of [Configuration Manager](https://www.nexusmods.com/subnautica/mods/1112)
   
   1. Drag the contents of the archive into the `BepInEx` folder so that the `.dll` and `.xml` files are in the `BepInEx\plugins` folder. It should look like this when done correctly:
      
      ![image](https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/e21554c2-4ff8-4e99-9320-93c900251b8f)
      
   1. Run Subnautica: Below Zero as normal (e.g. launch via Epic Games Launcher). Once you reach the main menu, press F5. If everything is working you should see the Configuration Manager window pop up:
      
      ![image](https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/199f4e8c-e1de-4010-89c9-30988002a0d9)
      
      And now ready to go wild installing mods. Have fun!

***

If you ran into any unexpected issues while following this guide, please feel free to send a DM on discord to `toebean` explaining the issue and I'll reply when I remember to check my message requests.