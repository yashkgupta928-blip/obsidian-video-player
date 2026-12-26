# Obsidian Cinema — Nova Video Player reskin

Fork of [NOVA Video Player](https://github.com/nova-video-player/aos-Video) (`v6.6`) with a complete frontend/UI/UX reskin called **Obsidian Cinema**. All playback, media library, network share, scraping, subtitle and Trakt functionality from Nova is preserved unchanged.

## What changed

- **Palette / theming:** `res/values/obsidian_colors.xml` and `res/values/obsidian_themes.xml` override the shared blue tokens from `MediaLib` (`lightblue*`, `ui_accent*`, `theme_*`, `leanback_*`, `ArchosTheme*`) with a near-black obsidian base (`#0B0D12`), elevated charcoal surfaces (`#151923` / `#1D2230`) and a warm amber accent (`#F4B740`). Both the phone (blue/black) and Android TV (Leanback) themes resolve to Obsidian Cinema.
- **Surfaces & focus:** obsidian window backdrop with a faint warm glow (`obsidian_window_bg.xml`), gradient top toolbar scrim, drawer with amber edge, 10dp rounded poster cards, amber focus/pressed button states, amber seek/resume bars, obsidian player bar and subtitle settings panel, larger TV posters.
- **Branding:** app name `Obsidian Video Player` (`@string/nova`), custom amber aperture/play launcher icon, adaptive icon foreground, private-mode icon and Android TV banner.
- **Package ID preserved:** `org.courville.nova` is intentionally unchanged so TMDB/Trakt/OAuth, TV search and existing library settings keep working. It cannot be installed side-by-side with the official Nova app (different signing key), so uninstall official Nova first.

## Building signed release APKs with GitHub Actions

1. Push this repo to GitHub (branch `reskin/obsidian` or any `reskin/**` branch).
2. Add repository **Secrets** (Settings → Secrets and variables → Actions):
   - `KEYSTORE_BASE64` — base64 of your release `.jks`
   - `KEYSTORE_PASSWORD` — keystore password
   - `KEY_ALIAS` — key alias
   - `KEY_PASSWORD` — key password
3. Open **Actions → Obsidian Cinema Release APK → Run workflow** (or push a `v*` tag to create a GitHub Release).

The workflow syncs the full v6.6 Nova source tree with Google's `repo` tool, swaps in this reskinned `Video` module, builds `assembleNoamazonRelease` and uploads signed **armeabi-v7a** and **arm64-v8a** APKs as artifacts.

> Keep a safe offline backup of your `.jks` and passwords. Android will not install an update signed with a different key over an existing install.

## Attribution

Based on NOVA Video Player, Copyright Archos SA / Nova contributors, licensed under Apache-2.0 (see `LICENSE.txt`). This fork is not affiliated with or endorsed by the Nova Video Player project.
