**This guide was written for macOS Monterey. The instructions below should still work for other versions of macOS, but there may be some slight differences.**

If you run into any unexpected issues while following this guide, join the [Subnautica Modding discord server](https://discord.gg/UpWuWwq) and send a message in one of the #help-and-support channels describing your problem. Make sure to mention you were following this guide, and what step you got stuck on, and I or someone else will help you out.

***

## Prerequisites

- You must own Subnautica: Below Zero on Steam for QModManager to work.

- Make sure you have BepInEx v5.4.21-payload.1.5.1 or newer successfully installed and working. Follow [the idiot's guide to macOS installation](Idiot's-guide-to-macOS-installation) if you are unsure!

## Installation

1. [Download the latest version of QModManager for Subnautica: Below Zero](https://www.nexusmods.com/subnauticabelowzero/mods/1?tab=files).

1. Find Subnautica: Below Zero in your Steam library, then right-click it and choose `Manage` -> `Browse local files`.
   
   ![image](https://github.com/toebeann/BepInEx.SubnauticaZero/assets/45315526/a5c38661-21b8-4cbb-9f6f-4ae3afb4323a)

1. Navigate into the `BepInEx` folder
   
   ![image](https://github.com/toebeann/BepInEx.SubnauticaZero/assets/45315526/4f58680d-6b3e-45f8-b9e6-b7221906b9a4)
   
1. Open the downloaded QModManager archive and navigate into the `BepInEx` folder.
   
   ![image](https://github.com/toebeann/BepInEx.SubnauticaZero/assets/45315526/623d5954-3945-4968-ad71-2307181ff685)
  
1. Select both the `patchers` and `plugins` folders from the downloaded QModManager archive's `BepInEx` folder, then copy and paste them into the game's `BepInEx` folder - it is important to copy, not move! When asked, choose to `Merge` folders.
   
   ![image](https://github.com/toebeann/BepInEx.SubnauticaZero/assets/45315526/40c7a50b-1185-47e0-a064-0dc690993d60)

1. In the downloaded QModManager archive, navigate into the `BepInEx/core` folder. Select both the `0Harmony12.dll` and `0Harmony109.dll` files, then drag them onto the game's `BepInEx/core` folder.
   
   ![image](https://github.com/toebeann/BepInEx.SubnauticaZero/assets/45315526/85674926-52ad-4f30-bd5e-dff9d9ebcde8)

1. At this point, you should be done! Run the game and you should see the Mods tab in the Options menu, and it should contain a heading for QModManager.
   
   ![image](https://github.com/toebeann/BepInEx.SubnauticaZero/assets/45315526/3038e521-0afa-4578-abed-4fba6eedc553)
   
   This means QModManager is successfully installed, and you can install mods for QModManager to the game's `QMods` folder which has been generated.
   
   In some rare cases, you may need to perform these additional steps to get QModManager to work:
   
   1. Navigate to the game's `BepInEx/plugins/QModManager` folder
   1. Rename `QModInstaller.dll` to `QModInstaller.dll.BACKUP`
   1. Rename `QModInstaller.dll.PATCHED` to `QModInstaller.dll`
   
   If you do not see a `QModInstaller.dll.PATCHED` file, this is usually because this operation was performed automatically for you.

***

If you ran into any unexpected issues while following this guide, join the [Subnautica Modding discord server](https://discord.gg/UpWuWwq) and send a message in one of the #help-and-support channels describing your problem. Make sure to mention you were following this guide, and what step you got stuck on, and I or someone else will help you out.