# Installation

**Compatibility: Planet Nomads Multiplayer supports vanilla Planet Nomads 1.0.7.2 only (Steam or GOG). Wand and imported custom blueprints that overwrite existing block IDs are not supported.**

If you wish to use a blueprint with modified blocks, open it in single player, remove the modded objects and re-export after replacing them with vanilla blocks.

## Windows — Multiplayer Manager 0.1.100

![INSTALL screen](images/install.jpg)

1. Download the **0.1.100 Manager installer** from [GitHub Releases](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/releases) and run the setup executable.
2. Open **Planet Nomads Multiplayer Manager** using its desktop icon or Start Menu shortcut.
3. Under **INSTALL**, choose the component you want:
   - **INSTALL CLIENT** — select your existing Planet Nomads game folder (containing `PlanetNomads.exe`), enter your player name, then install.
   - **INSTALL SERVER** — select a dedicated-server destination, then install.
4. You can install either component without installing the other. If you install the second component later, the first installation is left unchanged.
5. For server hosting, open **SERVER**, choose the world, name, player limit, port and optional password, then click **SAVE SETTINGS**.
6. Under **LAUNCH**, click **LAUNCH SERVER**. Use **PLAY GAME** to launch the client if installed locally.

**Manager requirements:** Windows 10/11 and **.NET 8 Desktop Runtime (x64)**. Client installation also requires Planet Nomads **1.0.7.2**. The original game can be purchased from [GOG](https://www.gog.com/en/game/planet_nomads) (DRM-free) or [Humble Store](https://www.humblebundle.com/store/planet-nomads) (Steam keys, subject to availability). Both versions can play together in multiplayer.

Three ready-to-play starter worlds are included: Day1, Day2 and Day3. See [starter worlds](SERVER.md#included-starter-worlds) for their different terrain settings. To use your own single-player world, follow the [world setup instructions](SERVER.md#using-your-own-world).

## Standalone client — manual installation

The [standalone client releases](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/releases) provide the client without the Manager. Choose the **0.4.99 Standalone Client** package. A matching **0.4.99 dedicated server** is required.

1. Download the standalone client ZIP from the **0.4.99 Standalone Client** release.
2. Open the Planet Nomads installation folder containing `PlanetNomads.exe`.
3. Extract the ZIP **directly into that folder**, preserving its directory structure. It includes BepInEx, the matching multiplayer and TNet plugins, configuration files, Doorstop, `winhttp.dll`, and the `version.txt` file required for game version 1.0.7.2 compatibility (including GOG installations).
4. Launch the game and select **Multiplayer** on the main menu.

### SteamOS / Linux using Proton (experimental)

For the standalone client under Proton, set the game's **Steam → Properties → General → Launch Options** to:

```text
WINEDLLOVERRIDES="winhttp=n,b" %command%
```

This makes Proton load the supplied BepInEx `winhttp.dll` proxy before Wine's built-in DLL. Without the override, the game may launch while BepInEx and the multiplayer menu do not.

Multiplayer has been played on Steam Deck using Proton. The first world load may require reconnecting; subsequent joins have worked in testing. SteamOS/Linux client support is experimental.

**Dedicated-server hosting is Windows-only.** The standalone ZIP contains the client, not the server.

## Blueprint sharing (Steam and GOG)

The Replicator exports blueprints into the local `UserConstructions` folder on both Steam and GOG. You can ZIP and share the complete numbered blueprint folder without Steam Workshop. See [Blueprint sharing instructions](BLUEPRINTS.md) for the folder location and an example using the Multiplayer Rover.

## Renew World

The Manager allows server owners to restore a world to its first-launch recovery copy without reinstalling the server. The server must be shut down before using **SERVER → RENEW WORLD**. This resets gameplay progress and constructions while preserving known player identities, administrator roles and bans. See [server world renewal](SERVER.md#renew-world).

## Updates and removal

> **Upgrading:** Existing 0.4.x multiplayer worlds can be retained when updating to 0.4.99. No world reset or server reinstallation is required. Back up the entire world folder and update both client and server. Multiplayer worlds from before 0.4.0 remain incompatible; those require a fresh world.

![Separate client and server update controls in Manager](images/manager-install-0.1.24.png)

The INSTALL screen has separate client and server destinations. Once a component is installed, its button becomes **UPDATE CLIENT** or **UPDATE SERVER** when a newer version is available.


- The manager detects the client and server independently. **UPDATE CLIENT** or **UPDATE SERVER** appears when the included version is newer than the installed component.
- Updating one component leaves the other unchanged.
- If managed files have changed outside the Manager, the Manager detects those changes and handles confirmation and backup before replacement. 
- Manager 0.1.100 bundles matching multiplayer client and dedicated server **0.4.99**. Update both components together.
- Version 0.4.95 fixes premature completion of the **National Geographic** quest. All six distinct species must be scanned; affected saves reopen the objective without awarding missing scans. See [the latest release notes](../README.md#whats-new-in-0495).
- Version 0.4.94 fixes the **Get Out** objective on mothership arrival while retaining replayable endings. See [the 0.4.94 release notes](../README.md#whats-new-in-0494).
- Version 0.4.93 adds player suit colours and remote player audio. See [the 0.4.93 release notes](../README.md#whats-new-in-0493).
- Version 0.4.91 adds the multiplayer mothership finale and fixes replicator material deduction and mover placement. See [the 0.4.91 release notes](../README.md#whats-new-in-0491).
- Version 0.4.74 fixes the Monolith virus choice being triggered without confirmed item insertion. Completed endings in existing saves remain unchanged. See [the 0.4.74 release notes](../README.md#whats-new-in-0474).
- Version 0.4.73 fixes shared pylon progress when override matrices are inserted and recounts installed matrices on server restart. See [the 0.4.73 release notes](../README.md#whats-new-in-0473).
- Version 0.4.72 fixes server crashes from excess blueprint generator energy and client joins involving modified weld values. See [the 0.4.72 release notes](../README.md#whats-new-in-0472).
- Version 0.4.70 fixes server-confirmed pylon activation and shared quest progress. See [the 0.4.70 release notes](../README.md#whats-new-in-0470).
- Version 0.4.69 fixes monument and alien wreck marker persistence and restores completed alien quest recipe unlocks, including Virus Extract, without replaying quest rewards. Previously unsaved marker discoveries may need to be rediscovered. Factory backlog handling from 0.4.68 is retained. The vehicle readiness, mining material filter, removed beacon marker and direct-from-storage item consumption fixes from 0.4.67 are retained. Previous industrial performance and profile backup improvements are retained. See [the 0.4.69 release notes](../README.md#whats-new-in-0469).
- Corrected excess material refunds and reduced stuttering when unwelding machinery and connected constructions. Cutting resumes when the machinery is ready. See [the 0.4.52 release notes](../README.md#whats-new-in-0452).
- The new Admin Tablet provides in-game player moderation, promotion and demotion by the owner, and teleport/summon controls. The Manager's **LAUNCH → ADMIN** tab provides connected and offline player management, persistent bans and unbanning. See [the 0.4.51 release notes](../README.md#previous-release-0451) and [Manager administration](MANAGER.md#admin--player-management).
- Standard and Admin Replicator printing now accept valid empty production properties, fixing blueprint placement failures affecting production machinery ([Issue #110](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/110)). Copied manufacturing queues and production progress are still cleared where required. Failed build attempts display one warning each, with duplicate callbacks suppressed and detailed diagnostic logging retained. See [the 0.4.44 release notes](../README.md#previous-release-0444).
- Containers and conveyors can now be welded in any order. Completed containers remain independently accessible until a fully welded connecting path is established. Storage networks merge or separate automatically as components are welded or unwelded. This fixes the construction failures reported in [Issue #107](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/107). See [the 0.4.42 release notes](../README.md#previous-release-0442).
- Take All now transfers all items that fit into the player's inventory in one click, leaving excess items in the source container. Fixed incorrect inventory-full messages and a server crash affecting inventory transfers in newly created worlds. See [the 0.4.41 release notes](../README.md#previous-release-0441).
- Administrators can now print fully welded local blueprints for free in Survival and Free Roam. While connected as an administrator, use **ESC → Options → Gameplay → ADMIN MODE** to enable or disable admin tools without reconnecting. This option is only available from the in-game Escape menu while connected to a server. See [the 0.4.40 release notes](../README.md#previous-release-0440).
- Large connected inventories now open much faster. The update also fixes blueprint loading crashes and allows worlds affected by the corrected purifier queue and duplicate block identity failures to recover. See [the 0.4.38 release notes](../README.md#previous-release-0438).
- Worlds affected by the construction payment crash (Issue #95) are automatically repaired on server startup, preserving inventories and manufacturing progress. Electrical disconnect controls now save wiring changes correctly. See [the 0.4.36 release notes](../README.md#previous-release-0436).
- Mining rigs affected by the extraction issue recover automatically. Worlds affected by the water purifier connection crash are repaired on server startup. Update both components and reopen the existing world after backing it up. See [the 0.4.34 release notes](../README.md#previous-release-0434).
- The 0.4.95 server automatically reconciles existing worlds affected by the pipe registration ordering defect associated with Issue #88. Back up the complete world folder and update both components before reopening the affected world; do not delete individual databases. See [Pipe Network Persistence and Server Stability](../README.md#pipe-network-persistence-and-server-stability).
- Enclosed cockpit water exclusion and protected underwater/high-altitude construction are included. Existing compatible constructions automatically gain protected interiors; no new world or additional installation is required. See [Underwater Construction](../README.md#underwater-construction--new-feature).
- Radar coverage and the single custom waypoint are now shared and persistent. Clients render their own maps without delaying gameplay entry. See [Shared Planetary Mapping](../README.md#shared-planetary-mapping).
- The Go Away Gun is automatically available to server administrators. See the [tool acquisition and controls](../README.md#go-away-gun--server-administration-tool).
- Existing affected Creative generators are automatically corrected during startup or registration; no dismantling is required.
- Missing presentation settings are automatically added to existing `server.cfg` files by the Manager. Existing values are preserved. See [presentation settings](SERVER.md#presentation-settings-in-0420).
- Missing exploration loot in affected existing worlds is repaired automatically when the updated server starts. No manual database repair is required.
- Keep a backup of old worlds for use with their matching older release. When upgrading from before 0.4.0, start a fresh world using the bundled templates or a newly created vanilla world. Existing 0.4.x worlds can be retained. See [the previous 0.4.67 release](../README.md#previous-release-0467) and [the latest 0.4.99 update](../README.md#whats-new-in-0499).
- **UNINSTALL** removes manager-managed client/server files while preserving saved worlds and unrelated files. Modified managed files may be retained.
- Windows **Uninstall** removes the manager application and shortcuts.

## Clean server installation (upgrading from before 0.4.0)

Only servers upgrading from before 0.4.0 require fresh worlds. For those servers, uninstalling and reinstalling is the recommended clean installation route. Existing 0.4.x servers can use UPDATE SERVER instead.

1. Shut down the dedicated server using **LAUNCH → SHUTDOWN**.
2. Back up the entire existing server folder (including Saves and any custom configuration) to a separate location if you want to retain your old worlds.
3. In Multiplayer Manager 0.1.100, open **INSTALL**, select the existing server installation and use the server's **UNINSTALL** control. Do not uninstall the game client.
4. Uninstalling may preserve saved worlds and other unmanaged files. Move any remaining old server folder to a separate archive location, or choose a new empty server installation directory. Do not reinstall over retained old world databases.
5. Select **INSTALL SERVER** to install 0.4.99 with clean Day1, Day2 and Day3 starter worlds.
6. Under **SERVER**, select a fresh world, configure your server settings and click **SAVE SETTINGS**. Update the multiplayer client to 0.4.99 before connecting.
7. Launch the server normally.

**Do not copy older multiplayer world databases back into the new installation.** Retain old backups only for use with their matching older server version. A clean server installation does not require uninstalling Planet Nomads or deleting local blueprints.

See [dedicated server setup](SERVER.md#clean-server-installation-upgrading-from-before-040) for further server information.

## Recovering work after disconnection

If a live connection is lost, the **DISCONNECTED** screen shows a brief reason and a **Backup Blueprints** option. Further progress is local and will not be saved to the server. Export new or modified constructions with the Replicator before leaving, then print the saved local blueprints after reconnecting. See [the recovery instructions](BLUEPRINTS.md#recovering-constructions-after-a-disconnection). Local saves do not replace full server backups.

## Persistent multiplayer hotbars

All ten hotbar pages (100 slots) are saved locally against your multiplayer player profile. Your layout follows you between sessions, worlds and servers, including after unexpected disconnections and game restarts. Depleted items show zero and are greyed out until replenished; locked construction blocks remain unavailable until unlocked. Single-player behaviour is unchanged.

Version 0.4.8 fixed a world-loading issue by waiting until the game's player and inventory systems are ready before restoring hotbars. Existing layouts are retained automatically.

## Player backup

Under **OPTIONS**, use **BACKUP PROFILE** to save your player configuration, local saves and multiplayer identity. **RESTORE PROFILE** restores that backup.

Automatic profile backup is skipped when another `PlanetNomads.exe` client is still running and may be holding shared profile files open. Normal automatic backup is attempted when the final managed client exits. Dedicated-server world backups are separate.

**Keep profile backup ZIPs private.** They contain the identity information used by your multiplayer character.
