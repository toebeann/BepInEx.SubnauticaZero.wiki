**This guide was written for macOS Monterey. The instructions below should still work for other versions of macOS, but there may be some slight differences.**

Note that while the images refer to Subnautica, this is just because I am too lazy to take Below Zero screenshots. Just pretend that the screenshots refer to Below Zero.

If you run into any unexpected issues while following this guide, please feel free to send me a DM `toebean#0001` on discord explaining the issue and I'll reply when I remember to check my message requests.

***

**IMPORTANT NOTE**: If you later install QModManager, please make sure to choose **NOT** to overwrite any files when you do.

This is because QModManager overwrites this pack's files with an old version of BepInEx, and many BepInEx plugins require the latest version. QModManager is compatible with this pack's version of BepInEx.

If you do overwrite files when you install QModManager, you will need to reinstall this pack for some BepInEx plugins to work.

You will also need to follow the instructions on the page [Getting QModManager to work on macOS](Getting-QModManager-to-work-on-macOS) after following this guide to get QModManager to work on macOS.

***

At this time, the best way to install the BepInEx Pack for Subnautica: Below Zero on macOS is by following these instructions:

1. Download the `unix` version of the BepInEx Pack for Subnautica: Below Zero. You can get this either [from the Files tab on Nexus Mods](https://www.nexusmods.com/subnauticabelowzero/mods/344?tab=files), or [here on GitHub](https://github.com/toebeann/BepInEx.SubnauticaZero/releases/latest), whichever you prefer.
   
1. Find Subnautica: Below Zero in your Steam library, then right-click it and choose `Manage` -> `Browse local files`.
   
   ![image](https://user-images.githubusercontent.com/45315526/215345592-155f95f9-690b-4384-8285-b0667154c48e.png)
   
1. Move the contents of the BepInEx archive you downloaded in step 1 into this folder.
   
   ![image](https://user-images.githubusercontent.com/45315526/215345943-b4b282d6-0471-4aa9-beda-0be647a88ea9.png)
   
1. If you aren't using QModManager mods, skip to step 5. Otherwise, follow these steps:
   
   1. Open the `BepInEx` folder, and from here open the `config` folder.
   1. Rename the file `BepInEx.cfg` to `BepInEx.stable.cfg`.
   1. Rename the file `BepInEx.legacy.cfg` to `BepInEx.cfg`.
   1. Now navigate back to the game folder which contains `Subnautica.app` and the `BepInEx` folder to continue with this guide.
   
   **Note**: Please remember to undo these changes if you later stop using QModManager mods.
   
1. 1. Hold the `Option` key to reveal the path bar at the bottom of the Finder window:
      
      ![image](https://user-images.githubusercontent.com/45315526/215346057-c64b0a42-feff-447b-a965-3bc9b9430a76.png)
      
   1. Then, right-click on the final folder of the path bar (usually "SubnauticaZero") and click `Open in Terminal` from the menu.
      
      ![image](https://user-images.githubusercontent.com/45315526/215346129-aad0cbf4-842b-4bd0-92b2-afd3febb5846.png)
      
      **Note**: On older macOS versions, you may not see the option to `Open in Terminal`. In this case, follow these steps:
      
      1. Right-click on the final folder of the path bar and click `Copy "SubnauticaZero" as pathname`.
      
      1. Then, open Terminal from the Launchpad.
      
      1. In the Terminal window, type the following command, replacing `<PASTE THE PATHNAME HERE>` with the pathname you just copied, and then press enter:
      
      ```
      cd "<PASTE THE PATHNAME HERE>"
      ```
      
      **Note**: Make sure to remove the `<>`, but leave in the `""`! It should look like this once pasted properly:
      
      ![image](https://user-images.githubusercontent.com/45315526/215370531-ca78ba7c-7d7d-4d08-b1b0-38ee0df796e9.png)
      
      You can now continue with the rest of this guide.
      
1. In the Terminal window, paste the following command and then press enter:
   
   ```
   chmod u+x run_bepinex.sh
   ```
   
   ![image](https://user-images.githubusercontent.com/45315526/215346216-0b079550-33ab-4987-be33-7a45ca02e4e2.png)
   
   **Note**: It's normal for there to be no console output after entering this command.
   
1. Close the Terminal window. Back in the Finder window, again holding the `Option` key, right-click the final folder of the path bar and this time click `Copy "SubnauticaZero" as Pathname`.
   
   ![image](https://user-images.githubusercontent.com/45315526/215346372-56bdac30-dbf8-44f6-9d9d-0514ef319269.png)
   
   Your clipboard should now contain the full path to the Subnautica: Below Zero directory when you paste it with `Command + V`. For example, on my machine it looks like this:
   `/Users/tobey/Library/Application Support/Steam/steamapps/common/SubnauticaZero`
   
1. Back in your Steam library, right-click Subnautica: Below Zero and this time choose `Properties...` from the menu.
   
1. In the `General` tab, set your launch options like this, replacing `<PASTE THE PATHNAME HERE>` with the pathname you just copied:
   
   ```
   "<PASTE THE PATHNAME HERE>/run_bepinex.sh" %command%
   ```
   
   **Note**: Make sure to remove the `<>`, but leave in the `""`! It should look like this once pasted properly:
   
   ![image](https://user-images.githubusercontent.com/45315526/215346645-9a0670cd-f8e7-4d08-9a29-3fa50e5acd5c.png)
   
1. Run the game via Steam.
   
1. If you see a prompt warning you that "`libdoorstop_x64.dylib`" cannot be opened, follow these steps:
   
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

If you ran into any unexpected issues while following this guide, please feel free to send me a DM `toebean#0001` on discord explaining the issue and I'll reply when I remember to check my message requests.