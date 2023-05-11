## Is BepInEx compatible with QModManager?

**BepInEx itself is _fully_ compatible with QModManager.** In fact, QModManager _requires_ BepInEx.

However, **mods made for QModManager (hereafter _QMods_) do _not_ automatically work with BepInEx** - you still need QModManager installed and working to use them. BepInEx loads QModManager, and then QModManager loads QMods. That's how it has always been since QModManager v4.0 released. The only thing that has changed is that QModManager has been deprecated and will no longer receive updates.

However, as QModManager still works on Subnautica: Below Zero, it is currently possible to run all working QMods and BepInEx plugins side-by-side. If an update is released for Subnautica: Below Zero which is incompatible with QModManager, such as the Living Large update which was released for Subnautica in December 2022, QModManager and QMods will no longer function on the latest version of the game, and as QModManager has been deprecated, it will never be updated.

## What if they release another update to Subnautica: Below Zero which breaks compatibility with BepInEx? Won't we end up in the same situation?

The major difference between BepInEx and QModManager is that BepInEx itself does not interact with or depend on the game assemblies to function, while QModManager does. This means that QModManager has been extremely brittle and prone to breaking whenever the game updates. BepInEx v5 only relies on the Unity game engine to function and is compatible with every version of Unity since Unity 5 (released in 2015), so it is extremely unlikely to stop working if the game updates.

Some BepInEx plugins or patchers might stop working when the game is updated if they rely on game code which has been changed by the update, but those which do not will be unaffected and continue to function. This means that only those mods which are specifically affected by an update will need to be updated, not all mods, and not BepInEx itself. This is part of the reason why the community is moving away from QModManager, why it has been deprecated, and why we believe BepInEx is the right mod loader for the future of Subnautica: Below Zero.

## Are there any caveats for QModManager compatibility?

- Some legacy QMods require the legacy BepInEx configuration to function correctly. Ensure you are using the `BepInEx.legacy.cfg` when using BepInex with QModManager, and that you are using the non-legacy configuration otherwise.

- QModManager ships with an old version of BepInEx. If you install QModManager after installing this BepInEx pack, you will be downgrading your version of BepInEx in the process, and some BepInEx plugins will stop working as they require a newer version of BepInEx. To remedy this, simply reinstall BepInEx after installing QModManager.