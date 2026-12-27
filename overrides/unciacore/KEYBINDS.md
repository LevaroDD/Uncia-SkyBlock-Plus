# Uncia SkyBlock+ 1 — Keybind Cheat Sheet

All binds below are the **clean pack defaults** shipped with the pack (Keybind preset: **Pack cheat sheet**). Every macro / auto-action / item-use key from the source configs is **unbound** on purpose. You can switch to **Essentials** (F10 + C only) or **Vanilla controls only** on the wizard's Keybinds page.

## ⭐ Pack shortcuts (the only mod keys bound)

| Key | Action | Mod |
|---|---|---|
| **F10** | Toggle shaders ON / OFF (master visuals switch) | Iris |
| **C** | Zoom (hold) | Zoomify |
| **F6** | Item price lookup | Skyblocker |
| **H** | Lock / unlock hotbar slot | Skyblocker |
| **O** | SkyOcean item search | SkyOcean |
| **J** | SkyOcean item value | SkyOcean |
| **V** | SkyOcean craft helper | SkyOcean |
| **R** | View recipe (inside Item List GUI) | SkyBlock Item List |
| **U** | View usage (inside Item List GUI) | SkyBlock Item List |
| **A** | Reopen previous recipe (inside Item List GUI) | SkyBlock Item List |
| **Right Ctrl** | Time & Weather Changer config | TimeChanger |

## Vanilla defaults (restored)

| Key | Action |
|---|---|
| W A S D | Move |
| Space | Jump |
| Left Shift | Sneak |
| Left Ctrl | Sprint |
| Mouse Left / Right | Attack / Use |
| Middle Mouse | Pick block |
| 1 – 9 | Hotbar slots |
| E | Inventory |
| Q | Drop item |
| T | Chat |
| / | Command |
| Tab | Player list |
| F | Swap offhand |
| F1 | Hide HUD |
| F2 | Screenshot |
| F5 | Toggle perspective |
| F11 | Fullscreen |
| L | Advancements |
| G | Quick actions |
| C / X | Save / load hotbar (creative only) |
| F3 + A/B/D/G/H/I/N/P/T etc. | Standard F3 debug combos |

> C is shared by Zoom and "save hotbar" (creative-only, harmless on Hypixel).

## Intentionally UNBOUND (no macros / auto-actions / item use)

| Mod | What was unbound / disabled |
|---|---|
| Iris | Shader pack selection, shader reload, wireframe |
| Skyblocker | Loadout hotkeys 1–12, wiki lookup, value breakdown popup, item protection, toggle A, default toggle, slot text |
| SkyOcean | Customize, item highlight |
| SkyHanni | Hunting fusion keys, Custom Loadout slot keys (toggle off), Chocolate Factory keys (off) |
| SBO | Guess-warp / rare-mob warp keys, all other SBO keys |
| IQ Addons | Wardrobe / loadout slots + menu keys |
| Odin | All keys unbound; **Auto Requeue disabled** |
| NoammAddons | **Auto Sprint disabled** |
| NoFrills | **Auto Sprint disabled** |
| Flashback | Recording markers 1–4 |
| Natural Motion Blur | Toggle key unbound, feature off |
| Entity Culling | Toggle keys unbound |
| Mod Menu | Open menu key unbound |
| Zoomify | Secondary zoom unbound |
| SkyBlock Item List | Hide overlay, favorite item, focus search |
| Bazaar Utils | Pick Up Stash |
| BetterHurtCam / btrbz / Gamma Utils / Inventory HUD / etc. | Every non-vanilla mod key unbound (130 mod keys total) |

## Visuals — OFF by default

- **Shaders:** off in `config/iris.properties` (`enableShaders=false`). Press **F10** in game to toggle, or pick a profile on the hub's **Resource packs & shaders** page.
  Preselected profile: `ComplementaryUnbound_r5.10.1 + EuphoriaPatches_1.11.8`.
  Alternatives in `shaderpacks/`: `ComplementaryReimagined_r5.9.3.zip`, `MakeUp-UltraFast-9.6b.zip`.
- **Disabled by default (turn on per-mod whenever you want):**
  Natural Motion Blur, Skyboxify, Visuality, Windy, World Alive, Particle Rain (neutralised), Particular, Subtle Effects, Swinging Lanterns, Better Hurt Cam, Gamma Utils fullbright toggle, inventory particles.
- **Left ON (HUD / gameplay helpers / base game feel):** SkyHanni, Skyblocker, SBO, SkyOcean, Odin, SkyBlockPv, Blade Addons, Stella, NoFrills, Scatha-Pro, Feesh, RFU, IQ, NoammAddons, Skysoft, Bazaar Utils, SkyBlock Item List, BetterF3, Sodium/Lithium/Iris performance stack, Fresh Animations + AL mob packs, Dark Skyblock UI.

## Display (Balanced 120 FPS default)

| Setting | Value |
|---|---|
| Window | 1920×1080 fullscreen |
| GUI scale | 2 |
| FPS limit | 120 (V-Sync off) |
| Render distance | 10 chunks |
| Simulation distance | 7 chunks |
| Graphics | Custom (Fancy-style) |
| Particles | Decreased |
| Entity shadows | Off |
| Clouds | On, 64-block range |
| Mipmaps / anisotropy | 4x / 2x |
| Menu blur | 5 px |

If FPS dips with shaders, switch Performance to **Cinematic** or **Max FPS** on the hub, or enable Complementary Reimagined / MakeUp UltraFast on the Visuals page.

## Enabling / disabling things fast

- **Shaders:** F10, or hub → Resource packs & shaders → pick a profile → Apply changes (next launch).
- **Any mod:** Mod Menu (key unbound by default — bind it in Controls, or click the Mods button on the title screen if shown) → pick mod → toggle; or Mod Menu → UnciaCore → Configure.
- **Hub in game:** `/unciacore` (alias `/slc`), with `/slc apply`, `/slc backup`, `/slc status`, `/slc reload`.
- **Raw config edits:** `minecraft/config/<mod>/…` in this instance folder. Use the hub's **Config backup & restore** screen before big edits.
- **Everything in this pack lives in this instance only** — your `Alan` instance is untouched.
