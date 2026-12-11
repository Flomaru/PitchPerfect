# Musik-Mastermind – Projekt-Dokumentation

## Projektstatus
* **Engine / Template:** Unreal Engine (First-Person Blueprint Template)
* **Netzwerk:** Listen Server (2 Spieler)
* **Aktueller Stand:** Schritt 1 (Grundtypen & Data Table) abgeschlossen

## Angelegte Assets
* `Content/MusicMastermind/Content/Blueprints/ECmajor` (Enum): `C4`, `D4`, `E4`, `F4`, `G4`, `A4`, `H4`, `C5`, `Rest`
* `Content/MusicMastermind/Content/Blueprints/ESlotFeedbackState` (Enum): `None`, `ExactMatch`, `WrongPosition`, `Absent`
* `Content/MusicMastermind/Content/Blueprints/FNoteDefinition` (Struct): `NoteType`, `DisplayLabel`, `NoteSound`, `BallMaterial`
* `Content/MusicMastermind/Content/Blueprints/DT_NoteDefinitions` (Data Table auf Basis `FNoteDefinition`): Zeilen `C4`–`C5` und `Rest`

## Offene Punkte / Design-Notizen
* SoundWaves / SoundCues für C4–C5 sowie Materialien für Kugeln und Pause noch einbinden/zuweisen.
* Nächster Schritt: Test-Level mit zwei getrennten Räumen, einseitig transparenter Wand und Spawnpoints aufbauen (oder direkt mit `BP_NoteBall_Base` starten).
