**This guide was written for macOS Monterey. The instructions below should still work for other versions of macOS, but there may be some slight differences.**

Note that while the images refer to Subnautica, this is just because I am too lazy to take new screenshots. Just pretend that the screenshots refer to Subnautica: Below Zero.

If you run into any unexpected issues while following this guide, please feel free to send a DM on discord to `toebean` explaining the issue and I'll reply when I remember to check my message requests.

***

**IMPORTANT NOTE**: If you wish to also use QModManager, it is _highly_ recommended to follow this guide first to get BepInEx working, and then follow the [Installing QModManager on macOS](Installing-QModManager-on-macOS) guide to get QModManager to work on macOS. Note that QModManager is only available for macOS if you own the game on Steam.

***

## Epic Games and other non-Steam platforms

[Click here for a full guide on installing Tobey's BepInEx Pack for Subnautica: Below Zero on macOS for non-Steam platforms](Installing-on-macOS-via-hardpatching-(for-non‐Steam-platforms,-e.g.-Epic-Games-etc.))

## Steam

1. Download [Tobey's BepInEx Pack for Subnautica: Below Zero](https://www.nexusmods.com/subnauticabelowzero/mods/344). You can get this either [from the Files tab on Nexus Mods](https://www.nexusmods.com/subnauticabelowzero/mods/344?tab=files), or [here on GitHub](https://github.com/toebeann/BepInEx.SubnauticaZero/releases/latest), whichever you prefer.
   
1. Find Subnautica: Below Zero in your Steam library, then right-click it and choose `Manage` -> `Browse local files`.
   
   ![image](https://user-images.githubusercontent.com/45315526/215345592-155f95f9-690b-4384-8285-b0667154c48e.png)
   
1. Move the contents of the BepInEx archive you downloaded in step 1 into this folder.
   
   ![image](https://user-images.githubusercontent.com/45315526/215345943-b4b282d6-0471-4aa9-beda-0be647a88ea9.png)
   
   **Note**: The contents of the archive may have changed since this screenshot was taken, make sure to move all files and folders from the downloaded archive into the folder, whether they appear in this screenshot or not.
   
1. 1. Hold the `Option` key to reveal the path bar at the bottom of the Finder window:
      
      ![image](https://user-images.githubusercontent.com/45315526/215346057-c64b0a42-feff-447b-a965-3bc9b9430a76.png)
      
   1. Then, right-click on the final folder of the path bar (usually "SubnauticaZero") and click `Open in Terminal` from the menu.
      
      ![image](https://user-images.githubusercontent.com/45315526/215346129-aad0cbf4-842b-4bd0-92b2-afd3febb5846.png)
      
      **Note**: On some macOS versions you may not see the option to `Open in Terminal`. In this case, follow these steps:
      
      1. Right-click on the final folder of the path bar and click `Copy "SubnauticaZero" as Pathname`.
      
      1. Then, open Terminal from the Launchpad.
      
      1. In the Terminal window, type the following command, replacing `<PASTE THE PATHNAME HERE>` with the pathname you just copied, and then press enter:
      
      ```sh
      cd "<PASTE THE PATHNAME HERE>"
      ```
      
      **Note**: Make sure to remove the `<>`, but leave in the `""`! It should look like this once pasted properly:
      
      ![image](https://user-images.githubusercontent.com/45315526/215370531-ca78ba7c-7d7d-4d08-b1b0-38ee0df796e9.png)
      
      You can now continue with the rest of this guide.
      
1. In the Terminal window, paste the following command and then press enter:
   
   ```sh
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
   
1. Drag the contents of the archive into the `BepInEx` folder so that the `.dll` and `.xml` files are in the `BepInEx/plugins` folder. It should look like this when done correctly:
   
   ![image](https://user-images.githubusercontent.com/45315526/215347502-6167b59a-e28f-4d78-8818-60b49e6d0229.png)
   
1. Run the game via Steam. Once you reach the main menu, press F5, and if everything is working you should see the Configuration Manager window pop up:
   
   ![image](https://user-images.githubusercontent.com/45315526/215347540-4f26a2a6-1756-4ae6-8809-6fe765d5d0f3.png)
   
And now you're ready to go wild installing mods. Have fun!

***

If you wish to also use QModManager, you will need to follow the [Installing QModManager on macOS](https://github.com/toebeann/BepInEx.SubnauticaZero/wiki/Installing-QModManager-on-macOS) guide to get QModManager to work on macOS. Note that QModManager is only available for macOS if you own the game on Steam.

***

If you ran into any unexpected issues while following this guide, please feel free to send a DM on discord to `toebean` explaining the issue and I'll reply when I remember to check my message requests.