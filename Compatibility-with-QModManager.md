## Is BepInEx compatible with QModManager?

**BepInEx itself is _fully_ compatible with QModManager.** In fact, QModManager _requires_ BepInEx.

However, **mods made for QModManager (hereafter _QMods_) do _not_ automatically work with BepInEx** - you still need QModManager installed and working to use them. BepInEx loads QModManager, and then QModManager loads QMods. That's how it has always been since QModManager v4.0 released. The only thing that has changed is that QModManager has been deprecated and will no longer receive updates.

However, as QModManager still works on Subnautica: Below Zero, it is currently possible to run all working QMods and BepInEx plugins side-by-side.

## Are there any caveats for QModManager compatibility?

- Some legacy QMods require the legacy BepInEx configuration to function correctly. Ensure you are using the `BepInEx.legacy.cfg` when using BepInex with QModManager, and that you are using the non-legacy configuration otherwise.

- QModManager ships with an old version of BepInEx. If you install QModManager after installing this BepInEx pack, you will be downgrading your version of BepInEx in the process, and some BepInEx plugins will stop working as they require a newer version of BepInEx. To remedy this, simply reinstall BepInEx after installing QModManager.