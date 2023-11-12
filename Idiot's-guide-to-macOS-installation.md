**This guide was written for macOS Monterey. The instructions below should still work for other versions of macOS, but there may be some slight differences.**

Please note that while the images refer to Subnautica, this is just because I am too lazy to take new screenshots. Just pretend that the screenshots refer to Subnautica: Below Zero.

If you run into any unexpected issues while following this guide, join the [Subnautica Modding discord server](https://discord.gg/UpWuWwq) and send a message in one of the #help-and-support channels describing your problem. Make sure to mention you were following this guide, and what step you got stuck on, and I or someone else will help you out.

***

**⚠️ IMPORTANT NOTE ⚠️**

If you wish to also use QModManager, it is _highly_ recommended to follow this guide first to get BepInEx working, and then follow [the guide to installing QModManager on macOS](Installing-QModManager-on-macOS).

***

## Prerequisites

If you don't own the game on Steam, you'll need to add it to Steam as a non-Steam game to run BepInEx on macOS. Follow [the guide to add a non-Steam game to Steam](https://github.com/toebeann/gib/wiki/Adding-non%E2%80%90Steam-games-to-Steam) if you're unsure how.

**ℹ️** If for whatever reason adding the game to Steam as a non-Steam doesn't work out for you, there is an alternative method to install BepInEx, but it is not well-supported. Please only use it as a last resort. [Click here for a guide and more information](https://github.com/toebeann/BepInEx.Subnautica/wiki/Installing-on-macOS-via-hardpatching-(for-non%E2%80%90Steam-platforms,-e.g.-Epic-Games-etc.)).

## Automated Installation with gib

By far the easiest, most foolproof way to get BepInEx working for Subnautica: Below Zero is to to use [gib](https://github.com/toebeann/gib) _(tobey's Guided Installer for BepInEx)_.

Simply download [Tobey's BepInEx Pack for Subnautica: Below Zero](https://www.nexusmods.com/subnauticabelowzero/mods/344), then follow the instructions in the [gib README](https://github.com/toebeann/gib#readme) to get BepInEx up and running.

## Manual Installation

If you're a glutton for punishment, follow these instructions to install manually:

1. Step one is to download BepInEx and put the files in your Subnautica: Below Zero installation folder:
   
   1. Download [Tobey's BepInEx Pack for Subnautica: Below Zero](https://www.nexusmods.com/subnauticabelowzero/mods/344). You can get this either [from the Files tab on Nexus Mods](https://www.nexusmods.com/subnauticabelowzero/mods/344?tab=files), or [here on GitHub](https://github.com/toebeann/BepInEx.SubnauticaZero/releases/latest), whichever you prefer.
   
   1. Find Subnautica: Below Zero in your Steam library, then right-click it and choose `Manage` -> `Browse local files`.
      
      **⚠️** _If you added Subnautica: Below Zero to Steam as a non-Steam game, simply open the Finder window where the Subnautica: Below Zero app (`SubnauticaZero.app`) is located instead._
      
      ![image](https://user-images.githubusercontent.com/45315526/215345592-155f95f9-690b-4384-8285-b0667154c48e.png)
      
   1. Move the contents of the BepInEx archive you downloaded into the folder with your Subnautica: Below Zero app (`SubnauticaZero.app`).
      
      **⚠️** The contents of the archive are the files and folders _inside_ the outer folder generated when you/Safari unzipped the downloaded archive. You want those _inner_ files and folders (`run_bepinex.sh` etc.) in **the same folder as the Subnautica: Below Zero app** like the below screenshot! Getting this wrong may result in some mods failing to work properly!
      
      ![image](https://user-images.githubusercontent.com/45315526/215345943-b4b282d6-0471-4aa9-beda-0be647a88ea9.png)
      
      **ℹ️** _The contents of the archive may have changed since this screenshot was taken - make sure to move all files and folders from inside the downloaded archive into the folder, whether they appear in this screenshot or not. However, the `run_bepinex.sh` file should **always** be here - **in the same folder as the Subnautica: Below Zero app** - as it is integral to this guide._
      
1. For step two, we need to make the `run_bepinex.sh` file executable, as this shell script is how we will launch the game with mods:
   
   1. Open Terminal from Launchpad by pressing `Command + Space`, typing `terminal` and pressing enter.
      
      <img width="600" alt="image" src="https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/f374da75-5c74-4b49-99c2-25daa296c504">
      
      **ℹ️** _This guide hasn't been tested with iTerm2 or other terminal apps. Use the standard terminal if you have problems._
      
   1. In the Terminal window, type the following command followed by a `Space`. **Don't press enter yet!**
      
      ```sh
      chmod u+x 
      ```
      
      **⚠️** _The `Space` after the `u+x` is important! Better to have too many spaces than not enough_ 😄
      
   1. Now, drag the `run_bepinex.sh` file from your Subnautica: Below Zero folder into the Terminal window:
      
      <img width="585" alt="image" src="https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/af2f670e-0f34-4a7d-928f-e778f3ba7209">
      
   1. Press enter to run the command:
      
      <img width="585" alt="image" src="https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/5b3c3424-6c7b-4ec3-bffd-6ad4589092fb">
      
      **ℹ️** _It's normal for there to be no output after running the command. If you get output, it _probably_ means you did something wrong. Check that you have a `Space` after the `u+x` and before the path to `run_bepinex.sh`, like in the screenshot above._
      
   1. You can now close the Terminal window.
      
1. Step three is telling Steam to launch the game via the `run_bepinex.sh` script:
   
   1. Back in the Finder window of your Subnautica: Below Zero folder, right-click the `run_bepinex.sh` file, and holding the `Option` key, click `Copy "run_bepinex.sh" as Pathname`.
      
      Your clipboard should now contain the full path to the `run_bepinex.sh` script in your Subnautica folder when you paste it with `Command + V`. For example, on my machine it looks like this:
      
      `/Users/toebean/Library/Application Support/Steam/steamapps/common/SubnauticaZero/run_bepinex.sh`
      
   1. In your Steam library, right-click Subnautica: Below Zero and this time choose `Properties...` from the menu.
      
   1. In the `General` tab (or the `Shortcut` tab if you have added Subnautica: Below Zero as a non-Steam game), set your launch options like this, replacing `<PASTE THE PATHNAME HERE>` with the pathname you just copied:
      
      ```
      "<PASTE THE PATHNAME HERE>" %command%
      ```
      
      **⚠️** Make sure to remove the `<>`, but leave in the `""`! It should look like this once pasted properly:
      
      ![image](https://user-images.githubusercontent.com/45315526/215346645-9a0670cd-f8e7-4d08-9a29-3fa50e5acd5c.png)
      
      **⚠️** _The quotes surrounding the path to `run_bepinex.sh` are important! Don't forget them!_
      
1. Run the game via Steam.
   
   If you see a prompt warning you that "`libdoorstop_x64.dylib`" cannot be opened, follow these steps:
   
   1. Open `System Preferences`.
   1. Go to `Security & Privacy` and select the `General` tab.
   1. Towards the bottom you should see a message saying that the program was blocked from opening. Click `Open Anyway` and confirm any prompts that pop up.
   1. Run the game via Steam, confirming any prompts that pop up.
   
At this point, assuming the game opens as normal, you're done! BepInEx is installed! You won't see any indication in-game that BepInEx is running, so it is suggested to install a simple plugin such as [Configuration Manager](https://www.nexusmods.com/subnautica/mods/1112) to check it's all working:

1. Download the latest version of [Configuration Manager](https://www.nexusmods.com/subnautica/mods/1112).
   
1. Drag the contents of the archive into the `BepInEx` folder so that the `.dll` and `.xml` files are in the `BepInEx\plugins` folder. It should look like this when done correctly:
   
   ![image](https://user-images.githubusercontent.com/45315526/215347502-6167b59a-e28f-4d78-8818-60b49e6d0229.png)
   
1. Run the game via Steam. Once you reach the main menu, press F5, and if everything is working you should see the Configuration Manager window pop up:
   
   ![image](https://user-images.githubusercontent.com/45315526/215347540-4f26a2a6-1756-4ae6-8809-6fe765d5d0f3.png)
   
And now you're ready to go wild installing mods. Have fun!

***

If you wish to also use QModManager, you will need to next follow [the guide to installing QModManager on macOS](Installing-QModManager-on-macOS).

***

If you ran into any unexpected issues while following this guide, join the [Subnautica Modding discord server](https://discord.gg/UpWuWwq) and send a message in one of the #help-and-support channels describing your problem. Make sure to mention you were following this guide, and what step you got stuck on, and I or someone else will help you out.