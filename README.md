<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="rv-checkpoint-plus" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/rv-checkpoint-plus/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/rv-checkpoint-plus?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-RV%20There%20Yet%3F-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/rvthereyet/mods/79"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

**English** · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)


The most common complaint in recent negative Steam reviews: you can only save at fixed checkpoints. One bad jump,
one glitch or one bear sends the whole group back, and a reload throws away the repairs you made since then.

RV Checkpoint+ adds:

| Key | What it does |
|---|---|
| **F5** | **Quick save.** Saves the RV right now: damage, repairs, items on it, inventory, and where it stands. |
| **F9** | **Quick load.** Takes you back to your last quick save. It does not send you back to the checkpoint. |
| **Shift+F9** | **Backups.** The mod keeps the last 3 copies of the game's own save (one at every quick save and checkpoint). Shift+F9 lists them (press again for older ones), F9 restores the selected one. A broken save no longer ruins the run. |
| **F8** | **Checkpoint menu.** Go back to any earlier checkpoint, for example to fetch an item you missed. Press F8 again to step back further, F9 to go, or wait to cancel. The RV keeps its current repairs. |
| **F7** | **Recover RV.** Flipped, stuck, or fell through the world? The first press lifts it free. A second press within a few seconds puts it back on its wheels at the last safe spot. |
| **F6** | **Unstuck.** Puts you next to the RV door. **Shift+F6** brings every player to the RV. |
| (auto) | **Repairs are saved** a few seconds after the RV gets repaired, so a reload no longer undoes them. |
| (auto) | **Up to 8 players.** The host can let up to 8 players join instead of the game's 4 (`max_players` in `config.lua`). |
| (auto) | **In your language.** Messages follow the game's language (English, Russian, German, Spanish, Polish, Brazilian Portuguese, Simplified Chinese); `language` in `config.lua` picks another one. |

More details:
- **Game over keeps your quick save.** When the RV is destroyed, the game restarts and the mod puts the RV and
  players back at your quick save, not at the checkpoint.
- **Quit mid-route.** Press F5, quit, then use *Load Game* later and you continue from the quick save.
- **Old quick saves expire.** Reaching a new checkpoint replaces the old quick save. Starting a new game that
  reuses an old name ignores the old file.
- **No bad saves.** The mod won't quick save while the RV is in the air or on its side.
- **Safe loading.** The RV is set straight down on its wheels, players come back around the RV (on the ground, never in
  mid-air) and nobody can take damage while a quick save loads. If the game ends (game over) within a minute of
  loading a quick save, the next restart stays at the checkpoint instead of looping; F9 still loads the quick save.

## Install
The mod runs on **UE4SS**. Without it nothing happens at all, and Vortex does not install UE4SS for you.

**Easiest:** download `RVCheckpointPlus-<version>-with-UE4SS.zip` and extract it into the game folder
(`...\steamapps\common\RV There Yet?`, the folder that has `Ride.exe`). It already contains UE4SS and the mod in
the right places. Start the game; a message appears on screen when you press F5.

**Manual / you already have UE4SS:**
1. Copy `dwmapi.dll` and the `ue4ss` folder from a recent
   [RE-UE4SS experimental build](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/experimental-latest) next to
   `RV There Yet?\Ride\Binaries\Win64\Ride-Win64-Shipping.exe`. Old UE4SS builds may not start on game v1.4.
2. Copy the `RVCheckpointPlus` folder into `...\Win64\ue4ss\Mods\`. It already contains `enabled.txt`.
3. Start the game.

Settings live in `RVCheckpointPlus\Scripts\config.lua`: keys, auto-save after repair, a timed auto-save, backups,
the player limit (`max_players`) and on-screen message length.

## Multiplayer
- Only the **host** needs the mod. Saves and checkpoints belong to the host in this game. Players without the
  mod can join.
- The RV is moved with the game's own network teleport, so every player's copy of the RV moves the same way.
  (Version 1.0.0 switched the RV's physics off while loading; friends then saw its armor panels under the ground and
  the RV could blow up when they touched it. Fixed in 1.1.0.)
- Players are moved with the game's own `TeleportPlayerTo`.
- Tested in co-op as host + one friend (two game copies): quick save/load near and far from the checkpoint, F7, F6,
  Shift+F6, backups, game over. The friend may have the mod too: their F6 works, host-only keys just say so.

### More than 4 players (1.3.0)
- The host's mod raises the game's player limit from 4 to **8** (`max_players = 8` in `config.lua`, anything from 4
  to 8; 4 = the game's own limit). Only the host needs the mod; friends join the normal way.
- **Join by IP:** tested with 2, 4, 5, 6, 7 and 8 players (one PC, 8 game copies): everyone joins, gets a character
  and sees everyone else; a 9th player gets "server full".
- **Steam sessions:** the Steam lobby really grows to 8 slots (checked on the lobby itself). Joining a Steam session
  with 5+ different Steam accounts could not be tested on one PC yet.
- **Epic (EOS) sessions:** the game sends the same new size to the session, but this was not tested.
- The RV has 7 seats (driver + 6). After a reload the game seats people in the 6 passenger seats; with 7 or 8 players
  the others stand. Someone standing inside rides along when the RV moves, like in the normal game (checked at low
  speed).
- Quick save / quick load, F8 (earlier checkpoint) and F6 / Shift+F6 work with up to 8 players: everybody comes back
  to their own spot, and no two players are ever put on the same spot.

## Uninstall
Delete `ue4ss\Mods\RVCheckpointPlus`. Quick saves live in its `saves` folder. Your normal game saves are never
changed, except by the game's own save function.

## Compatibility
- Tested on game version **v1.5.0.23622** (UE 5.6) with UE4SS v3.0.1-1218, Mabutts Valley.
- Other mods that change the player limit: RV Checkpoint+ only ever raises the limit, never lowers it.
- It doesn't replace any game files and uses no pak mods. If it stops working after a game update, update UE4SS first.
- The game crashes right at start after you added another mod: the same DLL loader may sit in
  `Ride\Binaries\Win64` under two names (for example `version.dll` and `winmm.dll`). Keep the one the other mod
  asks for and rename the second to `.off`. `dwmapi.dll` is UE4SS, which RV Checkpoint+ needs: keep that one.

## Changes
- **1.3.7**: fixes a game crash at the mod's first message on the screen. It happened with some builds of UE4SS and with an older version of the game. Everything else is as in 1.3.6.
- **1.3.6**: the mod's messages are shown in the game's language (7 languages, `language` in `config.lua`), and it tells you once when a newer version is out
  (`check_updates` in `config.lua`; only GitHub is asked for the version number, nothing about you is sent).
- **1.3.5**: Nothing personal in error reports any more, checked in the whole code with made-up players: names (Windows, PC,
  Steam, nicknames), IP addresses, Steam and other ids, mail addresses and folder paths are taken out of every text
  before it is sent. No memory dumps are sent, and the report server no longer works out a city from the sender's
  address. Reports still waiting on your PC from older versions are deleted, not sent. Saving, loading and the keys
  work as before.
- **1.3.4**: better crash reports. A report now says which UE4SS build and which other UE4SS mods ran in the
  session that crashed, and what this mod was doing at that moment, so a crash can be traced to its cause. Reports
  also no longer carry player names (voice chat and join lines of the game log), session names or join codes.
  Saving, loading and the keys work as before. Checked on game v1.5.0.23622 with 1, 4 and 8 players.
- **1.3.3**: fix: with friends in the game, the host's keys (F5, F8, F9, Shift+F9, F6, F7) could stop working
  after a level reload (quick load, checkpoint menu, backup, game over) and stayed dead until the next reload.
  The mod now always reads the keys from the host's own player. Checked with real key presses on game
  v1.5.0.23622 with 1, 2, 4 and 8 players, several reloads in a row.
- **1.3.2**: crash reports now name other mods' DLL loaders that show up in the crash (for example `version.dll` /
  `winmm.dll` next to the game), so a crash caused by another mod's loader is told apart from this mod's. New tip
  under Compatibility for a crash right at start. Checked on game v1.5.0.23622 with 1 and 2 players.
- **1.3.1**: fix: quick save, quick load and the F8 / Shift+F9 menus stopped working on game builds that don't
  have the save name the mod reads (error "attempt to call a TrivialObject value"). The mod now checks every value it
  reads from the game and turns off only what a build doesn't have (there: one quick save per map, no backups).
  Steadier during level changes. Checked on game v1.5.0.23622 with 1, 2, 4 and 8 players.
- **1.3.0**: up to **8 players** (host only, `max_players` in `config.lua`; tested over IP with 2-8 players, Steam lobby
  grows to 8). Loading a quick save with many players: nobody is put on someone else's spot, and players who stood
  outside the RV come back onto the ground instead of onto a part of the RV.
- **1.2.3**: crash fix: the mod's loop and keys now run only on the game's own thread (UE4SS's async loop, delays and key binds ran our Lua on other threads at the same time - the likely cause of the crashes inside UE4SS some players had).
- **1.2.2**: steadier after a game over or a level change during a quick load (the mod no longer keeps players from an old level); error reports list the other UE4SS mods you run, so crashes from another mod are told apart.
- **1.2.1**: reports never carry your Steam friends' names; the report log keeps its last lines before a crash; logs and
  reports show the game build and the mod version.
- **1.2.0**: checked on game v1.4.1.22327 (quick save / load, RV back on the spot within centimetres). Error and crash
  reports, so problems get fixed faster (`send_reports = false` in `config.lua` turns them off; no personal data).
  New license: all rights reserved, official downloads only from GitHub and Nexus Mods.
- **1.1.0**: co-op fix (RV armor under the ground / RV exploding for friends after a load), RV lands on its wheels
  instead of dropping from 3 m, players are restored around the RV and protected while loading (no more death loops),
  game-over loop guard, 3 rotating backups of the game save (Shift+F9), package with UE4SS included, tested on v1.4.1.
- **1.0.0**: first release.

## Credits
- Mod created by Claude (Anthropic AI) for [ImmortalSouull](https://www.nexusmods.com/profile/ImmortalSouull), who playtested it in game and publishes it.
- UE4SS by the UE4SS-RE team.
- RV There Yet? by Nuggets Entertainment.

## License
© 2026 ImmortalSouull. All rights reserved — this mod is **not open source**. It is published only here on GitHub and on [Nexus Mods](https://www.nexusmods.com/rvthereyet/mods/79). You may play it, show it in videos and streams (name the mod, its author ImmortalSouull and the page you downloaded it from, with a link) and add it to Nexus Collections. Re-uploads, modified versions, translations and reusing the code need my permission — Discord: **immortal_souul**. Full terms: [LICENSE](LICENSE); third-party parts: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
