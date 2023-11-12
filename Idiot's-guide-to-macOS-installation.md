**This guide was written for macOS Monterey. The instructions below should still work for other versions of macOS, but there may be some slight differences.**

Please note that while the images refer to Subnautica, this is just because I am too lazy to take new screenshots. Just pretend that the screenshots refer to Subnautica: Below Zero.

If you run into any unexpected issues while following this guide, join the [Subnautica Modding discord server](https://discord.gg/UpWuWwq) and send a message in one of the #help-and-support channels describing your problem. Make sure to mention you were following this guide, and what step you got stuck on, and I or someone else will help you out.

***

**⚠️ IMPORTANT NOTE ⚠️**

If you wish to also use QModManager, it is _highly_ recommended to follow this guide first to get BepInEx working, and then follow [the guide to installing QModManager on macOS](Installing-QModManager-on-macOS).

***

* [Instructions for Epic Games and other non-Steam platforms](#epic-games-and-other-non-steam-platforms)
  
* [Instructions for Steam](#steam)
   
## Epic Games and other non-Steam platforms

The best way to run BepInEx mods in Subnautica: Below Zero is to launch the game with [Steam](https://store.steampowered.com/about/). Luckily, Steam provides a way to launch non-Steam games!

If you own the game on Steam, simply [click here to jump straight to the Steam installation instructions](#steam), otherwise read on.

**⚠️** Please ignore that the screenshots for this portion of the guide refer to Untitled Goose Game rather than Subnautica: Below Zero - I only have Subnautica: Below Zero on Steam and don't feel like buying it again! Just pretend that the screenshots show Subnautica: Below Zero wherever you see Untitled Goose Game.

1. First, you'll want to open the folder where your Subnautica: Below Zero app (`SubnauticaZero.app`) is located in Finder.
   
   Example for Epic Games Launcher:
   
   1. Find Subnautica: Below Zero in your Epic Games Launcher library, then right-click it and choose `Manage`.
      
      <img width="437" alt="image" src="https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/c0cd2215-fefa-4a8f-85c3-aa01b23e629a">
      
   1. On the `Installation` line, there is a folder icon next to the `UNINSTALL` button. Click the folder icon to open the folder where Subnautica: Below Zero is installed in Finder.
      
      <img width="710" alt="image" src="https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/9d89d86c-9afa-4865-baa4-f4b475cfbad7">
      
   1. Hold the `Option` key to reveal the path bar at the bottom of the Finder window, and make a note of the location where the game is installed. We'll need to know this when we add it to Steam.

      <img width="920" alt="image" src="https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/cd87313e-bc36-4793-ad42-ff112df4f4a8">
      
      **ℹ️** _Don't forget that the screenshots in this portion of the guide are using Untitled Goose Game as an example - I only own Subnautica: Below Zero on Steam!_
      
      Keep this Finder window open, it'll be useful later.
      
   If you don't own Subnautica: Below Zero on Epic Games and are unable to determine how to find your Subnautica: Below Zero installation folder, follow [the guide to locate it by brute force](Locating-Subnautica%3A-Below-Zero's-install-location-on-macOS-(the-brute-force-approach)), then come back to this guide once you have a Finder window open at its location, and make a note of the path.
   
1. Next, we need to add Subnautica: Below Zero to [Steam](https://store.steampowered.com/about/) as a non-Steam game, so that we can use Steam to launch Subnautica: Below Zero with mods:

   1. With Steam open, in the menu bar at the top of the screen click `Games` -> `Add a Non-Steam Game to My Library...`
      
      <img width="595" alt="image" src="https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/f36d4899-de3a-4b1e-8ae2-6bd0f0db8171">
      
   1. In the window that opens up, if Subnautica: Below Zero is in the list, simply tick the box next to it. Otherwise, follow these steps:
      
      1. Click Browse at the bottom of the `Add Non-Steam Game` window.
         
      1. Navigate to the folder where Subnautica: Below Zero is located which we noted earlier, select the Subnautica: Below Zero app and click `Open`.
         
         <img width="800" alt="image" src="https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/773a9cfb-22bb-402b-8fa8-4cf390034c75">
         
         **ℹ️** _In the case of Epic Games Launcher, games are usually found in the `Shared` user folder. To navigate to the game, I had to click `Desktop` on the left, then hold the `Option` key and click `Users` in the path bar at the bottom, and from there I could navigate into `Shared` -> `Epic Games` -> `SubnauticaZero` and select the Subnautica: Below Zero app (`SubnauticaZero.app`)._
         
   1. With the app selected in the `Add Non-Steam Game` window, click `Add Selected Programs` at the bottom.
      
      <img width="700" alt="image" src="https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/b7440fc1-99a4-4284-b60a-75728bf2244c">
      
      **ℹ️** _Don't forget that the screenshots in this portion of the guide are using Untitled Goose Game as an example - I only own Subnautica: Below Zero on Steam!_
      
With Subnautica: Below Zero added to Steam as a non-Steam game, you can now follow the below guide for Steam to install BepInEx and get mods running - just keep in mind that when the guide below tells you to browse the game folder via the Steam interface, you'll want to instead simply go back to the Finder window we opened earlier from Epic Games Launcher. If you closed it, follow step one above to open it again.

**ℹ️** If you find that launching the game via Steam for whatever reason doesn't work out for you, there is an alternative method to running the game with BepInEx, but it is not well supported and is incompatible with QModManager. Please only use it as a last resort. [Click here for a guide and more information](Installing-on-macOS-via-hardpatching-(for-non‐Steam-platforms,-e.g.-Epic-Games-etc.)).

## Steam

If you don't own the game on Steam, first [follow the instructions to add a non-Steam game to Steam](#epic-games-and-other-non-steam-platforms), then come back and follow these steps.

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