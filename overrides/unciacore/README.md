# UnciaCore — pack data files

These files drive the companion setup mod bundled with **Uncia SkyBlock+**.

```
unciacore/
  pack.json       pack identity, title-screen behaviour and community links
  wizard.json     wizard pages (profile cards, packs page, helpers page) and the file patches they carry
  changelog.md    shown in the Changelog step (markdown)
  README.md       this file
  KEYBINDS.md     full keybind cheat sheet
  CREDITS.md      credits: SkyBlock Enhanced, ALAND, all 113 mods, 22 resource packs and 3 shader packs
  LICENSE-MODPACK.txt  MIT license for the original Uncia SkyBlock+ modpack work
```

The wizard is a single window: a left sidebar with the Uncia emblem and grouped steps
(Setup → Helpers → Routing → Finish) and a main content area. It opens on a **Welcome** step and
then shows the six `pages` plus three built-in steps (Review & apply, Backups & restore, Changelog):

- **Welcome** — `welcome` block in `wizard.json`: `kicker`, `title`, `tagline`, `body`, `included`,
  `steps` (each jumps to a page) and `hotkeys`.
- **Performance, HUD & chat, Routes & waypoints, Keybinds** — `options` cards (Recommended / others)
  with `summary`, `description`, `highlights`, `specs` or `keys`, and an `image` tile name.
- **Visuals & packs** (`type: "packs"`) — `options` for shader presets, `basePacks` for always-on
  base entries and a `packs` catalog with `id`, `label`, `entry`, `group` (`immersive`, `world`,
  `interface`, `sounds`), `recommended`, `incompatible`, `image`, `banner`, `titleColored`,
  `desc`, `descColored` and `author`. The page writes `resourcePacks` /
  `incompatibleResourcePacks` in `options.txt` from the user's switches, in the fixed curated order.
- **Game helpers** (`type: "helpers"`) — `groups[]` (one per game aspect: `id`, `title`, `glyph`,
  `intro`, `note`) each with `features[]` (`id`, `label`, `source`, `file`, `path`, `recommended`,
  `max`, `off`). Helpers whose `max == off` are not real switches and are omitted. The page shows
  aspect tabs with Recommended / Max helpers / All off shortcuts and plain switches. The Dungeons
  group lists only NoammAddons, Odin, Blade Addons and NoFrills switches; dungeon waypoints
  (Odin + NoammAddons) belong to the Routes page.

Every page has a `description` (mini markdown: `## Heading`, `- bullet`, `> tip`, `**bold**`,
`` `code` ``) and an `image` name. Profile pages are text-only: no inline preview and no option
preview tiles are drawn. The wizard is drawn on a fixed 960×540 canvas that is stretched to fill
the window at every resolution, screen size and GUI scale.

Every click in the wizard writes the changed selection, switch or pack to `state.json` and applies
the full plan immediately (`Core.applyNow`), then stores the same plan in `pending.json` so
`preLaunch` re-applies it on the next launch (after Minecraft rewrites `options.txt` on exit). The
first change of each session takes a `pre-apply` backup.

Preview images live in the mod resources under
`assets/unciacore/textures/previews/`:

- `<page-id>.png` — 512×288 page illustrations (`welcome`, `performance`, `visuals`, `hud`,
  `helpers`, `routes`, `keybinds`, `review`, `backups`, `changelog`).
- `tiles/<option-image>.png` — 320×180 per-option tiles. The three `hud-*.png` tiles are shown in
  the HUD preset preview card; replace them with real screenshots of the same names and sizes and
  set `HUD_PREVIEW_PLACEHOLDER` to `false` in `WizardScreen` to drop the PLACEHOLDER badge. Other
  tiles and page illustrations stay in the jar unused.

Current HUD images are clearly-labelled `PLACEHOLDER` mockups.

Pack card art lives in `assets/unciacore/textures/packs/` (`pack-N.png` 128×128 square icons
are shown in the Visuals detail card and pack rows; `pack-N-banner.png` 384×216 banners are kept in
the jar but no longer drawn). Branding textures live in
`assets/unciacore/textures/branding/` (`pack-icon.png` 256×256 is the full uncropped Welcome
emblem; `title-logo.png` and `leopard-cutout.png` are kept in the jar but no longer drawn).

Runtime files (created automatically, never shipped in the modpack overrides):

```
  state.json      selections, per-helper toggles, per-pack toggles, pending restore, last applied summary
  pending.json    apply plan (immediate apply + preLaunch re-check)
  log.txt         append-only apply / backup log
  backups/        auto + manual snapshots (*.zip)
  imports/        drop backup zips here to make them restorable
  exports/        exported copies of backups
  history/        applied plans
```

## How patches work

Each option in `wizard.json` contains a list of `patches`:

```json
{ "file": "options.txt", "format": "properties", "set": { "maxFps": "120", "graphicsPreset": "\"custom\"" } }
{ "file": "config/skyblocker.json", "format": "json", "set": { "dungeons.croesusHelper": true } }
{ "file": "config/odin/odin-config.json", "format": "json", "set": { "28.enabled": true } }
```

Helpers are grouped per file into one JSON patch per step, e.g.
`{ "file": "config/skyhanni/config.json", "format": "json", "set": { "mining.commissionsBlocksColor.enabled": false } }`.

- `format: "properties"` edits `key:value` files (`options.txt`) and `key=value` files (`iris.properties`). Values are written verbatim — options.txt enum strings are stored with their quotes, e.g. `"\"custom\""`.
- `format: "json"` edits JSON files using dotted paths; numeric segments index arrays, and the root may be an object or an array (e.g. Odin's feature list).
- Patches are applied immediately from the wizard and re-applied before Minecraft starts by the mod's `preLaunch` hook.

## Editing presets

`tools/gen_pack.py` in the source repository generates `pack.json` and `wizard.json` and validates every patch key against the real config files before writing. Run `python3 tools/gen_pack.py`, then copy the resulting files into this folder.
