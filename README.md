# Awesome Minecraft Java on Mobile [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of launchers, renderers, FPS mods, control layouts and
> troubleshooting guides for playing **Minecraft: Java Edition on Android**
> (and iOS where noted).

Java Edition on a phone is amazing — and confusing. Fake download sites,
dead launchers, renderer names nobody explains, mods that crash because of
one exact version pin. This list collects the real, maintained options and
the settings that actually work, so you don't have to learn it the hard way.

**You need to own Minecraft: Java Edition** (Microsoft account) to play
online. Every launcher below is free and open source — if a site asks you
to pay for a launcher, it's a scam.

## Contents

- [Launchers](#launchers)
- [Which launcher should I pick?](#which-launcher-should-i-pick)
- [Renderers explained](#renderers-explained)
- [FPS mods](#fps-mods-fabric)
- [Settings that actually boost FPS](#settings-that-actually-boost-fps)
- [Controls](#controls)
- [Troubleshooting](#troubleshooting)
- [Tools](#tools)
- [Contributing](#contributing)

## Launchers

Only download from the official GitHub releases linked here — look-alike
sites with ads and fake APKs are everywhere.

- [Zalith Launcher 2](https://github.com/ZalithLauncher/ZalithLauncher2) —
  Modern Material 3 interface, built-in mod/resource-pack/shader downloads,
  several renderers, custom control editor. Android 8.0+. Manual updates
  (not on Google Play).
- [MojoLauncher](https://github.com/MojoLauncher/MojoLauncher) — Lightweight
  Pojav fork, on Google Play as *MJLauncher* with automatic updates, modpack
  import, LTW/GL4ES/Freedreno renderers.
- [Amethyst Launcher](https://github.com/AngelAuraMC/Amethyst-Android) — The
  official successor to PojavLauncher, Android and iOS, launches almost
  every Minecraft version.
- [Fold Craft Launcher](https://github.com/FCL-Team/FoldCraftLauncher) —
  HMCL-style launcher on a Pojav backend; strong with heavy modpacks and
  mod-loader management.
- [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher) —
  The original. **Discontinued** (archived Sep 2025); use Amethyst instead.
  Listed here because old guides still point to it.

## Which launcher should I pick?

| You want… | Pick |
|---|---|
| Best interface + built-in downloads | Zalith Launcher 2 |
| Small download + Play Store updates | MojoLauncher |
| iPhone/iPad, or very old Minecraft versions | Amethyst |
| Heavy modpacks, HMCL-style management | Fold Craft Launcher |

All of them share the PojavLauncher engine family, so raw FPS is mostly
decided by your phone chip, renderer and settings — not the launcher logo.

## Renderers explained

Your phone GPU speaks OpenGL ES; Minecraft Java speaks desktop OpenGL. A
**renderer** (translator) bridges the two, and the right one depends on
your GPU:

- **MobileGlues / LTW** — Modern translators, best first try for recent
  Minecraft versions (1.21+) on most phones.
- **Krypton Wrapper** — Good fallback if MobileGlues/LTW crashes or
  glitches on your device.
- **GL4ES (Holy GL4ES)** — Older, very compatible; the safe fallback for
  old versions and Mali/MediaTek phones.
- **Freedreno + Turnip** — Vulkan drivers for **Snapdragon/Adreno only**.
  On Mali (MediaTek/Exynos) phones these do nothing or crash — set Vulkan
  driver to **System** instead.

Rule of thumb: try MobileGlues/LTW first, Krypton second, GL4ES last.
Test in the same world, same spot, for 2 minutes each.

## FPS mods (Fabric)

Get mods from [Modrinth](https://modrinth.com) — it shows exact version
compatibility. The core FPS set:

- [Sodium](https://modrinth.com/mod/sodium) — The single biggest FPS win.
  Replaces the rendering engine.
- [Lithium](https://modrinth.com/mod/lithium) — Game-logic optimisation,
  no gameplay changes.
- [FerriteCore](https://modrinth.com/mod/ferritecore) — Cuts memory usage;
  matters a lot on 4–6 GB phones.
- [Entity Culling](https://modrinth.com/mod/entityculling) — Skips rendering
  entities you can't see.
- [ImmediatelyFast](https://modrinth.com/mod/immediatelyfast) — Faster text
  and HUD rendering.
- [Krypton](https://modrinth.com/mod/krypton) — Network stack optimisation.
- [Dynamic FPS](https://modrinth.com/mod/dynamic-fps) — Drops FPS when the
  game is unfocused; saves battery and heat.
- [Cull Leaves](https://modrinth.com/mod/cull-leaves) and
  [MoreCulling](https://modrinth.com/mod/moreculling) — Cheaper leaves and
  block-face rendering.
- [Fabric API](https://modrinth.com/mod/fabric-api) — Required by most mods.

⚠️ **Version pins are real.** Some mods require *exactly* one version of
another mod (for example, Sodium Extra and Reese's Sodium Options pin an
exact Sodium version). Updating Sodium alone can make the game refuse to
start. Check dependencies before updating — or run
[fabric-mod-checker](https://github.com/farhachirabazarwala-droid/fabric-mod-checker)
on your mods folder first.

Avoid "FPS boost" mods from random sites, and never install cheat clients
from strangers — several popular ones have been caught stealing Discord
tokens and Minecraft sessions.

## Settings that actually boost FPS

For a mid-range phone (e.g. Dimensity 7300 / Mali-G615, 6 GB RAM),
Minecraft 1.21 + Fabric:

- **Java 21** for Minecraft 1.21+
- **Resolution scale 60%** — the biggest lever after Sodium. Raise to 75%
  if you're already at 50–60 FPS; drop to 50% if under 35.
- **RAM allocation ~2560 MB** on 6 GB phones (about 40% of device RAM).
  More is not better — Android kills the game if you starve the system.
  Turn **Extended/virtual RAM off**.
- **Render distance 6, simulation distance 5** to start; raise render
  distance only after FPS is stable.
- **Graphics: Fast**, smooth lighting off, clouds off, particles minimal,
  VSync off, Max FPS 60 (a cap reduces heat throttling).
- **Sustained performance / game mode on**, battery unrestricted for the
  launcher, close background apps, don't charge while playing if the phone
  gets hot — thermal throttling quietly halves FPS after ~10 minutes.

Change **one setting at a time** and measure in the same spot, or you'll
never know what helped.

## Controls

- Build your layout in your launcher's editor and **export a backup** —
  layouts resetting is a known pain across launchers.
- Moving from Pojav/Mojo/Hyper to Zalith? Layout files don't import
  directly; convert them with
  [zalith-controls-converter](https://github.com/farhachirabazarwala-droid/zalith-controls-converter)
  — same buttons and positions, plain WASD joystick.
- For PvP, put hotbar-slot + right-click combo buttons (crystal, anchor,
  obsidian, glowstone) where your thumbs already rest, and keep jump and
  sneak toggle reachable without lifting your aim finger.

## Troubleshooting

- **"JVM exited with code 1" / instant crash after adding mods** — It's
  almost always a mod problem, not the launcher. Read the last lines of
  the log, remove the newest mod, and check exact-version pins (above).
- **Game stops while loading on LTW/MobileGlues** — Switch renderer
  (Krypton, then GL4ES) before changing anything else.
- **Controls reset to default** — Re-save the layout and set it as the
  instance/default layout; in some launchers, editing in game only sticks
  if the saved name matches the layout the instance is set to.
- **A voice reads menus aloud** — That's Minecraft's **Narrator**, not your
  phone's TalkBack. Options → Accessibility → **Narrator: Off** and
  **Narrator Hotkey: Off** (Ctrl+B toggles it, and PvP buttons can hit
  that combo by accident).
- **"App is not compatible" when installing** — Wrong APK variant
  (you want arm64-v8a) or an incomplete download. Re-download from the
  official GitHub release.
- **20 FPS even with Sodium** — Check, in order: renderer, resolution
  scale, RAM allocation, render distance actually saved, phone heat.

## Tools

- [zalith-controls-converter](https://github.com/farhachirabazarwala-droid/zalith-controls-converter) —
  Convert Pojav/Mojo/Hyper control layouts to Zalith Launcher 2 format.
- [fabric-mod-checker](https://github.com/farhachirabazarwala-droid/fabric-mod-checker) —
  Scan a Fabric mods folder for missing dependencies, exact-version pin
  mismatches and duplicates before launching.
- [Modrinth](https://modrinth.com) — Mods, resource packs and shaders with
  clear version compatibility.

## Contributing

Found a maintained launcher, a renderer tip for a specific chip, or a
setting that measurably helps? Open a pull request. Rules:

- Official links only (project GitHub/website) — no APK mirrors.
- No cheat clients, no cracked-account launchers, no token/session tools.
- Claims about FPS should say the phone, Minecraft version and settings.

## License

[CC0](LICENSE) — copy, share and remix freely.
