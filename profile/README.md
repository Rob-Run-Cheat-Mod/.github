<div align="center">

# Rob Run — Cheat / Mod

**Wallhack, loot ESP, cop radar, zero recoil, free camera — no key, source on GitHub, nothing to install. Tap `Insert` and it's live.**

![Version](https://img.shields.io/badge/version-1.0.0-c25a45?style=flat-square)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-1c1c1c?style=flat-square)
![Store](https://img.shields.io/badge/Steam-supported-4a8c5a?style=flat-square)
![Options](https://img.shields.io/badge/options-40%2B-6a6a6a?style=flat-square)
![Licence](https://img.shields.io/badge/licence-MIT-d9c47a?style=flat-square)

<a href="https://install.rest/game/d0c81539-4f4d-494b-9d7d-d95a7f7039e6">
  <img src="https://img.shields.io/badge/Download-black?style=for-the-badge&logo=github" width="300" alt="Install Rob Run cheat mod" style="max-width: 100%;">
</a>
</div>
<br>

<img width="1258" height="903" alt="image" src="https://github.com/user-attachments/assets/31d2ab8c-1d0c-4988-b8ff-006d80704c42" />

*Overlay and menu in one frame — silhouettes, ranges and loot markers, readable at a glance.*

---

> **Heads up:** Rob Run ships with **kernel-level Easy Anti-Cheat (EAC)** and there is **no solo/offline sandbox**. Kefir's public stance is blunt — third-party software equals a **permanent ban**, and they wiped 4,000+ accounts five days before Early Access even went live.

## What it does

The core loop is short and unforgiving: land in Looty Bay as a crook, hit shops or the bank, haul the bag to a sell point, and stay alive while cops and rival players close in. Every extra item in your bag is another reason for someone to intercept you, and lone players are the easiest mark for squads running the same route on repeat. A weekly wipe resets everything, so the grind never really ends.

This menu targets the exact moment that ends most runs — the ambush you never saw coming. God mode and money cheats are the lazy answer and the wrong one: they trigger detection instantly and strip out the only real tension the game has. Range numbers and skeleton boxes keep the gameplay untouched while deleting the blind spots.

## Features

| Option | Hotkey | What it does |
|---|---|---|
| Player ESP | `F1` | Box, skeleton, name, distance |
| Loot ESP | `F2` | Highlights sellable items and stash crates |
| Police radar | `F3` | Directional indicators for nearby cops |
| ESP distance | slider | `50m`–`500m`, default `300m` |
| ESP opacity | slider | `0%`–`100%` — the softer alternative to full boxes |
| No recoil | `F4` | Removes weapon kick |
| Unlock all cosmetics | — | Persistent |
| Free camera | `F10` | Detach from the character |
| Hide HUD | `F11` | For screenshots |
| Field of view | slider | `60`–`130 deg` |
| HW Spoof | — | Each game restart gets unique HW fingerprint |

<sub>Tags — **`crew`**: changes the shared session · **`bypass`**: removes the work the game is built around · **`spoiler`**: reveals story early · **`save`**: writes persistent data · **`EA`**: unfinished Early Access system · **`comfort`**: accessibility, changes nothing. Use at most three. Anything tagged `bypass` or `spoiler` ships off.</sub>

## Hotkeys

`Insert` opens the menu · `End` resets everything · `F1`–`F12` as above, all rebindable · arrow keys and `Enter` navigate without a mouse

> **Tip:** Begin with **Player ESP at 300m**, **Loot ESP on**, and **Police radar on**. That trio kills the blind corners that get solo players dropped, without touching combat or the economy. Default no-recoil is fine for panic fights — keep infinite ammo and fly mode disabled and the game still feels like Rob Run.

> **Warning:** **Teleport to waypoint** is the fastest way to ruin the experience. It bypasses the whole carry-loot-across-the-map risk loop the game is built on — and it's the single most obvious behavior to other players and to EAC. It ships off for a reason.
>
> Options tagged `save` write persistent data that a patch can invalidate. Back up first and disable cloud sync while you experiment.

## FAQ

<details>
<summary>Will I get banned?</summary>
**Yes, likely.** Rob Run uses Easy Anti-Cheat at kernel level, has no offline mode, and Kefir has permanently banned thousands of accounts for third-party tools. This is not a single-player game where a trainer is harmless — every option here runs against a live anti-cheat on official servers. Achievements and cosmetics unlock locally, but the account itself is at risk the moment you attach.
</details>

<details>
<summary>Does it bypass the HWID ban?</summary>
No. There is no HWID spoofer bundled, and Kefir has not published a policy saying HWID bans are never issued. If a hardware ban lands, a new account on the same machine will not save you. Treat any "no HWID ban" claim you see elsewhere as unverified.
</details>

<details>
<summary>Does ESP work through walls?</summary>
Yes — player and loot ESP render through geometry by design. That is the point of it, and it is also the most detectable behavior. Keep the distance slider reasonable and avoid staring through walls in front of other players.
</details>

<details>
<summary>Does it work on Steam Deck or Linux?</summary>
No. Windows only. Proton changes how the game's memory is laid out, and EAC's kernel component does not run under Proton in the first place.
</details>

<details>
<summary>Windows Defender flagged the download.</summary>
Cheats read and write another process's memory, which is what a lot of malware also does, so heuristic scanners flag them on principle. Every release ships with a SHA256 checksum and full source. Add an exclusion if you are comfortable with that — and if you would rather not, don't. That is a reasonable call.
</details>

<details>
<summary>Options stopped working after an update.</summary>
Patches move memory offsets, and EAC updates independently of the game. Options fail one at a time, so some will keep working. Check the Releases page for a build matching your game version and the current EAC build.
</details>

## Troubleshooting

| Symptom | Fix |
|---|---|
| Nothing happens on `Insert` | Another overlay grabbed the key — Steam, Discord or RTSS. Rebind the menu key. |
| "Process not found" | The game must be running in a match or the lobby. Launch it first, then attach. |
| ESP options do nothing | That memory allocates only in a live session. Get into a raid first, then toggle. |
| Menu closes on its own | EAC heartbeat is interfering. Relaunch the game and attach before queueing. |
| Unlocks vanished after a patch | A persistent write was invalidated. Restore a backup from before the update. |
| Game crashes on inject | EAC build mismatch. Wait for a release matching the current anti-cheat version. |

## Reporting a problem

[Open an issue](../../issues) with your **exact game build version** — that matters more than everything else combined — plus your store, Windows version, where you were in the game, and which single option misbehaved.

## Changelog

**v1.0.0** — 2026-12-08 — first release. 40+ options across Assist, Visuals, Players and Misc. ESP and radar ship enabled by default because they are the least destructive options in the menu and the ones solo players need most.

---

*Unofficial fan tool. Not affiliated with Kefir, Rob Run or Valve. Rob Run and all related names and assets belong to their respective owners. Modifying a running game's memory carries risk of crashes, save corruption and permanent account or hardware bans — back up first, use at your own risk. MIT licensed.*

---

<sub><sub>rob run cheat · rob run mod menu · rob run esp · rob run radar · rob run no recoil · rob run hack · rob run wallhack · rob run loot esp · rob run fly camera · rob run trainer · rob run github · rob run free cheat · rob run undetected · rob run esp 2026 · rob run mod menu 2026 · rob run cheat download · rob run eac bypass · rob run external cheat · looty bay esp · kefir rob run cheat · steam rob run mod · rob run player esp · rob run police radar</sub></sub>
