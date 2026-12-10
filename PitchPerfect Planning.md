# Musik-Mastermind (Unreal Engine Blueprint – Listen Server)

## 1. Spielkonzept

### Grundidee
Ein asymmetrisches Multiplayer-Puzzle nach dem Prinzip von *Mastermind* / *Wordle*, jedoch mit Musik statt Farbpins und physischer Objekt-Interaktion in einer First-Person-Umgebung. Ein Spieler gibt eine geheime Notenfolge vor (**Composer**), der andere Spieler versucht diese zu erraten (**Breaker**).

### Räume, Sichtlinie und Audio-Isolation
* **Zwei getrennte Räume:** Beide Räume besitzen jeweils eine große Wand mit **8 Slots** für das Setzen bzw. Raten der Melodie sowie einen **Play-Button**.
* **Einseitig transparente Wand:** Trennt die Räume. Der **Composer** sieht den **Breaker** durch die Scheibe, der **Breaker** sieht den **Composer** nicht (bzw. blickt auf die Trennwand/Scheibe).
* **Strikte Audio-Isolation:**
  * Beim Setzen einer Note in einen Slot hört **nur** der **Composer** den zugehörigen Ton. Der **Breaker** hört beim Setzen der Zielreihe nichts.
  * Beim Abspielen über den **Play-Button** werden die 8 Slots nacheinander abgespielt.

### Tonvorrat, Objekte und Steuerung
* **Tonvorrat:** C-Dur-Viertelnoten (`C4`, `D4`, `E4`, `F4`, `G4`, `A4`, `H4`, `C5`) sowie die **Viertelpause** (`Rest`).
* **Mehrfachvorkommen:** Jede Note und die Pause dürfen in einer 8er-Reihe beliebig oft vorkommen.
* **Objekte:** Sowohl Noten als auch die Viertelpause sind greifbare 3D-Kugelobjekte (z. B. Billardkugel-Optik mit Notennamen bzw. Pausen-Kennzeichnung).
* **Kein festes Tempo:** Es gibt kein starres Metronom-Zwangstempo; das sequenzielle Abspielen erfolgt über den **Play-Button** mit einem festen kurzen Schrittabstand (z. B. `0,5 s` pro Slot).
* **Steuerung (First-Person):**
  * **Grab:** Der Spieler greift ein Kugelobjekt und hält es vor sich.
  * **Ghost-Mesh / Highlight & Snap:** Beim Anvisieren bzw. in Slot-Nähe erscheint ein Ghost-Mesh / Highlight am Slot; beim Bestätigen rastet das Objekt in den Slot ein (`Plug into Slot`).
  * **Loslassen ohne Einrasten:** Wird eine gehaltene Kugel losgelassen, ohne in einen gültigen Slot einzurasten, verschwindet sie (`Destroy Actor`).

### Rundenablauf, Wordle-Feedback und Rollentausch
* **Versuche:** Unendlich viele Rateversuche (kein festes Versuchslimit).
* **Visuelles Feedback pro Slot (wie *Wordle*):** Nach dem Abspielen erhält jeder der 8 Slots ein einfaches visuelles Feedback:
  * **Exakter Treffer** (richtiger Ton / richtige Pause an richtiger Position)
  * **Vorhanden, falsche Position** (Ton / Pause kommt in der Zielreihe vor, steht aber an einer anderen Stelle – unter Beachtung der Häufigkeiten wie bei *Wordle*)
  * **Nicht vorhanden / nicht zutreffend** (Ton / Pause kommt nicht bzw. nicht weiter in der Zielreihe vor)
* **Siegbedingung & Rollentausch:** Sobald alle 8 Slots **exakte Treffer** sind, wird die Sequenz vollständig abgespielt; **nachdem der Sound abgespielt wurde**, erfolgt der automatische **Rollen- und Raumtausch** (`Composer` ↔ `Breaker`) für die nächste Runde.

---

## 2. System- und Blueprint-Architektur (Listen Server)

Das Projekt wird vollständig in **Unreal Engine Blueprints** für einen **Listen Server** aufgebaut. Spielzustand und Validierung laufen autoritativ auf dem Server; lokale Darstellung und zielgerichtete Audioausgabe laufen clientseitig.

### Datenstrukturen & Enums
* **`ENoteType` (Enum):**
  * `C4`, `D4`, `E4`, `F4`, `G4`, `A4`, `H4`, `C5`, `Rest`
* **`ESlotFeedbackState` (Enum):**
  * `None` (noch nicht ausgewertet)
  * `ExactMatch` (exakter Treffer – wie Grün bei Wordle)
  * `WrongPosition` (vorhanden, falsche Stelle – wie Gelb bei Wordle)
  * `Absent` (nicht vorhanden – wie Grau/Neutral bei Wordle)
* **`FNoteDefinition` (Struct):**
  * `NoteType` (`ENoteType`)
  * `DisplayLabel` (`Text` / `Name`)
  * `NoteSound` (`SoundWave` / `SoundCue`, leer/still bei `Rest`)
  * `BallMaterial` (`MaterialInterface`)

### Zentrale Spielklassen
* **`BP_GameMode` (Server-only):**
  * Verwaltet `ComposerPlayerState` und `BreakerPlayerState` sowie die Raumzuordnung (`RoomA`, `RoomB`).
  * Speichert die geheime Zielreihe (`Array<ENoteType>`, Länge `8`) des Composers.
  * Verarbeitet den **Play-Button**-Trigger des Breakers, führt den *Wordle*-Vergleich durch, setzt das Slot-Feedback und stößt nach Abschluss des Abspielens bei 8 exakten Treffern den **Rollen- und Raumtausch** an.
* **`BP_GameState` (Replicated):**
  * Repliziert aktuelle Rolle, Rundennummer, Versuchszähler sowie die ausgewerteten `ESlotFeedbackState`-Werte der 8 Slots.
* **`BP_PlayerController`:**
  * Verarbeitet Spieler-Inputs (`Grab`, `Snap/Place`, `Release`, `Interact/Play`).
  * Sendet Zustandswünsche (z. B. `Server_PlaceNoteInSlot`, `Server_PressPlayButton`) über **Run on Server** RPCs an den Server.

### Welt- & Interaktions-Actors
* **`BP_NoteBall_Base` (Actor, Replicated):**
  * Repräsentiert eine Note oder die Viertelpause anhand von `ENoteType`.
  * Wird beim Greifen an den Grab-Punkt des Spielers geheftet/geführt.
  * Wird beim Loslassen ohne gültigen Slot zerstört (`Destroy Actor`).
* **`BP_NoteSlot` (Actor, Replicated):**
  * Repräsentiert einen der 8 Slots an der Wand.
  * Enthält:
    * `SlotIndex` (`0`–`7`)
    * `AssignedNote` (`ENoteType`, repliziert)
    * `FeedbackState` (`ESlotFeedbackState`, repliziert)
    * `GhostMeshComponent` (standardmäßig unsichtbar; wird beim Anvisieren/Annähern mit gehaltener Kugel lokal sichtbar)
    * `FeedbackVisualComponent` (Mesh/Material/Light/Widget zur *Wordle*-Farbcodierung)
  * Spielt beim Einsetzen durch den Composer lokal über ein Client-Event den Ton ab.
* **`BP_NoteDispenser` / Spawner (Actor):**
  * Stellt greifbare Kugelobjekte für die C-Dur-Noten und die Viertelpause bereit (z. B. Spawnen einer neuen greifbaren Kugel bei `Grab` am Dispenser).
* **`BP_PlayButton` (Actor):**
  * Interaktiver Schalter/Knopf an der Wand.
  * Löst auf dem Server die Sequenzwiedergabe der 8 Slots aus und sperrt während des Abspielens ggf. doppelte Auslösungen.

### Netzwerk- & Audio-Fluss im Überblick
1. **Setzen durch Composer:** Composer greift Kugel -> zielt auf Slot `i` -> Ghost-Mesh erscheint -> Bestätigung ruft `Server_PlaceNoteInSlot(SlotIndex, NoteType)` auf -> Server speichert `AssignedNote` repliziert -> Server ruft `Client_PlayNoteSound(NoteType)` **nur** auf dem Composer-Controller auf.
2. **Loslassen ohne Slot:** Release-Event prüft, ob ein gültiger Snap-Zielslot vorliegt; falls nein -> Kugel wird zerstört (`Destroy Actor`).
3. **Abspielen durch Breaker:** Breaker drückt `BP_PlayButton` -> `Server_PressPlayButton()` startet Schleife über Index `0` bis `7` (mit `Delay` zwischen den Schritten) -> spielt jeweiligen Ton für den Breaker ab -> berechnet *Wordle*-Feedback für alle 8 Slots -> repliziert `FeedbackState`.
4. **Rundenende & Tausch:** Sind alle 8 Slots `ExactMatch`, wartet die Logik ab, bis der Sound des Abspielens vollständig fertig abgespielt wurde -> setzt Slots/Feedback zurück -> tauscht Rollen und Räume (`Composer` ↔ `Breaker`) -> versetzt Spieler in den jeweils anderen Raum.

---

## 3. Wordle-Auswertungslogik (8 Slots mit Mehrfachvorkommen)

Damit Mehrfachvorkommen derselben Note oder Pause korrekt wie bei *Wordle* gewertet werden, erfolgt die Auswertung auf dem Server in **zwei Durchläufen**:

1. **Durchlauf 1 – Exakte Treffer (`ExactMatch`):**
   * Für jeden Index `i` von `0` bis `7`:
   * Wenn `Guess[i] == Target[i]`:
     * `Feedback[i] = ExactMatch`
     * Diese Position wird als verbraucht markiert (zählt nicht mehr für `WrongPosition`).
2. **Durchlauf 2 – Falsche Position (`WrongPosition`) / Nicht vorhanden (`Absent`):**
   * Zähle für jeden `ENoteType`, wie oft er in `Target` an Positionen vorkommt, die in Durchlauf 1 **kein** `ExactMatch` waren.
   * Für jeden Index `i` von `0` bis `7`, der noch nicht `ExactMatch` ist:
     * Falls `Guess[i]` im verbleibenden Häufigkeitszähler von `Target` größer `0` ist:
       * `Feedback[i] = WrongPosition`
       * Häufigkeitszähler für `Guess[i]` um `1` dekrementieren.
     * Sonst:
       * `Feedback[i] = Absent`

---

## 4. Geplante Arbeitsschritte (Umsetzungsplan)

### Schritt 1: Projektgrundlagen & Test-Level aufbauen
* Neues First-Person-Blueprint-Projekt in Unreal Engine anlegen.
* Basis-Enums (`ENoteType`, `ESlotFeedbackState`) und das Struct (`FNoteDefinition`) erstellen.
* Test-Level mit zwei getrennten Räumen, einer einseitig transparenten Scheibe und zwei Spawnpoints (`RoomA`, `RoomB`) bauen.
* Listen-Server-Test mit zwei Instanzen (Editor PIE: 2 Spieler, `Net Mode: Play As Listen Server`) verifizieren.

### Schritt 2: Noten-/Pausen-Kugeln, Grab und Destroy-on-Release
* `BP_NoteBall_Base` mit Material/Beschriftung für C-Dur-Viertelnoten (`C4`–`C5`) und Viertelpause (`Rest`) sowie `SoundWave`-Zuordnung anlegen.
* Grab-Logik im First-Person-Charakter / Controller implementieren: Kugel greifen und vor der Kamera mitführen.
* Release-Logik implementieren: Wenn beim Loslassen kein gültiger Slot aktiv ist, `Destroy Actor` ausführen.

### Schritt 3: 8 Wand-Slots, Ghost-Mesh und Snap-Mechanik
* `BP_NoteSlot` bauen und pro Wand 8 Instanzen (`SlotIndex` `0`–`7`) sauber ausrichten.
* Line-Trace / Overlap-Prüfung einbauen, die bei gehaltener Kugel das `GhostMeshComponent` am anvisierten freien Slot einblendet.
* `Server_PlaceNoteInSlot` implementieren: Note im Slot einrasten lassen, Zustand replizieren und den Ton über ein Client-Event **nur** an den Composer ausgeben.

### Schritt 4: Play-Button und sequenzielle Wiedergabe
* `BP_PlayButton` an der Wand platzieren und Interaktion anbinden.
* Sequenzschleife von Index `0` bis `7` mit `Delay` implementieren, sodass jede Note/Pause nacheinander erklingt (bei `Rest` ohne Ton).

### Schritt 5: Wordle-Feedback und Runden-/Rollentausch
* Zweistufige Auswertungslogik (`ExactMatch`, `WrongPosition`, `Absent`) in `BP_GameMode` umsetzen und `FeedbackState` pro Slot visuell darstellen (Farbe/Material/Indikator).
* Prüfbedingung für „alle 8 Slots `ExactMatch`“ einbauen.
* Sicherstellen, dass der Rollen- und Raumtausch erst **nach** vollständigem Abspielen des Sounds ausgeführt wird; Slots leeren, Feedback zurücksetzen und Spieler in die getauschten Räume/Rollen überführen.

### Schritt 6: Feinschliff & Playtest
* Audio-Isolation (Composer hört beim Setzen, Breaker hört beim Abspielen, keine ungewollten Sound-Leaks) im 2-Spieler-Listen-Server-Test prüfen.
* Kantenfälle testen: Überschreiben eines bereits belegten Slots, mehrfaches Vorkommen derselben Note/Pause, Loslassen in der Luft, mehrfache Rundenwechsel hintereinander.