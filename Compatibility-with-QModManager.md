## Is BepInEx compatible with QModManager?

**BepInEx is _fully_ compatible with QModManager.** In fact, QModManager _requires_ BepInEx.

Mods made for QModManager (hereafter _QMods_) do _**not**_ automatically work with BepInEx - you still need QModManager installed and working. BepInEx loads QModManager, and then QModManager loads QMods. That's how it has always been since QModManager v4.0 released. The only thing that has changed is that QModManager has been deprecated and will no longer receive updates.

However, as QModManager still works on Subnautica: Below Zero, it is currently possible to run all working QMods and BepInEx plugins side-by-side.

## Are there any caveats for QModManager compatibility?

- Some legacy QModManager mods require the legacy BepInEx configuration to function correctly. Ensure you are using the `BepInEx.legacy.cfg` when using BepInex with QModManager, and that you are using the non-legacy configuration otherwise. Installing with [Vortex Mod Manager](https://www.nexusmods.com/about/vortex/) should handle this for you.

- QModManager ships with an old version of BepInEx. If you install QModManager after installing this BepInEx pack, you will be downgrading your version of BepInEx in the process, and some BepInEx plugins will stop working as they require a newer version of BepInEx. To remedy this, simply reinstall BepInEx after installing QModManager. Installing with [Vortex Mod Manager](https://www.nexusmods.com/about/vortex/) should handle this for you.