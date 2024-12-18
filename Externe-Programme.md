Mit dem Setup von byzz werden bestimmte bekannte Programme in byzz eingebunden, die wie die Angaben über `Externe Programme` aufgerufen werden können.

# Die .json Datei(en)

Die `ProgramsDefault.json` Datei wird mit dem byzz Setup mitgeliefert und in `C:\ProgramData\byzz nxt\Resources\Programs` installiert. Zusätzlich enthält dieses Verzeichnis das Unterverzeichnis `Icons`, welches optional Bilddateien für die Programme enthalten kann.

# Aufbau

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
# Eigenschaften

| Tag | Bedeutung / Beispiel / Hinweise |
| --- | --- |
| Guid | **Pflichtangabe**<br>Beliebig wählbarer, eindeutiger Bezeichner im GUID Format.<br>`7641A6F8-98A2-9156-B678-19452B973DBE`
| FilePath | **Pflichtangabe**<br>Vollständiger Pfad zur ausführbaren Datei des Zielprogrammes.<br>`C:/Exocad/Exocad.exe`
| Icon | Name der Bilddatei ohne Extension.<br>*Ist keine Bilddatei angegeben, wird versucht das Icon aus dem Pfad der ausführbaren Datei zu erstellen.*<br>`Exocad`
| Title | Anzuzeigender Titel des Programmes.<br>*Ist kein Titel angegeben, wird der Anzeigename aus der Datei des Zielprogrammes erstellt*
| ObjectSwitches | [Objektschalter](#objektschalter), die entsprechend aufgelöst als Argumente an das Program übergeben werden.<br>`[opg, ceph]` oder auch z.B. mit einem Prefix: `-v [model]`
| OneInstancePerObject | Gibt an, ob für jede übergebene Datei das Programm einzeln gestartet werden soll.<br>`true` (Standard: `false`)
| Arguments | Allgemeine Argumente, die an das Program übergeben werden.<br>`-silent` |
| PlaceArgumentsAtEnd | Setzt die Argumente ans Ende der Argumentliste (ansonsten **vor** die Objektschalter).<br>`true` (Standard: `false`)
| ExportFolder | Zielpfad zum Exportieren der gewünschten Modalitäten.<br>`C:/Temp/Export`
| ImportFolder | Pfad aus dem importiert wird, nachdem das Zielprogramm geschlossen wurde.<br>`C:/Temp/Import`
| ImportImageType | **Pflichtangabe, wenn ImportFolder angegeben**<br>Einschränkung auf bestimmte [Bildtypen](#bildtypen) beim Rückimport.<br>`model`
| Service | Name des Services der verwendet wird, um den Aufruf des Zielprogrammes zu steuern und sonstige Arbeiten zu erledigen.<br>`Exocad`
| ServiceData  | Spezielle Daten für den angegebenen Service<br>*Wird als JSON-Objekt angegeben*
| DependencyFileExists | Zeigt das Program nur an, wenn die angegebene Datei exisitiert.<br>`C:/Temp/Files/File.exe`
| DependencyRegKeyExists | Zeigt das Program nur an, wenn dieser Registry Key exisitiert.<br>`HKEY_CURRENT_USER/Software/Microsoft/Edge/InstallerPinned`
| DependencyRegKeyIntValue | Zeigt das Program nur an, wenn dieser Registry Key den angegebenen Int-Wert hat.<br>`HKEY_CURRENT_USER/Software/Microsoft/Edge/BLBeacon/version/\|131.0.2903.70`<br>*Der Wert wird hier bei abgetrennt durch \| (Pipe) angehängt.*
| DependencyRegKeyStringValue | Zeigt das Program nur an, wenn dieser Registry Key den angegebenen String-Wert hat.<br>`HKEY_CURRENT_USER/Software/Microsoft/Edge/InstallerPinned\|0`<br>*Der Wert wird hier bei abgetrennt durch \| (Pipe) angehängt*.

## Hinweise

* Es ist zu beachten, das bei Pfadangaben anstatt des Backslash `\` immer ein Forward-Slash `/` zu verwenden ist.
* Damit ein externes Program in der Liste erscheint, gelten folgende Bedingungen:
  * Die Datei muss vorhanden sein: `FilePath`.
  * Falls Abhängigkeit angegenben werden, muss jede einzelne erfüllt sein:
    * `DependencyFileExists`
    * `DependencyRegKeyExists`
    * `DependencyRegKeyIntValue`
    * `DependencyRegKeyStringValue`
* Pfadangaben (`FilePath`, `ExportFolder`, `ImportFolder`) können mit Umgebungsvariablen beschrieben werden, z.B.: `%homedrive%/Diagnocat/Diagnocat.exe`
* Werden Objektschalter angegeben, nicht jedoch `ExportFolder`, so wird ein tmporäres Verzeichnis für den Bildexport angelegt, das mit dem Beenden von byzz wieder gelöscht wird.
* Die Angaben von `Service` und `ServiceData` bewirken nur dann etwas, wenn durch die Softwareentwicklung ein entsprechender Service bereitgestellt wurde.

# Objektschalter

Objektschalter dienen zum Ermitteln der gewünschten Modalitäten (Bilddateien, Videos, Dokumente) an das aufzurufende Programm (wobei Groß-/Kleinschreibung wird nicht beachtet wird).

| Objektschalter | Bedeutung | Beispiel/Hinweise |
| --- | --- | --- |
| [[Bildtyp](#bildtypen)] | (kommaseparierte) Platzhalter für den jeweiligen Bildtyp | [ceph,xray,opg] |
| [img] | Platzhalter für beliebige Bildtypen (ohne DVTs und Dokumente) | Kann nur für sich alleine stehen |
| \<prefix\> [[Bildtyp](#bildtypen)] | Jedem Element wird ein Prefix (ohne spitze Klammer) vorangestellt | -v [model]

Objektschalter wie auch Angaben in `Arguments` werden als Argumente an das aufzurufende Program übergeben. Standardmäßig werden hierbei die Argumente in `Arguments` **vor** die aufgelösten Objektschalter gesetzt. Dieses Verhalten kann mit der Angabe `PlaceArgumentsAtEnd` umgedreht werden.

# Bildtypen

| Typ | Bedeutung |
| --- | --- |
| Cbct | Digitale Volumentomographie (DVT) |
| Ceph | Fernröntgen (CEPH) |
| Document | Sonstige Dateitypen |
| LiveVideo | Videostreams (.mp4) |
| Model | Modelldaten (STL, OBJ, PLY) sowie deren zugehörigen Begleitdateien (z.B. .mtl, .jpg, .tif, .png, ...) 
| Opg | Panoramaschichtaufnahme (OPG, OPT) |
| Video | Videobilder |
| Xray | Kleinröntgen |
