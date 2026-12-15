# PitchPerfect – Dev-Diary

## Projektstatus
* **Netzwerk:** Listen Server (2 Spieler)
* **Aktueller Stand:** Grundtypen & Data Table abgeschlossen
### Schritt 1: Basic World Building and First Tries (20.11.2026 - 04.12.2026)
* We started with working out the rough concept and tried different implementations, f. e. using a `Item_Spawner` with random `Items` which had different sounds. However we later decided to make NoteBalls as the game would be easier this way. 
### Schritt 2: `BP_NoteBall_Base`, Grab & Destroy-on-Release ( DATUM )
* **Actor:** `BP_NoteBall_Base` mit `BallMesh`, optionaler Beschriftung und `NoteType` (`ENoteType`, `Expose on Spawn`).
* **Darstellung:** Lädt Material und Label passend zu `NoteType` (inkl. Viertelpause `Rest`).
* **Grab:** Line Trace aus der First-Person-Kamera führt gegriffene Kugel vor der Kamera mit (`HoldPoint`).
* **Release:** Ohne aktiven Ziel-Slot wird die Kugel beim Loslassen per `Destroy Actor` entfernt.
### Schritt 3: `BP_NoteSlot`, Ghost-Mesh, Snap & Composer-Audio ( DATUM )
* **Actor:** `BP_NoteSlot` mit `SlotIndex` (`0`–`7`), `PlacedBallMesh`, `GhostMesh`, `FeedbackIndicator` sowie replizierten Zuständen (`AssignedNote`, `bHasNote`, `FeedbackState`).
* **Ghost-Vorschau:** Beim Anvisieren eines Slots mit gehaltener Kugel wird lokal das `GhostMesh` eingeblendet.
* **Plug into Slot:** `Server_PlaceNoteInSlot` setzt den Slot-Zustand repliziert und zerstört die gehaltene Kugel.
* **Audio-Isolation:** Beim Setzen durch den Composer triggert `Client_PlayNoteSound` (`Run on Owning Client`) `Play Sound 2D` ausschließlich für den Composer.
### Schritt 4: `BP_NoteDispenser`, Spawning (12.12.2026)
* **Actor:** `BP_NoteDispenser` with `SpawnPlane` and `SpawnerType` (`C4`-`C5`, Rest).
* **Spawning:** `BP_NoteBall_Base` entities are spawned above the corresponding `SpawnPlane`. If one of the balls is placed in a `BP_NoteSlot` or destroyed the get respawned on the plane.
### Schritt 5: `BP_SoundButton`, Playing of the sequence (12.12.2026)
* **Actor:** `BP_SoundButton` with a `PlayButton` and a `NoteSounds` Array.
* **Playing the sequence:** When a `BP_NoteBall_Base` is put into a `BP_NoteSlot` the corresponding `NoteSound` is set as an array element in the `BP_SoundButton`. 
### Schritt 6: `BP_CheckButton`, Confirming the selection (13.12.2026)
* **Actor:** `BP_CheckButton` with a `CheckButton` and `ButtonType` (`ComposerConfirm`, `GuesserCheck`)
* **Confirming:** Depending on the `ButtonType` the sequence is saved and delegated to the "PlayingOriginal" button in the guesser's room or compared to the saved composer's sequence.
### Schritt 7: Basic UI, finding bugs and Environment-Building (14.12.2026)
* Implemented the Basic UI with the corresponding buttons `Play`, `Quit` and `Volume-Slider` as well as a reset button in the pause menu. 
## Angelegte Assets
* `Content/Blueprints/ECmajor` (Enum): `C4`, `D4`, `E4`, `F4`, `G4`, `A4`, `H4`, `C5`, `Rest`
* `Content/Blueprints/ESlotFeedbackState` (Enum): `None`, `ExactMatch`, `WrongPosition`, `Absent`
* `Content/Blueprints/FNoteDefinition` (Struct): `NoteType`, `DisplayLabel`, `NoteSound`, `BallMaterial`
* `Content/Blueprints/DT_NoteDefinitions` (Data Table auf Basis `FNoteDefinition`): Zeilen `C4`–`C5` und `Rest`
*  **Data Table `DT_NoteDefinitions`**
* **Pfad:** `Content/Blueprints/DT_NoteDefinitions`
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



Florian 12225979:
18.11.2026:
Setup Git Repository

20.11.2026: 
setup git version control on both members

9.12.2026: 16:30-19:00 
Added Note Blueprints, added files

10.12.2026:11:00-16:00 
Worked on note blueprints, documentation and merged and deleted branches 

11.12.2026: 12:00-17:00
Worked on balls (base, table) Added NoteSlot, Shaped Room

12.12.2026: 15:00-22:00
Worked on grabbing lgic for balls
implemented server side logic for grabbing, releasing, destroying and spawning the balls
updated NoteSlot

13.12.2026: 13:00-23:00
added one-way transparent moving door
added animations to various buttons
implemented role assignment and spawn points
added privilege restriction to DoorButton 
added note sequence saving feature
fixed synchronization issue for placing notes as client

14.12.2026: 11:00-24:00
Fixed Buttons to work client side
implemented note checking 
synchronized game logic 
added a media player for videos
added dynamically changing text
added piano with toggleable volume and equalizer
fixed sznc issues with media player
added custom NS to piano
created AI textures for the room
created ai generated sound for button
chreated ai generated 3d mesh for room
created ai generated ambiance music
added metacharacter
added ai generated animation to metacharacter
changed avatars to small samurai
added cutscene upon completion


Fabian 00671265  
04.12.2026 12:00-16:00  
added walls and translucent glass for worldbuilding  
added first version of item spawner  
added sound files for first items  
added sounds playing on collision 

12.12.2026 11:30-14:00  
added NoteDispensers (continuation of item spawner)  
added color and sounds to NoteBalls 

13.12.2026 8:30-12:30  
added feature of NoteBalls playing their sound when put into NoteSlots  
added SoundButton to play the corresponding sequence  
changed sound files of the NoteBalls  
added CheckButton for sequence confirmation  
added functionality for the ComposerConfirm  

14.12.2026 21:00-23:59  
added basic UI and level menu  
correction of level setting  
bug fixes for sound and check button  
bug fixes for weird spawn points  