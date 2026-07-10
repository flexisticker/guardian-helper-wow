# Changelog

## [4.10.2] - 2026-07-10

### Fix
- **TOC-Interface auf 20506** für WoW-Patch 2.5.6 angehoben — Addon wurde als „veraltet" angezeigt (Classic Era bleibt 11508)

### Geändert
- Version 4.10.2 / TOC 2.6.2

## [4.10.1] - 2026-06-21

### Fix
- **Klick auf Aggro-Kachel**: Makro-Ansatz funktioniert nicht in Combat Lockdown — umgestellt auf `partyXtarget` (WoW wertet das Ziel zur Klick-Zeit dynamisch aus, zeigt auf den NPC den der Spieler targetiert)

### Geändert
- Version 4.10.1 / TOC 2.6.1

## [4.10.0] - 2026-06-21

### Neu — Aggro Monitor Tile Grid (Raid-Umbau)
- **Kachel-Layout**: Alle Raid/Gruppen-Mitglieder als kompakte Tiles (62×18px) statt Liste
- **Spalten konfigurierbar**: `+`/`-` Buttons direkt im Header (2–8 Spalten, persistent in SavedVariables)
- **Dynamische Fenstergröße**: Breite und Höhe passen sich automatisch an Spaltenanzahl und Spielerzahl an
- **Farbschema**: Teal=Spieler, Orange-BG=Aggro, Rot-BG=Heiler mit Aggro, gedimmt=keine Aggro
- **`+`-Prefix** bei Heilern im Namen
- **Roster-Fix**: Periodisches Rebuild alle 5s + Inline-Check party1–4 — Gruppenmitglieder erscheinen auch nach Gruppen-Wechsel zuverlässig

### Geändert
- Version 4.10.0 / TOC 2.6.0

## [4.9.9] - 2026-06-21

### Neu
- **Aggro-Monitor: Klick auf Spieler-Zeile → NPC anvisieren**: Bei aktivem Aggro wird per Klick ein angreifender NPC anvisiert — bei mehreren Angreifern zufällige Auswahl (wechselt alle 0.5s mit dem UI-Tick)
- Kein Aggro → Klick targetiert den Spieler selbst (bisheriges Verhalten)

### Geändert
- Version 4.9.9 / TOC 2.5.7

## [4.9.8] - 2026-06-21

### Fix
- **Lua-Fehler TF nil**: Nil-Guards für alle TF-Zugriffe in Config-Panel-Buttons (`if TF then ... end`) — Config-Panel-Closures werden vor TF-Erstellung definiert

### Geändert
- Version 4.9.8 / TOC 2.5.6

## [4.9.7] - 2026-06-21

### Fix
- **Aggro-Monitor zeigt alle Gruppenmitglieder**: Iteration über `roster` statt `aggroData` — alle Spieler sichtbar, auch ohne aktive Aggro (zeigen `--`)
- Sortierung: Spieler mit Aggro oben, ohne Aggro unten

### Geändert
- Version 4.9.7 / TOC 2.5.5

## [4.9.6] - 2026-06-21

### Fix
- **Zermalmen (Maul) Name**: Richtiger DE-Name "Zermalmen" statt "KRALLENHIEB"
- **Zermalmen Detection**: `SPELL_CAST_SUCCESS` statt `SPELL_CAST_START` — Zermalmen ist instant, `CAST_START` feuert nie
- **Feenfeuer Detection**: Normale Faerie Fire IDs (770–9908) ergänzt; erkennt jetzt beide Varianten (regulär + Feral) unabhängig vom SpellID-Rückgabewert
- **Aggro-Monitor Transparenz**: TF folgt jetzt `DB.alpha` (Transparenz-Regler im Config)

### Geändert
- Version 4.9.6 / TOC 2.5.4

## [4.9.5] - 2026-06-21

### Fix
- **Root-Cause CLEU Fix**: In TBC Anniversary 2.5.5 feuert `COMBAT_LOG_EVENT_UNFILTERED` mit leeren Varargs — `CombatLogGetCurrentEventInfo()` wird jetzt verwendet. Damit funktionieren **Auto-Angriff-Erkennung UND Aggro-Tracking** erstmals zuverlässig
- Debug-Code vollständig entfernt (`/gh debug`, `GH_DEBUG` Variable, Debug-Prints)

### Geändert
- Version 4.9.5 / TOC 2.5.3

## [4.9.2-beta] - 2026-06-21

### Fix
- **Aggro-Tracking komplett überarbeitet**: CLEU Format-Erkennung prüft jetzt ob ein Wert wie eine GUID aussieht (`string` mit `-`) statt fehleranfälliger Roster/Prefix-Checks — funktioniert zuverlässig für Format A (hideCaster) und Format B
- `RecordAttack`: Spieler wird als Fallback direkt über `UnitGUID("player")` erkannt, falls Roster-Entry fehlt

### Geändert
- Version 4.9.2

## [4.9.1-beta] - 2026-06-21

### Fix
- **TF Forward-Declaration** vor Config-Panel — „Aggro Pos. reset" Button verursachte nil-Fehler

### Geändert
- Version 4.9.1

## [4.9.0-beta] - 2026-06-21

### Fix
- **Aggro-Erkennung**: CLEU GUID-Format-Erkennung auf Roster-Lookup umgestellt statt fehlerhafte `"Player-0"` Prefix-Prüfung — Spieler-Aggro wird jetzt korrekt erkannt und angezeigt

### Geändert
- Addon-Beschreibung (TOC Notes) erweitert für CurseForge
- Version 4.9.0 / TOC 2.5.0

## [4.8.0-beta] - 2026-06-21

### Neu
- **Aggro Monitor: Spieler immer sichtbar** — eigene Zeile immer an Position 1 (Teal-Farbe), zeigt eigene Mob-Anzahl oder `--`
- **Config: „Aggro: nur im Kampf"** — Monitor erscheint automatisch beim Pull und verschwindet nach Kampfende
- **Config: „Aggro Pos. reset"** — Button zum Zurücksetzen der Monitor-Position auf Standard
- **Minimap Rechtsklick** öffnet Config-Panel

### Fix
- `CFG` Forward-Declaration vor Minimap-Button (nil value bei OnClick)
- `DebuffOnTarget` / `HasBuff`: Erkennung per SpellID + Name-Fallback — Feenfeuer wird jetzt zuverlässig erkannt
- Config-Panel Layout: doppeltes Separator entfernt, Höhe und Button-Positionen korrigiert
- `PARTY_MEMBERS_CHANGED` → `PARTY_MEMBER_ENABLE` + `PARTY_MEMBER_DISABLE` (TBC Classic API)
- Aggro-Monitor: nil-Fehler bei mehrzeiligem Method-Chaining behoben

### Geändert
- Version 4.8.0 / TOC 2.5.0

## [4.7.0-beta] - 2026-06-21

### Neu — Aggro Monitor (Gruppe/Raid Threat Tracker)
- **Neues Panel**: Separater draggbarer Aggro-Monitor (`/gh aggro` zum Ein/Ausblenden)
- **Echtzeit-Tracking**: Erkennt via Combat Log welche Gruppenmitglieder von wievielen Gegnern angegriffen werden
- **Bis zu 8 Zeilen**: Spieler mit Aggro, sortiert nach Mob-Anzahl (meiste zuerst)
- **Klassen-Farb-Streifen** links in WoW-Klassenfarbe
- **Mob-Anzahl farbkodiert**: Weiss=1, Orange=2, Rot=3+
- **Heiler-Erkennung**: 
  - Klassen-basiert (Priester/Druide/Schamane/Paladin) als Vorgabe
  - SPELL_HEAL-Events aus dem Combat Log markieren Spieler dynamisch als Heiler
  - Heiler-Zeilen: rotes Hintergrund + `[H]`-Badge + rote Namensfarbe
- **Click-to-Target**: SecureActionButtonTemplate - zielt Mob des Spielers an, auch im Kampf (kein UI-Taint)
- **Hover-Tooltip**: Zeigt Namen der angreifenden Mobs
- **Aggro-TTL 4s**: Mob gilt nach 4s ohne Angriff als disengaged
- **Auto-Reset** bei Kampfende (PLAYER_REGEN_ENABLED)
- **Roster-Tracking**: party1-4 + raid1-40, aktualisiert bei Gruppen-Aenderungen
- Position persistent in SavedVariables (DB.tx/DB.ty)

### Fix
- CLEU Dual-Format Erkennung fuer Auto-Angriff (mit/ohne hideCaster)
- Sound-Selector in Config: 6 Blizzard-Sounds je Kategorie mit Preview

### Geaendert
- Version 4.7.0 / TOC 2.4.0

## [4.6.0-beta] - 2026-06-21

### Neu — Modern Gaming UI Redesign
- **Electric-Blue Theme**: Dunkles Blau-Schwarz BG mit Electric-Blue Rahmen + Teal Akzent
- **WoW StatusBar** fuer Rage-Anzeige (natives Widget, glatter als Custom-Textur)
- **Spell-Icons fuer Buff-Checker**: Zeigt echte 22x22 Ingame-Icons fuer MotW/Dornen
  - Gruener Rahmen + kein Overlay = Buff aktiv
  - Roter Rahmen + rotes Overlay = Buff fehlt
- **Sound-Alerts** (einstellbar per /gh config):
  - `AlarmClockWarning2.ogg` wenn Auto-Angriff im Kampf einschlaeft
  - `AlarmClockWarning1.ogg` beim Pull-Start wenn ein Buff fehlt
  - Edge-Detection: Sound nur einmal wenn Zustand wechselt, nicht jeden Tick
- **Bear-Icon im Header** (GetSpellTexture des Bear Form Spells)
- **Spell-Icons fuer FF/Demo Roar** Zeile (10x10 Icons neben Labels)
- MORPHEUS.TTF fuer Header-Texte (WoW Gaming-Schrift)
- Config-Panel: 2 neue Checkboxen fuer Sound-Einstellungen
- Cooldowns auf CD zeigen Electric-Blue Rahmen statt Gold
- Version 4.6.0 / TOC 2.3.0

## [4.5.0-beta] - 2026-06-21

### Neu
- **Auto-Attack Indikator**: Zweite Statuszeile im Maul-Block zeigt ob Auto-Angriff laeuft
  - Gruen: Auto-Angriff aktiv (letzter Swing innerhalb der Angriffsgeschwindigkeit + 1.5s)
  - Rot: "!! AUTO AUS" — Auto-Angriff steht still obwohl im Kampf (Baerengestalt)
  - Grau: kein Kampf oder keine Baerengestalt
- Automatische Erkennung via `SWING_DAMAGE` / `SWING_MISSED` im Combat Log
- Angriffsgeschwindigkeit via `UnitAttackSpeed("player")` dynamisch berechnet
- Kampfstart (`PLAYER_REGEN_DISABLED`) setzt Timer zurueck — kein Sofort-Alarm beim Pull

### Geaendert
- Version 4.5.0 (war 4.2.0 im Code), TOC 2.2.0 (war 2.1.0)
- Status: Alpha → Beta

---

## [4.4.0-beta] - 2026-06-07

### Neu
- **Click-to-Cast**: Cooldown-Slots direkt anklicken zum Zaubern (in und außerhalb Kampf)
- **Tastenbelegung**: Über WoW's eigenes System (`ESC → Tastenbelegung → Addons → GHSlot1-7`)
- Tooltip auf Cooldown-Slots zeigt Spellname + aktuelle Tastenbelegung
- Lokalisierter Hinweis auf Tastenbelegungsmenü (DE/EN)

### Technisch
- `SecureActionButtonTemplate` statt `CastSpellByName` — kein UI-Taint
- Kein `SetBindingClick` mehr — verhinderte Laden des Addons in TBC Classic
- Spell-Attribute werden nur bei `PLAYER_LOGIN` gesetzt (sicher, kein Taint)

---

## [4.3.1] - 2026-06-07

### Behoben
- Minimap-Button verschwand nach erstem Hover (`GameTooltip.Hide` rief `Hide` auf dem falschen Frame auf)

---

## [4.3.0] - 2026-06-07

### Neu
- Cooldown-Slots zeigen echte Ingame Spell-Icons via `GetSpellTexture()`
- Bereit: goldener Rahmen, kein Overlay
- Auf CD: dunkles Overlay über Icon + weißer Timer
- Fast bereit (< 5s): oranges Rahmen + leichtes Overlay
- Minimap-Button: Bear Form Icon via `GetSpellTexture(5487)`

### Behoben
- Minimap-Button: Parent auf `UIParent` geändert — kein hide-on-hover
- FrameLevel über Minimap gesetzt damit Button immer sichtbar bleibt

---

## [4.2.0] - 2026-06-07

### Neu
- Vollständige DE/EN Lokalisierung via `GetLocale()`
- Automatische Sprachauswahl: `deDE` = Deutsch, alle anderen = Englisch
- Maul heißt auf DE-Client: **Krallenhieb**
- Alle sichtbaren Texte in `L{}` Tabelle ausgelagert

---

## [4.1.0] - 2026-06-07

### Neu
- Kompletter Neuschrieb — stabiler Core für TBC Classic 2.5.5
- DB-Initialisierung via `ADDON_LOADED` Event
- Minimap-Button mit Drag & Tooltip
- Config Panel (`/gh config`): Checkboxen, Opacity +/- Buttons
- SavedVariables: Frame-Position und Einstellungen persistent

### Behoben
- `CombatLogGetCurrentEventInfo()` → varargs (TBC Classic API)
- `C_Timer` → Frame-basierte Delays
- `OptionsSliderTemplate` entfernt
- `## SavedVariables: GuardianHelperDB` im TOC ergänzt
- Emojis durch ASCII-Text ersetzt

---

## [4.0.0] - 2026-06-07

### Neu
- WoW Classic Style UI (Gold-Rahmen, dunkles Leder-Look)
- Minimap-Button
- Config Panel

---

## [3.0.0] - 2026-06-07

### Neu
- Kompaktes UI-Redesign
- Smaragdgrün + Gold Farbschema

---

## [2.2.1] - 2026-06-07

### Behoben
- TBC Classic API: varargs statt `CombatLogGetCurrentEventInfo()`

---

## [2.2.0] - 2026-06-07

### Neu
- Bear Icon (64x64 TGA) für WoW Addon-Liste

---

## [2.1.0] - 2026-06-07

### Neu
- Multi-Version Support: Classic Era, TBC Classic & Anniversary Edition
- `_Vanilla.toc` (Classic Era) und `_BCC.toc` (TBC 2.5.5)

---

## [2.0.0] - 2026-06-07

### Neu
- Level 1–70 Support (Classic Era & TBC Classic)
- Automatische Aktionsleisten-Aktualisierung beim Level-Up
- TBC-Spells: Mangle (Bear), Lacerate
- Slash-Commands: `/gh status`, `/gh update`

---

## [1.0.0] - 2026-06-06

### Erstveröffentlichung
- Rage-Bar, Bärenform-Warnung, Maul-Queue Indicator
- Faerie Fire & Demoralizing Roar Debuff-Timer
- Cooldowns: Bash, Growl, Enrage, Frenzied Regen, Barkskin
- Slash-Commands: `/gh lock`, `/gh hide`, `/gh show`, `/gh reset`
