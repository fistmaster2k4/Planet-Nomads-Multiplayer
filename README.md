<p align="center">
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/ac66f624-0773-417e-9329-252330513675" />
</p>

# Planet Nomads Multiplayer

**Multiplayer for the original Planet Nomads — a mod, not a game rebuild.**

Play the original Planet Nomads with a multiplayer client mod, a dedicated server and a Windows manager to install and control them.

**Compatibility: Planet Nomads Multiplayer supports vanilla Planet Nomads 1.0.7.2 only (Steam or GOG). Wand and imported custom blueprints that overwrite existing block IDs are not supported.**

## Included

| Component | Version |
| --- | --- |
| Multiplayer Manager | **0.1.100** |
| Multiplayer client mod | **0.4.99** |
| Dedicated server | **0.4.99** |

## Project status — Feature complete

**As of version 0.4.7, Planet Nomads Multiplayer is considered feature complete.**

The goal of this project was simple: to give Planet Nomads players the multiplayer experience they always wanted, without losing the character of the original game. You can now explore configurable, persistent worlds with friends, progress through the original quests together, build shared bases, construct and operate vehicles, and establish your own mining, manufacturing and transport networks.

The original game remains at the heart of the experience. A handful of carefully chosen additions address multiplayer balancing and quality of life, while the dedicated server handles shared world persistence, manufacturing and electrical simulation. The mod runs on the original retail game rather than a rebuilt Unity project.

Feature complete does not mean bug free, nor does it mean development has been abandoned. The focus now shifts towards maintenance, stability, compatibility, community-reported issues and refinements to server administration rather than continually expanding the scope of the mod.

Thank you to everyone who has downloaded, played, tested and reported issues along the way, with special thanks to **Cuddly-Robot** for independent multiplayer testing and detailed feedback.

**The foundations are in place. Grab some friends, build something ridiculous and enjoy being a Nomad again!**

## What's new in 0.4.99

### Large Storage Container (Filtered)

The new **Large Storage Container (Filtered)** uses the existing large container's capacity and conveyor connections. Inspect it directly to configure up to five accepted item types using the filter row above its inventory.
<p align="center">
<img width="525" height="822" alt="image" src="https://github.com/user-attachments/assets/6975fdd7-d3bc-4b50-b38d-aa14cac56c1b" />
</p>

- **Left-click** a filter slot to choose an item, or drag and drop an item onto the slot.
- **Right-click** a populated filter slot to clear it.
- With no filters set, the container accepts all items. With one or more filters set, it accepts only the selected types.
- Changing filters leaves existing contents available for withdrawal; new deposits must match the current selection.
<p align="center">
  <img width="1156" height="665" alt="image" src="https://github.com/user-attachments/assets/0612982e-428c-4dcb-be29-55601c237cae" />
</p>


Filter settings are shared and saved by the server. The network inventory displays stored items; filters are configured by inspecting the container directly.

### Go Away Gun

Improved removal of complex constructions, including large electrical structures.

### Multiplayer Manager 0.1.100

Manager 0.1.100 includes matching multiplayer client and dedicated server **0.4.99**. Update both components together.

## What's new in 0.4.95

### National Geographic quest

- Fixed the **National Geographic** quest completing before all six species had been scanned.
- Completion now requires all six distinct species.
- Affected saves reopen the objective, retaining existing scan progress without awarding missing scans.

Thanks to **Cuddly-Robot** for reporting this issue ([Issue #140](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/140)).

### Multiplayer Manager 0.1.96

Manager 0.1.96 includes matching multiplayer client and dedicated server **0.4.95**. Update both components together and back up the world before updating.

## What's new in 0.4.94

### Get Out objective

- Fixed **Get Out** not completing when players arrive at the mothership. It now remains completed after returning to the planet.
- Mothership quests still reset as intended, allowing players to replay the endings.

### Multiplayer Manager 0.1.95

Manager 0.1.95 includes matching multiplayer client and dedicated server **0.4.94**. Update both components together and back up the world before updating.

## What's new in 0.4.93

### Player suit customisation
<p align="center">
<img width="988" height="744" alt="Screenshot 2026-12-20 150534" src="https://github.com/user-attachments/assets/4ee8c7dc-d60d-40f4-bc06-cd111e487b24" />
</p>

- Choose a suit colour with RGB sliders in the multiplayer menu’s **Player** tab and see a live preview before joining.
- Your colour is saved with your player profile and shared with other players. It is retained when changing suits.
- The Player tab also contains your player name; connection settings remain on the **Connection** tab.

### Remote player audio

- Hear nearby players using their tools. Sounds come from the other player’s position and fade with distance.

### Multiplayer Manager 0.1.94

Manager 0.1.94 includes matching multiplayer client and dedicated server **0.4.93**. Update both components together and back up the world before updating.

## What's new in 0.4.91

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

### Multiplayer Manager 0.1.92

Manager 0.1.92 includes matching multiplayer client and dedicated server **0.4.91**. Update both components together and back up the world before updating.

## What's new in 0.4.74

### Monolith Virus Choice Fix

- Fixed the virus being marked as uploaded to the Monolith without a player choosing to install it.
- Upload now requires a confirmed insertion of the correct item.
- A confirmed upload persists across server restarts and is restored for joining players without awarding quest items again.

**Existing saves:** Completed endings are left unchanged because legitimate completions cannot be reliably distinguished from those affected by the bug.

### Multiplayer Manager 0.1.75

Manager 0.1.75 includes matching multiplayer client and dedicated server **0.4.74**. Update both components together and back up the world before updating.

## What's new in 0.4.73

### Pylon Quest Progression

- Fixed override matrices being saved in pylons without updating shared quest progress.
- Matrix insertion now updates progress through the existing shared container system.
- Matrices already installed in pylons are recounted when the server restarts.

### Multiplayer Manager 0.1.74

Manager 0.1.74 includes matching multiplayer client and dedicated server **0.4.73**. Update both components together and back up the world before updating.

## What's new in 0.4.72

### Modified Blueprint Fixes

- Fixed a dedicated-server crash when a printed blueprint contains generator energy above normal capacity. Imported energy is capped to the generator’s supported maximum.
- Fixed clients disconnecting when joining a world containing a blueprint with modified weld values. Saved health and weld values are restored in line with the original game’s loading behaviour.

### Multiplayer Manager 0.1.73

Manager 0.1.73 includes matching multiplayer client and dedicated server **0.4.72**. Update both components together and back up the world before updating.

## What's new in 0.4.70

### Pylon Quest Progression

- Fixed pylons activating and quest progress advancing before an override matrix was installed.
- The server confirms each matrix insertion and shares progress with all players. Each pylon counts once.
- Corrected phantom progress in affected saves to reflect the matrices actually installed.
- Progress persists across server restarts and is available to players joining later.

See [Issue #129](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/129).

### Multiplayer Manager 0.1.71

Manager 0.1.71 includes matching multiplayer client and dedicated server **0.4.70**. Update both components together and back up the world before updating.

## What's new in 0.4.69

### Discovery Markers & Alien Recipe Unlocks

- **Persistent discovery markers:** Monument and alien wreck discoveries now survive server restarts.
- **Alien recipe unlocks:** Restores crafting recipes earned through completed alien quests after joining or restarting, including Virus Extract.
- **Beacon removal preserved:** Dismantled beacons stay removed.
- **No duplicate rewards:** Restoring recipe unlocks does not award quest items again.

> **Existing saves:** Previously unsaved marker discoveries may need to be rediscovered.

Thanks to **Cuddly-Robot** for reporting these issues and supplying an affected server backup ([Issue #126](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/126)).

### Multiplayer Manager 0.1.70

Updated the bundled multiplayer client and dedicated server to **0.4.69**, including the discovery marker and alien recipe unlock fixes above.

**Manager 0.1.70 includes matching multiplayer client and dedicated server 0.4.69.**

> **Upgrading:** Existing 0.4.x multiplayer worlds can be retained. Back up the entire world folder and update both client and server. Multiplayer worlds from before 0.4.0 remain incompatible; those require a fresh world.

## What's new in 0.4.68

### Server Stability & Production Backlog Management

- Excessive unprocessed factory simulation backlogs are discarded during server shutdown to prevent prolonged startup delays.
- Startup recovery handles historical production backlogs in existing world saves.
- Previously committed inventories, machine configurations and saved production state are retained.
- Production associated with discarded simulation time will not be recovered.

### Multiplayer Manager 0.1.69

Updated the bundled multiplayer client and dedicated server to 0.4.68, including the revised production backlog handling.

**Manager 0.1.69 includes matching multiplayer client and dedicated server 0.4.68.**

> **Upgrading:** Existing 0.4.x multiplayer worlds can be retained when updating to 0.4.68. Back up the entire world folder and update both client and server. Multiplayer worlds from before 0.4.0 remain incompatible; those require a fresh world.

## Previous release: 0.4.67

### Vehicle, Mining & Persistence Fixes

- Fixed partially welded components and their dormant connections incorrectly preventing entry into otherwise functional vehicles.
- Mining rigs now synchronise material exclusions selected through the native **Expected Yield** icons. With all exclusions off, all available resource types can be mined. Filter settings are retained by the server and shared with other players.
- Fixed map and HUD markers reappearing for dismantled quest beacons ([Issue #122](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/122)).
- Fixed consumed items, including journal tablets used directly from server-owned storage, reappearing after reconnecting.

### Multiplayer Manager 0.1.68 — Factory processing and shutdown (historical)

> The shutdown and deferred-backlog behaviour described below was superseded by 0.4.68 / Manager 0.1.69.

When shutting down a server, the world clock pauses. If factory simulation work is still owed up to that paused time, the Manager presents an integrated choice: finish processing before shutdown, or preserve the outstanding work for the next startup. Ordinary queued manufacturing orders and machines blocked by full storage are not treated as a backlog. Neither choice cancels orders or discards resources. If work is deferred, the next startup displays a processing panel until initialisation finishes. Server logs record backlog detection, the administrator's choice and settlement progress, including the active factory domain. An incomplete assessment is distinguished from confirmed deferred work. Long startup delays are not claimed to be resolved by this update.

**Manager 0.1.68 includes matching multiplayer client and dedicated server 0.4.67.**

> **Upgrading:** Existing 0.4.x multiplayer worlds can be retained when updating to 0.4.67. No world reset or server reinstallation is required. Back up the entire world folder and update both client and server. Multiplayer worlds from before 0.4.0 remain incompatible; those require a fresh world.

Thanks to **Cuddly-Robot** for continued testing and reporting issues ([#121](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/121), [#122](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/122)).

## What's new in 0.4.66

### Industrial-Scale Performance & Stability Update

- Dramatically reduced client-side stuttering around large factories and automated production facilities.
- Implemented player event subscriptions and server event listener handling, reducing unnecessary updates from distant machinery.
- Optimised inventory processing, resource availability calculations and electrical network processing.
- Improved server-side production efficiency and database operations, reducing contention between simulation and networking.
- Improved world recovery following unexpected shutdowns, including world clock and production state synchronisation.
- Corrected an electrical simulation precision issue that could cause unexpected server termination.

Existing production, electrical, inventory and vehicle functionality is retained. Factories continue operating authoritatively on the server while clients receive relevant state updates.

Testing with a community-supplied world containing over 8,500 construction blocks demonstrated a reduction of over **99% in measured peak client inventory processing time**, with dramatically smoother gameplay around large industrial facilities.
<p align="center">
<img width="960" height="170" alt="image" src="https://github.com/user-attachments/assets/6bc65c41-7b80-4da5-a00e-f65635395406" /></br>
<sub><i>Server & Client profile performance before update</i></sub>
</p>

<p align="center">
<img width="960" height="189" alt="image" src="https://github.com/user-attachments/assets/790e8d26-b222-43a4-b2d7-f8766689e579" /></br>
<sub><i>Server & Client profile performance after update</i></sub>
</p>

Special thanks to **Cuddly-Robot** for supplying the nightmarish world, which proved invaluable in identifying and resolving these performance bottlenecks.

Planet Nomads isn't Factorio... but we're beginning to wonder!

### Multiplayer Manager 0.1.67

Improved automatic player profile backup reliability and resolved an exception that could occur during backups following player disconnection.

**Manager 0.1.67 includes matching multiplayer client and dedicated server 0.4.66.**

> **Upgrading:** Existing 0.4.x multiplayer worlds can be retained when updating to 0.4.66. No world reset or server reinstallation is required. Back up the entire world folder and update both client and server. Multiplayer worlds from before 0.4.0 remain incompatible; those require a fresh world.

## What's new in Manager 0.1.66

### Renew World
<p align="center">
<img width="802" height="619" alt="image" src="https://github.com/user-attachments/assets/6acaf079-8622-4ff0-859b-86259d20fa6a" />
</p>

The **RENEW WORLD** button in the SERVER panel restores the selected world to its original recovery copy. A reset point is created automatically on the world's first managed launch, for both bundled and custom worlds.

- Shut down the dedicated server before renewing a world.
- Select the world in the SERVER panel and click **RENEW WORLD**.
- Read the warning and confirm the reset to restore the saved initial state.
- Subsequent constructions, player inventories and gameplay progression are reset.
- Known player identities, administrator roles and bans are retained. Client-side hotbar assignments and preferences are unaffected.

For an existing world without an original recovery copy, the first managed launch establishes its current state as the reset point; renewal cannot recreate an earlier state that was never saved.

Manager 0.1.66 was a Manager-only update bundled with multiplayer client and dedicated server **0.4.52**. World renewal remains available in 0.1.100.

## What's new in 0.4.52

### Deconstruction Fixes

- Fixed an issue where unwelding machinery could return more construction materials than originally required.
- Corrected material refunds when dismantling connected machinery.
- Eliminated unnecessary construction rebuilds that could cause stuttering during deconstruction.
- Improved cutting tool responsiveness when dismantling machinery and connected constructions.

Thanks to **Cuddly-Robot** for reporting the symptoms.

All previous multiplayer improvements, including the Admin Tablet, administrative teleportation and Manager ADMIN panel, are retained.

**Manager 0.1.65 included matching multiplayer client and dedicated server 0.4.52.** Update both components together when upgrading from an earlier multiplayer build.

## Previous release: 0.4.51

### Admin Tablet — In-game player administration
<p align="center">
<img width="440" height="224" alt="Screenshot 2026-12-08 152911" src="https://github.com/user-attachments/assets/ea0f0399-b5e5-4c37-b080-f130e04c677a" />
</p>

Administrators now receive a dedicated **Admin Tablet** with a distinctive red inventory and hotbar icon. Use it to open the native journal-style administration interface without leaving the game.

- **PLAYER LIST** displays connected players in a scrollable list, with the owner and administrators highlighted in orange.
- **PROMOTE** and **DEMOTE** allow the original server administrator to grant or revoke administrative privileges.
- **KICK** disconnects a selected player. **BAN** disconnects them and prevents subsequent joins until unbanned through the Multiplayer Manager.
- Promoted administrators receive their administrative equipment immediately. Demoted administrators retain their equipment, but it becomes unusable.
- Promoted administrators cannot demote, kick or ban other administrators. The configured server owner is protected.
- The tablet respects **ADMIN MODE**. Disabled administrative equipment retains a muted red inventory and hotbar icon, distinguishing it from normal equipment.

### Administrative Teleportation
<p align="center">
<img width="960" height="540" alt="20261208153138_1" src="https://github.com/user-attachments/assets/a08a7572-a6ca-445b-9297-34d57d3b5f90" />
</p>

Open the **TELEPORT** page of the Admin Tablet and select a connected player.

- **TELEPORT TO** relocates the administrator to the selected player.
- **SUMMON** brings the selected player to the administrator.
- Both actions use the native teleportation transition and safe destination placement within a 2-metre radius.
- Teleportation is blocked if either player occupies a vehicle or no safe destination can be found.

### Multiplayer Manager — Server Administration
<p align="center">
<img width="812" height="617" alt="image" src="https://github.com/user-attachments/assets/53e6637a-1338-4a70-8a4e-ceaa37760083" />
</p>

The Multiplayer Manager's **LAUNCH** panel now has interchangeable **SERVER CONSOLE** and **ADMIN** tabs. Switching tabs changes both the content and the lower action buttons.

- The scrollable player list includes all known players, whether connected, offline or banned.
- Player names, persistent profile IDs, colour-coded roles and connection statuses are displayed. Historical names become available when those players next join.
- **KICK**, **BAN**, **UNBAN**, **PROMOTE** and **DEMOTE** controls are enabled according to the selected player's status and permissions.
- The configured server owner remains protected from demotion, kicking and banning.
- Roles and bans persist across server restarts. Changes made through the Manager and the in-game tablet are reflected live.

Server passwords remain available for private servers; no separate whitelist is required.

### Persistent Server Administration

Administrative actions are validated by the dedicated server and recorded in its logs. Roles and bans are associated with persistent authenticated player profile IDs rather than display names. Banned players receive a clear rejection message when attempting to reconnect. Unbanning is performed through **LAUNCH → ADMIN** in the Multiplayer Manager.

All previous multiplayer improvements are retained, including the Go Away Gun, Admin Replicator, Admin Mode, blueprint and construction fixes.

**Manager 0.1.64 included matching multiplayer client and dedicated server 0.4.51.**

## Previous release: 0.4.44

### Blueprint and Replicator Fixes

- Fixed blueprint placement failures affecting production machinery in standard and Admin Replicator printing, as reported in [Issue #110](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/110).
- Valid empty manufacturing states are now accepted when preparing blueprints.
- Existing safeguards against inherited manufacturing queues and partially completed production work are retained.

### User Interface Improvements

- Blueprint placement failures display one warning banner per build attempt.
- Subsequent failed attempts display a new warning, while duplicate callbacks within the same attempt are suppressed.
- Detailed diagnostic logging remains unaffected.

All previous multiplayer improvements are retained, including the construction and storage network fixes, Take All inventory fixes, Admin Replicator and Admin Mode.

**Manager 0.1.62 included matching multiplayer client and dedicated server 0.4.44.**

## Previous release: 0.4.42

### Construction and Storage Network Fixes

- Fixed containers failing to complete welding when connected directly to printers or conveyor networks, as reported in [Issue #107](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/107).
- Corrected construction material payment handling when automatic conveyor connections are established.
- Containers and conveyors can now be welded in any order.
- Fully welded containers remain independently accessible when separated by unfinished containers or conveyors.
- Storage networks automatically merge when connecting components are fully welded and separate when connecting components are unwelded, without affecting stored inventories.

All previous multiplayer improvements are retained, including the Take All inventory fixes, Admin Replicator and Admin Mode.

**Manager 0.1.61 included matching multiplayer client and dedicated server 0.4.42.**

## Previous release: 0.4.41

### Inventory Fixes

- Fixed the **Take All** button transferring only one stack at a time, as reported in [Issue #102](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/102).
- Take All now transfers as many items as the player's inventory can accommodate in one click, filling existing stacks and available slots.
- Excess items remain safely in the source container.
- Fixed incorrect "Inventory Full" notifications when space is still available.
- Fixed a server crash that could occur during inventory transfers in newly created worlds.

All previous multiplayer improvements are retained, including the Admin Replicator and Admin Mode.

**Manager 0.1.60 included matching multiplayer client and dedicated server 0.4.41.**

## Previous release: 0.4.40

### Admin Replicator

Administrators can now instantly print fully welded constructions without consuming materials in Survival and Free Roam.
<p align="center">
<img width="873" height="667" alt="image" src="https://github.com/user-attachments/assets/a9dc6403-51d6-432e-870a-a3d086a1d1af" />
</p>

- New administrator-exclusive **ADMIN** tab within the Replicator, using existing locally stored blueprints.
- Zero material cost, with electrical connections, conveyor networks and block settings retained.
- Empty containers and generators, fully charged batteries and no inherited manufacturing work.

Replace damaged vehicles, restore player buildings or provide community infrastructure without switching the world to Creative mode.

### Admin Mode

Administrators can temporarily disable their administrative tools and enjoy normal gameplay.

While connected to a multiplayer server as an administrator, press **ESC → Options → Gameplay → ADMIN MODE**. This option is only available from the in-game Escape menu while connected to a server, not from the main menu or in single player.

- Disabling Admin Mode makes the Go Away Gun unusable and greys out its inventory and hotbar icons.
- The Replicator's ADMIN tab is hidden while Admin Mode is disabled.
- Administrator permissions, inventory items and hotbar assignments remain unchanged.
- Click **OK** to apply the setting immediately, without reconnecting. Preferences are retained between sessions.
<p align="center">
<img width="418" height="340" alt="image" src="https://github.com/user-attachments/assets/fee2329e-1590-4f5a-9412-36ffdea1943a" />
</p>

### Blueprint Improvements

Newly printed blueprints in Survival and Free Roam no longer inherit saved manufacturing queues or partially completed production work, preventing unsupported production quantities from being imported. Creative mode retains its existing behaviour.

### Multiplayer Manager

Updated Multiplayer Manager credits.

All previous multiplayer improvements are retained.

**Manager 0.1.59 included matching multiplayer client and dedicated server 0.4.40.**

## Previous release: 0.4.38

### Inventory Performance Improvements

- Significantly improved inventory opening times, particularly for machines and containers connected to large conveyor networks.
- Connected inventories are retrieved together, eliminating lengthy sequential requests when opening and closing inventory interfaces.
- Live inventory updates remain synchronised between players.
<p align="center">
<img width="960" height="540" alt="20261206102343_1" src="https://github.com/user-attachments/assets/f7690c9b-e54b-4dee-8276-ee43001048f6" />
</p>

### Blueprint and Construction Fixes

- Fixed a server crash when importing water purifiers with oversized saved production queues, as reported in [Issue #99](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/99).
- Fixed duplicate functional block identities occurring when constructions are split or blocks are moved.
- Improved construction loading to prevent premature resource checks from causing client crashes or stalled loading screens.
- Corrected imported manufacturing queues to ensure materials are consumed before unpaid production begins.
- Existing worlds affected by the corrected persistence failures can recover automatically, preserving inventories and paid manufacturing progress.

### Blueprint Compatibility

Planet Nomads Multiplayer supports vanilla construction blocks. Workshop blueprints containing modified block properties, oversized container capacities or altered machine behaviour remain unsupported.

If you wish to use a blueprint with modified blocks, open it in single player, remove the modded objects and re-export after replacing them with vanilla blocks.

All previous multiplayer improvements are retained.

Thanks to **Cuddly-Robot** for supplying the affected world and helping identify the large conveyor network performance issue.

**Manager 0.1.58 included matching multiplayer client and dedicated server 0.4.38.**

## Previous release: 0.4.36

### Construction and Server Stability Fixes

- Fixed a server crash when machinery construction failed because the required materials could not be deducted, as reported in [Issue #95](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/95).
- Incomplete machinery no longer operates as a completed machine after a failed construction payment.
- Worlds affected by this specific crash are automatically repaired on server startup, preserving inventories and manufacturing progress.

### Electrical Connection Fixes

- Fixed wiring changes not being saved when disconnecting devices using the disconnect icon.
- Both radial menu and terminal disconnect controls now update the server, so disconnected wiring remains disconnected when players rejoin.

All previous multiplayer improvements are retained, including underwater construction, mining and water purifier fixes.

Thanks to **Cuddly-Robot** for supplying the affected world and diagnostic logs.

**Manager 0.1.57 included matching multiplayer client and dedicated server 0.4.36.**

## Previous release: 0.4.34

### Mining and Resource Extraction Fixes

- Fixed mining rigs failing to extract resources despite having power and being positioned over valid ore deposits.
- Existing affected mining rigs automatically recover without needing dismantling or replacement.
- Restored the **Estimated Yield per Hour** display. Mining output continues to respect the world's gathering settings.
- Corrected removal issues affecting mining rigs, legacy miners, water pumps and biomass miners.
- Removed persistent warnings relating to machinery that has already been dismantled.

### Water Purifier Fixes

- Fixed a server crash when connecting water purifiers to electrical networks, as reported in [Issue #92](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/92).
- Water pumps and purifiers now operate correctly together through connected conveyor and electrical networks.
- Worlds affected by this specific failure are automatically repaired when the updated server starts, preserving existing connections, inventories and manufacturing progress.

### User Interface Improvements

- Shortened warning banners and replaced technical terminology with player-friendly messages.
- Prevented repeated identical save-failure warnings from flooding the screen.

All previous multiplayer improvements are retained, including underwater construction and pipe network recovery.

Thanks to **Cuddly-Robot** for continued testing and bug reports.

**Manager 0.1.56 included matching multiplayer client and dedicated server 0.4.34.**

## Previous release: 0.4.30

### Pipe Network Persistence and Server Stability

Addresses a confirmed pipe topology persistence defect consistent with [Issue #88](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/88), where construction changes could cause a server crash followed by failure to reopen the affected world.

- Obsolete pipe connections and registrations are removed before replacement nodes are inserted at the same construction address, within the existing transaction.
- Failed pipe transactions roll back cleanly and can be retried after reopening.
- Startup reconciliation automatically repairs worlds affected by this specific defect without requiring restoration from a backup.
- Manufacturing cycles whose materials have already been consumed retain their progress when supply storage is disconnected. They can finish subject to power and output capacity; subsequent cycles cannot draw materials from the disconnected storage.
- Existing inventory contents, production progress and battery charge are preserved during network reconciliation.

The defect and subsequent startup failure were reproduced on disposable copies of Day1, Day2 and Day3. All three affected copies recovered successfully with inventory contents and revisions preserved. The production continuity and transaction rollback tests also passed.

Thanks to **Cuddly-Robot** for the diagnostic report. The reproduced defect matches the reported failure path; the exact original dismantling trigger has not been independently confirmed.

All underwater construction, protected interior, vehicle movement and cockpit improvements introduced in 0.4.29 are retained.

**Manager 0.1.55 included matching multiplayer client and dedicated server 0.4.30.**

## Previous release: 0.4.29

### Cockpit Water Exclusion Fixes

- Extended water exclusion to additional enclosed driver and passenger cockpit variants.
- Corrected underwater oxygen depletion, visor effects and breathing audio while occupying completed enclosed cockpits.
- Open cockpits and unfinished cockpit blocks retain their native behaviour.

### Underwater Construction — New Feature

Build dry, habitable structures beneath the ocean using existing Planet Nomads construction blocks.
<p align="center">
<img width="960" height="540" alt="20261203144141_1" src="https://github.com/user-attachments/assets/3898f359-7eb3-444a-aaca-d7858d7a99ee" />
</p>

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

All previous multiplayer improvements, including shared planetary mapping and the Go Away Gun, are retained.

**Manager 0.1.54 included matching multiplayer client and dedicated server 0.4.29.**

## Previous release: 0.4.24

### Shared Planetary Mapping

<p align="center">
<img width="632" height="356" alt="image" src="https://github.com/user-attachments/assets/c7e5b8cc-a13a-46ed-98fd-4c38a7369094" />
</p>

Radar scans now reveal terrain for everyone on the server. Discovered coverage is shared and persists across player rejoins and server restarts. Newly joining players receive the accumulated coverage automatically.

- Use an operational, powered radar as normal to survey the surrounding terrain.
- The single custom map waypoint is shared and persistent. Placing, moving or removing it updates the waypoint for all players.
- Quest POIs and exploration discoveries remain player-specific. Physical beacons retain their existing functionality.
- Only new discovery coverage is transmitted and stored; duplicate and redundant scan coverage is eliminated.
- Clients generate their own map imagery using the native terrain renderer, with reusable local caching. Map generation does not delay entry into gameplay.
- No continuous map synchronisation or server-side image generation is required.

Resolves [Issue #83 — Map not saved](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/83). Shared radar coverage, the shared waypoint, rejoin and server restart persistence have been verified in multiplayer gameplay.

All previous multiplayer improvements, including the Go Away Gun, are retained.

**Manager 0.1.53 included matching multiplayer client and dedicated server 0.4.24.**

## Previous release: 0.4.23

### Go Away Gun — Server Administration Tool
<p aling="center">
<img width="146" height="165" alt="Screenshot 2026-12-02 035702" src="https://github.com/user-attachments/assets/b36a79f7-d3eb-44bb-92f6-679050980560" />
</p>
The **Go Away Gun** is a server administrator-only construction recovery and removal tool, using a distinctive red scanner model and inventory icon.
<p aling="center">
<img width="201" height="320" alt="Screenshot 2026-12-02 040656" src="https://github.com/user-attachments/assets/f19b56e3-f58e-433f-ad37-829632a9c668" />
</p>

**Obtaining the tool:** Administrators receive it automatically in Survival and Free Roam when an inventory slot is available. In Creative mode it is assigned to hotbar page 1, slot 1. It cannot be crafted, and all actions require server-validated administrator permissions.

**Using the Go Away Gun:**

1. Equip the tool and aim at the construction you wish to freeze, unfreeze or remove. The complete connected assembly, including articulated child grids, is highlighted.
2. **Left click:** Toggle freeze physics mode on the selected construction.
3. **Right click:** Remove the selected construction after accepting the confirmation dialogue.
<p aling="center">
<img width="556" height="126" alt="Screenshot 2026-12-02 035817" src="https://github.com/user-attachments/assets/5e675fab-93f1-43e2-af69-19f33768cb9a" />
<img width="486" height="319" alt="image" src="https://github.com/user-attachments/assets/7acdf908-8ae0-4d24-9e95-576aa3365523" />
</p>

Frozen constructions retain their immobilised state across server restarts. Electrical networks, manufacturing and inventory access remain operational while frozen. Players can disable problematic machinery before the administrator releases the construction. Unfreezing resumes normal physics from rest, clearing previous linear and angular momentum.

**Warning:** Airborne constructions may fall when unfrozen as normal gravity and physics resume. Removal permanently deletes the complete selected construction, including child grids and stored contents, without material refunds. Use it with care.

**Note:** Some remnants may be visible after removal, they'll be cleaned from your client on next rejoin.

All previous multiplayer improvements are retained.

**Manager 0.1.52 included matching multiplayer client and dedicated server 0.4.23.**

## Previous release: 0.4.21

### Creative Mode Generator Fix

- Fixed Creative-mode infinite fuel initialisation for generators with an already registered inventory, including generators printed through the Replicator.
- Covers all seven entries in the native fuel catalogue, including both deuterium generator sizes.
- Existing affected generators are corrected during startup or registration without requiring dismantling and replacement.
- Existing inventory contents are preserved; Survival fuel consumption is unchanged.

All player and vehicle presentation improvements introduced in 0.4.20 are retained.

**Manager 0.1.51 included matching multiplayer client and dedicated server 0.4.21.**

## Previous release: 0.4.20

### Improved Player and Vehicle Presentation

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

See the [dedicated server guide](docs/SERVER.md#presentation-settings-in-0420) for configuration details.

**Manager 0.1.50 included matching multiplayer client and dedicated server 0.4.20.**

## Previous release: 0.4.17

### Vehicle Control, Construction Stability and Inventory Consistency

- Passenger cockpits can control a vehicle when the driver's cockpit is unoccupied. Control transfers automatically to the driver when they enter and returns to a seated passenger when the driver exits.
- Fixed newly constructed cockpits becoming inaccessible and unfinished construction frames preventing vehicle operation.
- Fixed a server shutdown when detaching vehicles from jack stands. Inventories, electrical connections, stored energy and production progress are retained when constructions split.
- Fixed wireless construction material duplication. Construction now correctly deducts materials from server-authoritative inventories.
- Connected printers and storage containers automatically provide their current inventory contents through wireless transmitters, without requiring manual inspection.
- Live material availability updates are retained across all wireless transmitters within range.

**Manager 0.1.49 included matching multiplayer client and dedicated server 0.4.17.**

## Previous release: 0.4.13

### Physics Restoration and Light Colour Persistence

<p align="center">
<img width="960" height="540" alt="20261201104931_1" src="https://github.com/user-attachments/assets/fafb4870-c356-4bf4-afef-53817b81401c" />
</p>

- Improved construction and vehicle physics restoration when joining multiplayer worlds. Complete connected assemblies, including suspension, pivots and child grids, are restored before physics simulation resumes.
- Prevented delayed construction restoration from interfering with actively simulated vehicles, reducing the risk of runaway vehicles.
- Fixed indoor lights and illuminated pylons reverting to white instead of retaining their selected colours.
- Light colour persistence is corrected for blueprint printing, world import and subsequent sessions.

Repeated reconnects with a heavily articulated 20-wheel rover and light colour retention on rejoining have been verified in gameplay.

**Known limitation:** Aircraft left hovering may descend to the ground when rejoining.

The physics changes address a potential cause of the runaway vehicle behaviour reported in [issue #72](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/72). Further community verification is welcomed; this issue is not yet confirmed resolved.

**Manager 0.1.48 included matching multiplayer client and dedicated server 0.4.13.**

## Previous release: 0.4.11

### Wireless Construction Inventory Fix

- Fixed newly manufactured components not becoming available through wireless transmitters until manually inspecting connected printers or storage containers.
- Wireless construction material availability now updates automatically as connected inventories change.
- Players can continue building as newly manufactured components become available, without leaving Build Vision or manually refreshing inventories.
- Retains server-authoritative manufacturing and inventory management without introducing additional network traffic or polling.

**Manager 0.1.47 included matching multiplayer client and dedicated server 0.4.11.**

## Previous release: 0.4.10

### Generator Network Stability and Build Vision Fixes

- Fixed a server shutdown issue when connecting multiple generators through shared pipe networks and storage containers.
- Generator network changes preserve existing fuel quantities and stored electrical energy.
- Fixed generator usage and remaining fuel timers not appearing in Build Vision until manually inspecting the generator.
- Generator displays now update automatically using server-authoritative data, without requiring player interaction.
- Both fixes apply to all applicable generator types.

**Manager 0.1.46 included matching multiplayer client and dedicated server 0.4.10.**

## Previous release: 0.4.8

### Hotbar Initialisation Fix

- Fixed an issue where persistent hotbar restoration could prevent players from completing world loading.
- Hotbar assignments are restored once the game's player and inventory systems are ready, without interrupting GUI initialisation or multiplayer connection.
- Existing hotbar layouts are retained; no reconfiguration is required.
- Successful world loading and hotbar persistence have been verified in gameplay when joining a different Survival world, including greyed-out items and locked technology.

**Manager 0.1.44 included matching multiplayer client and dedicated server 0.4.8.**

## Previous release: 0.4.7

### Persistent Hotbars

- All 100 hotbar slots are saved locally against your multiplayer player profile, retaining your preferred layout across sessions, worlds and servers.
- Items that run out retain their icons, greyed out with a quantity of zero. Replenishing your inventory automatically reactivates them and updates their quantities.
- Construction block assignments remain visible but unavailable until the required technology is unlocked.
- Hotbar changes are saved immediately, surviving unexpected disconnections and game restarts.
- Single-player hotbar behaviour remains unchanged.

  <img width="724" height="135" alt="Screenshot 2026-11-30 213512" src="https://github.com/user-attachments/assets/4550afad-ef64-4ba6-a92f-eb99729eddd3" />

<img width="702" height="115" alt="Screenshot 2026-11-30 213529" src="https://github.com/user-attachments/assets/f60cbbdb-d2fc-40f9-84e8-2c0b2d4708d8" />

Hotbar persistence, depleted-item icons, replenishment, reconnecting, forced disconnection and a full game restart have been verified in multiplayer gameplay.

**Manager 0.1.43 included matching multiplayer client and dedicated server 0.4.7.**

## Previous release: 0.4.6

### Quest and exploration loot fix

- Restored missing loot in wreck, monument and present containers using the original game's loot tables.
- Existing affected worlds are automatically repaired when the dedicated server starts. Previously collected loot is not replenished, and dismantled containers are not restored.
- Corrected a server startup issue following loot restoration.
- Removed the obsolete Craneballs **Report a Bug** button from the game's main menu. Please use the Multiplayer Manager's **OPTIONS → PLAYER PROFILE → REPORT BUG** or the [GitHub issue tracker](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues).

Loot restoration has been verified in an existing Survival world by revisiting a previously empty alien monument container. Existing quest progress is retained.
<p align="center">
<img width="582" height="371" alt="image" src="https://github.com/user-attachments/assets/d4526e43-2b71-496a-ae28-9155dcd24a2c" />
</p>

**Manager 0.1.42 included matching multiplayer client and dedicated server 0.4.6.**

## Previous release: 0.4.4

- Fixed a production issue that could interrupt manufacturing when a machine's output was blocked or its storage was full.
- Improved the disconnect screen: **DISCONNECTED** now shows a brief reason and a **Backup Blueprints** option to help preserve your constructions.
- Retains the vehicle and cockpit stability improvements introduced in 0.4.2, including driver priority over passengers.

Survival gameplay testing completed without further observed production exceptions or unexpected disconnections. This does not mean every intermittent issue has been resolved.

**Manager 0.1.41 included matching multiplayer client and dedicated server 0.4.4.**

## Previous release: 0.4.2

A maintenance release addressing unexpected cockpit ejections during vehicle travel ([#57](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/57)).

- Driver physics authority remains with the seated, connected driver until they exit, disconnect, the cockpit is destroyed or the server explicitly revokes authority.
- Transient physics lease acknowledgement delays no longer forcibly eject the driver.
- Driven cockpits take priority over passenger cockpits; proximity-based leasing for unoccupied vehicles and native physics synchronisation are retained.

Rover travel involving tree collisions and wildlife encounters was tested without the previously observed ejections. Two-player rover testing confirmed that passenger cockpits do not override the driver's authority. Further gameplay reports are welcome.

## Previous release: 0.4.1

A gameplay and stability maintenance release addressing issues reported after the 0.4.0 milestone.

- Fixed native printer recipe submission and cancellation by resolving missing recipe package information using the game's existing resolver.
- Native block health and weld values are preserved independently during blueprint import and client checkpoint replay.
- Rejected world operations display a native not-saved notification instead of deliberately disconnecting the client.
- Incomplete mining captures remain pending; unsupported extraction is isolated rather than terminating the factory worker or preventing server startup.
- Genuine disconnections during gameplay display a native quest-style local-only notification and leave the world playable for local backup.

### Gameplay testing and known issues

Survival manufacturing, inventory transfers, construction, resource gathering, respawning and vehicle operation have been exercised. In the 0.4.1 gameplay session, multiple large vehicle blueprints were printed and operated, including Bug MkIII flight at approximately 300 km/h, without observed disconnections or errors. This does not establish that all earlier intermittent failures are resolved.

Intermittent native SQLite and Manager compression failures, and a separate construction regression baseline failure, remain under investigation. If you encounter crashes, unexpected disconnections or other instability, please [open a GitHub issue](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues) with diagnostic logs and a description of what you were doing.

Rapidly toggling electrical switches may still occasionally desynchronise connected devices. Thanks to **Cuddly-Robot** for detailed testing and reports, particularly [#54](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/54).

**Manager 0.1.38 included matching multiplayer client and dedicated server 0.4.1.**

**Manager 0.1.39 included matching multiplayer client and dedicated server 0.4.2.**

## Recovering constructions after a disconnection

If a live multiplayer connection is lost, 0.4.41 displays **DISCONNECTED**, a brief reason and a **Backup Blueprints** option. Further progress is local and will not be saved to the server. The loaded world remains available for local recovery.

To preserve newly built or modified vehicles and structures:

1. Before leaving the local world, use the game's **Replicator** to export the construction as a local blueprint.
2. Confirm that the blueprint appears in your local blueprint collection. You can also save the local world for your own use.
3. Return to the main menu and reconnect to the multiplayer server.
4. Select the saved local blueprint in the Replicator and print it in the server world. Normal construction material requirements still apply in Survival.

Steam Workshop publishing is not required; this recovery route works with local blueprints on Steam and GOG.

**A local save is not a complete multiplayer server backup.** It does not contain all authoritative server persistence databases. Do not replace the server's world files with a disconnected client's save. Blueprint recovery preserves construction designs, not all inventories, quest progress or other server state. Server administrators should use the Manager's world backups for complete server recovery.

A rejected world operation is different from a lost connection: 0.4.41 displays a not-saved notification without deliberately disconnecting the player. A rejected operation has not been committed to the server; do not assume that its local result will survive reconnecting.

See the [blueprint recovery guide](docs/BLUEPRINTS.md#recovering-constructions-after-a-disconnection) for more information.

## Previous release: 0.4.0

### Server-side manufacturing and electricity

- The dedicated server now handles shared manufacturing, resource extraction and electrical simulation, reducing client workload.
- Containers and production interfaces open substantially faster. Players can access shared inventories without taking ownership of machine simulation.
- Factory processing runs independently of networking; world initialisation takes place at server startup wherever saved data permits. Simulation pauses when the server is empty.
- Creative-mode infinite generator fuel is supported, including printed blueprints. Native vehicle physics leasing is retained.

### Faster, more reliable blueprint printing

- Printed constructions are uploaded as complete native construction data and registered in a batched operation, rather than individual block placements.
- Electrical and pipe links, child grids, machine settings, custom names and action keybindings are retained.
- Complete registration avoids partially persisted constructions on failure. Large flying bases became operational within approximately 20 seconds in gameplay testing (actual times vary).
- Addresses the slow blueprint registration and construction loss reported in [#50](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/50).
<p align="center">
<img width="960" height="540" alt="20261129041018_1" src="https://github.com/user-attachments/assets/9ac8029c-1290-4c82-8a70-a1ed7c700a13" />
</p>

### Joining and quality of life

- World audio remains muted until the player enters the visible, playable world.
- Build Vision defaults to off when joining.
- Retains the 0.3.71 loading readiness deadline of 300 seconds and 360-second loading inactivity allowance, returning to 20 seconds after activation.
- Separate server simulation diagnostics with rolling log retention.

**Known issue:** Rapidly toggling electrical switches may occasionally desynchronise connected devices.

Special thanks to **Cuddly-Robot** for extensive gameplay testing and blueprint bug reporting.

**Manager 0.1.37 included client and dedicated server 0.4.0.** This was the previous milestone release.


## Previous release: 0.3.71

### Connection reliability and diagnostics

- Increased the client world-loading timeout from 120 to 300 seconds.
- Extended server network inactivity tolerance to 360 seconds during world initialisation, returning to the normal 20-second timeout once the client is ready.
- Improved client and server connection logging, including loading stages, elapsed time, outstanding readiness checks and disconnection diagnostics.

These changes give slower clients more time to initialise larger worlds and help identify connection failures.

**Manager 0.1.36 includes matching multiplayer client and dedicated server 0.3.71.** Update both components together; use the matching 0.3.71 standalone client when installing manually.

## Previous release: 0.3.69

### Expanded server-authoritative world persistence

- Shared quest objectives, journal entries, story progression and technology unlocks are maintained by the server.
- Custom block labels are available immediately on joining, without having to inspect each block first.
- Doors retain their open or closed state.
- Cryopod respawn availability and selection follow the shared world state, including power availability.
- Winch and shackle connections, including cable length, persist between sessions.
- Plant pot growth, fruit maturity and harvesting follow the authoritative world clock, including time advanced through sleeping. Harvested plants retain their state on reconnect.
- Item spawner collection states persist so collected items do not reappear simply because a player reconnects.

### Server-authoritative trees

- Tree destruction and Terraformer restoration are controlled by the dedicated server.
- Joining clients no longer upload their local tree catalogue or overwrite existing tree provenance.
- Fixed tree provenance conflicts that could prevent players from joining existing worlds.
- Existing tree destruction and restoration records are retained.

### Fixes and upgrading

- Corrected winch, shackle and plant pot welding thresholds to match native game behaviour.
- Fixed plant maturity and harvesting availability by using the running authoritative world clock rather than a cleared loading-time clock replica.
- For the historical 0.3.69 update, existing worlds could be upgraded without a reset. This does not apply to 0.4.0.

**Manager 0.1.35 includes matching multiplayer client and dedicated server 0.3.69.** Update both components together; use the matching 0.3.69 standalone client when installing manually.

## Previous release: 0.3.62

### Rotor settings, solar beacons and loading audio

- Small and large flight rotors now retain their idle hover, stabilisation, forward steering and side steering settings between multiplayer sessions. Rotor configurations are also captured when printing blueprints through the Replicator.
- Solar beacons correctly use their internal power supply without an external electrical connection. Navigation visibility, custom labels and selected navigation icons are persistent.
- Gameplay audio is suppressed during multiplayer world initialisation, reducing machinery and other sound effects behind the loading screen.
- Existing flight physics and vehicle controls remain unchanged.

**Manager 0.1.34 includes matching multiplayer client and dedicated server 0.3.62.** Update both components together; older clients and servers are not compatible with 0.3.62.

## Previous release: 0.3.60

### Moving Tool and object settings

- Fixed blocks moved with the Moving Tool disappearing after reconnecting ([#35](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/35)). Moved blocks retain their new position, orientation and existing settings, including inventory contents and machine production queues.
- Custom block names and action keybindings are now saved by the server and shared between players ([#36](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/issues/36)).
- Moved block positions, switch keybindings and custom names on switches, doors and printers have been verified through reconnects and server restarts.
- Previously lost names and keybindings need to be reassigned.

All stability, performance and automatic database maintenance improvements from 0.3.59 are retained.

**Manager 0.1.33 includes matching multiplayer client and dedicated server 0.3.60.** Both must be updated together; older clients and servers are not compatible with 0.3.60.

Thanks to Cuddly Robot for reporting both issues.

## Previous release: 0.3.59

### Stability and performance

- Improved inventory and machine interface responsiveness, including a fix for an interaction that could leave the cursor visible without opening the inventory.
- Removed redundant inventory requests and accumulating callbacks.
- Improved vehicle responsiveness by removing expensive recurring server-side Terraformer obstruction checks. Necessary obstruction checks were approximately 60 times faster across seven restoration sites in our test world.
- Fixed Terraformer progress stalling following server restarts, overlay leakage into other machine interfaces and production queue icon alignment.
- Build Vision now defaults to OFF when joining a multiplayer world.
- Fixed players being ejected from vehicles.

### Container database maintenance

Fixed excessive growth of the dedicated server's container database caused by unnecessary persistent inventory transaction records. Existing affected databases are automatically cleaned on server startup, retaining current inventory and machine state. No manual database maintenance is required.

**Manager 0.1.32 includes matching multiplayer client and dedicated server 0.3.59.** Update both components together. This update is strongly recommended for existing servers.
*Launch the server at least once on each of the server saves (Day1-3 + Any you've created) to cleanup the excessively bloated containers.db*

## Previous release: 0.3.43

### New: Terraformer
<p align="center">
<img width="808" height="695" alt="Screenshot 2026-11-22 081554" src="https://github.com/user-attachments/assets/837cd1ee-12d1-4736-9ad1-7b5c9244caf3" />
</p>

The **Terraformer** restores trees you've previously harvested within a **100-metre radius**, using technology related to the huge planetary devices aboard your lost ship, originally intended for world colonisation.

It unlocks alongside the **Nuclear Generator** and requires substantial electrical power — at least a nuclear generator.
<p align="center">
<img width="541" height="142" alt="Screenshot 2026-11-22 081614" src="https://github.com/user-attachments/assets/699740a7-9d25-48e7-be68-32d13734a764" />
</p>

- Each restored tree requires **1 seed and 5 biomass**, placed in the Terraformer or connected storage containers.
- Each tree takes **two in-game days** to restore, based on the server world's configured day length.
- The machine shows restoration progress and remaining time, and preserves progress through server restarts.
- Once all eligible trees in its area are regrown, the machine stops consuming power.
<p align="center">
  <img width="580" height="840" alt="Screenshot 2026-11-22 075226" src="https://github.com/user-attachments/assets/bd49bcd9-6619-4471-b4cb-042dcd709ac6" />
</p>

**Overlapping Terraformers prevent each other from operating — spacing is vital!**

### Shared quests, journals and lore

- Quest objectives and completed quests are now shared across the server.
- Completed quests and journal entries persist through reconnects and server restarts.
- Discovered story logs and lore entries remain available to every player, including late joiners.
- Shared technology unlocks continue to work as before.

### Fixes and improvements

- Fixed harvested rocks and plants leaving remnants behind.
- Restored the **Biomass Stove** to starting build options.
- Fixed construction checkpoint errors preventing players from rejoining existing worlds.
- Corrected Terraformer timers and added progress and pause-status displays.
- Improved the Manager's detection of running dedicated servers, preventing duplicate launches and allowing world settings to be edited when the server stops.

**Manager 0.1.31 includes matching multiplayer client and dedicated server 0.3.43.** Update both components together.

## Previous release: 0.3.36

### Replicator blueprint persistence

Constructions printed with the game's native **Replicator**, including locally saved and Steam Workshop blueprints, are registered with the dedicated server and remain in the world after reconnecting. Printed vehicles and structures retain their child grids, suspension, electrical connections and component settings. Steam players can print Workshop vehicles that GOG players can see and use.

> In this older release, newly printed constructions could take a short time to settle before becoming interactive.

### Manager 0.1.30

**PLAY GAME** launches Steam installations through Steam for Workshop access; GOG installations launch directly. **OPTIONS → PLAYER PROFILE → REPORT BUG** packages available diagnostic logs and version information for a GitHub report.

<img width="807" height="602" alt="Manager Report Bug option" src="https://github.com/user-attachments/assets/a9fdd2c1-3c40-4c69-b157-2a3458c0d837" />

## Previous release: 0.3.34

### Biomass Miner — multiplayer automation

<p align="center">
<img width="1429" height="816" alt="Screenshot 2026-11-19 134914" src="https://github.com/user-attachments/assets/76db284e-6189-4631-8310-cec3132687b4" />

<img width="895" height="452" alt="Screenshot 2026-11-19 130249" src="https://github.com/user-attachments/assets/e3c5cd67-5149-4119-ac67-d74db4122626" />

</p>

The **Biomass Miner** is now supported in multiplayer. Place it where it makes contact with the terrain and power it to produce organic matter automatically. The miner uses the game's existing terrain-placement detection to establish valid ground contact, rather than a costly new terrain scan.

Production and its output container can be used in a shared multiplayer world. Its interface shows drilling progress, estimated hourly yield and harvested material. It also offers the native option to use connected containers when its internal storage is full.

### Multiplayer quality-of-life fixes

- **Respawning:** Corrected problems with multiplayer death and respawn handling.
- **Logging out of vehicles:** Occupied vehicles are exited correctly on player logout, avoiding the previously observed death-on-logout behaviour.
- **In-game pause menu:** Simplified to **Continue**, **Options** and **Logout**. Logout now returns from the multiplayer session without closing the entire game.

### Also included from previous releases

- Player respawning on death, with selection of available drop pods and Cryopods.
- Synchronised sleeping in Sleeping Bags and powered Cryopods. All connected players must agree to sleep before shared time acceleration begins.
- Synchronised physics authority leasing for vehicles and dynamic constructions, including articulated structures, vehicle controls and remote wheel rotation.
- Multiplayer passenger transport, including occupied Cryopods mounted on vehicles.
- Synchronised electrical grids and connections, battery charge levels and charging/discharging timers. Parked vehicles can connect to a base electrical grid for charging.
- Enclosed vehicle cockpits and Cryopods exclude water when submerged.
- Improved water rendering performance, frame pacing, player instantiation and initial world synchronisation on joining a server.
- Fixed the Emergency Printer incorrectly requiring an external power supply in multiplayer.
- Added the **Biomass Stove**, a starter construction for producing dried fruitage, dried meat and purified water using biomass fuel.

![Multiplayer rover with an enclosed cockpit and Cryopod](docs/images/multiplayer-vehicle.jpg)

### New construction from 0.3.27: Biomass Stove

Available from the beginning of multiplayer survival, the Biomass Stove is a self-contained appliance with an internal power supply. Add biomass fuel and the recipe ingredients, then queue production of dried fruitage, dried meat or purified water. No external power grid or unlocked Fabricator is required.

<p align="center">
  <img src="docs/images/biomass-stove.jpg" alt="Biomass Stove construction menu and description" width="350">
  <img src="docs/images/biomass-stove-production.jpg" alt="Biomass Stove producing purified water with another batch queued" width="350">
</p>

### Manager installation and world controls

The Manager provides independent client and dedicated-server installation and update controls, plus per-world gameplay settings. It recognises managed files changed outside the Manager and supports updating either component separately. See [Manager controls](docs/MANAGER.md) and [starter worlds](docs/SERVER.md#included-starter-worlds).

## Multiplayer features

- Windows installer, desktop icon and Start Menu shortcut.
- Independent client and dedicated-server installation and updates, with confirmation and backups for modified files.
- Manager launch, save, restart and clean shutdown of the dedicated server.
- Multiplayer client connection to a dedicated server.
- Server time applied when players join or reconnect, with native day/night progression between events.
- Server-owned weather schedules for the game's 25 biome profiles.
- Remote players' flashlights illuminate the environment at night, with on/off state synchronised to other clients.
- Dropped items appear at shared positions for connected players and can be collected by either player (verified in-game).
- Server-owned dropped-item state supports partial pickups, late joiners and restart recovery (broader in-game verification ongoing).
- Original single-player game modes and menus remain available.
- Custom world loading from the dedicated server.
- Persistent player identity and configured server administrator recognition.
- Protected underwater and high-altitude interiors using existing construction blocks, with enclosed cockpit water exclusion and vehicle environmental corrections.
- Shared persistent radar mapping and a single shared custom map waypoint, with persistent monument and alien wreck discoveries.
- Administrator-only Go Away Gun for freezing, unfreezing and permanently removing complete constructions.
- Admin Replicator for free, fully welded blueprint placement in Survival and Free Roam, with an in-game Admin Mode toggle.
- Admin Tablet for in-game player moderation and safe player-to-player teleportation.
- Manager ADMIN panel for persistent online/offline player management, administrative roles and bans.
- Game launch from the manager, with the server console left visible. Steam installations launch through Steam; GOG installations launch directly.

## Current limitations

- Dedicated-server query is not active.
- Some multiplayer gameplay interactions and world changes are not yet synchronised; not every vehicle configuration or persistence edge case has been exhaustively tested.
- SteamOS/Linux client support through Proton is experimental.

## Get started

- [Installation instructions — manager or standalone client](docs/INSTALLATION.md)
- [Sharing blueprints between Steam and GOG](docs/BLUEPRINTS.md)
- [Share blueprints directly in multiplayer — no file transfers required](docs/BLUEPRINTS.md#share-blueprints-directly-in-multiplayer)
- [Dedicated server and custom worlds](docs/SERVER.md)
- [Manager controls](docs/MANAGER.md)
- [Releases](https://github.com/fistmaster2k4/Planet-Nomads-Multiplayer/releases)

**Manager requirements:** Windows 10/11 and .NET 8 Desktop Runtime (x64). A Planet Nomads 1.0.7.2 installation is required to install the client, but not to install the dedicated server.

## Credits

- **Cuddly-Robot — Independent QA and blueprint abuse specialist.** Special thanks for extensive multiplayer testing, detailed bug reports, supplying affected world saves and pushing the game to its limits with some truly ridiculous constructions. His unique brand of stress testing has helped make multiplayer more stable and responsive for everyone.

## Optional companion control panel — ROCCAT Power-Grid

Turn an Android phone or tablet into an external Planet Nomads control panel using [Power-Grid Rescue](https://github.com/fistmaster2k4/Power-Grid-Rescue).

<p align="center">
  <img src="https://github.com/user-attachments/assets/c2684fed-65b9-4bd1-93e1-4004e78406b9" alt="Planet Nomads Power-Grid control panel running on a Samsung Galaxy Note 10.1" width="360" height="640">
</p>

The custom Planet Nomads grid includes five configurable controls for base lights, generators, printers, vehicle headlights and drive wheels, mapped to NumPad 1–5. Assign those shortcuts to your equipment or electrical switches in-game and operate them from your tablet.

- **[Planet Nomads grid — download and setup instructions](https://github.com/fistmaster2k4/Power-Grid-Rescue/tree/main/Grids/New/Planet%20Nomads)**
- [Power-Grid Rescue — restored Windows host and Android client](https://github.com/fistmaster2k4/Power-Grid-Rescue)

This is an optional companion grid using the game's native keyboard shortcuts. It works independently of the multiplayer mod and requires no additional game plugin. The ON indicator is momentary button-press feedback, not live equipment status.

**Need the original game?** [Planet Nomads on GOG](https://www.gog.com/en/game/planet_nomads) (DRM-free) or [Planet Nomads on Humble Store](https://www.humblebundle.com/store/planet-nomads) (Steam keys, subject to availability). Both versions can play together in multiplayer.

**Unofficial fan-made mod.** Not affiliated with Craneballs. Planet Nomads and its original assets belong to their respective rights holders.

**Distribution:** Compiled releases and user guides only. Project source code is private.
