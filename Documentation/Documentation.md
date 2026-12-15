# Mastermind – Projekt-Dokumentation

## Projektstatus
* **Netzwerk:** Listen Server (2 Spieler)
* **Aktueller Stand:** Grundtypen & Data Table abgeschlossen

### Schritt 2: `BP_NoteBall_Base`, Grab & Destroy-on-Release
* **Actor:** `BP_NoteBall_Base` mit `BallMesh`, optionaler Beschriftung und `NoteType` (`ENoteType`, `Expose on Spawn`).
* **Darstellung:** Lädt Material und Label passend zu `NoteType` (inkl. Viertelpause `Rest`).
* **Grab:** Line Trace aus der First-Person-Kamera führt gegriffene Kugel vor der Kamera mit (`HoldPoint`).
* **Release:** Ohne aktiven Ziel-Slot wird die Kugel beim Loslassen per `Destroy Actor` entfernt.
### Schritt 3: `BP_NoteSlot`, Ghost-Mesh, Snap & Composer-Audio
* **Actor:** `BP_NoteSlot` mit `SlotIndex` (`0`–`7`), `PlacedBallMesh`, `GhostMesh`, `FeedbackIndicator` sowie replizierten Zuständen (`AssignedNote`, `bHasNote`, `FeedbackState`).
* **Ghost-Vorschau:** Beim Anvisieren eines Slots mit gehaltener Kugel wird lokal das `GhostMesh` eingeblendet.
* **Plug into Slot:** `Server_PlaceNoteInSlot` setzt den Slot-Zustand repliziert und zerstört die gehaltene Kugel.
* **Audio-Isolation:** Beim Setzen durch den Composer triggert `Client_PlayNoteSound` (`Run on Owning Client`) `Play Sound 2D` ausschließlich für den Composer.
### Schritt 4: `BP_NoteDispenser`, Spawning
* **Actor:** `BP_NoteDispenser` mit `SpawnPlane` sowie `SpawnerType` (`C4`-`C5`, Rest).
* **Spawning:** Spawned bei Spielstart den korrespondierenden NoteBall auf der Spawnfläche.
### Schritt 5: `BP_SoundButton`, Abspielen der Sounds
* **Actor:** `BP_SoundButton` mit einem `PlayButton` sowie einem `NoteSounds` Array.
* **Abspielen:** Wenn eine Note in den `BP_NoteSlot` gelegt wird, wird der zugehörige Sound in `NoteSounds` gespeichert. Mittels Interaction in `BP_FirstPersonCharacter` mit dem `PlayButton` kann die Seqeunz abgespielt werden.
### Schritt 6: `BP_CheckButton`, Bestätigen der Auswahl
* **Actor:** `BP_CheckButton` mit einem `CheckButton` sowie `ButtonType` (`ComposerConfirm`, `GuesserCheck`)
* **Bestätigen:** Je nach `ButtonType` wird entweder die Auswahl des Composers an einen PlayButton im anderen Raum weitergeleitet oder die Auswahl des Breakers mit der Lösung abgeglichen.
## Wichtige Angelegte Assets
* `Content/MusicMastermind/Content/Blueprints/ECmajor` (Enum): `C4`, `D4`, `E4`, `F4`, `G4`, `A4`, `H4`, `C5`, `Rest`
* `Content/MusicMastermind/Content/Blueprints/ESlotFeedbackState` (Enum): `None`, `ExactMatch`, `WrongPosition`, `Absent`
* `Content/MusicMastermind/Content/Blueprints/FNoteDefinition` (Struct): `NoteType`, `DisplayLabel`, `NoteSound`, `BallMaterial`
* `Content/MusicMastermind/Content/Blueprints/DT_NoteDefinitions` (Data Table auf Basis `FNoteDefinition`): Zeilen `C4`–`C5` und `Rest`
*  **Data Table `DT_NoteDefinitions`**
* **Pfad:** `Content/Content/Blueprints/DT_NoteDefinitions`
* **Row Structure:** `FNoteDefinition`
* **Zeilen (`RowName` / `NoteType` / `DisplayLabel`):** `C4`, `D4`, `E4`, `F4`, `G4`, `A4`, `H4`, `C5`, `Rest` (`Pause`)
* **Blueprint `BP_NoteDispenser`**
* **Pfad:** `Content/Blueprints/BP_NoteDispenser`
* `Content/Media/Audio/CMajorScale/`: `C4`, `D4`, `E4`, `F4`, `G4`, `A4`, `H4`, `C5`, `Rest`
* **Blueprint `BP_SoundButton`**
* **Pfad:** `Content/Blueprints/BP_SoundButton`
* **Blueprint `BP_CheckButton`**
* **Pfad:** `Content/Blueprints/BP_CheckButton`
* `Content/Blueprints/EButtonType` (Enum): `ComposerConfirm`, `GuesserCheck`

* important `Content/MusicMastermind/Content/Blueprints/` :
* **Blueprint `BP_DoorButton`**
*  **Blueprint `BP_Instagram`**
*  **Blueprint `BP_Lewakas`**
*  **Blueprint `BP_Piano`**
* important metahuman `Content\Fab\MetaHuman\Unpacked\Akuma\


### Interaction-Logik im `BP_FirstPersonCharacter` (Schritt 2 und 5)

#### Funktionsweise der Logik
1. **Blickprüfung (Line Trace):** Ausgehend von der `FirstPersonCamera` wird entlang des `Forward Vector` (Distanz `300`) ein `Line Trace by Channel` (`Visibility`) ausgeführt, um ein Objekt vor dem Spieler zu erfassen.
2. **Typ- und Zustandscheck:** Zuerst wird der getroffene Actor per `Cast To BP_SoundButton` geprüft. Durch den Cast wird sichergestellt, dass entweder die Sequenz mittles `StartSequence` abgespielt wird oder im Falle, dass der Cast failed, die anderen Logiken überprüft werden. Dieselbe Überprüfung wird mit `Cast To BP_CheckButton` durchgeführt. Sollte dieser Cast erfolgreich sein, wird je nach `ButtonType` die Auswahl des Composers bestätigt oder der Lösungsversuch überprüft. Wenn der Cast failed wird die Grab-Logik ausgeführt. Hier wird der getroffene Actor wird per `Cast To BP_NoteBall_Base` geprüft. Über eine `Branch`-Node (`NOT Is Grabbed`) wird sichergestellt, dass nur nicht bereits gegriffene Kugeln aufgenommen werden.
3. **Referenz speichern:** Die getroffene Kugel wird auf dem Charakter in `Grabbed Ball` gespeichert und `Is Grabbed` auf `true` gesetzt
4. **An `HoldPoint` heften:** Über `Get Component by Class` (`Static Mesh Component`) wird der Kugel-Mesh ermittelt und per `Attach Component To Component` an `HoldPoint` geheftet (`Location Rule: Snap to Target`, `Rotation Rule: Snap to Target`, `Scale Rule: Keep World`)

#### Zu beachtende Dinge (Reihenfolge & Setup)
* **Reihenfolge der Zustandssetzung:** `Is Grabbed` und `Grabbed Ball` werden vor dem eigentlichen `Attach Component To Component` gesetzt, damit der Zustand konsistent ist, bevor das Mesh an `HoldPoint` snappt. Beim späteren Loslassen bzw. Zerstören (`Destroy Actor`) muss `Grabbed Ball` zwingend wieder auf `None` zurückgesetzt werden, damit kein veralteter Zeiger erneutes Greifen blockiert.
* **Charakter- vs. Ball-Variablen:** Sicherstellen, dass `Grabbed Ball` als Variable am `BP_FirstPersonCharacter` liegt (und nicht versehentlich auf dem Ball), damit Release- und Snap-Logik im Charakter jederzeit darauf zugreifen können.
* **Hierarchie von `HoldPoint`:** `HoldPoint` sollte als Child-Component unter `FirstPersonCamera` liegen (nicht nur auf gleicher Ebene daneben), damit die gehaltene Kugel Blickbewegungen der Kamera sauber folgt.
* **Physik & Attachment-Regeln:** Falls `BallMesh` Physik simuliert, diese vor dem Anhängen deaktivieren (`Set Simulate Physics (false)`) bzw. `Weld Simulated Bodies` passend zum gewählten Setup prüfen.



 
