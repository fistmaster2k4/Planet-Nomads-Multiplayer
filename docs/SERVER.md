# Dedicated server

**Compatibility: Planet Nomads Multiplayer supports vanilla Planet Nomads 1.0.7.2 only (Steam or GOG). Wand and imported custom blueprints that overwrite existing block IDs are not supported.**

![SERVER screen](images/server.jpg)

Manager 0.1.100 bundles matching multiplayer client and dedicated server **0.4.99**. Update both components together.

> **Upgrading:** Existing 0.4.x multiplayer worlds can be retained when updating to 0.4.99. No world reset or server reinstallation is required. Back up the entire world folder and update both client and server. Multiplayer worlds from before 0.4.0 remain incompatible; those require a fresh world.

## National Geographic quest — 0.4.95

The **National Geographic** quest now requires scans of all six distinct species. Affected saves reopen the objective, retaining existing scan progress without awarding missing scans.

See [Issue #140](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/140).

## Get Out objective — 0.4.94

The **Get Out** objective now completes on arrival at the mothership and remains completed after returning to the planet. Mothership quests still reset for replaying endings.

## Multiplayer mothership finale — 0.4.91

### Complete the story together

The mothership finale is available in multiplayer. Travel alone or bring a party to experience the story and its endings together.

- Players can enter the alien teleporter together. When one player activates it, everyone aboard travels to the mothership.
- Explore the mothership, make your choice and experience the ending and credits together.
- Mothership quest updates are limited to visiting players; those remaining on the planet are unaffected.
- After the credits, players return to the planet with their inventory, equipped weapons and suit upgrades intact. Only Maynard’s key is removed.
- Mothership quests and journal tasks reset after the visit, allowing players to return and experience the alternative ending.

### Fixes

- Fixed the replicator failing to deduct required construction materials from cargo containers before building.
- Fixed components placed with the mover tool appearing underground while waiting for the server.
- Corrected Monolith shield and beam state restoration before and after a confirmed virus upload.

**Existing saves:** An accidental virus completion already saved by an older build requires a pre-virus backup.

## Monolith virus choice — 0.4.74

- Fixed the virus being marked as uploaded to the Monolith without a player choosing to install it.
- Upload now requires a confirmed insertion of the correct item.
- A confirmed upload persists across server restarts and is restored for joining players without awarding quest items again.

**Existing saves:** Completed endings are left unchanged because legitimate completions cannot be reliably distinguished from those affected by the bug.

## Pylon quest progression — 0.4.73

- Fixed override matrices being saved in pylons without updating shared quest progress.
- Matrix insertion now updates progress through the existing shared container system.
- Matrices already installed in pylons are recounted when the server restarts.

## Modified blueprint fixes — 0.4.72

- Fixed a dedicated-server crash when a printed blueprint contains generator energy above normal capacity. Imported energy is capped to the generator’s supported maximum.
- Fixed clients disconnecting when joining a world containing a blueprint with modified weld values. Saved health and weld values are restored in line with the original game’s loading behaviour.

## Pylon quest progression — 0.4.70

- Fixed pylons activating and quest progress advancing before an override matrix was installed.
- The server confirms each matrix insertion and shares progress with all players. Each pylon counts once.
- Corrected phantom progress in affected saves to reflect the matrices actually installed.
- Progress persists across server restarts and is available to players joining later.

## Discovery markers and alien recipe unlocks — 0.4.69

- **Persistent discovery markers:** Monument and alien wreck discoveries now survive server restarts.
- **Alien recipe unlocks:** Restores crafting recipes earned through completed alien quests after joining or restarting, including Virus Extract.
- **Beacon removal preserved:** Dismantled beacons stay removed.
- **No duplicate rewards:** Restoring recipe unlocks does not award quest items again.

> **Existing saves:** Previously unsaved marker discoveries may need to be rediscovered.

See [the 0.4.69 release notes](../README.md#whats-new-in-0469).

## Renew World

The **RENEW WORLD** button in the SERVER panel restores the selected world to its original recovery copy. A reset point is created automatically on the world's first managed launch, for both bundled and custom worlds.

- Shut down the dedicated server before renewing a world.
- Select the world in the SERVER panel and click **RENEW WORLD**.
- Read the warning and confirm the reset to restore the saved initial state.
- Subsequent constructions, player inventories and gameplay progression are reset.
- Known player identities, administrator roles and bans are retained. Client-side hotbar assignments and preferences are unaffected.

For an existing world without an original recovery copy, the first managed launch establishes its current state as the reset point; renewal cannot recreate an earlier state that was never saved.

Renewal is optional; installing Manager 0.1.100 does not reset any world. Existing 0.4.x worlds remain compatible.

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

## Factory processing at startup and shutdown — introduced in 0.4.68

When shutting down a server, the world clock pauses. Excessive unprocessed factory simulation backlogs are discarded rather than deferred to the next startup. Startup recovery also handles historical backlogs in existing world saves. Previously committed inventories, machine configurations and saved production state are retained; production associated with discarded simulation time will not be recovered.

The server pauses world time when empty; downtime does not accrue additional production. Outstanding processing refers only to work owed up to the saved world clock. See [Manager shutdown and startup](MANAGER.md#factory-processing-at-shutdown-and-startup).

### Vehicle, mining and persistence fixes from 0.4.67 (retained in 0.4.69)

- Fixed partially welded components and their dormant connections incorrectly preventing entry into otherwise functional vehicles.
- Mining rigs now synchronise material exclusions selected through the native **Expected Yield** icons. With all exclusions off, all available resource types can be mined. Filter settings are retained by the server and shared with other players.
- Fixed map and HUD markers reappearing for dismantled quest beacons ([Issue #122](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/122)).
- Fixed consumed items, including journal tablets used directly from server-owned storage, reappearing after reconnecting.

See [the 0.4.67 release notes](../README.md#previous-release-0467).

### Industrial-scale performance and stability in 0.4.66

The dedicated server retains authoritative production, inventory and electrical simulation. Player event subscriptions and server event listeners scope machinery updates to relevant players, while improved inventory processing reduces client stuttering around large factories. Server production settlement and database operations have also been optimised.

Startup recovery now reconciles the restored world clock with committed simulation state after an unexpected shutdown. An electrical simulation precision issue that could terminate the server has been corrected. Existing 0.4.x worlds are supported; back up the complete world folder before updating.

See [the 0.4.66 release notes](../README.md#whats-new-in-0466).

### Deconstruction fixes in 0.4.52

Corrected excess material refunds and reduced stuttering when unwelding machinery and connected constructions. Cutting resumes when the machinery is ready. Existing worlds remain compatible.

### Player administration in 0.4.51

Administrative actions are validated by the dedicated server and recorded in its logs. Roles and bans are associated with persistent authenticated player profile IDs rather than display names. Banned players receive a clear rejection message when attempting to reconnect. Unbanning is performed through **LAUNCH → ADMIN** in the Multiplayer Manager.

Administrators can use the [Admin Tablet](../README.md#admin-tablet--in-game-player-administration) to moderate connected players and teleport or summon players. The server owner can promote and demote administrators in-game. The [Manager ADMIN panel](MANAGER.md#admin--player-management) also supports offline player management and unbanning. The configured owner is protected, and promoted administrators cannot demote, kick or ban other administrators.

### Blueprint and Replicator fixes in 0.4.44

Standard and Admin Replicator printing now accept valid empty production properties, fixing blueprint placement failures affecting production machinery ([Issue #110](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/110)). Copied manufacturing queues and production progress are still cleared where required. Failed build attempts display one warning each, with duplicate callbacks suppressed and detailed diagnostic logging retained.

### Construction and storage network fixes in 0.4.42

Containers and conveyors can now be welded in any order. Completed containers remain independently accessible until a fully welded connecting path is established. Storage networks merge or separate automatically as components are welded or unwelded. This fixes the construction failures reported in [Issue #107](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/107).

### Inventory fixes in 0.4.41

The Take All button transfers everything that fits into the player's inventory in one action, leaving excess items in the source container. Incorrect inventory-full messages and a server crash affecting inventory transfers in newly created worlds have been fixed ([Issue #102](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/102)). Existing worlds remain compatible.

### Admin Replicator and Admin Mode in 0.4.40

Server administrators can use the Replicator's ADMIN tab to print fully welded local blueprints at zero material cost in Survival and Free Roam. Electrical and conveyor networks and block settings are retained. Containers and generators start empty, batteries are fully charged, and manufacturing queues and unfinished production work are cleared. Ordinary blueprint printing retains its material requirements; Creative mode is unchanged.

While connected as an administrator, press **ESC → Options → Gameplay → ADMIN MODE** and click **OK** to enable or disable administrative tools immediately. This option appears only in the in-game Escape menu while connected to a server. Disabling it hides the ADMIN tab and disables the Go Away Gun without removing items or changing server permissions. The preference persists between sessions. See [Admin Mode](../README.md#admin-mode).

### Inventory and blueprint fixes in 0.4.38

Machines and containers connected to large conveyor networks now open much faster, with live inventory updates shared between players. Fixed a server startup crash involving oversized saved purifier production queues ([Issue #99](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/99)) and duplicate block identities following construction splits or moves. Worlds affected by these corrected persistence failures can recover on startup while retaining inventories and paid production progress.

Back up the complete world folder, update both components and reopen the existing world. Modified block properties remain unsupported. If you wish to use a blueprint with modified blocks, open it in single player, remove the modded objects and re-export after replacing them with vanilla blocks. See [Blueprint sharing](BLUEPRINTS.md) for details.

### Construction and electrical fixes in 0.4.36

Worlds affected by the construction payment crash reported in [Issue #95](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/95) are automatically repaired during startup, preserving inventories and manufacturing progress. Incomplete machines remain inactive until construction is successfully completed. Electrical disconnections made using the radial menu or terminal disconnect icon are now saved by the server.

Back up the complete world folder, update both components and reopen the existing world. No world reset is required. If a world still fails to start, retain its save files and diagnostic logs for a bug report.

### Mining and water purification fixes in 0.4.34

Mining rigs that previously failed to extract valid resources can recover automatically. Water purifiers now work alongside water pumps on connected electrical and conveyor networks. Worlds affected by the water purifier connection crash reported in [Issue #92](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/92) are automatically repaired during startup, preserving their existing connections, inventories and manufacturing progress.

Back up the complete world folder, update both client and server, and launch the existing world normally. No world reset or machine replacement is required for these fixes. If a world still fails to load, retain its save files and diagnostic logs for a bug report rather than deleting its databases.

### Pipe topology recovery in 0.4.30

Addresses a confirmed pipe topology persistence defect consistent with [Issue #88](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/88), where construction changes could cause a server crash followed by failure to reopen the affected world.

- Obsolete pipe connections and registrations are removed before replacement nodes are inserted at the same construction address, within the existing transaction.
- Failed pipe transactions roll back cleanly and can be retried after reopening.
- Startup reconciliation automatically repairs worlds affected by this specific defect without requiring restoration from a backup.
- Manufacturing cycles whose materials have already been consumed retain their progress when supply storage is disconnected. They can finish subject to power and output capacity; subsequent cycles cannot draw materials from the disconnected storage.
- Existing inventory contents, production progress and battery charge are preserved during network reconciliation.

The defect and subsequent startup failure were reproduced on disposable copies of Day1, Day2 and Day3. All three affected copies recovered successfully with inventory contents and revisions preserved. The production continuity and transaction rollback tests also passed.

Thanks to **Cuddly-Robot** for the diagnostic report. The reproduced defect matches the reported failure path; the exact original dismantling trigger has not been independently confirmed.

All underwater construction, protected interior, vehicle movement and cockpit improvements introduced in 0.4.29 are retained.

For worlds affected by this specific duplicate-address failure, back up the complete world folder, update both components and launch the existing world normally. Do not delete individual persistence databases. If startup still fails, preserve the save and diagnostic logs and report the failure. The fix does not establish that every SQLite failure or the separate reconnect exception has been resolved.

### Protected interiors in 0.4.29

The client now corrects enclosed cockpit water exclusion and derives protected underwater and high-altitude interiors from compatible, fully welded construction blocks. Existing construction synchronisation supplies the geometry; no new server-side room simulation, persistence database, network messages or configuration settings are required. Protected volumes are regenerated locally as construction geometry changes, and move with their parent rigid grid. Native physics leasing and server-authoritative production remain in place.

Use matching 0.4.99 clients. Existing 0.4.x worlds and blueprints are supported. See [Underwater Construction](../README.md#underwater-construction--new-feature) for gameplay behaviour and limitations.

### Shared planetary mapping in 0.4.24

Radar scans now reveal terrain for everyone on the server. Discovered coverage is shared and persists across player rejoins and server restarts. Newly joining players receive the accumulated coverage automatically.

- Use an operational, powered radar as normal to survey the surrounding terrain.
- The single custom map waypoint is shared and persistent. Placing, moving or removing it updates the waypoint for all players.
- Quest POIs and exploration discoveries remain player-specific. Physical beacons retain their existing functionality.
- Only new discovery coverage is transmitted and stored; duplicate and redundant scan coverage is eliminated.
- Clients generate their own map imagery using the native terrain renderer, with reusable local caching. Map generation does not delay entry into gameplay.
- No continuous map synchronisation or server-side image generation is required.

Resolves [Issue #83 — Map not saved](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/83). Shared radar coverage, the shared waypoint, rejoin and server restart persistence have been verified in multiplayer gameplay.

All previous multiplayer improvements, including the Go Away Gun, are retained.

The server retains discovered coverage as native world-space centres and radii, rather than rendered map images or a history of radar activations. Unchanged coverage requires no further discovery writes or broadcasts. Keep mapping state with the rest of the world when making backups.

### Go Away Gun — Server Administration Tool in 0.4.23

The **Go Away Gun** is a server administrator-only construction recovery and removal tool, using a distinctive red scanner model and inventory icon.

**Obtaining the tool:** Administrators receive it automatically in Survival and Free Roam when an inventory slot is available. In Creative mode it is assigned to hotbar page 1, slot 1. It cannot be crafted, and all actions require server-validated administrator permissions.

**Using the Go Away Gun:**

1. Equip the tool and aim at the construction you wish to freeze, unfreeze or remove. The complete connected assembly, including articulated child grids, is highlighted.
2. **Left click:** Toggle freeze physics mode on the selected construction.
3. **Right click:** Remove the selected construction after accepting the confirmation dialogue.

Frozen constructions retain their immobilised state across server restarts. Electrical networks, manufacturing and inventory access remain operational while frozen. Players can disable problematic machinery before the administrator releases the construction. Unfreezing resumes normal physics from rest, clearing previous linear and angular momentum.

**Warning:** Airborne constructions may fall when unfrozen as normal gravity and physics resume. Removal permanently deletes the complete selected construction, including child grids and stored contents, without material refunds. Use it with care.

**Note:** Some remnants may be visible after removal, they'll be cleaned from your client on next rejoin.

All previous multiplayer improvements are retained.

### Creative Mode Generator Fix in 0.4.21

- Fixed Creative-mode infinite fuel initialisation for generators with an already registered inventory, including generators printed through the Replicator.
- Covers all seven entries in the native fuel catalogue, including both deuterium generator sizes.
- Existing affected generators are corrected during startup or registration without requiring dismantling and replacement.
- Existing inventory contents are preserved; Survival fuel consumption is unchanged.

All player and vehicle presentation improvements introduced in 0.4.20 are retained.

### Presentation settings in 0.4.20

**Default server presentation settings (Manager 0.1.50):**

```ini
# Presentation only; supported frequencies: 15/30/60 Hz.
# Read on server restart.
# World: remote player movement, orientation and animation.
# Vehicle: moving/articulated grids and wheel presentation; not physics timesteps.
WorldPresentationHz=60
VehiclePresentationHz=60
VehicleInterpolationBufferMs=120
```

Adjust these values in `server.cfg` to suit your hardware and network. The buffer value is in milliseconds; changes take effect on server restart. The Manager adds missing settings on installation or update while preserving existing values and other server settings. These options affect presentation, not native physics timesteps or production simulation.

Both presentation frequencies support 15, 30 and 60 Hz. Lower rates can reduce bandwidth and processing overhead; higher rates provide more frequent motion updates. Vehicle interpolation retains at least two update intervals at the lowest frequency. Passenger third-person camera updates follow vehicle presentation without changing driver camera behaviour or native physics.

### Vehicle control, construction stability and inventory consistency in 0.4.17

- Passenger cockpits can control a vehicle when the driver's cockpit is unoccupied. Control transfers automatically to the driver when they enter and returns to a seated passenger when the driver exits.
- Fixed newly constructed cockpits becoming inaccessible and unfinished construction frames preventing vehicle operation.
- Fixed a server shutdown when detaching vehicles from jack stands. Inventories, electrical connections, stored energy and production progress are retained when constructions split.
- Fixed wireless construction material duplication. Construction now correctly deducts materials from server-authoritative inventories.
- Connected printers and storage containers automatically provide their current inventory contents through wireless transmitters, without requiring manual inspection.
- Live material availability updates are retained across all wireless transmitters within range.

The dedicated server validates construction costs against actual available stock and commits material consumption together with accepted construction progress. Queued production is not available stock. Wireless inventory views refresh automatically as connected containers become accessible, and live updates keep material availability current. No additional server configuration is required.

### Physics restoration and light colour persistence in 0.4.13

- Improved construction and vehicle physics restoration when joining multiplayer worlds. Complete connected assemblies, including suspension, pivots and child grids, are restored before physics simulation resumes.
- Prevented delayed construction restoration from interfering with actively simulated vehicles, reducing the risk of runaway vehicles.
- Fixed indoor lights and illuminated pylons reverting to white instead of retaining their selected colours.
- Light colour persistence is corrected for blueprint printing, world import and subsequent sessions.

Repeated reconnects with a heavily articulated 20-wheel rover and light colour retention on rejoining have been verified in gameplay.

**Known limitation:** Aircraft left hovering may descend to the ground when rejoining.

The physics changes address a potential cause of the runaway vehicle behaviour reported in [issue #72](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/72). Further community verification is welcomed; this issue is not yet confirmed resolved.

No additional server configuration is required.

### Wireless construction inventory fix in 0.4.11

Newly manufactured components in connected printers and storage containers now become available through wireless transmitters without manually opening those inventories. The client refreshes the wireless construction display when an inventory in the player's current network receives an authoritative update. Manufacturing and inventory management remain server-authoritative; no additional polling, network traffic or server configuration is required.

### Generator network stability in 0.4.10

Connecting active generator networks through pipes and shared storage no longer causes the reported server shutdown. Existing fuel quantities, stored electrical energy and connections are preserved. The fix applies to all applicable fuel-powered generator types.

Generator usage and remaining fuel timers now appear in Build Vision without opening the generator interface first. No additional server configuration is required.

### Hotbar initialisation fix in 0.4.8

The client now waits until the game's player and inventory systems are ready before restoring saved hotbar assignments, fixing a world-loading issue. Existing layouts and worlds are retained; no additional server configuration is needed.

### Persistent player hotbars (introduced in 0.4.7)

Multiplayer hotbar layouts are stored locally against each player's profile, not in the server world. All ten pages follow the player between servers. Unavailable items and locked blocks retain their assignments without granting inventory items or technology. Server administrators need no additional configuration.

### Quest and exploration loot repair in 0.4.6

Missing loot in surviving wreck, monument and present containers is restored automatically at world startup using the original game's loot tables. Already collected loot is not replenished, dismantled containers are not recreated, and existing quest progress is retained. No manual database changes or world reset are needed for existing 0.4.x worlds. A startup issue following loot restoration has also been corrected.

### Manufacturing stability (introduced in 0.4.4)

Fixed a production issue when machine output is blocked or storage is full. Existing 0.4.x worlds can be retained; use matching 0.4.99 clients.

### Vehicle authority and cockpit stability (introduced in 0.4.2)

- Driver physics authority remains with the seated, connected driver until they exit, disconnect, the cockpit is destroyed or the server explicitly revokes authority.
- Transient physics lease acknowledgement delays no longer forcibly eject the driver.
- Driven cockpits take priority over passenger cockpits; proximity-based leasing for unoccupied vehicles and native physics synchronisation are retained.

See [issue #57](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/57).

### Stability improvements introduced in 0.4.1

- Fixed native printer recipe submission and cancellation by resolving missing recipe package information using the game's existing resolver.
- Native block health and weld values are preserved independently during blueprint import and client checkpoint replay.
- Rejected world operations display a native not-saved notification instead of deliberately disconnecting the client.
- Incomplete mining captures remain pending; unsupported extraction is isolated rather than terminating the factory worker or preventing server startup.
- Genuine disconnections during gameplay display a native quest-style local-only notification and leave the world playable for local backup.

Intermittent native SQLite and Manager compression failures, and a separate construction regression baseline failure, remain under investigation. If you encounter crashes, unexpected disconnections or other instability, please [open a GitHub issue](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues) with diagnostic logs and a description of what you were doing.

### Server-side simulation (introduced in 0.4.0)

Shared manufacturing, resource extraction and electrical simulation run on the dedicated server, independently of the networking loop. Factory and electrical state are prepared at startup wherever saved data permits; simulation time pauses when no players are connected. Shared inventories are available to players without exclusive machine simulation ownership. Native vehicle physics leasing remains in place.

Blueprint registration imports the complete native construction in a batch, including electrical and pipe connections and machine settings. This reduces registration delay and prevents partially committed constructions on import failure.

Separate simulation diagnostic logs retain the newest 12 files per log series. Rapid switch toggling may occasionally desynchronise connected devices.

### Connection timeouts in 0.4.0 (retained from 0.3.71)

The client allows up to 300 seconds for world-loading readiness. Server network inactivity tolerance is extended to 360 seconds during client initialisation and returns to the normal 20 seconds once the client is ready.

Server logging now includes inactivity timeout changes, timeout disconnects, disconnect packets, world checkpoint preparation duration and connection closure diagnostics.

Dropped items use server-owned shared state. Connected players can see and collect items dropped by other players, including partial stacks.

World time is owned by the dedicated server. Joining and reconnecting players must receive and apply a fresh live server-clock reply before loading completes; connected clients then advance their sky phase at the same rate rather than applying different local sun-angle speed multipliers. The server manages independent weather schedules for the game's 25 biome profiles. Client-side sky, shelter and atmospheric rendering remain native.

## Multiplayer gameplay

### Server-authoritative persistence in 0.3.69

The dedicated server maintains the shared state of quest progression, journals and technology unlocks; block labels on join; door open/closed states; Cryopod respawn availability; winch/shackle connections and cable length; plant pot growth and harvesting; and collected item spawners. Plant growth follows server world time, including shared sleeping, and harvest state is retained when players reconnect.

Tree destruction and Terraformer restoration are controlled by the dedicated server. Joining clients receive authoritative tree state rather than uploading their own tree catalogue. This prevents tree provenance conflicts during joining while preserving existing tree destruction and restoration records.

These features were introduced in [0.3.69](../README.md#previous-release-0369). The previous release's world-upgrade compatibility does not apply to 0.4.0.


Small and large flight rotor configurations (idle hover, stabilisation and forward/side steering) are saved by the dedicated server, including settings captured from printed blueprints. Solar beacons use their native internal power supply; their navigation visibility, custom labels and selected icons persist. Existing vehicle physics and controls remain unchanged.

Blocks relocated using the Moving Tool retain their new placement, inventory contents and machine settings. Custom block names and action keybindings are saved by the server and shared with joining players. These settings persist through reconnects and server restarts. Previously lost names and keybindings must be reassigned.

The server maintains **shared quest objectives, completed quests, journals and discovered story logs** for everyone in the world, including returning and late-joining players.

The **Terraformer** restores harvested trees within 100 metres, using electricity and **1 seed and 5 biomass per tree** from its own inventory or connected containers. It unlocks alongside the Nuclear Generator, requires nuclear-generator-level power and takes **two in-game days per tree** at the world's configured day length. Progress persists through server restarts; electricity consumption stops once trees in range are restored. **Overlapping Terraformers cannot operate.**

In 0.3.59, routine countdown updates no longer perform obstruction checks. Restoration sites are validated when needed, and accumulated production progress is retained if no safe site is available. This reduces server processing overhead and improves inventory and vehicle responsiveness.


The server coordinates player respawning, shared sleeping, vehicle physics authority, electrical connections and battery state. Sleeping requires all connected players to agree, using Sleeping Bags or powered Cryopods. Vehicle physics authority can move between players while vehicle and electrical state remain shared.

The Biomass Stove is available from starting technology in multiplayer. It uses its own biomass-fuelled power supply to produce dried fruitage, dried meat and purified water. See the [Biomass Stove description](../README.md#new-construction-from-0327-biomass-stove).

### Vehicle cockpit occupants (introduced in 0.3.30)

Seated-player presentation now covers **both driven and undriven cockpits**, including stationary vehicles and players joining later. When two adjacent rounded cockpits are empty, **either can be occupied**: the remote seated representation follows the cockpit that actually reports occupancy and its native seat pivot. The server/client driver-admission and vehicle physics-leasing rules remain separate; being shown in a seat does not grant vehicle driving authority.

### Biomass Miner in 0.3.34

The automated Biomass Miner now works in shared multiplayer worlds. Position it in contact with terrain, supply power and monitor its drilling progress, hourly yield and output in its inventory interface. The miner uses the game's existing terrain-placement checks to establish terrain contact. Its native interface also provides an option to use connected containers when full. See [the 0.3.34 notes](../README.md#previous-release-0334).

## Included starter worlds

The dedicated server includes three pre-generated starter worlds. For a new installation or an upgrade from before 0.4.0, use fresh bundled templates. Existing 0.4.x worlds can continue on 0.4.99. Each has different terrain settings.

| World | Terrain and starting conditions | Ideal for |
| --- | --- | --- |
| **Day1** | Very flat terrain with a low water table | Large bases, expansive construction and wheeled vehicles |
| **Day2** | Slightly raised terrain with excellent starter materials around the player | Cooperative survival and early progression |
| **Day3** | More rugged terrain | Challenging exploration and specialist vehicle engineering |

Select a world under **SERVER → SAVE WORLD**, click **SAVE SETTINGS**, then launch your server.

## Using your own world

For a new custom world, use a newly created vanilla single-player world. Do not import pre-0.4.0 multiplayer worlds or their persistence databases. Existing 0.4.x server worlds can be retained.

1. Launch the original **Planet Nomads**.
2. Create a new single-player game or custom single-player world.
3. Enter the world, **save**, then quit the game.
4. In Windows File Explorer, paste this location into the address bar:

   ```text
   %USERPROFILE%\AppData\LocalLow\Craneballs\PlanetNomads\Saves
   ```

5. Copy **`_main.db`** and **`_working.db`**. You don't need the numbered `save_*.db` files.
6. In your dedicated-server installation's **Saves** folder, create a new folder named after your world, such as **MyWorld**.
7. Paste the two copied files into **MyWorld**.
8. Open the manager's **SERVER** page, choose **MyWorld** from **SAVE WORLD**, then click **SAVE SETTINGS**.
9. Select **LAUNCH → LAUNCH SERVER**.

**Copy the files; don't move them.** Your original single-player save stays in place.

## Server settings

The **SERVER** screen lets you choose:

- **Save World** — the world to load.
- **Server Name** — the name of your server.
- **Max Players** — player limit.
- **Server Port** — default **6553**.
- **Bind IP** — **0.0.0.0** for all available local network interfaces.
- **Admin Player** — your chosen administrator character.
- **Backup Frequency / Rolling Backup Max** — automatic server-save backups.
- **Server Password** — optional password for joining.

The **World / Gameplay Configuration** section also provides per-world settings for game mode, day/night cycle length, night speed, day slowdown, player attributes, mining-machine excavation, gathering multiplier, animal nest density, bad weather reduction, aggressive animals, aggressive flora and weather. See [Manager gameplay configuration](MANAGER.md#world--gameplay-configuration) for details and the Creative mode warning.

![World gameplay settings in Manager](images/manager-world-settings.jpg)

Click **SAVE SETTINGS** when finished. Restart the server to load the saved settings if it is running.

## World backups

Back up the entire selected world folder (for restoration using its matching server version), including `_main.db`, `_working.db` and all multiplayer persistence databases, before updating or changing game modes. The multiplayer databases store construction, containers, drops, electricity, environment, players, technology, quest progression, tree destruction and restoration, and shared object state. Preserve all of them, including plant and item spawner records. Copying only the two native databases is appropriate for importing a newly created single-player world, not for preserving or migrating an existing multiplayer world. Backups from earlier multiplayer versions are not compatible with 0.4.0.

### Client-side recovery is not a server backup

A disconnected client may save its local world or export constructions with the Replicator for printing after reconnecting. These local saves lack the complete authoritative server databases and must not replace the server world. Use the Manager's world backup functionality for server recovery. See [blueprint recovery](BLUEPRINTS.md#recovering-constructions-after-a-disconnection).

## Allowing friends to connect

Forward the selected **TCP server port** through your router to the computer running the server, and allow it through Windows Firewall.

The manager also displays the following TCP port as a reminder, but the separate query service is **not active** in this version.
