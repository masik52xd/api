# Havoc Rebirth Launcher

A lightweight Windows launcher for [Havoc](https://store.steampowered.com/app/2149290/Havoc/) (Steam), made for the MakeIt / Havoc Rebirth community.

It takes care of installing and managing mods, so players don't have to copy DLL files by hand.

## What it does

- **Installs MelonLoader** automatically, so mods work in Havoc.
- **Vanilla ↔ Auto + Mods switch**: play without mods in one click, without deleting the Mods folder or losing configs, skins, or maps.
- **Verified mod catalog**: every mod downloaded through the launcher is checked with SHA-256 before it is placed in the game folder. Integrity can also be re-checked locally at any time.
- **Custom mods**: import your own `.dll` mods via the Mods tab. Note that unverified DLLs may not be allowed in competitive MakeIt matches.
- **Discord sign-in (OAuth2) and Rich Presence**: unlocks beta builds and shows your Havoc Rebirth status in your Discord profile.
- **Built-in Latest.log viewer**: opens MelonLoader's log with color-coded errors, useful when debugging mods or maps.
- **6 UI themes**: Classic, Material You, Liquid Glass, Metro UI, Xbox, and Havoc Mix.

## Requirements

- Windows 10 / 11
- Havoc installed from Steam (auto-detected, or select `Havoc.exe` manually)

## Quick start

1. Run the launcher. It detects your Havoc folder.
2. The setup wizard installs and verifies MelonLoader and your selected mods.
3. Choose Vanilla or Auto + Mods and press Play.

## Status

Current release: v0.1.0-beta. Expect bugs.

Because releases are new and not yet widely downloaded, Windows SmartScreen may show a warning on first launch. The source code is open for inspection in this repository.

## Disclaimer

This is an independent community project, not affiliated with the developers of Havoc.
The launcher does not collect telemetry or analytics. It connects to the network only to do what the user asks:
- download the mod manifest and mods (verified with SHA-256 before installation);
- sign in with Discord (OAuth2) and show Discord Rich Presence, if the user enables them.

No other data is sent to any other system.
