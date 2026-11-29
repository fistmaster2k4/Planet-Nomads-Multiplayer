# Sharing Blueprints — Steam and GOG

**Compatibility: Planet Nomads Multiplayer supports vanilla Planet Nomads 1.0.7.2 only (Steam or GOG). Wand and imported custom blueprints that overwrite existing block IDs are not supported.**

Planet Nomads can export construction blueprints locally through the **Replicator**, including on GOG. Steam Workshop publishing is optional: the local blueprint folder can be shared directly.

## Printing blueprints in multiplayer — 0.4.0

With matching multiplayer client and dedicated server **0.4.0**, the game's native Replicator registers printed constructions with the dedicated server, including blueprints saved locally and those obtained from Steam Workshop.

- Printed vehicles and structures persist when players disconnect and reconnect.
- Generated child grids, suspension assemblies, electrical connections and functional component settings are included in construction synchronisation.
- Steam players can print Workshop constructions that GOG players can see and use when connected to the same dedicated server.
- The complete printed construction is uploaded using native construction data and committed together, rather than block by block. Electrical and pipe links, machine settings and other native metadata are registered with it.
- Large constructions now become interactive much faster; allow the registration to complete before use. Actual times depend on size, network and hardware.
- Failed registration is rolled back rather than leaving a partially persisted construction.

**Steam Workshop access:** If launching the Steam version through **Multiplayer Manager 0.1.37**, use **PLAY GAME**. It launches through Steam so that the game's native Steam integration and Workshop library are available. The Manager launches GOG installations directly through the game executable.

Steam Workshop access is not needed to use locally shared blueprint folders.

Custom block names and action keybindings defined in printed blueprints are captured and shared by the dedicated server (introduced in 0.3.60). Since version 0.3.62 the server also captures small and large flight rotor settings, including idle hover, stabilisation and forward/side steering.

**Custom blueprints that overwrite the properties of existing game block IDs are not supported.**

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

**Custom multiplayer blocks require the matching multiplayer client mod.** For the Multiplayer Rover on the current release, use matching multiplayer client and server **0.4.0**. A stock game may not recognise custom blocks. Steam Workshop access is not required to share the local files.

This describes the native local blueprint format. For manual imports, check the blueprint appears in the receiving game's Replicator before relying on it.
