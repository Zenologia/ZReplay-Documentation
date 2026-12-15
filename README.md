# ZReplay *Developed by Zenologia*

[Buy the plugin](https://builtbybit.com/resources/zreplay-player-session-recorder.116343/)

A first-party Paper-only replay plugin for Minecraft Java 26.x servers. ZReplay records player sessions, staff target captures, and staff radius captures into ZReplay's own replay format, then plays them back through an immersive, config-driven playback workflow with independent controls per viewer.

## What it does (and doesn’t) do

- ✅ Self-recording under `/zreplay start`, `/zreplay stop`, and `/zreplay list`.
- ✅ Staff recording for one named online player or a radius around the staff member.
- ✅ Silent staff capture: recorded players are not notified.
- ✅ Replay playback with location restore, seek, pause, resume, speed, restart, and stop controls.
- ✅ Viewer forced into a configurable playback game mode (Adventure or Spectator), invulnerable, non-collidable, and isolated from live-world block packets during playback.
- ✅ Optional viewer radius leash that keeps `zreplay.use` viewers near the recorded target.
- ✅ YAML, SQLite, and MySQL metadata drivers.
- ✅ Custom item models (`minecraft:item_model`) on ghost equipment and dropped items are preserved in replays.
- ✅ PacketEvents is the required protocol dependency.
- ✅ Optional ZRestart, PlaceholderAPI, and vanish-metadata integrations.
- ✅ Configurable GUI items with modern `minecraft:item_model` support.
- ✅ Append-only staff/deletion/cleanup audit logging.
- ❌ Does not support Spigot, Folia, Velocity, BungeeCord, proxies, or old Minecraft versions.
- ❌ Does not provide built-in auto-recording triggers, opt-outs, disk caps, or audit rotation.

---

## ⚙️ FEATURES

- 🎥 Self-service player recordings with quota and cooldown controls
- 🛡️ Staff target recording that follows the player across worlds
- 📡 Staff radius recording (1–128 blocks) that follows the staff anchor across worlds
- 🎞️ 20 Hz capture rate with seek, restart, pause, resume, and speed controls
- 🎮 Config-driven forced playback game mode (Adventure or Spectator), resolved per viewer with staff priority
- 🚧 Optional spectator block-collision correction and a viewer radius leash for `zreplay.use` viewers
- 👁️ Dynamic capture radius for staff named recordings (`max(32, view-distance × 16)` blocks)
- 🧱 Captures placed, broken, burned, faded, formed, grown, physics-driven, and explosion-cleared blocks; cancelled block events are skipped
- 🧍 Player ghosts use the real player's skin, fetched asynchronously from Mojang when the player is offline
- 🎒 Item models on ghost equipment and dropped items render on viewers who have the resource pack loaded
- ⏱️ Restart-aware start capping and overlap-stop through optional ZRestart
- 👻 Vanish-aware quit handling through the shared `vanished` metadata key
- 🗃️ YAML, SQLite, and MySQL recording metadata storage
- 🧭 Separate player and staff browse GUIs with pagination
- 🔎 Staff filters for recorded name, initiator, date range, stop reason, and kind
- 🧾 Chat confirmation when deleting a recording from a menu
- 📜 Plain-text append-only audit log
- 🧩 PlaceholderAPI expansion registered internally when PlaceholderAPI is installed
- 🔌 Public Bukkit service API and lifecycle events for other plugins

---

## Requirements

- Paper 26.1.2+
- Java 25+
- Gradle 9.5.0+ for building from source
- Required: PacketEvents 2.12.1+
- Optional: ZRestart 1.4+
- Optional: PlaceholderAPI 2.12.2+
- Optional vanish plugins: SuperVanish, PremiumVanish, EssentialsX, or CMI

JDBC drivers are downloaded by Paper's plugin loader on first start:

- `org.xerial:sqlite-jdbc:3.53.0.0`
- `com.mysql:mysql-connector-j:9.7.0`

Both come from `https://repo.papermc.io/repository/maven-public/`.

---

## Installation

1. Build the plugin JAR.
2. Install PacketEvents on the server.
3. Drop `ZReplay.jar` into the server’s `plugins/` folder.
4. Optional: install ZRestart, PlaceholderAPI, and/or a supported vanish plugin.
5. Start the server once to create `config.yml`, `messages.yml`, the `replays/` folder and the storage file or table.
6. Edit `plugins/ZReplay/config.yml` for quotas, storage, GUI items, cleanup, playback, and restart rules.
7. Edit `plugins/ZReplay/messages.yml` for all user/admin/console text.
8. Reload after config changes:

```text
/zreplay reload
```

Important notes:

- PacketEvents is a hard dependency. ZReplay disables itself if PacketEvents is missing.
- ZRestart is optional. If unavailable, restart capping and overlap-stop rules are skipped. Other restart plugins will not automatically work even if they expose an API - a new bridge plugin will be required.
- PlaceholderAPI is optional and must not be bundled into ZReplay.
- SQLite and MySQL JDBC libraries are resolved by Paper’s plugin loader at runtime.
- ZReplay targets Paper 26.x APIs and Java 25 only.

### Auto-migration of config and messages

Keep `config.yml` and `messages.yml` when you update the JAR. ZReplay checks
both files on startup. It upgrades older files, fills in missing keys even
when the versions match, and leaves newer files alone. `/zreplay reload`
reads your edits. Restart the server to run the upgrade.

Before rewriting a file, ZReplay saves a copy next to it as
`<file>.bak-yyyyMMdd-HHmmss`. If ZReplay backs up the same file again
within a second, it appends `-2`, `-3` and so on to the filename.

Legacy `item_model` values carry over to `minecraft:item_model` when
that key is missing or blank.

### Changes in `messages-version: 3`

The upgrade adds three keys to `messages.yml`.

- `commands.storage-restart-required` explains when a storage change needs a restart.
- `recording.empty` tells you a recording stopped before the first frame.
- `recording.save-failed` tells you a recording couldn’t be saved.

The new `commands.usage` lists the playback commands and shows that the
radius is optional. The `config.invalid-radius-config` warning now gives
the full range of 1 to 128 blocks.

ZReplay updates each of those two messages only if it still matches the
version 2 default exactly. It keeps custom text and empty strings. If you
translated the help text, you can add the playback commands from the
[command list](#commands) to your translation.

---

## Configuration (`config.yml`)

Core defaults:

```yaml
max-recording-length: 300
max-recordings-per-player: 9
recording-cooldown: 0

max-staff-recording-length: 600
max-staff-recordings-per-target: 27
default-staff-radius: 32       # hard-capped 1..128
max-concurrent-recordings: 15

auto-cleanup-days: -1          # one-shot startup cleanup; -1 disables
restart-stop-window: 60

console:
  allow-staff-recording: true

gui-size: 27                   # legacy fallback; 9/18/27/36/45/54
recording-complete-message-duration: 3

deletion-confirm-word: "confirm"
deletion-cancel-word: "cancel"
```

Notes:

- `default-staff-radius` is hard-capped at `1..128`. Values outside that range fall back to the default with a console warning.
- `auto-cleanup-days` runs once, on plugin enable, roughly 2 seconds after the server finishes loading. A value of `-1` (or `0`) skips the cleanup pass.
- `recording-cooldown` is measured from the moment a self-recording is saved, per-player, in seconds. It does not apply to staff recordings.
- `recording-complete-message-duration` controls how long the "Recording saved!" action-bar message lingers after a self-recording ends from reaching `max-recording-length`.
- Use `deletion-confirm-word` or `deletion-cancel-word` to answer a menu deletion prompt. Other messages go to chat. Starting a filter or logging out clears the prompt. API calls and automatic cleanup skip chat confirmation.
- `restart-stop-window` tells ZReplay how many seconds before a ZRestart restart to stop player recordings. With a 60-second window and a restart in 90 seconds, a player can record for up to 30 seconds. Cancelling the countdown restores the original limit. Console recordings and SYSTEM recordings started through the API are exempt from the early stop.
- `console.allow-staff-recording: false` disables console-initiated `/zreplay record <player>` calls.
- `gui-size` is the legacy global GUI size and is only consulted when the modern per-menu `gui.own-list.size` / `gui.browse.size` keys are missing.

### Storage

Restart the server after changing the `storage` settings. If you switch
drivers, move the metadata yourself before starting the server. ZReplay
doesn't copy entries between databases or import them from YAML. Keep
the `replays/` folder with your data.

| Driver | Backend | Default location |
|---|---|---|
| `yaml` | Flat YAML | `plugins/ZReplay/<storage.yaml.file>` (default `recordings.yml`) |
| `sqlite` | SQLite | `plugins/ZReplay/<storage.sqlite.database>` (default `zreplay.db`), table `recordings` |
| `mysql` | Remote MySQL | configured database, table `zreplay_recordings` |

```yaml
storage:
  driver: yaml
  yaml:
    file: "recordings.yml"
  sqlite:
    database: "zreplay.db"
  mysql:
    host: "localhost"
    port: 3306
    database: "minecraft"
    username: "root"
    password: "password"
    pool-size: 5
```

The save path uses `REPLACE INTO` semantics — re-saving by the same
`recording_name` overwrites the row. SQLite and MySQL each create
their own indexes on owner UUID, recorded UUID, initiator UUID, the
lower-cased name columns, recording kind, and `created_at`.

### Playback

| Setting | Values |
|---|---|
| `playback.return-to` | `PRE_PLAYBACK_LOCATION`, `WORLD_SPAWN`, `UNCHANGED` |
| `playback.speed-min` | Minimum playback speed |
| `playback.speed-max` | Maximum playback speed |

If `playback.speed-min` is not strictly less than `playback.speed-max`, ZReplay falls back to `0.25 / 4.0`.

#### Forced game mode

Viewers are forced into a game mode for the duration of playback. The mode is
config-driven (never changed in-game) and resolved per viewer from their
permissions:

```yaml
playback:
  game-mode:
    player: ADVENTURE                 # ADVENTURE or SPECTATOR
    staff: SPECTATOR                  # ADVENTURE or SPECTATOR
    player-spectator-collision: false
    staff-spectator-collision: false
  leash:
    use-radius: 0                     # 0 disables; otherwise 1..128
```

- `game-mode.player` applies to `zreplay.use` viewers; `game-mode.staff` applies to `zreplay.staff` viewers.
- Only `ADVENTURE` and `SPECTATOR` are valid. Any other value logs a console warning and falls back to `ADVENTURE`. The warning fires on both startup and `/zreplay reload`.
- If a viewer holds both `zreplay.use` and `zreplay.staff`, the staff settings win outright — staff mode, staff collision, and the leash exemption all apply together.
- Flight is derived from the mode, not configured: forced on in Spectator, off in Adventure.
- `player-spectator-collision` / `staff-spectator-collision` only take effect when that tier's resolved mode is `SPECTATOR`:
  - `false` — true spectator (noclip through blocks).
  - `true` — spectator with block collision. A spectator client always noclips, so ZReplay approximates collision by pushing the viewer back out of replay walls after the fact. Expect brief phasing/jitter at surfaces, and possible pass-through of thin walls at high fly speed. Collision is judged against what the viewer sees — the replay's block changes layered over the live world.

#### Viewer leash

- `playback.leash.use-radius` keeps `zreplay.use`-only viewers within the given block radius of the recorded target. `0` disables it; other values must fall in `1..128` or the leash is disabled with a console warning.
- The leash never applies to `zreplay.staff` viewers, or to viewers who hold both nodes (staff wins).
- When a leashed viewer leaves the radius they are teleported back immediately: to the nearest safe standing spot near the target in Adventure, or directly onto the target in Spectator.

### GUI

ZReplay reads two layers of GUI config: a legacy fallback block at the
top of `gui:`, and a modern per-menu block under `gui.own-list:` and
`gui.browse:`. The per-menu block takes precedence; the legacy block
is consulted only when a per-menu key is missing.

Every configurable GUI item supports:

```yaml
material: "CLOCK"
"minecraft:item_model": ""
```

Invalid materials fall back to the bundled item default and log a
console warning. Invalid `minecraft:item_model` values fall back to
empty (no model override). The legacy unnamespaced `item_model:` key
is migrated to `minecraft:item_model:` automatically on next start.

#### Legacy fallback block

```yaml
gui:
  show-owner-as-system: true
  recording-item:
    material: "CLOCK"
    "minecraft:item_model": ""
  play-button:
    slot: 2
    material: "DIAMOND_BLOCK"
    "minecraft:item_model": ""
  back-button:
    slot: 4
    material: "ARROW"
    "minecraft:item_model": ""
  delete-button:
    slot: 6
    material: "BARRIER"
    "minecraft:item_model": ""
  pagination:
    previous-button:
      slot-offset: 0
      material: "ARROW"
      "minecraft:item_model": ""
    page-indicator:
      slot-offset: 4
      material: "PAPER"
      "minecraft:item_model": ""
    next-button:
      slot-offset: 8
      material: "ARROW"
      "minecraft:item_model": ""
  filters:
    text-input-mode: ANVIL
    cycle-button:
      material: "HOPPER"
      "minecraft:item_model": ""
```

- `gui.show-owner-as-system` — when `true`, the `{owner}` placeholder on staff recording GUI items renders as `SYSTEM`. When `false`, it renders as the staff initiator's name.
- `gui.filters.text-input-mode` — `ANVIL` (default) opens an anvil rename for the recorded/initiator filter inputs. `CHAT` switches to chat input.

#### Per-menu blocks

`gui.own-list.*` controls the self-recording list opened by `/zreplay list`:

```yaml
gui:
  own-list:
    title: "<dark_gray>Your Recordings</dark_gray>"
    size: 27                   # 9, 18, 27, 36, 45, 54
    recording-slots: [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17]
    recording-item:
      material: "CLOCK"
      "minecraft:item_model": ""
    previous-button:
      slot: 18
      material: "ARROW"
      "minecraft:item_model": ""
    page-indicator:
      slot: 22
      material: "PAPER"
      "minecraft:item_model": ""
    next-button:
      slot: 26
      material: "ARROW"
      "minecraft:item_model": ""
```

`gui.browse.*` controls the staff browse GUI opened by `/zreplay browse`:

```yaml
gui:
  browse:
    title-all: "<dark_gray>All Recordings</dark_gray>"
    title-player: "<dark_gray>{player}'s Recordings</dark_gray>"
    size: 27
    recording-slots: [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17]
    recording-item:
      material: "CLOCK"
      "minecraft:item_model": ""
    previous-button:
      slot: 18
      material: "ARROW"
      "minecraft:item_model": ""
    kind-filter-button:
      slot: 20
      material: "HOPPER"
      "minecraft:item_model": ""
    stop-reason-filter-button:
      slot: 21
      material: "HOPPER"
      "minecraft:item_model": ""
    page-indicator:
      slot: 22
      material: "PAPER"
      "minecraft:item_model": ""
    date-filter-button:
      slot: 23
      material: "HOPPER"
      "minecraft:item_model": ""
    recorded-filter-button:
      slot: 24
      material: "HOPPER"
      "minecraft:item_model": ""
    initiator-filter-button:
      slot: 25
      material: "HOPPER"
      "minecraft:item_model": ""
    next-button:
      slot: 26
      material: "ARROW"
      "minecraft:item_model": ""
```

Click a recording in either list to open its 9-slot submenu. Set the
slots, materials and models under `gui.play-button`, `gui.back-button`
and `gui.delete-button` in `config.yml`. The labels and `gui.title-submenu`
are in `messages.yml`.

The list and browse titles in `config.yml` take priority. Leave a title
blank to use `gui.title-own`, `gui.title-browse-all` or
`gui.title-browse-player` from `messages.yml`.

The `recording_name` used as a key in storage and as the replay
filename has the format `<recordedUuidNoDashes>_<startMillis>` for
self recordings and `system_<recordedUuidNoDashes>_<startMillis>`
for staff and SYSTEM-actor recordings.

---

## Configuration (`messages.yml`)

All player, staff, admin, and console-facing messages live in `messages.yml`.

MiniMessage is canonical, and legacy `&` color codes are accepted before render.

When PlaceholderAPI is installed, `%placeholder%` tokens inside any
player-targeted message are resolved against the recipient before
MiniMessage parses the result.

Console-facing recording output is configured separately under
`console.recording.*` in `messages.yml`.

The GUI recording item's display name (`gui.recording-item-name`) and
lore (`gui.recording-item-lore`) are configurable as MiniMessage
strings/lists. Filter button names, page indicator name, prompt
strings, and playback feedback messages are configurable under
`gui.*` and `deletion.*` keys.

Common placeholders:

| Placeholder | Meaning |
|---|---|
| `{prefix}` | Configurable message prefix |
| `{duration}` | Human-readable duration like `5m 30s` |
| `{elapsed}` | Elapsed recording time, same format |
| `{max}` | Relevant configured limit |
| `{remaining}` | Cooldown remaining (recording start messages) |
| `{recorded}` | Recorded player name |
| `{initiator}` | Staff/console/SYSTEM initiator |
| `{owner}` | GUI item owner column (`SYSTEM` for staff when `show-owner-as-system: true`) |
| `{kind}` | `SELF` or `STAFF` |
| `{recording}` | Recording filename / primary key |
| `{timestamp}` | Saved recording timestamp |
| `{stop_reason}` | Saved stop reason |
| `{radius}` | Radius for staff radius start messages |
| `{speed}` | Playback speed |
| `{second}` | Playback seek target seconds |
| `{page}`, `{total}` | Pagination indicator |
| `{value}` | Current filter value in browse GUI; offending value in config warnings (radius, game mode, leash) |
| `{field}` | Config field name in invalid-material / invalid-item-model / invalid-game-mode warnings |
| `{confirm}`, `{cancel}` | Configured deletion confirm/cancel words |
| `{player}` | `gui.title-browse-player` substitution and player-not-found messages |
| `{error}` | Error text in console storage and audit failure messages |

Durations rendered through `{duration}` and `{elapsed}` are formatted
as `Nd Nh Nm Ns`. Zero units are skipped, so 3,601 seconds displays
as `1h 1s`. A duration of zero displays as `0s`.

---

## Replay files

Each recording produces two files in `plugins/ZReplay/replays/`:

- `<recording-name>.zreplay` — binary frame stream with the magic
  header `ZREPLAY3`, followed by one record per captured tick
  (position, world, entities with serialized inventory bytes per
  slot, and any block changes within the capture radius for that
  tick).
- `<recording-name>.zreplay.idx` — UTF-8 text seek index, one
  `<second>:<byte-offset>` line per captured second. ZReplay writes
  this sidecar for compatibility and diagnostics; current playback
  loads the frame stream before resolving seek/restart controls.

ZReplay can still read older `ZREPLAY2` replay files. Those files do
not contain previous block-state baselines, so rewind/seek block
rebasing is best-effort for recordings created before `ZREPLAY3`.

Item stacks inside the binary file are full Paper `serializeAsBytes`
payloads, so any `minecraft:item_model`, NBT, or other data components
on equipment and dropped items survive the round trip and are sent
to viewers during playback. A viewer with the matching resource pack
loaded will see custom models on ghost players and dropped item
entities.

---

## Capture details

- **Tick rate**: 20 Hz. ZReplay snapshots the recording anchor every
  server tick. Each snapshot becomes one frame.
- **Capture radius (staff named and self)**: `max(32, view-distance × 16)`
  blocks. The capture follows the anchor across worlds.
- **Capture radius (staff radius)**: the value passed to
  `/zreplay record radius [radius]`. Leave it out to use `default-staff-radius`.
  Values outside `1..128` are rejected.
- **Entities recorded**: every entity inside the capture radius is
  serialized once per tick — UUID, type, custom name, world,
  position, yaw/pitch, and all six equipment slots (helmet,
  chestplate, leggings, boots, main hand, off hand). Item entities
  store their carried stack in the main-hand slot.
- **Block/portal events recorded**: `BlockPlaceEvent`, `BlockBreakEvent`,
  `BlockBurnEvent`, `BlockFadeEvent`, `BlockFormEvent`,
  `BlockGrowEvent`, `PortalCreateEvent`, `EntityCreatePortalEvent`,
  End portal frame `PlayerInteractEvent`, `BlockPhysicsEvent`,
  `BlockExplodeEvent`, and `EntityExplodeEvent`. All listeners use
  `ignoreCancelled = true`,
  so block edits cancelled by other plugins (WorldGuard, region
  protection, etc.) are not captured. Where Bukkit exposes it,
  ZReplay stores both the new block state and the previous block
  state so seeks and restarts can rebase changed blocks correctly.
- **Player skins**: when a recorded player is offline, ZReplay fetches
  their Mojang profile asynchronously and applies the textures to
  the ghost when it next renders. Until textures arrive, the ghost
  uses the default skin.

---

## Playback details

- **Viewer state during playback**: forced into the resolved playback
  game mode (Adventure or Spectator), invulnerable, non-collidable,
  fall damage and fire ticks cleared. Flight follows the mode —
  disabled in Adventure, forced on in Spectator — and flight toggling
  is intercepted. The following events are cancelled for the viewer for
  the duration of playback: damage, mob targeting, right-click interact
  (block or entity), armor stand manipulation, block place, block
  break, drop item, pickup item, item consume, food level change, and
  any game mode change away from the resolved mode.
- **Forced mode resolution**: the mode (and spectator collision
  behavior) is resolved once at playback start from the viewer's
  permissions — staff settings win when a viewer holds both nodes — and
  does not change if the config is reloaded while the session is live.
  See the `playback.game-mode.*` config for values.
- **Spectator block collision**: when the resolved mode is Spectator and
  that tier's `*-spectator-collision` is `true`, ZReplay samples the
  viewer's movement each tick against the replay geometry (its block
  changes layered over the live world) and teleports the viewer back
  out of walls. Because a spectator client noclips, correction is
  after-the-fact: brief phasing/jitter is expected, and very fast fly
  can still cross thin walls between samples.
- **Radius leash**: when `playback.leash.use-radius` is set, a
  `zreplay.use`-only viewer who leaves the radius around the recorded
  target is teleported back each tick — to the nearest safe spot near
  the target in Adventure, or directly onto the target in Spectator.
  Staff viewers, and viewers holding both nodes, are exempt.
- **Live world isolation**: any outgoing packet whose name contains
  `BLOCK` is suppressed for the viewer while the engine is not in
  its own render pass, so live-world block updates do not overwrite
  replay-rendered block changes during playback. ZReplay does not
  snapshot untouched terrain/chunks; terrain that never changed in
  the recording still comes from the currently loaded world.
- **Cross-world playback**: when the next replay frame's world
  differs from the viewer's current world, ZReplay restores visible
  fake block changes and teleports the viewer to that frame's camera
  position in the new world. If the
  recorded world is not loaded on the server, playback ends with
  the `gui.replay-world-missing` message. If the teleport is blocked,
  playback ends with the `gui.replay-teleport-failed` message.
- **Restore on stop**: when playback ends, ZReplay restores the
  viewer's game mode, flight permissions, invulnerability,
  collidability, and clears any residual fall damage/fire ticks.
  Where the viewer is placed afterwards depends on
  `playback.return-to`.

---

## Commands

| Command | Description | Permission |
|---|---:|---|
| `/zreplay` | Show the same command list to everyone, including staff and admin commands | none |
| `/zreplay start` | Start self-recording | `zreplay.use` |
| `/zreplay stop` | Stop your self-recording | `zreplay.use` |
| `/zreplay list` | Open your recording GUI | `zreplay.use` |
| `/zreplay record <player>` | Staff: record a player. Console allowed when `console.allow-staff-recording: true` | `zreplay.staff` / console allowed |
| `/zreplay record radius [radius]` | Staff: record around yourself (1–128 blocks, defaults to `default-staff-radius`) | `zreplay.staff` |
| `/zreplay stop <player>` | Staff/console: stop a recording you initiated for that target | `zreplay.staff` / console allowed |
| `/zreplay stop radius` | Staff: stop your active radius recording | `zreplay.staff` |
| `/zreplay browse` | Browse all recordings | `zreplay.staff` |
| `/zreplay browse <IGN\|UUID>` | Browse one target’s recordings | `zreplay.staff` |
| `/zreplay reload` | Reload config and messages | `zreplay.admin` |
| `/zreplay playback pause` | Pause current playback | same viewer |
| `/zreplay playback resume` | Resume current playback | same viewer |
| `/zreplay playback seek <second>` | Seek current playback | same viewer |
| `/zreplay playback speed <value>` | Set playback speed | same viewer |
| `/zreplay playback restart` | Jump to start | same viewer |
| `/zreplay playback stop` | Stop playback and restore state | same viewer |

---

## Permissions

| Node | Default | Effect |
|---|---:|---|
| `zreplay.use` | `op` | Self-recording, own list, own playback, and own deletion |
| `zreplay.staff` | `op` | Record players, browse recordings and play other players' recordings |
| `zreplay.admin` | `op` | Delete any recording and reload configuration |

Grant each node separately. Staff still need `zreplay.use` to play
their own recordings. An admin who needs to browse and delete other
players' recordings also needs `zreplay.staff` to open the browser.

---

## PlaceholderAPI

Player placeholders:

| Placeholder | Output |
|---|---|
| `%zreplay_active%` | `true` / `false` |
| `%zreplay_elapsed%` | Current self-recording elapsed seconds |
| `%zreplay_remaining%` | Current self-recording remaining seconds |
| `%zreplay_max%` | Effective max seconds |
| `%zreplay_count%` | Saved self-recording count |
| `%zreplay_quota%` | `n/max` |
| `%zreplay_cooldown%` | Remaining self-recording cooldown seconds |
| `%zreplay_last_duration%` | Most recent self-recording duration |
| `%zreplay_last_timestamp%` | Most recent self-recording timestamp |

Staff placeholders return blank without `zreplay.staff`. The two live
checks need an online player. For an offline count, ZReplay looks up
the last recorded UUID for the supplied name.

| Placeholder | Output |
|---|---|
| `%zreplay_active_total%` | Active recording count |
| `%zreplay_active_global_max%` | Configured active cap |
| `%zreplay_total_saved%` | Total saved recordings |
| `%zreplay_storage_bytes%` | Replay file disk size in bytes |
| `%zreplay_count_<name>%` | Saved self-recordings for `<name>` |
| `%zreplay_active_<name>%` | Whether `<name>` has an active self-recording |
| `%zreplay_being_recorded_<name>%` | Whether `<name>` is an active named recording target |

---

## Audit log

ZReplay creates `plugins/ZReplay/audit.log` on the first write and appends
one UTF-8 line per entry.

```text
[<ISO-8601 timestamp>] actor=<name/uuid|CONSOLE|name/SYSTEM|SYSTEM> action=<ACTION> target=<recorded-name>/<recorded-uuid> recording=<recording-name> result=<SUCCESS|FAILURE> extra=<comma-separated key:value pairs>
```

Actions written:

| Action | When |
|---|---|
| `RECORDING_STARTED` | A staff or SYSTEM-actor recording starts. Self-recordings are not audited at start. |
| `RECORDING_STOPPED` | A staff or SYSTEM-actor recording stops. Self-recordings are not audited at stop. |
| `DELETE_RECORDING` | A player or plugin attempts a deletion. Calls without a player use `CONSOLE`. Denied and cancelled attempts are logged as failures. |
| `AUTO_CLEANUP_DELETE` | Startup cleanup attempts to delete an expired recording as `SYSTEM`. |

There is no audit rotation in v1.

---

## Public API

ZReplay registers `com.zenologia.zreplay.api.ZReplayApi` through Bukkit’s services manager:

```java
ZReplayApi api = Bukkit.getServicesManager().load(ZReplayApi.class);
```

Or use:

```java
ZReplayApi api = ZReplayApi.get();
```

The API supports recording control, playback control, metadata reads, and deletion. See [docs/API.md](docs/API.md) for full method signatures.

Lifecycle events live under `com.zenologia.zreplay.api.event`:

- `ZReplayRecordingStartingEvent` *(cancellable)*
- `ZReplayRecordingStartedEvent`
- `ZReplayRecordingStoppingEvent` *(cancellable; only fired for manual self/staff/radius stops)*
- `ZReplayRecordingStoppedEvent`
- `ZReplayRecordingDeletingEvent` *(cancellable)*
- `ZReplayRecordingDeletedEvent`
- `ZReplayPlaybackStartingEvent` *(cancellable)*
- `ZReplayPlaybackStartedEvent`
- `ZReplayPlaybackStoppedEvent`

---

## Troubleshooting

- Plugin disables on startup: confirm PacketEvents is installed and enabled.
- Recording refuses to start: check quota, cooldown, global active cap, and ZRestart stop-window state.
- Console cannot record: verify `console.allow-staff-recording: true`.
- GUI item looks wrong: confirm `material` is a valid Bukkit material and `minecraft:item_model` is a valid namespaced key.
- Custom item models don't show in replays: confirm the viewer has the resource pack loaded — ZReplay only ships the components, not the assets.
- MySQL fails to connect: check host, port, database, username, password, pool size, and server firewall.
- Playback restores to the wrong place: review `playback.return-to`.
- Playback ends immediately with `replay-world-missing`: the recorded world is not loaded on this server.
- PlaceholderAPI values are blank: confirm PlaceholderAPI is installed and the viewer has the required permission for staff placeholders.

---

## Uninstall

1. Stop the server.
2. Remove `ZReplay.jar` from `plugins/`.
3. Delete `plugins/ZReplay/` if you no longer need configs, metadata, replay files, or audit logs.
4. Restart the server.

---

## 👤 Author

- **Zenologia**
- [GitHub](https://github.com/Zenologia)
