# Sharing Blueprints — Steam and GOG

**Compatibility: Planet Nomads Multiplayer supports vanilla Planet Nomads 1.0.7.2 only (Steam or GOG). Wand and imported custom blueprints that overwrite existing block IDs are not supported.**

Planet Nomads can export construction blueprints locally through the **Replicator**, including on GOG. Steam Workshop publishing is optional: the local blueprint folder can be shared directly.

## Modified blueprint values — 0.4.72

- Fixed a dedicated-server crash when a printed blueprint contains generator energy above normal capacity. Imported energy is capped to the generator’s supported maximum.
- Fixed clients disconnecting when joining a world containing a blueprint with modified weld values. Saved health and weld values are restored in line with the original game’s loading behaviour.

## Printing blueprints in multiplayer — 0.4.91

With matching multiplayer client and dedicated server **0.4.99**, the game's native Replicator registers printed constructions with the dedicated server, including blueprints saved locally and those obtained from Steam Workshop.

Standard and Admin Replicator printing now accept valid empty production properties, fixing blueprint placement failures affecting production machinery ([Issue #110](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/110)). Copied manufacturing queues and production progress are still cleared where required. Failed build attempts display one warning each, with duplicate callbacks suppressed and detailed diagnostic logging retained.

Containers and conveyors can now be welded in any order. Completed containers remain independently accessible until a fully welded connecting path is established. Storage networks merge or separate automatically as components are welded or unwelded. This fixes the construction failures reported in [Issue #107](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/107).

In Creative mode, the fix introduced in 0.4.21 corrects missing infinite fuel in blueprint-printed generators across all seven native fuel-catalogue entries. Existing affected generators are corrected during startup or registration without dismantling; stored items are preserved and Survival fuel consumption is unchanged.

- Printed vehicles and structures persist when players disconnect and reconnect.
- Generated child grids, suspension assemblies, electrical connections and functional component settings are included in construction synchronisation.
- Steam players can print Workshop constructions that GOG players can see and use when connected to the same dedicated server.
- The complete printed construction is uploaded using native construction data and committed together, rather than block by block. Electrical and pipe links, machine settings and other native metadata are registered with it.
- Large constructions now become interactive much faster; allow the registration to complete before use. Actual times depend on size, network and hardware.
- Failed registration is rolled back rather than leaving a partially persisted construction. Native health and weld values are preserved independently; rejected operations display a not-saved notification instead of deliberately disconnecting the client.

Indoor lights and illuminated pylons now retain their selected colours when blueprints are printed. Physics restoration for connected vehicle assemblies has also been improved when rejoining a world.

**Steam Workshop access:** If launching the Steam version through **Multiplayer Manager 0.1.100**, use **PLAY GAME**. It launches through Steam so that the game's native Steam integration and Workshop library are available. The Manager launches GOG installations directly through the game executable.

Steam Workshop access is not needed to use locally shared blueprint folders.

Custom block names and action keybindings defined in printed blueprints are captured and shared by the dedicated server (introduced in 0.3.60). Since version 0.3.62 the server also captures small and large flight rotor settings, including idle hover, stabilisation and forward/side steering.

**Custom blueprints that overwrite the properties of existing game block IDs are not supported.** Modified container capacities, altered machine behaviour and other non-vanilla block properties are outside multiplayer support.

If you wish to use a blueprint with modified blocks, open it in single player, remove the modded objects and re-export after replacing them with vanilla blocks.

## Underwater construction and protected interiors — 0.4.29

Existing and newly printed blueprints automatically generate protected interior volumes from compatible, fully welded structural geometry. No extra blueprint metadata, custom water exclusion blocks or manual conversion is needed. This allows players to print underwater bases, tunnels and garages, including constructions placed below the waterline.

Protected interiors move with their parent rigid grid. Independently articulated grids generate their own volumes. Unfinished blocks do not contribute to protection, and open doors do not invalidate a qualifying volume. Enclosed driver and passenger cockpits also benefit from corrected underwater oxygen, visual and audio behaviour.

See [Underwater Construction](../README.md#underwater-construction--new-feature) for details.

## Pipe network persistence — 0.4.30

The server corrects pipe registration ordering when functional blocks are removed and replaced at the same construction address. Existing worlds affected by this specific defect can recover through startup reconciliation while preserving inventory contents and production state. No blueprint conversion is needed. See [the 0.4.30 release notes](../README.md#previous-release-0430).

## Mining and water purification — 0.4.34

Existing and newly printed mining rigs, water pumps and purifiers benefit from the resource extraction and water purification fixes. No blueprint conversion is needed. See [the 0.4.34 release notes](../README.md#previous-release-0434).

## Construction and electrical fixes — 0.4.36

Failed construction material payments no longer cause incomplete machinery to crash the server. Electrical wiring disconnected using the radial menu or terminal disconnect icon is now saved correctly. Existing affected worlds can recover automatically on server startup without losing inventories or manufacturing progress. See [the 0.4.36 release notes](../README.md#previous-release-0436).

## Inventory and blueprint fixes — 0.4.38

Connected machine and container inventories now open much faster, even on large conveyor networks. Fixed crashes and stalled loading when restoring certain constructions, oversized saved purifier queues and duplicate block identities caused by splits or moves. Existing worlds affected by the corrected persistence failures can recover on startup without losing inventories or paid manufacturing progress. See [the 0.4.38 release notes](../README.md#previous-release-0438).

## Admin Replicator — 0.4.40

In Survival and Free Roam, administrators can select the **ADMIN** tab in the Replicator to access their local blueprints and print fully welded constructions at zero material cost. Electrical connections, conveyor networks and block settings are retained. Containers and generators are empty, batteries are fully charged, and manufacturing queues and unfinished production work are cleared.

To enable or disable the ADMIN tab, while connected as an administrator press **ESC → Options → Gameplay → ADMIN MODE**, then click **OK**. This option is only available from the in-game Escape menu while connected to a server. No reconnect is needed.

All newly printed blueprints in Survival and Free Roam now start without inherited manufacturing queues or partially completed production work. Normal printing still requires materials. Creative mode retains its existing behaviour. Modified Workshop blocks remain unsupported.

See [Admin Replicator](../README.md#admin-replicator) for details.

## Inventory fixes — 0.4.41

When collecting items from containers or machinery, **Take All** now transfers as much as the player's inventory can accommodate in one click. Excess items remain in the source container. This update also fixes incorrect inventory-full notifications and a server crash affecting inventory transfers in newly created worlds. See [the 0.4.41 release notes](../README.md#previous-release-0441).

## Player administration — 0.4.51

The Admin Tablet provides in-game player moderation and safe teleportation. Administrative equipment and Admin Replicator access respect **ADMIN MODE** and server-validated permissions. Newly promoted administrators receive their equipment immediately; demotion revokes access without removing existing tools. The Manager supports persistent player management and unbanning. See [Admin Tablet](../README.md#admin-tablet--in-game-player-administration) and [Manager administration](MANAGER.md#admin--player-management).

## Deconstruction fixes — 0.4.52

Corrected excess material refunds and reduced stuttering when unwelding machinery and connected constructions. Cutting resumes when the machinery is ready. See [the 0.4.52 release notes](../README.md#whats-new-in-0452).

## World renewal — Manager 0.1.66

Server owners can restore a world to its first-launch recovery copy through **SERVER → RENEW WORLD** while the server is shut down. Constructions and subsequent gameplay progress are reset. Locally exported Replicator blueprints remain available, as do client-side preferences. See [server world renewal](SERVER.md#renew-world). World renewal remains available in Manager 0.1.100.

## Industrial-scale performance — 0.4.66

Existing and newly printed industrial constructions benefit from improved inventory and resource processing, selective machinery updates and server production efficiency. No blueprint conversion is required. Vanilla block compatibility rules remain unchanged. See [the 0.4.66 release notes](../README.md#whats-new-in-0466).

## Vehicle readiness — 0.4.67 (retained in 0.4.91)

Partially welded components and their dormant connections no longer incorrectly block cockpit entry on otherwise operational vehicles. Unfinished components remain inactive until completed. This applies to existing and newly printed constructions; no blueprint conversion is required. See [the 0.4.67 release notes](../README.md#previous-release-0467).

## Administrator construction removal

The Go Away Gun introduced in 0.4.23 can freeze, unfreeze or permanently remove entire printed or manually built constructions, including articulated child grids. Aim at the construction you wish to freeze, unfreeze or remove. Left click toggles freeze physics mode; right click removes the construction after confirmation.

Removal includes stored contents and does not refund materials. Some remnants may be visible after removal, they'll be cleaned from your client on next rejoin. Airborne constructions may fall when unfrozen.

See the [Go Away Gun instructions](../README.md#go-away-gun--server-administration-tool) for administrator access and further details.

## Recovering constructions after a disconnection

If a live multiplayer connection is lost, 0.4.91 displays **DISCONNECTED**, a brief reason and a **Backup Blueprints** option. Further progress is local and will not be saved to the server. The loaded world remains available for local recovery.

To preserve newly built or modified vehicles and structures:

1. Before leaving the local world, use the game's **Replicator** to export the construction as a local blueprint.
2. Confirm that the blueprint appears in your local blueprint collection. You can also save the local world for your own use.
3. Return to the main menu and reconnect to the multiplayer server.
4. Select the saved local blueprint in the Replicator and print it in the server world. Normal construction material requirements still apply in Survival.

Steam Workshop publishing is not required; this recovery route works with local blueprints on Steam and GOG.

**A local save is not a complete multiplayer server backup.** It does not contain all authoritative server persistence databases. Do not replace the server's world files with a disconnected client's save. Blueprint recovery preserves construction designs, not all inventories, quest progress or other server state. Server administrators should use the Manager's world backups for complete server recovery.

A rejected world operation is different from a lost connection: 0.4.91 displays a not-saved notification without deliberately disconnecting the player. A rejected operation has not been committed to the server; do not assume that its local result will survive reconnecting.

## Share blueprints directly in multiplayer

Players connected to the same server can share construction blueprints using the existing Replicator, without exchanging files or using Steam Workshop.

1. Player A selects a blueprint from their local or Steam Replicator library and prints the construction in the shared world.
2. Wait for the printed construction to finish registering with the server.
3. Player B uses their own Replicator to capture/export the completed construction as a new local blueprint.
4. The captured design is now available in Player B's local blueprint library for future printing, including after leaving the server.

This method works between Steam and GOG players using matching multiplayer versions and compatible blocks. Normal printing material costs apply in Survival and Free Roam, but an administrator can use the **ADMIN** tab of the Replicator to print the original construction for free. Player B does not need administrator permissions to capture it.

Server owners can even create a community blueprint showroom where visiting players capture and take home their favourite vehicle and building designs. No server-side blueprint library, Workshop subscription or manual file transfer is required.

## Local blueprint directory

Paste this path into Windows File Explorer:

```text
%USERPROFILE%\AppData\LocalLow\Craneballs\PlanetNomads\UserConstructions
```

Each blueprint has its own numbered directory (the creation timestamp) containing `Blueprint.xml`, `MetaData.xml`, and `thumbnail.png`. Use the thumbnail to recognise the construction without opening its XML files.

## Share a construction

1. Use the Replicator to export the blueprint locally.
2. Open `UserConstructions` and find its numbered folder by looking at `thumbnail.png`.
3. **ZIP the entire numbered folder**, not just its contents.
4. Send the ZIP to another player.
5. The recipient extracts that numbered folder into their own `UserConstructions` directory.
6. Launch Planet Nomads and find the construction in the Replicator.

Example:

```text
UserConstructions\
  1794951413\
    Blueprint.xml
    MetaData.xml
    thumbnail.png
```

Keep the original numbered folder name and files intact. If a folder with the same number already exists, back it up first rather than overwriting it.

## Multiplayer Rover example

![Multiplayer Rover blueprint thumbnail](images/multiplayer-rover-blueprint.jpg)

Our Multiplayer Rover was created and tested on GOG, then published to Steam Workshop using the Steam version's Replicator. Its local exported blueprint includes the **undriven rounded cockpit (block 30004)** as well as the standard driven cockpit.

**Custom multiplayer blocks require the matching multiplayer client mod.** For the Multiplayer Rover on the current release, use matching multiplayer client and server **0.4.99**. A stock game may not recognise custom blocks. Since 0.4.17, a passenger cockpit can control the vehicle when the driver's cockpit is unoccupied. The driver takes exclusive control on entry, with control returning to a seated passenger on exit. Version 0.4.20 introduced improved first- and third-person passenger presentation without changing these control rules. Steam Workshop access is not required to share the local files.

This describes the native local blueprint format. For manual imports, check the blueprint appears in the receiving game's Replicator before relying on it.
