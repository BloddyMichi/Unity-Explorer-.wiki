# Installation

## 🇩🇪 Deutsch

Diese Seite erklärt die Installation des **Unity Explorer - Data Center Forks**.

### Voraussetzungen

Du brauchst:

- eine installierte Version von **Data Center**
- **MelonLoader** passend für das Spiel
- den aktuellen Unity-Explorer-Release aus diesem Repository
- Windows

### 1. Data-Center-Spielordner finden

Der Standardpfad über Steam ist meistens:

`C:\Program Files (x86)\Steam\steamapps\common\Data Center`

Falls du Steam in einem anderen Ordner installiert hast, öffne Steam:

**Steam → Bibliothek → Data Center → Rechtsklick → Verwalten → Lokale Dateien durchsuchen**

### 2. MelonLoader installieren

Installiere **MelonLoader** in den Hauptordner von **Data Center**.

Nach der Installation sollte der Spielordner ungefähr so aussehen:

- `Data Center.exe`
- `MelonLoader`
- `Mods`
- `UserData`
- `version.dll`

Wenn der Ordner `Mods` noch nicht existiert, kannst du ihn manuell erstellen.

### 3. Unity Explorer herunterladen

Lade den aktuellen Release herunter:

https://github.com/BloddyMichi/Unity-Explorer-/releases

Empfohlen ist immer der neueste Release.

### 4. Dateien entpacken

Entpacke die heruntergeladene ZIP-Datei.

Die ZIP kann zum Beispiel enthalten:

- `UnityExplorer...`
- `UniverseLib...`
- einen vorbereiteten `Mods`-Ordner

### 5. Dateien installieren

Kopiere die Unity-Explorer-Dateien in den `Mods`-Ordner von Data Center:

`C:\Program Files (x86)\Steam\steamapps\common\Data Center\Mods`

Wichtig:

- nicht in `Managed` kopieren
- nicht in `Il2CppData` kopieren
- nicht direkt in den Steam-Ordner kopieren
- alte Unity-Explorer-Versionen vorher entfernen

### 6. Spiel starten

Starte **Data Center** normal über Steam.

Wenn alles funktioniert, sollte **MelonLoader** beim Start den Unity Explorer laden.

Im MelonLoader-Fenster oder in der Log-Datei sollten Einträge zu Unity Explorer sichtbar sein.

### 7. Unity Explorer öffnen

Je nach Build und Konfiguration kann Unity Explorer über die Standard-Taste geöffnet werden.

Häufig verwendete Taste:

`F7`

Falls sich Unity Explorer nicht öffnet, prüfe:

- ob MelonLoader korrekt installiert ist
- ob die Datei im richtigen `Mods`-Ordner liegt
- ob alte Versionen entfernt wurden
- ob die MelonLoader-Log Fehler zeigt

### Logs finden

Die wichtigste Log-Datei findest du normalerweise hier:

`Data Center\MelonLoader\Latest.log`

Diese Datei ist wichtig für Bug Reports.

### Fehler melden

Wenn die Installation nicht funktioniert, erstelle bitte ein Issue:

https://github.com/BloddyMichi/Unity-Explorer-/issues

Bitte füge hinzu:

- Screenshot vom Fehler
- `Latest.log`
- Data-Center-Version
- MelonLoader-Version
- Unity-Explorer-Version

---

## 🇬🇧 English

This page explains how to install the **Unity Explorer - Data Center Fork**.

### Requirements

You need:

- an installed copy of **Data Center**
- **MelonLoader** compatible with the game
- the latest Unity Explorer release from this repository
- Windows

### 1. Find the Data Center game folder

The default Steam path is usually:

`C:\Program Files (x86)\Steam\steamapps\common\Data Center`

If Steam is installed somewhere else, open Steam:

**Steam → Library → Data Center → Right click → Manage → Browse local files**

### 2. Install MelonLoader

Install **MelonLoader** into the main **Data Center** game folder.

After installation, the game folder should look similar to this:

- `Data Center.exe`
- `MelonLoader`
- `Mods`
- `UserData`
- `version.dll`

If the `Mods` folder does not exist, you can create it manually.

### 3. Download Unity Explorer

Download the latest release here:

https://github.com/BloddyMichi/Unity-Explorer-/releases

Using the newest release is recommended.

### 4. Extract the files

Extract the downloaded ZIP file.

The ZIP may contain:

- `UnityExplorer...`
- `UniverseLib...`
- a prepared `Mods` folder

### 5. Install the files

Copy the Unity Explorer files into the `Mods` folder of Data Center:

`C:\Program Files (x86)\Steam\steamapps\common\Data Center\Mods`

Important:

- do not copy them into `Managed`
- do not copy them into `Il2CppData`
- do not copy them directly into the Steam folder
- remove old Unity Explorer versions first

### 6. Start the game

Start **Data Center** normally through Steam.

If everything works, **MelonLoader** should load Unity Explorer during startup.

You should see Unity Explorer entries in the MelonLoader console or log file.

### 7. Open Unity Explorer

Depending on the build and configuration, Unity Explorer can be opened with the default hotkey.

Common hotkey:

`F7`

If Unity Explorer does not open, check:

- whether MelonLoader is installed correctly
- whether the file is inside the correct `Mods` folder
- whether old versions were removed
- whether the MelonLoader log shows errors

### Finding logs

The most important log file is usually located here:

`Data Center\MelonLoader\Latest.log`

This file is important for bug reports.

### Reporting installation problems

If the installation does not work, please create an issue:

https://github.com/BloddyMichi/Unity-Explorer-/issues

Please include:

- screenshot of the error
- `Latest.log`
- Data Center version
- MelonLoader version
- Unity Explorer version