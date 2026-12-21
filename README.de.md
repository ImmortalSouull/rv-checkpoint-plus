<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="rv-checkpoint-plus" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/rv-checkpoint-plus/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/rv-checkpoint-plus?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-RV%20There%20Yet%3F-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/rvthereyet/mods/79"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · **Deutsch** · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

Die häufigste Beschwerde in negativen Steam-Rezensionen: Man kann nur an festen Checkpoints speichern. Ein schlechter
Sprung, ein Fehler oder ein Bär, und die ganze Gruppe muss zurück, und ein Neuladen wirft die Reparaturen seitdem weg.

RV Checkpoint+ fügt hinzu:

| Taste | Was sie macht |
|---|---|
| **F5** | **Schnellspeichern.** Speichert das Wohnmobil sofort: Schäden, Reparaturen, Gegenstände darauf, Inventar und wo es steht. |
| **F9** | **Schnellladen.** Bringt dich zum letzten Schnellspeicherstand zurück, nicht zum Checkpoint. |
| **Umschalt+F9** | **Sicherungen.** Die Mod behält die letzten 3 Kopien des Spielstands des Spiels (bei jedem Schnellspeichern und Checkpoint). Umschalt+F9 listet sie (nochmal drücken für ältere), F9 stellt die gewählte wieder her. Ein kaputter Spielstand ruiniert den Lauf nicht mehr. |
| **F8** | **Checkpoint-Menü.** Zurück zu jedem früheren Checkpoint, etwa um einen vergessenen Gegenstand zu holen. F8 erneut geht weiter zurück, F9 springt hin, oder warten bricht ab. Das Wohnmobil behält seine aktuellen Reparaturen. |
| **F7** | **Wohnmobil bergen.** Umgekippt, festgefahren oder durch die Welt gefallen? Der erste Druck hebt es frei. Ein zweiter Druck innerhalb weniger Sekunden stellt es an der letzten sicheren Stelle auf die Räder. |
| **F6** | **Befreien.** Setzt dich neben die Tür des Wohnmobils. **Umschalt+F6** holt alle Spieler zum Wohnmobil. |
| (auto) | **Reparaturen werden gespeichert**, ein paar Sekunden nachdem das Wohnmobil repariert wurde, sodass ein Neuladen sie nicht rückgängig macht. |
| (auto) | **Bis zu 8 Spieler.** Der Host kann bis zu 8 Spieler beitreten lassen statt der 4 des Spiels (`max_players` in `config.lua`). |
| (auto) | **In deiner Sprache.** Die Meldungen folgen der Sprache des Spiels (Deutsch, Englisch, Russisch, Spanisch, Polnisch, brasilianisches Portugiesisch, vereinfachtes Chinesisch); `language` in `config.lua` wählt eine andere. |

Mehr Details:
- **Game Over behält deinen Schnellspeicherstand.** Wird das Wohnmobil zerstört, startet das Spiel neu und die Mod setzt
  Wohnmobil und Spieler zurück an deinen Schnellspeicherstand, nicht an den Checkpoint.
- **Mitten auf der Strecke aufhören.** F5 drücken, beenden, später *Spiel laden* — und du machst am Schnellspeicherstand weiter.
- **Alte Schnellspeicherstände verfallen.** Ein neuer Checkpoint ersetzt den alten. Ein neues Spiel mit einem alten Namen ignoriert die alte Datei.
- **Keine kaputten Spielstände.** Die Mod speichert nicht, solange das Wohnmobil in der Luft oder auf der Seite liegt.
- **Sicheres Laden.** Das Wohnmobil wird gerade auf seine Räder gestellt, die Spieler erscheinen um das Wohnmobil
  (auf dem Boden, nie in der Luft), und niemand nimmt Schaden, während ein Schnellspeicherstand lädt.

## Installation
Die Mod läuft mit **UE4SS**. Ohne UE4SS passiert gar nichts, und Vortex installiert UE4SS nicht für dich.

**Am einfachsten:** `RVCheckpointPlus-<Version>-with-UE4SS.zip` herunterladen und in den Spielordner entpacken
(`...\steamapps\common\RV There Yet?`, der Ordner mit `Ride.exe`). Darin sind UE4SS und die Mod schon an den richtigen
Stellen. Spiel starten; beim Druck auf F5 erscheint eine Meldung.

**Von Hand / UE4SS schon vorhanden:**
1. `dwmapi.dll` und den Ordner `ue4ss` aus einem aktuellen
   [RE-UE4SS-Experimental-Build](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/experimental-latest) neben
   `RV There Yet?\Ride\Binaries\Win64\Ride-Win64-Shipping.exe` kopieren. Alte UE4SS-Builds starten mit Spiel v1.4 evtl. nicht.
2. Den Ordner `RVCheckpointPlus` nach `...\Win64\ue4ss\Mods\` kopieren. `enabled.txt` ist schon drin.
3. Spiel starten.

Einstellungen stehen in `RVCheckpointPlus\Scripts\config.lua`: Tasten, Auto-Speichern nach Reparatur, zeitgesteuertes
Auto-Speichern, Sicherungen, Spielerlimit (`max_players`) und Dauer der Bildschirmmeldungen.

## Mehrspieler
- Nur der **Host** braucht die Mod. Spielstände und Checkpoints gehören in diesem Spiel dem Host. Spieler ohne Mod können beitreten.
- Das Wohnmobil wird mit dem spieleigenen Netzwerk-Teleport bewegt, sodass sich jede Kopie gleich bewegt.
- Spieler werden mit dem spieleigenen `TeleportPlayerTo` bewegt.
- Im Koop getestet mit Host + einem Freund (zwei Spielkopien). Der Freund darf die Mod auch haben: Sein F6 funktioniert,
  Host-Tasten sagen ihm nur, dass sie dem Host gehören.

### Mehr als 4 Spieler (1.3.0)
- Die Mod des Hosts hebt das Spielerlimit des Spiels von 4 auf **8** an (`max_players = 8` in `config.lua`, jeder Wert
  von 4 bis 8; 4 = das eigene Limit des Spiels). Nur der Host braucht die Mod; Freunde treten ganz normal bei.
- **Beitritt per IP:** getestet mit 2, 4, 5, 6, 7 und 8 Spielern (ein PC, 8 Spielkopien): Alle treten bei, bekommen
  eine Spielfigur und sehen alle anderen; ein 9. Spieler bekommt "server full".
- **Steam-Sitzungen:** Die Steam-Lobby wächst wirklich auf 8 Plätze (an der Lobby selbst geprüft). Der Beitritt zu einer
  Steam-Sitzung mit 5+ verschiedenen Steam-Konten ließ sich auf einem PC noch nicht testen.
- **Epic-Sitzungen (EOS):** Das Spiel gibt dieselbe neue Größe an die Sitzung weiter, das wurde aber nicht getestet.
- Das Wohnmobil hat 7 Sitze (Fahrer + 6). Nach dem Laden setzt das Spiel alle auf die 6 Passagiersitze; bei 7 oder 8
  Spielern stehen die übrigen. Wer drinnen steht, fährt mit, wenn sich das Wohnmobil bewegt, wie im normalen Spiel
  (bei niedriger Geschwindigkeit geprüft).
- Schnellspeichern / Schnellladen, F8 (früherer Checkpoint) und F6 / Umschalt+F6 funktionieren mit bis zu 8 Spielern:
  Jeder kommt an seine eigene Stelle zurück, und nie landen zwei Spieler auf derselben Stelle.

## Deinstallieren
`ue4ss\Mods\RVCheckpointPlus` löschen. Schnellspeicherstände liegen in dessen Ordner `saves`. Deine normalen Spielstände
werden nie verändert, außer durch die Speicherfunktion des Spiels selbst.

## Kompatibilität
- Getestet mit Spielversion **v1.5.0.23622** (UE 5.6) und UE4SS v3.0.1-1218, Mabutts Valley.
- Andere Mods, die das Spielerlimit ändern: RV Checkpoint+ hebt das Limit immer nur an, senkt es nie.
- Ersetzt keine Spieldateien und nutzt keine Pak-Mods. Funktioniert sie nach einem Spielupdate nicht mehr, zuerst UE4SS aktualisieren.
- Das Spiel stürzt direkt beim Start ab, nachdem eine andere Mod dazukam: Derselbe DLL-Loader liegt eventuell unter
  zwei Namen in `Ride\Binaries\Win64` (zum Beispiel `version.dll` und `winmm.dll`). Den behalten, den die andere
  Mod verlangt, den zweiten in `.off` umbenennen. `dwmapi.dll` ist UE4SS, das RV Checkpoint+ braucht: das bleibt.

## Änderungen
Siehe die [englische Seite](README.md#changes).

## Mitwirkende
- Mod erstellt von Claude (KI von Anthropic) für [ImmortalSouull](https://www.nexusmods.com/profile/ImmortalSouull), der sie im Spiel getestet hat und veröffentlicht.
- UE4SS vom UE4SS-RE-Team.
- RV There Yet? von Nuggets Entertainment.

## Lizenz
© 2026 ImmortalSouull. Alle Rechte vorbehalten — diese Mod ist **nicht Open Source**. Sie wird nur hier auf GitHub und auf [Nexus Mods](https://www.nexusmods.com/rvthereyet/mods/79) veröffentlicht. Du darfst sie spielen, in Videos und Streams zeigen (nenne die Mod, ihren Autor ImmortalSouull und die Seite, von der du sie geladen hast, mit Link) und sie zu Nexus Collections hinzufügen. Neu-Uploads, veränderte Versionen, Übersetzungen und die Wiederverwendung des Codes brauchen meine Erlaubnis — Discord: **immortal_souul**. Vollständige Bedingungen: [LICENSE](LICENSE); Teile Dritter: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
