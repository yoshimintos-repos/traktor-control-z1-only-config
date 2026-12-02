# Changelog

## Version 9
- 4 Decks: Play/Pause, Track laden und Sprung an den Track-Anfang (Shift) macht jetzt der Mod statt des Layouts. Sie folgen damit dem Deck, das die Seite gerade steuert (A/B oder C/D über die Mode-Taste), genau wie Loop-Taste, Gain-Knopf und Displays.
- Sync fest auf Shift + FX 1/2/3/4 = Deck A/B/C/D, ohne Umschalten.
- Alle Deck-Befehle haben je Deck einen festen Zielpfad (wie im Original von NI), statt das Deck als Variable im Pfad zu tragen.
- Channel-FX-On lädt den Track, wenn „Only Browser“ an ist (LED weiß gedimmt), sonst Play/Pause.
- Begleit-Layout: Die deck-festen Zeilen sind entfernt (15 statt 22 Zeilen). Shift + Stems-Taste links setzt Only Browser und den Browser-Modus der Cue-Tasten bei jedem Druck gleich, sodass beide nicht mehr dauerhaft auseinanderlaufen. Das Layout muss neu importiert werden.
- `Layout pruefen.bat` erkennt ein altes Layout mit festen Deck-Zeilen.

## Version 8
- Begleit-Layout korrigiert: Der Browser-Modus (Modifier 3) wurde mit Shift + Mode eingeschaltet und mit Shift + Stems-Taste links ausgeschaltet. Jetzt schaltet Shift + Stems-Taste links ihn an und aus, zusammen mit „Only Browser“. Die Mode-Taste (die auch in den MIDI-Mode schaltet) hat mit Shift keine Funktion mehr.
- Mod: Die Mode-Taste ist mit Shift aus (vorher orange für den Browser-Modus) und wechselt mit Shift auch nicht die Decks.

## Version 7
- Behoben: Die Loop-Taste setzte nach dem ersten Loop immer einen 4-Beat-Loop, auch wenn eine andere Loop Size eingestellt war (z. B. Loop gesetzt, im Loop auf 8 vergrößert, beendet, neu gesetzt → wieder 4). Ursache: Traktor übernimmt den Wert eines `SetPropertyAdapter` offenbar nur einmal beim Laden und ignoriert spätere Änderungen des Bindings (NI verwendet dort ausschließlich feste Werte). Jetzt gibt es pro Loop-Größe einen Adapter mit festem Wert, von dem nur der zur aktuellen Loop Size passende aktiv ist.
- `Layout pruefen.bat`: Einträge ohne zugewiesenes Gerät (Port „None“) gelten jetzt als inaktiv und werden nicht mehr als Problem gemeldet.

## Version 6.1
- Neu: `Layout pruefen.bat` findet doppelte oder veraltete Z1-MK2-Layouts im Controller Manager (damals für die Ursache von „Loop immer 4“ gehalten, siehe Version 7). Der Installer zeigt das Ergebnis am Ende ebenfalls an.

## Version 6
- Shift-Taste (Filter) leuchtet immer weiß: gedimmt = bereit, hell = gedrückt.
- Only-Browser-Taste leuchtet mit Shift weiß.
- Soft-Takeover-Pfeil überlappt nicht mehr den Namen (z. B. bei „LOOP 1/32“). Er steht dann über dem Wert.
- Installation über `patches/patches.json`, es werden keine NI-Dateien mehr mitgeliefert.

## Version 5
- Mit Shift leuchten alle Tasten mit Shift-Belegung in passenden Farben, Tasten ohne Shift-Belegung sind aus.
- Stem-Mode: Shift + Gain-Knopf = Loop Size (mit Soft Takeover).

## Version 4
- Loop-Taste im Mod (Shift + EQ links / Stems rechts), deterministisch, kann nicht mehr hängen bleiben.
- Filter-Taste ist auch für den Mod die Shift-Taste.
- Seiten-Displays im Ruhezustand: Restzeit, BPM und Loop Size.

## Version 3
- „LOOP“ wird beim Drehen hinterlegt, wenn ein Loop gesetzt ist.
- Mittleres Display: Listen-Symbole im Only-Browser-Modus.

## Version 2
- Gain-Knopf im EQ-Mode = Loop Size mit echtem Soft Takeover (Traktors eingebautes Soft-Takeover-Modul).

## Version 1
- Erster Versuch. Lud wegen `Component.onCompleted` nicht (in Traktors CSI-Dateien nicht verfügbar).
