# Multiplayer Manager 0.1.100

**Compatibility: Planet Nomads Multiplayer supports vanilla Planet Nomads 1.0.7.2 only (Steam or GOG). Wand and imported custom blueprints that overwrite existing block IDs are not supported.**

## What's new in 0.1.100

Bundled multiplayer client and dedicated server updated to **0.4.99**.

- Added server support for the **Large Storage Container (Filtered)**, including saved filter settings and enforcement for player deposits and automated transfers.
- Improved Go Away Gun removal of complex constructions.

See [what's new in 0.4.99](../README.md#whats-new-in-0499).

## What's new in 0.1.96

Bundled multiplayer client and dedicated server updated to **0.4.95**.

### National Geographic quest

- Fixed the **National Geographic** quest completing before all six species had been scanned.
- Completion now requires all six distinct species.
- Affected saves reopen the objective, retaining existing scan progress without awarding missing scans.

Thanks to **Cuddly-Robot** for reporting this issue ([Issue #140](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/140)).

## Previous release: 0.1.95

Bundled multiplayer client and dedicated server updated to **0.4.94**.

### Get Out objective

- Fixed **Get Out** not completing when players arrive at the mothership. It now remains completed after returning to the planet.
- Mothership quests still reset as intended, allowing players to replay the endings.

## Previous release: 0.1.94

Bundled multiplayer client and dedicated server updated to **0.4.93**.

### Player suit customisation

- Choose a suit colour with RGB sliders in the multiplayer menu’s **Player** tab and see a live preview before joining.
- Your colour is saved with your player profile and shared with other players. It is retained when changing suits.
- The Player tab also contains your player name; connection settings remain on the **Connection** tab.

### Remote player audio

- Hear nearby players using their tools. Sounds come from the other player’s position and fade with distance.

## Previous release: 0.1.92

Bundled multiplayer client and dedicated server updated to **0.4.91**.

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

## Previous release: 0.1.75

Bundled multiplayer client and dedicated server updated to **0.4.74**.

- Fixed the virus being marked as uploaded to the Monolith without a player choosing to install it.
- Upload now requires a confirmed insertion of the correct item.
- A confirmed upload persists across server restarts and is restored for joining players without awarding quest items again.

**Existing saves:** Completed endings are left unchanged because legitimate completions cannot be reliably distinguished from those affected by the bug.

## Previous release: 0.1.74

Bundled multiplayer client and dedicated server updated to **0.4.73**.

- Fixed override matrices being saved in pylons without updating shared quest progress.
- Matrix insertion now updates progress through the existing shared container system.
- Matrices already installed in pylons are recounted when the server restarts.

## Previous release: 0.1.73

Bundled multiplayer client and dedicated server updated to **0.4.72**.

- Fixed a dedicated-server crash when a printed blueprint contains generator energy above normal capacity. Imported energy is capped to the generator’s supported maximum.
- Fixed clients disconnecting when joining a world containing a blueprint with modified weld values. Saved health and weld values are restored in line with the original game’s loading behaviour.

## Previous release: 0.1.71

Bundled multiplayer client and dedicated server updated to **0.4.70**.

- Fixed pylons activating and quest progress advancing before an override matrix was installed.
- The server confirms each matrix insertion and shares progress with all players. Each pylon counts once.
- Corrected phantom progress in affected saves to reflect the matrices actually installed.
- Progress persists across server restarts and is available to players joining later.

## Previous release: 0.1.70

Bundled multiplayer client and dedicated server updated to **0.4.69**.

- **Persistent discovery markers:** Monument and alien wreck discoveries now survive server restarts.
- **Alien recipe unlocks:** Restores crafting recipes earned through completed alien quests after joining or restarting, including Virus Extract.
- **Beacon removal preserved:** Dismantled beacons stay removed.
- **No duplicate rewards:** Restoring recipe unlocks does not award quest items again.

> **Existing saves:** Previously unsaved marker discoveries may need to be rediscovered.

## INSTALL

![Manager showing independent client and server updates](images/manager-install-0.1.24.png)


Choose **INSTALL CLIENT** for the Planet Nomads game folder or **INSTALL SERVER** for a dedicated-server destination. Only the selected component and its path are required.

The manager detects each installed component separately. **UPDATE CLIENT** and **UPDATE SERVER** appear when the packaged version or managed payload requires updating. It also recognises files changed or upgraded outside the Manager. Installing or updating one component leaves the other unchanged.

Manager 0.1.100 bundles matching multiplayer client and dedicated server **0.4.99**. Update both components together. Existing 0.4.x worlds can be retained; back them up before updating. Use **UPDATE CLIENT** and **UPDATE SERVER** together.

> **Upgrading:** Existing 0.4.x multiplayer worlds can be retained when updating to 0.4.99. No world reset or server reinstallation is required. Back up the entire world folder and update both client and server. Multiplayer worlds from before 0.4.0 remain incompatible; those require a fresh world.

If managed files were modified outside the Manager, an update asks for confirmation and preserves copies of those files before replacing them. Declining leaves the installation unchanged.

## SERVER

![SERVER screen](images/server.jpg)

Choose the server's world, name, port, password, administrator and backup settings. The redesigned SERVER page uses a two-column layout, with gameplay configuration alongside the server connection and hosting settings.

### World / Gameplay Configuration

![Manager per-world gameplay configuration](images/manager-world-settings.jpg)

Select a world under **SAVE WORLD**. Its gameplay settings load automatically. You can change these settings for an existing world without generating new terrain:

| Setting | Purpose |
| --- | --- |
| Game Mode | Select Survival, Free Roam or Creative. |
| Day/Night Cycle Length | Length of the day/night cycle in minutes. |
| Night Speed | Night-time progression multiplier. |
| Day Slowdown | Daytime progression slowdown. |
| Player Attributes Effect | Survival attribute difficulty. |
| Ore Excavation by Mining Machines | Mining-machine excavation setting. |
| Gathering Multiplier | Resource gathering yield. |
| Animal Nest Density | Density of animal nests. |
| Bad Weather Reduction | Reduction of bad-weather effects. |
| Aggressive Animals | Enable or disable aggressive animals. |
| Aggressive Flora | Enable or disable aggressive flora. |
| Weather | Enable or disable weather. |

Click **SAVE SETTINGS** to apply changes. Restart a running server to load the saved configuration.

> **Creative mode warning:** Switching an existing Survival or Free Roam world to Creative can permanently unlock technology for that world. Switching back does not undo those unlocks. The Manager displays a warning when Creative is selected; **UNDERSTOOD** dismisses the warning without saving the settings. Back up the entire world before changing to Creative.

The three included [starter worlds](SERVER.md#included-starter-worlds) offer different terrain and resource environments.

### Renew World

The **RENEW WORLD** button in the SERVER panel restores the selected world to its original recovery copy. A reset point is created automatically on the world's first managed launch, for both bundled and custom worlds.

- Shut down the dedicated server before renewing a world.
- Select the world in the SERVER panel and click **RENEW WORLD**.
- Read the warning and confirm the reset to restore the saved initial state.
- Subsequent constructions, player inventories and gameplay progression are reset.
- Known player identities, administrator roles and bans are retained. Client-side hotbar assignments and preferences are unaffected.

For an existing world without an original recovery copy, the first managed launch establishes its current state as the reset point; renewal cannot recreate an earlier state that was never saved.

See [server world renewal](SERVER.md#renew-world) for details.

## LAUNCH

![LAUNCH screen](images/launch.jpg)

Start the dedicated server inside the manager without opening another console window. Its live output appears here, together with server name, version, world, status and player count. The Manager detects an existing dedicated-server process to prevent duplicate launches and lets you edit world settings when the server is stopped.

Select **SERVER CONSOLE** for the live server log and its existing controls: **LAUNCH SERVER**, **SAVE**, **SHUTDOWN**, **RESTART**.

### Factory processing at shutdown and startup

When shutting down a server, the world clock pauses. Excessive unprocessed factory simulation backlogs are discarded rather than deferred to the next startup. Startup recovery also handles historical backlogs in existing world saves. Previously committed inventories, machine configurations and saved production state are retained; production associated with discarded simulation time will not be recovered.

### ADMIN — Player management

<img width="812" height="617" alt="image" src="https://github.com/user-attachments/assets/d289b15a-5e7a-4ad6-a45f-4ba7a6abbbef" />

The Multiplayer Manager's **LAUNCH** panel now has interchangeable **SERVER CONSOLE** and **ADMIN** tabs. Switching tabs changes both the content and the lower action buttons.

- The scrollable player list includes all known players, whether connected, offline or banned.
- Player names, persistent profile IDs, colour-coded roles and connection statuses are displayed. Historical names become available when those players next join.
- **KICK**, **BAN**, **UNBAN**, **PROMOTE** and **DEMOTE** controls are enabled according to the selected player's status and permissions.
- The configured server owner remains protected from demotion, kicking and banning.
- Roles and bans persist across server restarts. Changes made through the Manager and the in-game tablet are reflected live.

Server passwords remain available for private servers; no separate whitelist is required.

Administrative actions are validated by the dedicated server and recorded in its logs. Roles and bans are associated with persistent authenticated player profile IDs rather than display names. Banned players receive a clear rejection message when attempting to reconnect. Unbanning is performed through **LAUNCH → ADMIN** in the Multiplayer Manager.

## PLAY GAME

Launches the original Planet Nomads game. The manager stays open on the same page so you can watch server activity on another monitor.

- **Steam installation:** Launches through Steam, retaining the Steam overlay and Steam Workshop blueprint access.
- **GOG installation:** Launches `PlanetNomads.exe` directly.

Use the Manager's configured client installation to launch the appropriate copy of the game.

## OPTIONS

<img width="807" height="602" alt="Screenshot 2026-11-21 192637" src="https://github.com/user-attachments/assets/fcd72189-4047-4b44-9c37-bb92160415b0" />


- **LAUNCHER MUSIC** and **UI SFX** — sound on/off.
- **WORLD BACKUPS** — automatic or manual.
- **GAME ARGUMENTS** — additional game launch options.
- **BACKUP PROFILE** and **RESTORE PROFILE** — back up your saves and multiplayer identity.
- **REPORT BUG** — collect game and server diagnostics into a ZIP for a GitHub issue.

### Automatic profile backups

When the Manager launches a Planet Nomads client and automatic profile backup is enabled, it normally backs up the shared player profile after that client exits. **The Manager skips the automatic profile backup if another `PlanetNomads.exe` client is still running**, reducing collisions with locked files in the shared `AppData\LocalLow\Craneballs\PlanetNomads` profile (including `Saves\_main.db`). Once the last managed client exits, its normal automatic backup can proceed. This is separate from dedicated-server world backups. Manager 0.1.67 improves automatic profile backup reliability and resolves an exception that could occur after a client exits.

### Report Bug

Under **OPTIONS → PLAYER PROFILE**, select **REPORT BUG** to collect information for a GitHub issue. This replaces the obsolete Craneballs reporting route removed from the game's main menu in 0.4.6.

1. Choose where to save `NomadsBugReport.zip`. The default location is the dedicated-server installation folder.
2. The Manager packages available BepInEx client logs, dedicated-server logs, Unity `Player.log` files and the installed Manager, client and server versions.
3. A confirmation tells you where the ZIP was saved and the Manager opens the project's GitHub issue tracker.
4. Describe the problem in a new issue and attach the saved ZIP.

World saves and databases are not included.

### Multiplayer client/server 0.4.67 bundled improvements — Vehicle, Mining & Persistence Fixes (retained in 0.4.69)

- Fixed partially welded components and their dormant connections incorrectly preventing entry into otherwise functional vehicles.
- Mining rigs now synchronise material exclusions selected through the native **Expected Yield** icons. With all exclusions off, all available resource types can be mined. Filter settings are retained by the server and shared with other players.
- Fixed map and HUD markers reappearing for dismantled quest beacons ([Issue #122](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/122)).
- Fixed consumed items, including journal tablets used directly from server-owned storage, reappearing after reconnecting.

See [the previous 0.4.67 release](../README.md#previous-release-0467) and [the latest 0.4.99 update](../README.md#whats-new-in-0499).

### Previous: multiplayer client/server 0.4.66 bundled improvements — Industrial-Scale Performance

- Dramatically reduced stuttering around large factories through optimised inventory and resource processing.
- Player event subscriptions and server event listeners reduce irrelevant state updates.
- Improved server production efficiency, startup recovery and electrical simulation stability.

See [What's new in 0.4.66](../README.md#whats-new-in-0466).

### Previous: multiplayer client/server 0.4.52 bundled improvements — Deconstruction Fixes

- Fixed an issue where unwelding machinery could return more construction materials than originally required.
- Corrected material refunds when dismantling connected machinery.
- Eliminated unnecessary construction rebuilds that could cause stuttering during deconstruction.
- Improved cutting tool responsiveness when dismantling machinery and connected constructions.

Thanks to **Cuddly-Robot** for reporting the symptoms.

All previous administration functionality is retained.

See [What's new in 0.4.52](../README.md#whats-new-in-0452).

### Previous: multiplayer client/server 0.4.51 bundled improvements — Admin Tablet

<img width="440" height="224" alt="Screenshot 2026-12-08 152911" src="https://github.com/user-attachments/assets/4da4b207-1c15-470e-be8e-68ca944890b3" />

Administrators now receive a dedicated **Admin Tablet** with a distinctive red inventory and hotbar icon. Use it to open the native journal-style administration interface without leaving the game.

- **PLAYER LIST** displays connected players in a scrollable list, with the owner and administrators highlighted in orange.
- **PROMOTE** and **DEMOTE** allow the original server administrator to grant or revoke administrative privileges.
- **KICK** disconnects a selected player. **BAN** disconnects them and prevents subsequent joins until unbanned through the Multiplayer Manager.
- Promoted administrators receive their administrative equipment immediately. Demoted administrators retain their equipment, but it becomes unusable.
- Promoted administrators cannot demote, kick or ban other administrators. The configured server owner is protected.
- The tablet respects **ADMIN MODE**. Disabled administrative equipment retains a muted red inventory and hotbar icon, distinguishing it from normal equipment.

#### Administrative Teleportation

Open the **TELEPORT** page of the Admin Tablet and select a connected player.

- **TELEPORT TO** relocates the administrator to the selected player.
- **SUMMON** brings the selected player to the administrator.
- Both actions use the native teleportation transition and safe destination placement within a 2-metre radius.
- Teleportation is blocked if either player occupies a vehicle or no safe destination can be found.

Administrative actions are validated by the dedicated server and recorded in its logs. Roles and bans are associated with persistent authenticated player profile IDs rather than display names. Banned players receive a clear rejection message when attempting to reconnect. Unbanning is performed through **LAUNCH → ADMIN** in the Multiplayer Manager.

See [What's new in 0.4.51](../README.md#previous-release-0451).

### Previous: multiplayer client/server 0.4.44 bundled improvements — Blueprint and Replicator Fixes

- Fixed blueprint placement failures affecting production machinery in standard and Admin Replicator printing, as reported in [Issue #110](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/110).
- Valid empty manufacturing states are now accepted when preparing blueprints.
- Existing safeguards against inherited manufacturing queues and partially completed production work are retained.

#### User Interface Improvements

- Blueprint placement failures display one warning banner per build attempt.
- Subsequent failed attempts display a new warning, while duplicate callbacks within the same attempt are suppressed.
- Detailed diagnostic logging remains unaffected.

All previous multiplayer improvements are retained.

See [What's new in 0.4.44](../README.md#previous-release-0444).

### Previous: multiplayer client/server 0.4.42 bundled improvements — Construction and Storage Network Fixes

- Fixed containers failing to complete welding when connected directly to printers or conveyor networks, as reported in [Issue #107](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/107).
- Corrected construction material payment handling when automatic conveyor connections are established.
- Containers and conveyors can now be welded in any order.
- Fully welded containers remain independently accessible when separated by unfinished containers or conveyors.
- Storage networks automatically merge when connecting components are fully welded and separate when connecting components are unwelded, without affecting stored inventories.

All previous multiplayer improvements are retained.

See [What's new in 0.4.42](../README.md#previous-release-0442).

### Previous: multiplayer client/server 0.4.41 bundled improvements — Inventory Fixes

- Fixed the **Take All** button transferring only one stack at a time, as reported in [Issue #102](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/102).
- Take All now transfers as many items as the player's inventory can accommodate in one click, filling existing stacks and available slots.
- Excess items remain safely in the source container.
- Fixed incorrect "Inventory Full" notifications when space is still available.
- Fixed a server crash that could occur during inventory transfers in newly created worlds.

All previous multiplayer improvements are retained, including the Admin Replicator and Admin Mode.

See [What's new in 0.4.41](../README.md#previous-release-0441).

### Previous: multiplayer client/server 0.4.40 bundled improvements — Admin Replicator and Admin Mode

#### Admin Replicator

Administrators can now instantly print fully welded constructions without consuming materials in Survival and Free Roam.

- New administrator-exclusive **ADMIN** tab within the Replicator, using existing locally stored blueprints.
- Zero material cost, with electrical connections, conveyor networks and block settings retained.
- Empty containers and generators, fully charged batteries and no inherited manufacturing work.

Replace damaged vehicles, restore player buildings or provide community infrastructure without switching the world to Creative mode.

#### Admin Mode

Administrators can temporarily disable their administrative tools and enjoy normal gameplay.

While connected to a multiplayer server as an administrator, press **ESC → Options → Gameplay → ADMIN MODE**. This option is only available from the in-game Escape menu while connected to a server, not from the main menu or in single player.

- Disabling Admin Mode makes the Go Away Gun unusable and greys out its inventory and hotbar icons.
- The Replicator's ADMIN tab is hidden while Admin Mode is disabled.
- Administrator permissions, inventory items and hotbar assignments remain unchanged.
- Click **OK** to apply the setting immediately, without reconnecting. Preferences are retained between sessions.

#### Blueprint Improvements

Newly printed blueprints in Survival and Free Roam no longer inherit saved manufacturing queues or partially completed production work, preventing unsupported production quantities from being imported. Creative mode retains its existing behaviour.

#### Multiplayer Manager

Updated Multiplayer Manager credits.

All previous multiplayer improvements are retained.

See [the 0.4.40 release notes](../README.md#previous-release-0440).

### Previous: multiplayer client/server 0.4.38 bundled improvements — Inventory and Blueprint Fixes

#### Inventory Performance Improvements

- Significantly improved inventory opening times, particularly for machines and containers connected to large conveyor networks.
- Connected inventories are retrieved together, eliminating lengthy sequential requests when opening and closing inventory interfaces.
- Live inventory updates remain synchronised between players.

#### Blueprint and Construction Fixes

- Fixed a server crash when importing water purifiers with oversized saved production queues, as reported in [Issue #99](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/99).
- Fixed duplicate functional block identities occurring when constructions are split or blocks are moved.
- Improved construction loading to prevent premature resource checks from causing client crashes or stalled loading screens.
- Corrected imported manufacturing queues to ensure materials are consumed before unpaid production begins.
- Existing worlds affected by the corrected persistence failures can recover automatically, preserving inventories and paid manufacturing progress.

#### Blueprint Compatibility

Planet Nomads Multiplayer supports vanilla construction blocks. Workshop blueprints containing modified block properties, oversized container capacities or altered machine behaviour remain unsupported.

If you wish to use a blueprint with modified blocks, open it in single player, remove the modded objects and re-export after replacing them with vanilla blocks.

All previous multiplayer improvements are retained.

Thanks to **Cuddly-Robot** for supplying the affected world and helping identify the large conveyor network performance issue.

See [the 0.4.38 release notes](../README.md#previous-release-0438).

### Previous: multiplayer client/server 0.4.36 bundled improvements — Construction and Electrical Fixes

#### Construction and Server Stability Fixes

- Fixed a server crash when machinery construction failed because the required materials could not be deducted, as reported in [Issue #95](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/95).
- Incomplete machinery no longer operates as a completed machine after a failed construction payment.
- Worlds affected by this specific crash are automatically repaired on server startup, preserving inventories and manufacturing progress.

#### Electrical Connection Fixes

- Fixed wiring changes not being saved when disconnecting devices using the disconnect icon.
- Both radial menu and terminal disconnect controls now update the server, so disconnected wiring remains disconnected when players rejoin.

All previous multiplayer improvements are retained, including underwater construction, mining and water purifier fixes.

Thanks to **Cuddly-Robot** for supplying the affected world and diagnostic logs.

See [the 0.4.36 release notes](../README.md#previous-release-0436).

### Previous: multiplayer client/server 0.4.34 bundled improvements — Mining and Water Purification

#### Mining and Resource Extraction Fixes

- Fixed mining rigs failing to extract resources despite having power and being positioned over valid ore deposits.
- Existing affected mining rigs automatically recover without needing dismantling or replacement.
- Restored the **Estimated Yield per Hour** display. Mining output continues to respect the world's gathering settings.
- Corrected removal issues affecting mining rigs, legacy miners, water pumps and biomass miners.
- Removed persistent warnings relating to machinery that has already been dismantled.

#### Water Purifier Fixes

- Fixed a server crash when connecting water purifiers to electrical networks, as reported in [Issue #92](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/92).
- Water pumps and purifiers now operate correctly together through connected conveyor and electrical networks.
- Worlds affected by this specific failure are automatically repaired when the updated server starts, preserving existing connections, inventories and manufacturing progress.

#### User Interface Improvements

- Shortened warning banners and replaced technical terminology with player-friendly messages.
- Prevented repeated identical save-failure warnings from flooding the screen.

All previous multiplayer improvements are retained, including underwater construction and pipe network recovery.

Thanks to **Cuddly-Robot** for continued testing and bug reports.

See [the 0.4.34 release notes](../README.md#previous-release-0434).

### Previous: multiplayer client/server 0.4.30 bundled improvements — Pipe Network Persistence

Addresses a confirmed pipe topology persistence defect consistent with [Issue #88](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/88), where construction changes could cause a server crash followed by failure to reopen the affected world.

- Obsolete pipe connections and registrations are removed before replacement nodes are inserted at the same construction address, within the existing transaction.
- Failed pipe transactions roll back cleanly and can be retried after reopening.
- Startup reconciliation automatically repairs worlds affected by this specific defect without requiring restoration from a backup.
- Manufacturing cycles whose materials have already been consumed retain their progress when supply storage is disconnected. They can finish subject to power and output capacity; subsequent cycles cannot draw materials from the disconnected storage.
- Existing inventory contents, production progress and battery charge are preserved during network reconciliation.

The defect and subsequent startup failure were reproduced on disposable copies of Day1, Day2 and Day3. All three affected copies recovered successfully with inventory contents and revisions preserved. The production continuity and transaction rollback tests also passed.

Thanks to **Cuddly-Robot** for the diagnostic report. The reproduced defect matches the reported failure path; the exact original dismantling trigger has not been independently confirmed.

All underwater construction, protected interior, vehicle movement and cockpit improvements introduced in 0.4.29 are retained.

See [the 0.4.30 release notes](../README.md#previous-release-0430).

### Previous: multiplayer client/server 0.4.29 bundled improvements — Underwater Construction

#### Cockpit Water Exclusion Fixes

- Extended water exclusion to additional enclosed driver and passenger cockpit variants.
- Corrected underwater oxygen depletion, visor effects and breathing audio while occupying completed enclosed cockpits.
- Open cockpits and unfinished cockpit blocks retain their native behaviour.

#### Underwater Construction — New Feature

Build dry, habitable structures beneath the ocean using existing Planet Nomads construction blocks.

- Compatible, fully welded structural blocks generate protected interior volumes where their perpendicular projections overlap. No new construction blocks, airtight rooms or sealed doors are required.
- Players can walk, build and interact with machinery and storage normally inside protected underwater areas. Swimming, underwater visual effects and oxygen depletion are suppressed within these volumes.
- Water entry and exit sounds and environmental audio transition naturally at protected boundaries.
- Protected interiors also provide breathable environments above the planet's natural atmospheric limit.
- Wheels, floaters and hover pads recognise protected interiors, allowing normal vehicle operation in submerged garages and transport tunnels.
- Protected volumes move with their parent rigid construction grid, opening up possibilities for mobile underwater habitats and submersibles. Independently articulated grids generate their own volumes.
- Existing constructions and Replicator blueprints automatically benefit from the system. Volumes are regenerated when qualifying construction geometry changes.

Protected interiors are geometry-based, not a flooding or pressure simulation. Open doors do not invalidate a protected volume. Cockpit occupancy alone does not remove water effects from external vehicle components.

The system derives its volumes locally from existing construction data, with negligible observed performance overhead and no additional dedicated-server simulation or network synchronisation.

Underwater bases, garages and vehicle tunnels have been demonstrated in gameplay. More elaborate mobile habitats and submersibles are possibilities for players to explore.

See [the 0.4.29 release notes](../README.md#previous-release-0429).

### Previous: multiplayer client/server 0.4.24 bundled improvements — Shared Planetary Mapping

Radar scans now reveal terrain for everyone on the server. Discovered coverage is shared and persists across player rejoins and server restarts. Newly joining players receive the accumulated coverage automatically.

- Use an operational, powered radar as normal to survey the surrounding terrain.
- The single custom map waypoint is shared and persistent. Placing, moving or removing it updates the waypoint for all players.
- Quest POIs and exploration discoveries remain player-specific. Physical beacons retain their existing functionality.
- Only new discovery coverage is transmitted and stored; duplicate and redundant scan coverage is eliminated.
- Clients generate their own map imagery using the native terrain renderer, with reusable local caching. Map generation does not delay entry into gameplay.
- No continuous map synchronisation or server-side image generation is required.

Resolves [Issue #83 — Map not saved](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/83). Shared radar coverage, the shared waypoint, rejoin and server restart persistence have been verified in multiplayer gameplay.

All previous multiplayer improvements, including the Go Away Gun, are retained.

See [the 0.4.24 release notes](../README.md#previous-release-0424).

### Previous: multiplayer client/server 0.4.23 bundled improvements — Go Away Gun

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

See [Previous release 0.4.23](../README.md#previous-release-0423).

### Previous: multiplayer client/server 0.4.21 bundled improvements — Creative Mode Generator Fix

- Fixed Creative-mode infinite fuel initialisation for generators with an already registered inventory, including generators printed through the Replicator.
- Covers all seven entries in the native fuel catalogue, including both deuterium generator sizes.
- Existing affected generators are corrected during startup or registration without requiring dismantling and replacement.
- Existing inventory contents are preserved; Survival fuel consumption is unchanged.

All player and vehicle presentation improvements introduced in 0.4.20 are retained.

See [Previous release 0.4.21](../README.md#previous-release-0421).

### Previous: multiplayer client/server 0.4.20 bundled improvements — Improved Player and Vehicle Presentation

- Independently configurable player and vehicle presentation rates of 15, 30 or 60 Hz.
- Improved vehicle interpolation using a time-based buffer for smoother movement and reduced visible network jitter.
- Improved third-person passenger camera presentation, synchronised with the displayed vehicle movement whilst retaining native orbit, zoom and collision handling.
- Smoother first-person cockpit presentation for passengers.
- Grid-relative presentation for remote players walking aboard moving constructions.
- Existing native vehicle physics, driver controls and cockpit authority remain unchanged.

Passenger cockpit and third-person camera improvements have been observed in local two-client gameplay. Local walking behaviour aboard moving vehicles has not been changed or fully verified.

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

See [Previous release 0.4.20](../README.md#previous-release-0420).

### Previous: multiplayer client/server 0.4.17 bundled improvements — Vehicle Control, Construction Stability and Inventory Consistency

- Passenger cockpits can control a vehicle when the driver's cockpit is unoccupied. Control transfers automatically to the driver when they enter and returns to a seated passenger when the driver exits.
- Fixed newly constructed cockpits becoming inaccessible and unfinished construction frames preventing vehicle operation.
- Fixed a server shutdown when detaching vehicles from jack stands. Inventories, electrical connections, stored energy and production progress are retained when constructions split.
- Fixed wireless construction material duplication. Construction now correctly deducts materials from server-authoritative inventories.
- Connected printers and storage containers automatically provide their current inventory contents through wireless transmitters, without requiring manual inspection.
- Live material availability updates are retained across all wireless transmitters within range.

See [Previous release 0.4.17](../README.md#previous-release-0417).

### Previous: multiplayer client/server 0.4.13 bundled improvements — Physics Restoration and Light Colour Persistence

- Improved construction and vehicle physics restoration when joining multiplayer worlds. Complete connected assemblies, including suspension, pivots and child grids, are restored before physics simulation resumes.
- Prevented delayed construction restoration from interfering with actively simulated vehicles, reducing the risk of runaway vehicles.
- Fixed indoor lights and illuminated pylons reverting to white instead of retaining their selected colours.
- Light colour persistence is corrected for blueprint printing, world import and subsequent sessions.

Repeated reconnects with a heavily articulated 20-wheel rover and light colour retention on rejoining have been verified in gameplay.

**Known limitation:** Aircraft left hovering may descend to the ground when rejoining.

The physics changes address a potential cause of the runaway vehicle behaviour reported in [issue #72](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/72). Further community verification is welcomed; this issue is not yet confirmed resolved.

See [Previous release 0.4.13](../README.md#previous-release-0413).

### Previous: multiplayer client/server 0.4.11 bundled improvements — Wireless Construction Inventory Fix

- Fixed newly manufactured components not becoming available through wireless transmitters until manually inspecting connected printers or storage containers.
- Wireless construction material availability now updates automatically as connected inventories change.
- Players can continue building as newly manufactured components become available, without leaving Build Vision or manually refreshing inventories.
- Retains server-authoritative manufacturing and inventory management without introducing additional network traffic or polling.

See [Previous release 0.4.11](../README.md#previous-release-0411).

### Previous: multiplayer client/server 0.4.10 bundled improvements — Generator Network Stability and Build Vision Fixes

- Fixed a server shutdown issue when connecting multiple generators through shared pipe networks and storage containers.
- Generator network changes preserve existing fuel quantities and stored electrical energy.
- Fixed generator usage and remaining fuel timers not appearing in Build Vision until manually inspecting the generator.
- Generator displays now update automatically using server-authoritative data, without requiring player interaction.
- Both fixes apply to all applicable generator types.

See [Previous release 0.4.10](../README.md#previous-release-0410).

### Previous: multiplayer client/server 0.4.8 bundled improvements — Hotbar Initialisation Fix

- Fixed an issue where persistent hotbar restoration could prevent players from completing world loading.
- Hotbar assignments are restored once the game's player and inventory systems are ready, without interrupting GUI initialisation or multiplayer connection.
- Existing hotbar layouts are retained; no reconfiguration is required.
- Successful world loading and hotbar persistence have been verified in gameplay when joining a different Survival world, including greyed-out items and locked technology.

See [Previous release 0.4.8](../README.md#previous-release-048).

### Previous: multiplayer client/server 0.4.7 bundled improvements — Persistent Hotbars

- All 100 hotbar slots are saved locally against your multiplayer player profile, retaining your preferred layout across sessions, worlds and servers.
- Items that run out retain their icons, greyed out with a quantity of zero. Replenishing your inventory automatically reactivates them and updates their quantities.
- Construction block assignments remain visible but unavailable until the required technology is unlocked.
- Hotbar changes are saved immediately, surviving unexpected disconnections and game restarts.
- Single-player hotbar behaviour remains unchanged.

See [Previous release 0.4.7](../README.md#previous-release-047).

### Previous: multiplayer client/server 0.4.6 bundled improvements

- Restored native exploration loot in wrecks, monuments and presents.
- Existing affected worlds are repaired automatically on server startup without refilling collected loot or restoring dismantled containers.
- Fixed a startup issue following loot restoration.
- The obsolete in-game Craneballs bug-reporting button has been removed. Use the Manager's **REPORT BUG** option for multiplayer issues.

See [Previous release 0.4.6](../README.md#previous-release-046).

### Previous: multiplayer client/server 0.4.4 bundled improvements

- Fixed a manufacturing issue that could interrupt production when machine output was blocked or storage was full.
- The **DISCONNECTED** screen shows a brief reason and a **Backup Blueprints** option.
- Retains the cockpit and vehicle stability fixes from 0.4.2.

See [Previous release 0.4.6](../README.md#previous-release-046).

### Previous: multiplayer client/server 0.4.2 bundled improvements

- Driver physics authority remains with the seated, connected driver until they exit, disconnect, the cockpit is destroyed or the server explicitly revokes authority.
- Transient physics lease acknowledgement delays no longer forcibly eject the driver.
- Driven cockpits take priority over passenger cockpits; proximity-based leasing for unoccupied vehicles and native physics synchronisation are retained.

Rover travel and two-player driver/passenger authority have been tested successfully. See [What's new in 0.4.2](../README.md#previous-release-042).

### Previous: multiplayer client/server 0.4.1 bundled improvements

- Fixed native printer recipe submission and cancellation by resolving missing recipe package information using the game's existing resolver.
- Native block health and weld values are preserved independently during blueprint import and client checkpoint replay.
- Rejected world operations display a native not-saved notification instead of deliberately disconnecting the client.
- Incomplete mining captures remain pending; unsupported extraction is isolated rather than terminating the factory worker or preventing server startup.
- Genuine disconnections during gameplay display a native quest-style local-only notification and leave the world playable for local backup.

See [Previous release 0.4.6](../README.md#previous-release-046) and [recovering constructions after a disconnection](BLUEPRINTS.md#recovering-constructions-after-a-disconnection).

Intermittent native SQLite and Manager compression failures, and a separate construction regression baseline failure, remain under investigation. If you encounter crashes, unexpected disconnections or other instability, please [open a GitHub issue](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues) with diagnostic logs and a description of what you were doing.

### Previous: multiplayer client/server 0.4.0 bundled improvements

**Server-side simulation:** Shared production, resource extraction and electricity run on the dedicated server. Faster inventory opening, improved startup initialisation and independent factory processing improve responsiveness.

**Blueprints:** Complete native construction data is registered together, retaining electrical and pipe links and machine configuration. Large prints become usable much faster.

**Quality of life:** World audio is muted during loading, Build Vision defaults to off on join, and separate simulation diagnostics are retained in rolling logs.

**Known issue:** Rapid switch toggling may occasionally desynchronise connected devices.

See [What's new in 0.4.0](../README.md#previous-release-040).

### Previous: multiplayer client/server 0.3.71 bundled improvements

**Connection reliability:** The client world-loading timeout is now 300 seconds (previously 120). Server network inactivity tolerance during initialisation is 360 seconds, returning to the normal 20 seconds once the client is ready.

**Diagnostics:** Improved client and server logging of join stages, elapsed time, outstanding readiness checks and disconnection diagnostics.

See [What's new in 0.3.71](../README.md#previous-release-0371).

### Previous: multiplayer client/server 0.3.69 bundled improvements

**World persistence:** Shared quests and journals, technology unlocks, block labels on join, door states, Cryopod respawn availability, winch connections and cable length, plant pot growth and harvesting, and item spawner collection are maintained by the dedicated server.

**Trees:** Tree destruction and Terraformer restoration are server-authoritative. Joining clients no longer upload their local tree catalogue, preventing provenance conflicts that could block joining existing worlds. Existing tree records are preserved.

**Fixes:** Native welding thresholds for winches, shackles and plant pots are respected. Plant maturity and gather availability use the authoritative running world clock, including shared sleeping.

See [What's new in 0.3.69](../README.md#previous-release-0369) for the full release overview.

### Previous: multiplayer client/server 0.3.62 improvements

**Rotor settings:** Small and large flight rotors retain idle hover, stabilisation and forward/side steering settings between sessions, including configurations captured from Replicator blueprints.

**Solar beacons:** Internal solar power works without external wiring. Navigation visibility, custom labels and selected icons persist.

**Loading audio:** Gameplay audio is suppressed while joining a multiplayer world. Existing flight physics and vehicle controls are unchanged.

### Previous: multiplayer client/server 0.3.60 improvements

**Moving Tool:** Fixed relocated blocks disappearing after reconnecting. Moved blocks retain their new position, inventory contents and machine settings.

**Block names and action keybindings:** Custom names and assigned action keys are now saved by the dedicated server and shared between players. Previously lost settings must be reassigned.

Both fixes have been verified in-game through reconnects and server restarts. The stability, performance and automatic database maintenance improvements from 0.3.59 are retained.

### Previous: multiplayer client/server 0.3.59 improvements

**Performance and stability:** Improved inventory and vehicle responsiveness, fixed inventory opening failures and removed redundant network requests, callbacks and recurring Terraformer obstruction checks.

**Database maintenance:** Existing affected container databases are automatically cleaned on server startup, preserving current inventory and machine state. Excessive database growth caused by unnecessary persistent transaction records has been fixed.

**Fixes:** Corrected Terraformer production stalls, overlay leakage and queue icon alignment. Build Vision defaults to OFF on joining a multiplayer world.

### Previous: multiplayer client/server 0.3.43 improvements

**Terraformer:** A late-game machine unlocked alongside the Nuclear Generator that restores harvested trees within 100 metres. Requires nuclear-generator-level electricity, **1 seed and 5 biomass per tree** from its inventory or connected storage, and **two in-game days per tree** based on the server's day length. Progress survives restarts; it stops consuming electricity when finished. **Overlapping Terraformers cannot operate.**

**Shared expedition history:** Completed quests, objective progression, journal entries and discovered story logs are shared across the server and retained for reconnecting and late-joining players.

**Fixes:** Restored the Biomass Stove to starting technology, fixed harvested resource remnants and server-rejoin errors, and improved Terraformer progress displays.

### Previous: multiplayer client/server 0.3.36 improvements

Replicator-printed vehicles and structures, including Steam Workshop blueprints, are registered with the dedicated server so they persist through player disconnects and reconnects. The replication covers child grids, suspension assemblies, electrical connections and component settings, and resolves cockpit interaction problems on printed vehicles.

A Steam-built Workshop rover has been confirmed visible and usable from a GOG client in the same world. A short delay after printing may occur while the construction is handed off to the server and settles.

### Earlier improvements from 0.3.34

Client and server **0.3.34** add shared-world support for the automated **Biomass Miner**, using native terrain-contact checks for operation and displaying drilling progress, estimated yield and harvested output.

This release also fixes multiplayer respawning and vehicle logout behaviour, and simplifies the pause menu to **Continue**, **Options** and **Logout**, so leaving a session no longer exits the game. See [the 0.3.34 notes](../README.md#previous-release-0334) and [the latest 0.4.99 update](../README.md#whats-new-in-0499).

## Sharing blueprints

Steam and GOG players can exchange locally exported Replicator constructions by ZIPping the numbered blueprint folder and extracting it into the recipient's `UserConstructions` directory. With client/server 0.4.91, structures printed through the native Replicator are synchronised and persisted by the dedicated server, including Steam Workshop blueprints. See [Blueprint sharing](BLUEPRINTS.md) for instructions and the Multiplayer Rover example.
