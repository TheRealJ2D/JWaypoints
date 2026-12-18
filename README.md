<p align="center">
  <img src="assets/banner.webp" alt="JWaypoints: Set a waypoint. Follow the arrow." width="100%">
</p>

JWaypoints is a waypoint plugin for Paper servers. Players save locations and pick one to follow. A floating arrow made of real blocks then points the way, in first person or in F5, with a distance bar, arrival sounds and particles.

![Paper](https://img.shields.io/badge/Paper-1.21.11%20–%2026.3-blue) ![Java](https://img.shields.io/badge/Java-21%2B-orange) ![Version](https://img.shields.io/badge/version-1.8-brightgreen)

---

## Features

### 🧭 A 3D arrow that shows you the way
- **Compass style (default):** the arrow floats just above your crosshair and points at the waypoint, including up and down. It points straight up when you're right under it. Made for first person.
- **World style:** the arrow hovers in the waypoint's direction, which looks best in F5.
- Smooth movement and turning, with no jitter while you stand still.
- If a wall hides the arrow, directions move to the action bar until you can see it again.
- A boss bar shows how far you have left. When you arrive you get a sound and particles.

### 🎨 14 arrow designs
standard · chevron · compass · diamond · emerald · gold · redstone · comet · frost · inferno · amethyst · ender · cherry · sculk

They're built from 7 shapes (classic, chevron, gem, needle, comet, drill, wave), with glow colours, particle trails and bob, spin or pulse motion. Players pick their favourite in the menu. Server owners can make their own designs in `designs.yml`.

### 📋 Menus
- Your waypoints in a sidebar layout, sortable A to Z, nearest first or newest first, with pages of 42.
- Tooltips show the world, coordinates, distance and when the waypoint was saved. The waypoint you're following glows.
- Edit a waypoint without commands: navigate, rename, move it to where you're standing, set coordinates, or delete it (with a confirmation).
- A settings menu for your arrow design, arrival sound and particles (all with previews) and on/off switches.

### 🗄️ Storage that scales
- **SQLite** out of the box (a single `data.db` file, no setup) or **MySQL / MariaDB** for networks.
- Saving runs in the background, so it never lags the server.
- Each player's waypoints load when they join and are released when they leave.

### ✨ Also included
- **Quick set:** sneak and right-click a block with an empty hand, then type a name in chat.
- **Sharing:** send a copy of a waypoint to another player.
- **Icons:** give each waypoint its own item icon.
- **Across dimensions:** following a waypoint in another dimension tells you where it is, with matching Overworld ↔ Nether coordinates for building a portal.
- **Messages:** a clean small-caps style with clickable commands.
- **Update checker:** tells ops when a new version is out.

---

## Requirements

| | |
|---|---|
| **Server** | Paper 1.21.11 – 26.3, or forks of Paper (tested on 1.21.11 and 26.3) |
| **Java** | 21 or newer |
| **Dependencies** | None. SQLite and MySQL drivers come with Paper. |

## Installation

1. Download `JWaypoints-1.8.jar` from [Releases](https://github.com/TheRealJ2D/JWayPoints/releases) or Modrinth.
2. Put it in your server's `plugins` folder.
3. Restart the server. Don't use `/reload`.
4. Optional: edit `plugins/JWaypoints/config.yml`, then run `/wp reload`.

**Upgrading from 1.7 or older:** your `waypoints.yml` and `user_preferences.yml` are imported into the database automatically on first start. The old files are kept as `*.yml.migrated`.

---

## Commands

All commands start with `/waypoint`, or the shorter `/wp`.

| Command | What it does |
|---|---|
| `/wp gui` or `/wp list` | Open the waypoint menu |
| `/wp set <name> [x y z]` | Save where you're standing, or the given coordinates |
| `/wp remove <name>` | Delete a waypoint |
| `/wp confirm` · `/wp cancel` | Confirm or cancel a delete started from the menu |
| `/wp activate <name>` | Start following a waypoint |
| `/wp deactivate` | Stop following |
| `/wp current` | Show the waypoint you're following and how far it is |
| `/wp share <name> <player>` | Send a copy of a waypoint to another player |
| `/wp seticon <name> <material>` | Change a waypoint's icon |
| `/wp icons` | Show icon ideas |
| `/wp design <name>` · `/wp designs` | Pick or list arrow designs |
| `/wp sound <name>` · `/wp sounds` | Pick or list arrival sounds |
| `/wp particle <name>` · `/wp particles` | Pick or list arrival particles |
| `/wp distance` | Turn the distance bar on or off |
| `/wp guidance` | Turn the arrow/action-bar switch messages on or off |
| `/wp silent` | Silent mode: no arrival sound or particles |
| `/wp nosound` · `/wp noparticles` | Turn off only the arrival sound or particles |
| `/wp cq` | Cancel a quick-set naming prompt |
| `/wp updatecheck` | Check for a new version (ops) |
| `/wp reload` | Reload the config (ops) |

---

## Permissions

Everything players need is allowed by default. Ops get the admin permissions.

| Permission | Default | Allows |
|---|---|---|
| `jwaypoints.use` | everyone | Using `/waypoint` at all |
| `jwaypoints.set` | everyone | Saving waypoints |
| `jwaypoints.quickset` | everyone | Quick set with sneak and right-click |
| `jwaypoints.remove` | everyone | Deleting waypoints |
| `jwaypoints.activate` · `jwaypoints.deactivate` | everyone | Starting and stopping navigation |
| `jwaypoints.share` · `jwaypoints.receive` | everyone | Sending and receiving shared waypoints |
| `jwaypoints.icon` | everyone | Changing waypoint icons |
| `jwaypoints.design` | everyone | Changing the arrow design |
| `jwaypoints.sound` · `jwaypoints.particles` | everyone | Changing arrival sound and particles |
| `jwaypoints.distance` · `jwaypoints.settings` | everyone | Personal display settings |
| `jwaypoints.bypass.limit` | op | Saving more than `waypoint_limit` waypoints |
| `jwaypoints.updatecheck` | op | Running `/wp updatecheck` |
| `jwaypoints.update.notify` | op | Being told about new versions on join |
| `jwaypoints.admin` | op | `/wp reload` and all admin features |

---

## Configuration

The most useful settings in `config.yml`. Every option is explained by comments in the file itself.

```yaml
arrow:
  style: compass          # compass (first person) or world (best in F5)
  compass_scale: 0.6      # size of the compass arrow
  compass_height: 0.8     # above your eyes; negative puts it below your view
  compass_distance: 2.8   # blocks in front of you
  tilt: true              # point up or down at waypoints above or below you
  visible_to_others: false
  full_bright: true       # stays visible at night and in caves

settings:
  waypoint_limit: 10           # per player (bypass: jwaypoints.bypass.limit)
  absolute_max_waypoints: 100  # hard cap, even with bypass
  allow_sharing: true

storage:
  type: sqlite            # sqlite or mysql
  table_prefix: "jwp_"
  mysql:
    host: "localhost"
    port: 3306
    database: "minecraft"
    username: "root"
    password: ""
    use_ssl: false

performance:
  arrow_update_ticks: 2   # 1 follows your view faster, 3+ uses less CPU
```

### Custom arrow designs
Designs live in `designs.yml`. Copy one, rename it, then change its shape, materials, glow colour, particles or motion:

```yaml
designs:
  my_arrow:
    description: "My own arrow"
    shape: classic            # classic, chevron, gem, needle, comet, drill, wave
    main_material: LIME_CONCRETE
    head_material: YELLOW_CONCRETE
    tail_material: RED_CONCRETE
    animation: bob,pulse      # none, bob, spin, pulse (combine with commas)
    glowing: true
    glow_color: "#8CF5C4"
    particle_effect: END_ROD  # or none
    scale: 1.0
```

Run `/wp reload` and the new design appears in the menu.

---

## FAQ

**The arrow is too high, too low or too big.**
Change `arrow.compass_height`, `arrow.compass_distance` or `arrow.compass_scale` in `config.yml`, then run `/wp reload`.

**I prefer the old arrow that hovers in front of me in F5.**
Set `arrow.style: world`.

**Can other players see my arrow?**
No, only you see it. Set `arrow.visible_to_others: true` to show everyone's arrows.

**Can I follow a waypoint in another dimension?**
Not directly: the arrow only works inside one world. The plugin tells you which dimension the waypoint is in and, between the Overworld and the Nether, the matching coordinates for a portal.

**How do I move to MySQL?**
Set `storage.type: mysql`, fill in the `mysql` section and restart. Existing SQLite data isn't copied over automatically.

**How do I go back to 1.7?**
Rename `waypoints.yml.migrated` and `user_preferences.yml.migrated` back to `.yml` and put the old jar back. Waypoints made after updating only exist in `data.db`.

---

## Support

Found a bug or have an idea? [Open an issue](https://github.com/TheRealJ2D/JWayPoints/issues). Include your server version, the JWaypoints version and any console errors.

Anonymous usage statistics are collected with [bStats](https://bstats.org/). You can turn this off for all plugins in `plugins/bStats/config.yml`.

Made by **J2D**.
