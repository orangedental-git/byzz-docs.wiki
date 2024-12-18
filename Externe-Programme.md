# Specification - Programs.json

## Die Programs.json Datei

Die Programs.json Datei wird mit dem byzz Setup mitgeliefert und in `C:\ProgramData\byzz nxt\Resources\Programs` installiert. Zusätzlich enthält dieses Verzeichnis das Unterverzeichnis `Icons`, welches optional Bilddateien für die Programme enthalten kann.

## Aufbau

Ein exemplarischer Aufbau kann z.B. so aussehen:
```
[
    {
        "Guid": "E6235491-FC67-473F-96E3-273B8F65E418",
        "Title": "Exocad",
        "Icon": "Exocad",
        "FilePath": "%homedrive%/Exocad/exocad-DentalCAD/DentalDB/bin/DentalDB.exe",
        "ObjectSwitches": "[model]",
        "Service": "Exocad"
    },
    {
        "Guid": "32A93B47-EAEE-4303-8341-7B07BAEA129A",
        "Title": "Fussen ScanFlex",
        "Icon": "ScanFlex",
        "FilePath": "%homedrive%/Fussen/ScanFlex/ScanFlex.exe",
        "Service": "ScanFlex",
        "ServiceData": {
            "ScanType": 1,
            "FileTypes": "SO",
            "BackupFolder": "%homedrive%/Fussen/byzz nxt/byzzBackupData"
        }
    }
]
```
## Eigenschaften

| Tag  | Bedeutung / `Beispiel` | Benötigt | Typ | Standardwert | 
| --- | --- | --- | --- | --- |
| Guid | Eindeutiger Bezeichner.<br>`Bsp.: 7641A6F8-98A2-9156-B678-19452B973DBE` | Ja | GUID |
| Icon | Name der Bilddatei ohne Extension.<br>*Ist keine Bilddatei angegeben, wird versucht das Icon aus dem Pfad der ausführbaren Datei zu erstellen.*<br>`Exocad` | Nein | string |
| Title | Titel.<br>*Ist kein Titel angegeben, wird der Anzeigename aus der Datei des Zielprogrammes erstellt*</br> | Nein | string |
| FilePath | Vollständiger Pfad zur ausführbaren Datei des Zielprogrammes.<br>`C:\Exocad\Exocad.exe` | Ja | string |
| ObjectSwitches | [Objektschalter](#objektschalter).<br>`-v [model]` | Nein | string |
| OneInstancePerObject | Gibt an, ob für jede übergebene Datei das Programm einzeln gestartet werden soll.<br>`true` | Nein | bool | false |
| Arguments | Allgemeine Argumente.<br>`-silent` | Nein | string | string |
| PlaceArgumentsAtEnd | Setzt die Argumente ans Ende der Argumentliste (ansonsten **vor** die Objektschalter).<br>`true` | Nein | bool | false |
| ExportFolder | Zielpfad zum Exportieren der gewünschten Modalitäten.<br>`C:\Temp\Export` | Nein | string |
| ImportFolder | Pfad aus dem importiert wird, nachdem das Zielprogramm geschlossen wurde.<br>`C:\Temp\Import` | Nein | string |
| ImportImageType | Einschränkung auf bestimmte [Bildtypen](#bildtypen) beim Rückimport.<br>`STL` | Nein | string |
| Service | Name des Services der verwendet wird, um den Aufruf des Zielprogrammes zu steuern und sonstige Arbeiten zu erledigen.<br>`Exocad` | Nein | string |
| ServiceData  | Spezielle Daten für den angegebenen Service | Nein | JSON |
| ShowOnlyWhenFileExists | Zeigt das Program nur an, wenn die angegebene Datei exisitiert.<br>`C:\Temp\Files\File.exe` | Nein | string |
| ShowOnlyWhenRegKeyExists | Zeigt das Program nur an, wenn dieser Registry Key exisitiert.<br>`HKEY_CURRENT_USER\Software\Microsoft\Edge\InstallerPinned` | Nein | string |
| ShowOnlyWhenRegKeyIsStringValue | Zeigt das Program nur an, wenn dieser Registry Key den angegebenen String-Wert hat.<br>`HKEY_CURRENT_USER\Software\Microsoft\Edge\InstallerPinned\|0`<br>Der Wert wird hier bei abgetrennt durch \| (Pipe) angehängt.  | Nein | string |
| ShowOnlyWhenRegKeyIsIntValue | Zeigt das Program nur an, wenn dieser Registry Key den angegebenen Int-Wert hat.<br>`HKEY_CURRENT_USER\Software\Microsoft\Edge\BLBeacon\version\|131.0.2903.70`<br>Der Wert wird hier bei abgetrennt durch \| (Pipe) angehängt.  | Nein | string |

## Objektschalter

Objektschalter dienen zum Ermitteln der gewünschten Modalitäten (Bilddateien, Videos, Dokumente) and das aufzurufende Programm.

| Objectschalter | Bedeutung | Beispiel/Hinweise |
| --- | --- | --- |
| [[Bildtyp](#bildtypen)] | (kommaseparierte) Platzhalter für den jeweiligen Bildtyp | [ceph,xray,opg] |
| [img] | Platzhalter für beliebige Bildtype (ohne DVTs und Dokumente) | Kann nur für sich alleine stehen |
| -v [[Bildtyp](#bildtypen)] | 

> *Groß-/Kleinschreibung wird nicht beachtet*

## Bildtypen

| Bildtypen | Bedeutung |
| --- | --- |
| Xray | Kleinröntgen |
| Video | Videobilder |
| Opg | Kleinröntgen |
| Ceph | CEPH |
| Document | Sonstige Dateitypen |
| Cbct | DVT |
| Model | Modelldaten (STL, OBJ, PLY) sowie deren zugehörigen Begleitdateien (MTL, Bilddateien) |
| LiveVideo | Videostreams |
