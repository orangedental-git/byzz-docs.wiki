# Allgemeine Hinweise
Nicht alle der hier aufgelisteten Versionen wurden veröffentlicht. Neben den Hauptversionen wurden zahlreiche Zwischenversionen erstellt, die ebenso die Versionsnnummer erhöht haben.

# Besondere Hinweise für Aktualisierungen
## von 10.2.89 oder älter auf eine neuere Version:
* Beachten Sie bitte, dass Wartungsaufgaben von `byzz Maintenance` nach einem Update nicht länger funktionieren! Sie müssen diese daher über den Konfigurator neu anlegen.

## von 10.x.x auf 11.x.x:
Bei einigen Punkten wurden besondere Änderungen vorgenommen:
* Die Speicherart des Standard-Logins wurde überarbeitet - sie müssen diesen daher erneut setzen.
* Die Speicherart der Positionen der Bildfenster wurde überarbeitet - sie müssen diese daher erneut setzen.
* Die Speicherart der Liste der letzten Patienten wurde überarbeitet - die Schnellauswahl wird daher geleert sein.
* Die Suche wurde grundlegend überarbeitet - sämtliche Sucheknoten wurden daher entfernt.

<!-- ignoreareastart -->
# Hauptversionen
1. [11.1.11](#11111---oktober-2026)
1. [11.1.5](#1115---august-2026)
1. [10.2.157](#102157---januar-2026)
1. [10.2.153](#102153---april-2025)
1. [10.2.149](#102149---juli-2024)
1. [10.2.146](#102146---oktober-2023)
1. [10.2.142](#102142---märz-2023)
1. [10.2.121](#102121---märz-2021)
1. [10.2.118](#102118---dezember-2020)
1. [10.2.89](#10289---januar-2019)
1. [10.2.65](#10265---juni-2017)
1. [10.2.41](#10241---dezember-2016)
<!-- ignoreareaend -->

# 11.1.17 – Dezember 2026
* Der Multi Merger wurde hinzugefügt und ermöglicht das Zusammenführen (Mergen) von mehreren Datenbanken in eine Zieldatenbank.
* Weitere kleinere Fehler wurden behoben.

# 11.1.16 – Dezember 2026
* Ein Fehler wurde behoben, der nur auftrat, wenn mehr als 8 Server in einem Netzwerk gefunden wurden.
* Ein Fehler wurde behoben, durch den die Benutzeroberfläche bei Verwendung eines Hintergrundbildes zu viel Arbeitsspeicher beanspruchte.
* Ein Fehler wurde behoben, durch den die App in bestimmten Fällen Ressourcen aus dem Internet statt vom Server neu lud.
* Ein Fehler wurde behoben, durch den bei OBJ-Modellen die Begleitdateien nicht exportiert wurden.
* Ein Fehler wurde behoben, durch den Twain-Aufnahmen in byzz Constancy nicht korrekt durchgeführt werden konnten.
* Das Kontrollzentrum kann nun wieder durch Drücken der Taste F5 aktualisiert werden.
* Weitere kleinere Fehler wurden behoben.

# 11.1.15 - November 2026
* Es wurde ein Fehler behoben, durch den beim Laden eines DVTs im internen Viewer zu viel Speicher benötigt wurde.
* Es wurden weitere Speicher- und Leistungs-Optimierungen vorgenommen.
* In seltenen Fällen konnte es vorkommen, dass Virenscanner das Installationsprogramm fälschlicherweise als verdächtig eingestuft haben. Es wurden Anpassungen vorgenommen, um dieses Problem zu entschärfen.
* Weitere kleinere Fehler wurden behoben.

# 11.1.14 - November 2026
* Ein Fehler wurde behoben, durch den in bestimmten Fällen das Abspielen von Videos zu einem Memory-Leak führen konnte.
* Ein Fehler wurde behoben, durch den der Aufnahmedienst in bestimmten Fällen von byzz nicht kontaktiert werden konnte.
* Ein Fehler wurde behoben, durch den anonymisierte DVTs nicht korrekt exportiert wurden.
* Fehlende DLLs zur Nutzung von Sirona Sensoren wurden hinzugefügt.
* Es wurden zahlreiche Speicher- und Leistungs-Optimierungen vorgenommen.
* Weitere kleinere Fehler wurden behoben.

# 11.1.13 - November 2026
* Ein Fehler wurde behoben, durch den EzSensoren nicht korrekt geladen wurden.
* Segmentierungsvorgänge konnten zu einem Fehler führen, wenn noch Hintergrundaufgaben liefen – dies wurde behoben.
* Daten von Sidexis 4 können jetzt übernommen werden.
* Kleinere Fehler bei Konvertierungen von Fremddatenbanken wurden behoben.
* Weitere kleinere Fehler wurden behoben.

# 11.1.12 - November 2026
* Für Segmentierungsvorgänge wurden Optimierungen vorgenommen.
* Die EzSensor Anbindung erfordert kein manuelles Eingreifen mehr.
* Der Aufnahmedienst wird jetzt in Fehlerfällen korrekt beendet.
* Konvertierungen von denvis zu byzz können jetzt durchgeführt werden.
* Ein Anmeldeproblem bei VDDS-Aufrufen ohne `Doctor` Eintrag wurde behoben.
* DVT-Viewer
  * Die Performance wurde stark verbessert.
  * In den MPR-Ansichten können jetzt Helligkeit und Kontrast geändert werden. Diese Funktionalität ist standardmäßig aktiv und über die rechte Maustaste anwendbar. Auf Tablets muss die Funktion über die Toolbar aktiviert werden und ist per Wischgeste anwendbar.
  * In den MPR-Ansichten können jetzt Messungen vorgenommen werden.
  * Messungen in MPR-Ansichten können in einem frei verschiebbaren Fenster bearbeitet werden.
  * Der "Zurücksetzen" Button öffnet jetzt ein Menü und bietet Möglichkeiten das Zurücksetzen auf bestimmte Aktionen zu beschränken (Messungen sind hiervon nicht betroffen):
    * Alles - setzt alles zurück.
    * Wie beim Öffnen - stellt alles auf den ursprünglichen Ladezustand zurück.
    * Hilfslinien und Schichten - setzt nur Hilfslinen (Rotation und Verschiebung) und Schichten aller Ansichten zurück.
    * Kontrast/Helligkeit - setzt nur Kontrast und Helligkeit zurück.
    * Zoom/Verschiebung - setzt nur Zoom/Verschiebung aller Ansichten zurück.
  * Zusätzlich enthält jede MPR-Ansicht ihren eigenen Zurücksetzen-Button unterhalb des Namens, der nur Zoom/Verschiebung der eigenen Ansicht zurücksetzt.
* Für die App wurden folgende Änderungen vorgenommen:
  * Die App ist ab Version 2.0.0 auch für Smartphones verfügbar (noch nicht in den Stores erhältlich). 
  * Elemente in der Hauptansicht, wie Modelldaten, DVTs, Videos und PDFs, die eine extra Ansicht benötigen, können jetzt ohne Zwischenschritt über die Großansicht sofort betrachtet werden, indem auf das Auge-Symbol, bzw. Play-Symbol bei Videos, in der linken oberen Ecke des Vorschaubildes getippt wird.
  * Das Informationssymbol des aktuell ausgewählten Vorschaubildes wurde überarbeitet und ist jetzt gelb-orange hinterlegt, solange die Informationsleiste sichtbar ist.
  * Die Einstellungen wurden überarbeitet und in ein- und ausklappbare Sektionen aufgeteilt. Beim ersten Betreten der Einstellungen ist die Sektion "Allgemein" ausgeklappt. Änderungen der Sichtbarkeit der Sektionen durch den Benutzer werden gespeichert und beim nächsten Betreten der Einstellungen wieder hergestellt.
  * Einstellungen die in der Desktop-App im DVT-Viewer vorgenommen werden, werden auch in der App wieder hergestellt.
  * Bilder können jetzt bearbeitet werden, indem in der Bildansicht über das Stiftsymbol in der rechten oberen Ecke der Bearbeitungsmodus aktiviert wird. Hierdurch werden alle Elemente der Ansicht entfernt und eine Werkzeugleiste am unteren Bildschirmrand angezeigt.
    * In der Werkzeugleiste können über `...` im erscheinenden Popup-Menü die Beschriftungen de-/aktiviert und über "Weitere Informationen" eine Beschreibung der Bearbeitungsfunktionen angezeigt werden.
    * Über den "Zurück"-Button kann die letzte Bearbeitungsfunktion zurückgenommen werden. Über den Pfeil rechts daneben und der erscheinenden Bearbeitungsliste können alle Schritte auf einmal oder nur eine bestimmte Anzahl davon zurückgenommen werden.  
  
  Hinweise:
  * Bearbeitungen die bereits in der Desktop App vorgenommen wurden, werden derzeit NICHT beachtet und können in der App nicht entfernt werden.
  * Bearbeitungen in der App werden derzeit NICHT gespeichert.
* Weitere kleinere Fehler wurden behoben.

# 11.1.11 - Oktober 2026
* Ein Fehler wurde behoben, durch den beim Start von byzz das Ermitteln der Speicherbelegung einen Fehler verursachen konnte.
* Ein Fehler wurde behoben, durch den Backups von älteren Postgres Versionen nicht eingespielt werden konnten.
* Konvertierungen von VistaSoft und denvis wurden vorbereitet.
* Weitere kleinere Fehler wurden behoben.

# 11.1.10 - Oktober 2026
* Ein Fehler wurde behoben, durch den der Server-Service während der Setup-Aktualisierung seine Anmeldedaten verliert.
* Ein Fehler wurde behoben, durch den bei bestimmten Twain-Einstellungen eine Fehlermeldung erscheinen konnte.
* Die Elemente im `Toolbar bearbeiten` Dialog können jetzt per Drag & Drop verschoben werden.
* Weitere kleinere Fehler wurden behoben.

# 11.1.9 - September 2026
* Ein Fehler wurde behoben, durch den nach einer Migration oder einem Update einer sehr alten 10er Version der Server-Service abstürzen konnte.
* Weitere kleinere Fehler wurden behoben.

# 11.1.8 - September 2026
* Eine fehlende Sensoren DLL wurde hinzugefügt.
* Ein Fehler wurde behoben, durch den die VDDS Übergabe mit Zielansicht zu einer Fehlermeldung geführt hat.
* Im Bereich MSSQL-Server wurden weitere Optimierungen und Fehlerbehebungen vorgenommen.
* Weitere kleinere Fehler wurden behoben.

# 11.1.7 - September 2026
* Ein Fehler wurde behoben, durch den die Abnahme für Green X 21 nicht korrekt durchgeführt werden konnte.
* Ein Fehler wurde behoben, durch den der Aufnahmedienst nicht gestartet werden konnte.
* Ein Fehler wurde behoben, durch den der Migrator nicht gestartet werden konnte.
* Weitere kleinere Fehler wurden behoben.

# 11.1.6 - September 2026
* Ein Fehler wurde behoben, durch den clientseitig bei langsamen Netzwerk-/VPN-Verbindungen das automatische Update in einen Timeout geraten konnte und das Setup abgebrochen wurde.
* Ein Fehler wurde behoben, durch den während einer Twain-Aufnahme das Aufnahmefenster in den Hintergrund geraten konnte.
* Ein Fehler wurde behoben, durch den die Software abstürzen konnte, wenn auf einem Rechner außerhalb der Domäne versucht wurde einen externen 3D-Viewer zu öffnen.
* Ein Fehler wurde behoben, durch den beim Ersetzen einer Messung durch ein Implantat eine Fehlermeldung erschien und die Messung gelöscht wurde.
* Im Bereich MSSQL-Server wurden einige Optimierungen und Fehlerbehebungen vorgenommen.
* Ein Fehler wurde behoben, durch den bei transformierten (Rotation, Spiegelung) Bildern die Läsionsüberlagerungen falsch positioniert wurden.
* Ein Fehler wurde in byzz Constancy behoben, durch den im Abnahmeprotokoll Aufnahmewerte nicht abgebildet wurden.
* Ein Fehler wurde behoben, durch den nach einer Erstinstallation die Setupsprache ignoriert und immer die Systemsprache verwendet wurde.
* Ein Fehler wurde behoben, durch den bei bestimmten PVS Programmen bei der VDDS-Übertragung die Software durch einen Zugriffsfehler beendet wurde.
* Ein Fehler wurde behoben, durch den Patchvorgänge nicht ausgeführt wurden.
* Weitere kleinere Fehler wurden behoben.

# 11.1.5 - August 2026
`Änderung der Client-Server-Kommunikation` `Änderung des Suchprozesses` `Mergen von Datenbanken` `DVT-Viewer`
* Es wurde eine grundlegende Überarbeitung der Kommunikation zwischen Clients und Server vorgenommen. Diese erfolgt jetzt über http.
* `Server Konfigurator`
  + Lizenzierungen können jetzt auch hier vorgenommen werden.
  + Clients werden jetzt auch korrekt angezeigt, wenn deren Hauptfenster nicht sichtbar ist.
  + Patch-Vorgänge werden jetzt über den Reiter "Aktualisierung" vorgenommen.
  + In den Datenbankeinstellungen können jetzt auch neue Datenbanken angelegt werden.
  + Die Angabe und Darstellung der Remoteserver wurde überarbeitet.
  + Es wurde ein neuer Reiter `Werkzeuge` hinzugefügt, über den bestimmte Datenbankaktionen durchgeführt werden können. Die Beschreibung der einzelnen Hilfsmittel finden Sie dort.
* Bildansicht
  + Die Icons können jetzt über das Systemmenü kleiner angezeigt werden.
  + Ein neues Werkzeug wurde hinzugefügt: `EzOrtho`.
  + Ein neues Werkzeug wurde hinzugefügt: Export. Hierdurch kann das dargestellte Bild sofort exportiert werden.
  + Ein neues Werkzeug wurde hinzugefügt: Linie. Hierdurch kann eine einfache Linie gezeichnet werden. Weiterhin kann diese während der Erstellung durch Halten der Umschalten-Taste in 90° Schritten ausgerichtet werden.
  + Ein neues Werkzeug wurde hinzugefügt: Drucken in PDF. Hierdurch wird in den Druckereinstellungen der Standard-PDF-Drucker ausgewählt.
* DVT-Viewer
  + Es wurde eine neue konfigurierbare Ansicht zur Anzeige von DVTs hinzugefügt.
  + Neuinstallationen nutzen diesen Viewer als Standardanzeige.
  + Einzelne DVTs können mit diesem Viewer jetzt auch exportiert werden.
* Röntgenkontrollbuch
  + Die Liste kann jetzt auch nach dem Behandler sortiert werden.
  + Das Feld "Beschreibung" kann jetzt optional angezeigt werden.
  + Über einen Doppelklick kann jetzt das selektierte Bild geöffnet werden.
  + Testpatienten (sofern diese explizit als solche markiert sind) können jetzt ausgeblendet werden.
  + Gelöschte Elemente können auf Wunsch eingeblendet werden.
* Aufnahmeaufträge
  + Es kann jetzt angegeben werden, ab wann der Auftrag gültig ist.
  + Es kann jetzt angegeben werden, dass auch andere Arbeitsstationen informiert werden.
* Import
  + Es können jetzt mehrere Verzeichnisse mit DVT-Serien per Drag & Drop importiert werden.
  + Es kann jetzt aus zip-Dateien importiert werden. Geschachtelte Dateien (zip Dateien in zip Dateien) sowie enthaltene Unterverzeichnisse werden nicht beachtet. Falls die zip Datei mit einem Passwort versehen ist, kann dieses entsprechend angegeben werden.
* Export
  + Es wurden neue Export Einstellungen für Dateinamen bereitgestellt
    * Das Format des Erstellungsdatums kann jetzt ausgewählt werden.
    * Das Format des Geburtsdatums kann jetzt ausgewählt werden.
    * Die Angabe `OPT` kann jetzt alternativ für OPGs ausgewählt werden.
  + Für den Email-Versand wurde bisher immer der aktuell geladene Patient ausgewählt, sofern bei diesem eine Email-Adresse hinterlegt war. Anstatt nur dieser festgelegten Möglichkeit wurden weitere Optionen hinzugefügt. Aus folgenden kann jetzt ausgewählt werden.
    * Derzeitig geladener Patient (entspricht dem früheren Verhalten, wird jetzt allerdings auch ausgewählt, wenn keine Email-Adresse hinterlegt ist)
    * Zuletzt ausgewählter Partner 
    * Keine Vorauswahl
  + Für den E-Mail Versand kann jetzt für die Email der Zielperson angegeben/geändert werden. In diesem Fall erfolgt eine Abfrage, ob diese gespeichert werden soll.
  + Im Exportdialog wurde die Anonymisierung erweitert. Bisher wurden auf Wunsch nur die Patientendaten anonymisiert. Über eine Auswahl-Box kann jetzt zwischen folgenden drei Möglichkeiten gewählt werden:
    * \- (keine)
    * Patientendaten (Praxis- und Behandler bleiben erhalten)
    * Vollständig (Praxis- und Behandler werden ebenfalls entfernt)
  + Im Exportdialog wurde die Einstellung Exportverzeichnisse erweitert um
    * Vor- und Nachname des Patienten.
    * Nach- und Vorname des Patienten.
    * kein Unterverzeichnis - hierbei wird bei einzelnen Dateien kein Unterverzeichnis angelegt. Elemente mit mehreren Dateien (wie Modelldaten, DVTs) werden nach wie vor in Unterverzeichnisse exportiert.
  + Im Exportdialog werden jetzt Einträge farblich hervorgehoben, falls Bildoptionen auf diese nicht angewandt werden können.
* Einstellungen
  + Allgemein
    * Unter "Beim Öffnen des Patienten" kann jetzt festgelegt werden, welche Bildansichten sichtbar sein sollen. Hierdurch können nicht benötigte Schaltflächen der Seiten- und Werkzeugleiste sowie des Menüs ausgeblendet werden.
    * Unter "Sonstiges" kann jetzt festgelegt werden, dass die Patientenliste nach (1 - 60) Minuten versteckt werden soll.
  + Zoom-Einstellungen wurden entfernt. Die Einstellung des Highlight-Tools befindet sich jetzt am Tool wenn dieses in der Werkzeugleiste sichtbar ist.
  + Anordnungs-Einstellungen wurden entfernt. Diese befinden sich jetzt in der Statusleiste des Hauptfensters.
  + pa-on: Statt der Standardansicht (PA-Befund) kann hier festgelegt werden, dass bei einer Befundübergabe immer die 01-Ansicht angezeigt werden soll.
* Überarbeitung der folgende Ansichten und Dialoge
  + Dokumente
  + Serien
  + Suche
  + Historie
  + Modelldaten
    * Der Hintergrund des Fensters wurde auf weiß geändert.
    * Der Rahmen des Fensters wurde entfernt.
    * Die Modellbeleuchtung wurde angepasst.
  + Patientenliste
  + Patientendaten
  + Login
  + LiveVideo
    * Der Hintergrund des Fensters wurde auf schwarz geändert.
    * Der Rahmen des Fensters wurde entfernt.
    * Steuerungsanzeigen werden jetzt erst sichtbar, wenn der Mauszeiger an den oberen oder unteren Rand des Fensters bewegt wird.
    * Ein Doppelklick auf das Video schaltet zwischen Vollbild- und Fensteransicht um.
    * Mit einem Slider kann die Größe der Vorschaubilder angepasst werden
  + Katalog
    * Die Hintergrunddarstellung bei Videos wurde auf schwarz geändert.
    * Videos spielen jetzt automatisch ab.
* Weitere Oberflächenanpassungen
  + Die Darstellung der letzten Patienten in der Werkzeugleiste wurde optimiert.
  + Rahmen wurden an vielen Stellen entfernt.
  + Icons der Werkzeugleiste des Hauptfensters werden etwas verkleinert dargestellt.
  + Patientenliste
    * Konstanz- und Testpatienten können jetzt (über die 3 Punkte auf der rechten Seite der Suchleiste) gesondert angezeigt werden. Administratoren erhalten außerdem weitere Optionen bezüglich gelöschter Patienten.
    * Die Liste kann jetzt anstatt im .txt im .csv Format exportiert werden.
  + Ansichten können jetzt über Icons am unteren Bildschirmrand neben der üblichen freien Ansicht sowohl in Listen- als auch in Rasterdarstellung umgeschaltet werden.
* Weitere Importmöglichkeiten
  + Dokumente können jetzt auch in der Dokumentenansicht über das Menü importiert werden.
  + In den Patientendaten kann das Bild jetzt auch per Drag & Drop eingefügt werden.
* Weitere Exportmöglichkeiten
  + Patienten können jetzt als .zip exportiert werden.
  + Die Patientenstatistik kann jetzt im .csv Format exportiert werden.
* Migration
  + Die Dauer der Migration konnte sich zwischen der Log-Ausgabe und der Ergebnis-Darstellung unterscheiden - dies wurde behoben.
  + Nach erfolgreicher Migration wird die .mdb Datei umbenannt.
  + Das Migrations-Log wird jetzt als PDF-Datei ausgegeben.
* Neue Programme
  + `byzz Merge Migrator`
    * Der Merge Migrator wurde hinzugefügt und ermöglicht das Zusammenführen (Mergen) von Datenbanken in eine Zieldatenbank.
    * Außerdem wurden die Möglichkeiten der DICOMDIR- und PACS-Migrationen aus dem byzz Migrator hierhin verschoben.
  + `byzz Datenbank System Migrator`
    * Der Datenbank System Migrator wurde hinzugefügt und ermöglicht das Überführen von Postgres Datenbanken einer älteren in eine neue Version.
* Es wurden folgende Sprachen hinzugefügt:
  + Dänisch
  + Italienisch
  + Portugiesisch
  + Russisch
  + Spanisch
* `byzz Constancy`
  + Es wurden einige graphische und funktionale Anpassungen vorgenommen.
  + Bedienungsanleitungen wurden hinzugefügt und sind über Menü -> Hilfe aufrufbar.
  + Mehrere kleinere Fehler und Unschönheiten wurden beseitigt.
* Externe Programme
  + Die Position der globalen Schalter kann jetzt bestimmt werden (vor oder hinter den Objektschaltern).
  + Das Löschen eines Eintrages muss jetzt bestätigt werden.
* `dentaleyepad`
  + Das [dentaleyepad](http://www.dentaleyepad.de) der Firma doctorseyes kommuniziert jetzt direkt mit dem Server Service und benötigt keine weitere Software mehr.
  + Es können jetzt Bilder hochgeladen werden, die keinem Patienten zugewiesen sind. Das Verzeichnis hierzu liegt standardmäßig unter "\<byzznxtData\>\Upload". Das dentaleyepad als auch andere Quellen können somit als zusätzliche Aufnahmequelle und byzz als Empfänger-Software genutzt werden. Um den Import dieser nicht zugeordneten Bilder zu ermöglichen, wurde die Importfunktion für dieses Verzeichnis über „Import (Uploads) bereitgestellt.
  + Das bisherige Import-Prozedere wird hierdurch hinfällig, weswegen der spezialisierte dentaleyepad Import entfernt wurde.
* In den VDDS-Optionen kann jetzt angegeben werden, unter welchem Softwarenamen über VDDS importiert werden soll.
* Stichwörter können jetzt auch aus den Bildparametern heraus angepasst werden (Stichwörter öffnen - Button an der Unterseite des Fensters).
* Der Mouse-Over-Tooltip enthält jetzt bei Kamerabildern auch die Auflösung.
* Die Liste der Besuche in der Suche-Ansicht kann jetzt gefiltert werden.
* Ein Fehler wurde behoben, durch den gelöschte Benutzer noch als Standard-Login genutzt werden konnten.
* Globale Historie: Das über Rechtsklick auf selektierten Bildern erscheinende Popup-Menü enthält jetzt als ersten Punkt die Möglichkeit den zugehörigen Patienten zu öffnen.
* EzRay Parameter werden jetzt auch ausgelesen, wenn das Gerät an einer anderen Arbeitsstation angeschlossen ist.
* Bilder können jetzt per Drag & Drop auch aus dem `Control Center` in die eigenen Ansichten gezogen werden.
* OBJ-Modelle, die nicht dem Standard entsprechen und Vertices mit Farbinformationen enthalten, werden jetzt korrekt dargestellt.
* Setup: Server Installationen können jetzt auch ohne Angabe einer Datenbank vorgenommen werden.
* Es wurde eine grundlegende Überarbeitung der Suche vorgenommen. Sämtliche Suchparameter werden jetzt gespeichert und bei jedem Betreten der Ansicht neu ausgeführt. Bisherige Such-Ansichten werden entfernt, da deren Suchparameter nicht vorliegen und die Ansicht daher leer wäre.
* Weitere kleinere Fehler wurden behoben.

# 10.2.157 - Januar 2026
* In den DVT-Einstellungen kann jetzt für den Segmentierungsdienst auch der Port angegeben werden.
* Weitere kleinere Fehler wurden behoben.

# 10.2.156 - November 2025
*	Ein Fehler wurde behoben, durch den die Segmentierung nicht gestartet werden konnte, wenn keine Netzwerkverbindung vorlag.
*	Ein Fehler wurde behoben, durch den bestimmte Modelldaten nicht gesichert wurden.

# 10.2.155 - November 2025
*	In den Ez3D-i Einstellungen kann jetzt zusätzlich festgelegt werden, dass jedes Mal nachgefragt werden soll, ob die Segmentierung verwendet werden soll.
*	Ein Fehler wurde behoben, durch den Anmerkungen an Notizen auf Bildern nicht korrekt gespeichert wurden.
*	Die „Externe Bilder ausschließen“ Option beim Bildexport wird jetzt korrekt angewandt.
*	Mehrere kleinere Fehler in der Konstanzprüfung wurden behoben.
*	Das Abbrechen der Control Center Bearbeitung stellt die vorherigen Kacheln wieder korrekt her.
*	Weitere kleinere Fehler wurden behoben.

# 10.2.154 - November 2025
* Für Ez3D-i kann jetzt Segmentierung verwendet werden.
* Weitere kleinere Fehler wurden behoben.

# 10.2.153 - April 2025
* Ein Fehler wurde behoben, bei dem mehrmaliges Öffnen eines DVT's mit Ez3D-i in schneller Folge zum Absturz führen konnte.
* Ein Fehler bei Drag and Drop Vorgängen, wenn sich der Client nicht in einer Domäne befindet, wurde behoben.
* Ein sehr selten auftretender Fehler wurde behoben, durch den bei der Migration Patientennummern mit Leerzeichen falsch übertragen wurden.
* Weitere kleinere Fehler wurden behoben.

## Patch - 02.10.2025 ##
* Eine falsche Version der System.Memory.dll wurde ersetzt.
* Die VDDS-Übergabe erfolgt nun mit zusätzlichen Informationen (Zähne und Kommentare).
* Ein Fehler bei der Bildübertragung wurde behoben.
* Für das Gerät PaX-i 3D Green ist jetzt eine aktualisierte Gerätedatei enthalten.
* Bilder für RIS-Aufträge können jetzt importiert werden.
* Für Vatech-Geräte wird jetzt UTF-8 als Zeichensatz übergeben. 
* Weitere kleinere Fehler wurden behoben.

# 10.2.152
* Ein Fehler wurde behoben, durch den das Programm in den Login-Bildschirm gesprungen ist, anstatt sich zu beenden.
* Ein Fehler wurde behoben, durch den die Einstellungsdatei beschädigt werden konnte.
* Ein Fehler wurde behoben, durch den viele Fenster gleichzeitig geöffnet wurden.
* Externe Behandler werden jetzt nicht mehr im Login-Bildschirm aufgeführt.
* In der Praxisverwaltung wurde ein Schalter eingebaut, mit dem externe Behandler angezeigt werden können.
* Ein Fehler bezüglich Ez3Di und Screenshots wurde behoben.
* Ein Fehler bei der Sensortyp-Auswahl von VistaEasy wurde behoben.
* Ein VDDS-Fehler wurde behoben, durch den keine Bilder übertragen wurden.
* Ein Fehler wurde behoben, durch den nach der Migration Röntgeneinrichtungen mit Sensortyp Demo gesetzt waren.
* Ein Fehler wurde behoben, durch den die Bildvergleichsoption nicht mehr abwählbar war.
* Ein Fehler wurde behoben, durch den alte Serverinstallationen während des Setups nicht korrekt aktualisiert wurden.
* Der pa-on XML-Export gibt jetzt auch die PUS-Werte aus.
* Weitere kleinere Fehler wurden behoben.

# 10.2.151 - Januar 2025
* Es wurde eine Änderung bezüglich der DICOM-Tags beim Speichern von OPG-DICOM Dateien vorgenommen.
* Ein kleiner Fehler bei der VDDS-Übertragung wurde behoben.
* Weitere kleinere Fehler wurden behoben.

## Patch - 03.02.2025 ##
* Ein Fehler bei der Aufnahme von Multiframebildern wurde behoben.
* Ein Fehler wurde behoben, durch den die Option "Original- und verändertes Bild anzeigen" nach Aktivierung nicht mehr abwählbar war.
* Ein Fehler bei Migration bezüglich von Gerätetypen wurde behoben.
* Ein Fehler beim Löschen von Bildern wurde behoben.
* Ein Fehler bei der VDDS-Bildübertragung wurde behoben.
* Ein Fehler wurde behoben, durch den beim Entpacken von Multiframebildern nicht alle DICOM-Tags korrekt übernommen wurden.

# 10.2.150
* Ein vormals falsch gesetztes DICOM-Tag wird jetzt beim Speichern von OPG-Aufnahmen korrekt geschrieben.
* Ein Fehler beim Laden von fehlerhaften Bild-Anmerkungen wurde behoben.
* Ein Fehler beim DICOM-Drucken wurde behoben.
* Ein Fehler bei der Erkennung von VSP Scannern wurde behoben.
* Ein selten auftretender Fehler bei der VDDS-Übertragung wurde behoben.
* Es wurde eine neue Admin-Option hinzugefügt: Beenden beim Schließen des Hauptfensters. Hierdurch wird das Programm nach dem Schließen vollständig beendet und läuft nicht wie bisher als Tray-Anwendung weiter.
* byzz Constancy: Ein Fehler beim Import von Referenzaufnahmen wurde behoben.
* byzz Migrator: Ein Fehler beim Anzeigen des Ergebnis-Logs wurde behoben.

# 10.2.149 - Juli 2024
* Eine erneut fehlerhafte Vatech VSP Scanner Datei wurde ausgetauscht.
* Es wurden Vorbereitungen für zukünftige Versionen getroffen.
* Ein Fehler wurde behoben, durch den bei der Migration einige Bildpositionen nicht immer korrekt übertragen wurden.
* Die interne Protokollierung für Annotationen wurde geringfügig erweitert.

## Patch - 08.09.2024 ##
* Ein Fehler bei der Deserialisierung in Bildern wurde behoben.
* Ein Fehler bezüglich DICOM Drucken wurde behoben.
* Ein Fehler bezüglich der Anzeige des Ergebnis-Logs der Migration wurde behoben.
* Ein Fehler bezüglich der Nachkommastellen von DAP-Werten wurde behoben.
* Ein Fehler bezüglich der Nachkommastelle von Volumenhöhen wurde behoben.
* Ein Fehler beim Neuladen einer Ansicht nach dem VDDS-Import wurde behoben.
* Ein Fehler beim Speichern des zuletzt genutzen Gerätes in der Dokumentenansicht wurde behoben.
* Mehrere kleine Fehler bezüglich VDDS wurden behoben.
* Mehrere kleine Fehler im Clinic-Migrator wurden behoben.
* Eine Aktualisierung bezüglich der Deinstallation des Vatech VSP-Scanners wurde vorgenommen.

# 10.2.148
* Über dentaleyepad importierte Bilder werden nicht länger als extern gekennzeichnet.
* Eine fehlerhafte `Vatech VSP Scanner` Datei wurde ausgetauscht.
* In byzz Constancy wurden kleinere Fehler behoben.
* Weitere kleinere Fehler wurden behoben.

# 10.2.147 - Februar 2024
* Migrator: Die Migration kann jetzt auch über PACS ausgeführt werden.
* byzz Constancy: Konstanzbilder werden jetzt schneller geladen.
* VDDS: In den Optionen kann jetzt angegeben werden, dass die übergebene Praxisnummer ignoriert werden soll (nur möglich, wenn genau eine Praxis vorhanden ist).
* Ein neues Gerät wurde hinzugefügt: `x-on vision`.
* Export: Beim Erzeugen von Dateinamen mit benutzerdefinierten Mustern wird jetzt die Option $P (Ort oder Typ des Bildes) verwendet, wenn sich ein leerer Text ergibt (z.B. für den Fall $T, wenn der Titel leer ist).
* Ein Problem im Exportdialog wurde behoben, durch den bei sehr großen Bildern zu viel Speicher belegt wurde.
* Weitere kleinere Fehler wurden behoben.

# 10.2.146 - Oktober 2023
* Export:
  + Die Formulierung der Export-Option zum Konvertieren von 16 Bit Bildern wurde angepasst. In vorherigen Versionen wurde diese Option nicht gespeichert und musste jedes Mal explizit gesetzt werden, da dies mit einem Verlust wichtiger Bildinformationen einhergeht. Dies wurde auf vielfachen Benutzerwunsch geändert.
  + Die Export-Option „Aufnahmeparameter“ konnte zu einer falschen Darstellung der Belichtungszeit führen – dies wurde behoben.
* Ein selten auftretender Fehler beim Verschieben von Messwerten auf Bildern wurde behoben.
* Ein Fehler wurde behoben, durch den eingegebene Buchstaben im Suchfeld der Patientenliste verschwinden konnten.
* Ein Fehler wurde behoben, durch den die Lizenzierung des Moduls „practice“ nicht korrekt überprüft wurde.
* VDDS:
  + Gedrehte/gespiegelte Bilder werden jetzt entsprechend übergeben.
  + Für Patientenübergaben, bei denen der Patient in einer anderen Praxis bereits vorhanden ist, wird jetzt ein entsprechender Auswahldialog angezeigt.
* Weitere kleinere Fehler wurden behoben.

# 10.2.145 - Juni 2023
* Es wurden kleinere Fehlerbehebungen und Optimierungen in byzz Constancy vorgenommen.
* Es wurde ein Absturz behoben, der auftrat, wenn für extrem kleine Bilder Thumbnails erstellt wurden.
* 16 Bit Bilder werden jetzt bei Kopiervorgängen mit Strg+C, Strg+V wieder in 8 Bit umgewandelt.
* Ein selten auftretender Fehler bei der Abfrage des Datenpfades wurde behoben.

# 10.2.144
* Aktualisierungen der Datenbank während des Setups und im `Server Konfigurator` sollten jetzt deutlich seltener in Timeouts reinrennen.
* Bestimmte, durch Patches ersetzte Dateien, wurden beim nächsten Update nicht korrekt ersetzt – dieser Fehler wurde behoben.
* Ein neues Gerät wurde hinzugefügt: `Rayscan`.
* Es wurde ein Fehler behoben, durch den Röntgeneinrichtungen in den Bildeigenschaften nicht angezeigt wurden, wenn diese einer anderen Arbeitsstation zugeordnet sind.
* Der Import von DICOM-Bildern mit falscher Signatur ist jetzt möglich.
* Gelöschte Bilder werden jetzt über VDDS als DELETED übertragen.
* `byzz Constancy`: Alle für eine Prüfung relevanten Bilder und Dokumente können jetzt mit einem Klick exportiert werden.
* Weitere kleinere Fehler wurden behoben.

# 10.2.143
* Ein Fehler wurde behoben, durch den beim Export per Email der Email-Client nicht geöffnet wurde.
* Ein Fehler wurde behoben, durch den bei der PayPerUse Nutzung weitere Aufnahmen nicht gezählt wurden.
* Ein Verbindungsfehler bei DICC-Sensoren wurde behoben.
* Die Auswahl des EzSensors, wenn mehr als einer angeschlossen ist, funktioniert jetzt richtig.
* EzRay-Werte werden jetzt über die serielle Schnittstelle ausgelesen.
* Es wurden Optimierungen für `byzz Constancy` bezüglich der Strahlerbeschreibung vorgenommen.
* Die globalen Schalter der externen Programme wurden um vorgefertigte Platzhalter erweitert:
  + [LN] Nachname des Patienten
  + [FN] Vorname des Patienten
  + [DOB] Geburtsdatum des Patienten
  + [NO] Nummer des Patienten
  + [SEX] Geschlecht des Patienten
* Weitere kleinere Fehler wurden behoben.

# 10.2.142 - März 2023
* Im Rahmen normativer Änderungen zum `01.01.2023` wurden Änderungen an der Speicherung und Verarbeitung des Dosisflächenproduktes vorgenommen.
* Die `Vatech VSP Scanner` Installation wurde in das Setup integriert.
* Waren in den Server-Einstellungen mehrere Datenbanken angegeben, wurde während des Setups nur die erste Datenbank aktualisiert - dieser Fehler wurde behoben.
* Weitere kleinere Fehler wurden behoben.

# 10.2.141
* Es wurden weitere Anpassungen und Optimierungen in `byzz Constancy` vorgenommen.
* Ein Absturz wurde behoben, der in bestimmten Fällen auftreten konnte, wenn versucht wurde die Verwaltung der externen Programme zu öffnen, in den Einstellungen jedoch nur eine leere Liste vorhanden war.

# 10.2.140
* Ein Absturz wurde behoben, der auftrat, wenn eine neue Knochenabbaumessung gleich wieder gelöscht oder der zugehörige Dialog abgebrochen wurde.
* Nach einer Migration werden jetzt Techniker-Benutzer in der Datenbank angelegt.
* Weitere kleinere Fehler wurden behoben.

# 10.2.139
* Die DVT-Abnahmeprüfung wurde in `byzz Constancy` hinzugefügt.
* Ein Fehler wurde behoben, durch den auf 32 Bit Systemen das mitgelieferte Postgres Setup nicht erkannt wurde.
* Weitere kleinere Fehler wurden behoben.

# 10.2.138
* Der `VSP Folienscanner` von Vatech wurde hinzugefügt.
* Weitere kleinere Fehler wurden behoben.

# 10.2.137
* Die Ansicht der EzOrtho Einstellungen wurde überarbeitet.
* Ein Absturz wurde behoben, der auftrat, wenn in Netzwerken mit mehreren byzz Servern der Dialog zur Serverauswahl erscheinen sollte.
* Ein Absturz wurde behoben, der auftrat, wenn aus Serien heraus ein Bild per Drag and Drop auf den Desktop gezogen wurde.
* Die Darstellung von `PLY-Modelldaten` wurde überarbeitet.
* Weitere kleinere Fehler wurden behoben.

# 10.2.136
* Geräteeinstellungen – Kamera:
  + Für Tastenkombinationen wird jetzt zwischen langem und kurzen Drücken unterschieden.
  + Tastenkombinationen können jetzt zurückgesetzt werden.
* Bildbearbeitung: Es wurde ein neues Werkzeug bereitgestellt, mit dessen Hilfe der Knochenabbau gemessen werden kann.
* `Parodontitis Klassifizierung (Staging/Grading)`: Es wurde eine neuer Dialog zur Unterstützung einer Parodontitis Therapie bereitgestellt, die den Knochenabbau aller gemessenen Zähne berücksichtigt.
* Multiframebilder vom Pax-i können jetzt gespeichert werden.
* Die `GDT-Schnittstelle` wurde erweitert, so dass Patienten auch anderen Programmen übergeben werden können.
* Scanvorgänge im Dokumentenmodul funktionieren jetzt wieder korrekt.
* Weitere kleinere Fehler wurden behoben.

# 10.2.135 - Oktober 2021
* Gelöschte Patienten können jetzt von Administratoren in der Patientenliste auf Wunsch (ohne Bilder) wiederhergestellt werden.
* Ein Fehler wurde behoben durch den im Dokumente-Modul keine Scanvorgänge möglich waren.
* In `byzz Constancy` können jetzt Teilabnahmen durchgeführt werden.
* Setup: Über den Kommandozeilenschalter –qu (quiet uninstallation) kann jetzt auch die Deinstallation ohne Benutzerinteraktion durchgeführt werden.
* Weitere kleinere Fehler wurden behoben.

# 10.2.134
* Gelöschte Patienten können jetzt von Administratoren in der Patientenliste auf Wunsch angezeigt werden.
* Weitere kleinere Fehler wurden behoben.

# 10.2.133
* `byzz Constancy`:
  + Ein Fehler beim Import von Referenzaufnahmen wurde behoben.
  + Ein Fehler beim Abbruch von Uraufnahmen wurde behoben.
* Im Info Dialog wird jetzt angezeigt, wenn ein Patch angewandt wurde.
* Bildansicht: Notizen An-/Ausschalten funktioniert jetzt mit allen Anmerkungen.
* Weitere kleinere Fehler wurden behoben.

# 10.2.132
* Die Patch-Funktionalität funktioniert jetzt auch auf Einzelplatzsystemen korrekt.
* `Server Konfigurator`: Für die Multi-Praxen Unterstützung wurde die Option „Diesen Datenbankserver für Server in anderen Netzwerken verfügbar machen“ eingeführt, um anderen Server-Diensten den Datenbankzugang zu diesem Computer zu ermöglichen.
* Es wurde eine neue Bildanmerkung implementiert, mit deren Hilfe der Winkel zwischen zwei Geraden dargestellt werden kann.
* Weitere kleinere Fehler wurden behoben.

# 10.2.131
* Die Röntgenabnahme wurde an einigen Stellen stark überarbeitet und optimiert.
* Weitere kleinere Fehler wurden behoben.

# 10.2.130
`Änderung der Patientendatenspeicherung`
`Änderung der Lizenzierung`
* Verzeichnisse der Patientendaten werden nicht länger über die Nummern der Patienten, sondern basierend auf dem Datum zum Zeitpunkt der ersten Speicherung erstellt.
* Die kontextsensitive Hilfe (F1) wurde überarbeitet.
* In der Fernröntgen-Ansicht können jetzt auch Demo-Bilder aufgenommen werden.
* Für Untermenüs, die Aktionen auf einem Zielbildschirm anbieten (z.B. Bildvergleich), wurde die „Zeige Bildschirminformationen“ Option hinzugefügt, um die aktuellen Monitorreihenfolge anzuzeigen.
* Für Vorschaubilder kann jetzt über das Menü Ansicht - Zeige Thumbnail Erstellungsdatum und –zeit das Erstellungsdatum angezeigt werden.
* Für bekannte Dateitypen wird jetzt in der Dokumentenansicht ein Vorschaubild angezeigt.
* Import:
  + Im Verzeichnisbaum kann jetzt auch über die Tastatur navigiert werden.
  + Dateien aus DICOM-DIR können jetzt importiert werden.
* Export:
  + Es wurde eine Option hinzugefügt durch die jetzt entschieden werden kann, ob die Exportverzeichnisse wie bisher nach Behandlungsdatum oder mit dem Datum zum Zeitpunkt des Exports angelegt werden.
  + Die Metadaten-Option „Patientendaten anonymisieren“ deaktiviert jetzt auch die Optionen „Patientenname“ und „Geburtstag“ der Ansichtsoptionen, sowie das Geburtsdatum der Zip-Optionen.
* Bildeigenschaften:
  + Die Option zum Anzeigen der Bildparameter wird jetzt beibehalten und nicht mehr deaktiviert, wenn keine Bildanzeigen (wie z.B. die Patientenliste oder die Einstellungen) aktiv sind. In diesen Fällen werden die Bildparameter zwar nicht angezeigt, sie werden jedoch wieder aktiv, sobald eine Bildansicht betreten wird.
  + Rechtfertigende Indikationen werden jetzt unabhängig der Stichwörter als eigener Punkt zur Verfügung gestellt.
* Bildansicht:
  + Für gleichartige wiederkehrende Filteranwendungen können jetzt alle angewendeten Filter über das Kontextmenü als Standardfilter gespeichert werden (Ansicht übergreifend). Bereits gespeicherte Standardfilter werden hierbei überschrieben. Die Anwendung der Standardfilter kann auch über ein Symbol in der Werkzeugleiste durchgeführt werden.
  + Für Anmerkungen können jetzt die Linienfarbe und –breite als Standardeinstellung gespeichert werden.
* Datensicherung:
  + Die Einstellungen zur Datensicherung können jetzt auch im `Server Konfigurator` vorgenommen werden.
  + Im `Server Konfigurator` wurde die Löschautomation hinzugefügt, die die Löschung von Datensicherungen an den angegebenen Speicherorten basierend auf den Kriterien Anzahl und Alter vornimmt.
  + Es werden jetzt automatische Datenbanksicherungen im Verzeichnis `C:\ProgramData\<Programmname>\AutoBackups\<Verbindungsname>` abgelegt. Die Anzahl ist hierbei beschränkt. Sicherungen werden gelöscht, wenn diese älter als 7 Tage sind, wobei jedoch mindestens 3 behalten werden.
* Multi-Praxen Unterstützung:
Server-Dienste können jetzt über den `Server Konfigurator` als „Remote Server“ miteinander verbunden werden. Näheres hierzu entnehmen Sie bitte dem Handbuch.
* Änderung der Lizenzierung:
Lizenzierungen basieren nicht länger auf konkreten Geräten, sondern auf den erworbenen Modulen. Geräte einer Modul-zugehörigen Kategorie (z.B. OPG) können hierdurch nach Belieben de-/aktiviert werden, ohne dass hierzu die Lizenz geändert werden muss.
* Es wurde eine Abnahmeprüfung für Röntgengeräte implementiert.
* Eine Funktionalität zum Einspielen von Patches wurde implementiert.
* Es wurde ein Fehler behoben, durch den Screenshots in die DVT-Ansicht importiert werden konnten.
* Es wurde ein Fehler behoben, durch den die Navigation mit Pfeiltasten in der Patientenansicht nicht wie vorgesehen funktionierte.
* Weitere kleinere Fehler wurden behoben.

# 10.2.121 - März 2021
* Ein gelegentlich auftretender Fehler beim Laden der Einstellungen wurde behoben.
* Die `DICOMDIR` Migration bietet jetzt Optionen zum Spiegeln von Kleinröntgen- und Kamerabildern sowie zum Eintragen ins Röntgenkontrollbuch an.

# 10.2.120
* Das Gerät `Green X` wird jetzt unterstützt.
* Es wurden Vorbereitungen getroffen, um Einstellungen der Server Service Anmeldung für zukünftige Versionen zu übernehmen.

# 10.2.119
* Geräteeinstellungen: Kameraschalter können jetzt Tastatur-Tasten emulieren.
* Das neue Programm `byzz.Clinic.Migrator` zum Migrieren von SQL Server Daten wurde hinzugefügt.
* Migrator: Die Migration kann jetzt auch über `DICOMDIR` ausgeführt werden.
* Ein Fehler in der patientenübergreifenden Suche wurde behoben.
* Ein Fehler wurde behoben, durch den in der Historie manche Bilder nicht ermittelt werden konnten.
* Linienbreiten in Bildern können jetzt als Standard gespeichert werden.
* `ibyzzFTP`: Der Bildexport wurde optimiert.
* Externe Programme: Es kann jetzt ein Zielordner angegeben werden, in den die Dateien vor dem Programmaufruf exportiert werden.
* Weitere kleinere Fehler wurden behoben.

# 10.2.118 - Dezember 2020
* Ein Fehler beim Schreiben des DICOM-Headers der mittleren Schicht von DVT Serien wurde behoben.
* Ein Fehler beim Warten auf neue Bilder über VDDS wurde behoben.
* Model- und Video-Dateien verwenden jetzt beim Import den Dateinamen ohne Erweiterung als Titel.
* Die Slida Anbindung funktioniert jetzt wieder korrekt.
* Das STL Export Fenster wurde überarbeitet.
* Weitere kleinere Fehler wurden behoben.

# 10.2.117
* Serien: Verschieben von Elementen einer Serie, lässt diese nach erneutem Laden der Ansicht nicht länger verschwinden.
* Änderungen der `VDDS_MMI.ini` beachten jetzt die Kodierung korrekt.
* Die `DenOptix` Scanner-Anbindung funktioniert jetzt korrekt.
* Ein kleinerer Fehler in der Sirona Sivision Kamera Anbindung wurde behoben.
* Weitere kleinere Fehler wurden behoben.

# 10.2.116 - Oktober 2020
* Monatliche Datensicherungen für Monate, die einen Tag ausgewählt haben, der außerhalb der Anzahl der Tage des Monats liegt, werden jetzt korrekt ausgeführt.
* Geöffnete Bilder in der Serienansicht führen nach dem Schließen nicht länger zu einer falschen Darstellung.
* Ein Fehler wurde behoben, durch den in bestimmten Fällen `VDDS_MMI.ini` Einträge nicht korrekt geschrieben wurden.
* Weitere kleinere Fehler wurden behoben.

# 10.2.115
* Nach dem Löschen von eigenen Ansichten die an oberster Stelle stehen, wurde die Ansicht nicht aktualisiert – dies wurde behoben.
* Die Funktion „Zweites Fenster“ kann jetzt auch aus der Bildansicht heraus bei erneutem Drücken des entsprechenden Buttons geschlossen werden.
* Scannen im Dokumente-Modul ist wieder möglich.
* Ein Fehler bei der VDDS Übertragung von Patienten deren Nummern in der PVS und byzz nxt unterschiedlich sind wurde behoben.

# 10.2.114
* Namen von Röntgeneinrichtungen akzeptieren jetzt keine ungültigen Zeichen mehr (hierzu gehören u.A.: / \ : * ? „ < > |).
* Export: Die Bild-Option „Alle Schichten“ arbeitet wieder wie vorgesehen.
* Zu einer Praxis neu hinzugefügte Ärzte werden jetzt ohne Neustart der Anwendung sofort im Dropdownmenü des Aufnahmeauftrages angezeigt.
* Die Suche über Patientenlisten, für deren Patienten noch keine Bilder erstellt wurden, führte zu langen Suchvorgängen – dies wurde behoben.
* Clients werden jetzt korrekt beendet, wenn der Serverdienst angehalten wird.
* byzz Setup: Bei angegebenem Hilfe-Kommandozeilenschalter wird das Setup jetzt korrekt beendet, wenn das Hilfefenster geschlossen wird.
* `byzz Migrator`:
  + Schlüsselwörter werden jetzt wieder korrekt übernommen.
  + Der Behandler wird jetzt korrekt als ausführender Arzt übernommen.
* `byzz Constancy`: Röntgenparameter der Uraufnahme werden jetzt korrekt übernommen.

# 10.2.113
* `byzz Maintenance` zeigt beim Schließen keine Fehlermeldung mehr an.
* Die Röntgenkontrollbuch-Druckausgabe wurde optimiert.
* Bildexporte zeigen jetzt auch Titel der Patienten an, wenn diese angegeben wurden.
* `byzz Constancy`:
  + Die Konstanzliste kann wieder gedruckt werden.
  + Das Löschen von Röntgeneinrichtungen führt nicht länger zu einem Absturz.
* Weitere kleinere Fehler wurden behoben.

# 10.2.112
* Neuere MS SQL Services werden jetzt korrekt erkannt.
* Ein Fehler der Zeitbereichssuche (z.B. in der Patientenstatistik) wurde behoben.
* Weitere kleinere Fehler wurden behoben.

# 10.2.111
* Integration von Klinikfunktionalitäten:
  + Praxisverwaltung: Im Zuge der Anpassungen zur Verwendung des Softwaresystems in Kliniken wurde die Verwaltung entsprechend erweitert. Die ursprüngliche Hierarchie `Praxis → Benutzer` wurde durch die Hierarchie `Praxis → Abteilung → Benutzergruppe → Benutzer` ersetzt. Weitere Informationen hierzu entnehmen Sie bitte dem Handbuch.
  + Unterstützung von PACS/RIS: Über den `Server Konfigurator` können jetzt entsprechende Einstellungen vorgenommen werden.
  + Bei Verwendung von RIS werden die Aufnahmeaufträge durch RIS Aufträge ersetzt.
* Externe Bildverwaltung: Im Zuge der Implementierung der Klinikfunktionalitäten können jetzt über Fremdsoftware aufgenommene Bilder gesondert behandelt und dargestellt werden. Weitere Informationen hierzu entnehmen Sie bitte dem Handbuch.
* Bei Export mit explizit gesetzter DICOM Option kann jetzt zusätzlich die Speicherung als DICOM-Dir ausgewählt werden.
* Patientendaten können jetzt über `Datei → Zeige Patientenstammdaten` angezeigt werden.
* Im Login-Dialog kann die Benutzerliste über ein Suchfeld gefiltert werden.
* Die Anzahl der Patienten in der Schnellauswahl kann jetzt unter `Optionen → Allgemein → Sonstiges` eingestellt werden.
* Die Patientenliste kann jetzt über Datumsbereiche so gefiltert werden, dass nur Patienten erscheinen, deren letztes Bild innerhalb des angegeben Zeitraums erstellt wurde.
* Die Einzelauswahl der Bilder in den Bildansichten funktioniert jetzt auch mit gedrückter Umschalten/Shift Taste und Links-Klick (vorher nur mit Strg/Ctrl).
* Das Röntgenkontrollbuch wurde überarbeitet. Die Spalten Quelle, Sensor und Testblock wurden entfernt und durch die Spalte Einrichtung ersetzt. Ebenso wurden die Spalten Behandelnder Arzt und Beauftragender Arzt entfernt und durch die Spalte Ausführen-der Arzt ersetzt. Hinzugekommen ist die Spalte Rechtfertigende Indikation.
* Setup: Um Client-Installationen mit vielen Stationen zu vereinfachen, kann das Setup jetzt mit Kommandozeilenschaltern versehen werden (anstatt – geht auch /):
  + -help oder -?
Die Hilfe anzeigen.
  + -q[uiet]
Installation im Hintergrund. Nur gültig für eine reine Client- oder Upgrade-Installation. Wird ignoriert, wenn eine Server Installation durchgeführt wird.
  + -i[nstallpath]
Der Installationspfad (Standard: `C:\Program Files (x86)\byzz nxt`).
* Die Modelldatenanzeige führt jetzt nicht mehr zum Absturz des Programmes, wenn das Programm über eine Remotedesktopverbindung verwendet wird.
* TransCrypt: Ein Fehler beim Empfang von OPG- und DVT-Daten wurde behoben.
* Bildanzeige: Die Darstellung der Werkzeugleiste kann jetzt über `Ansicht → Toolbars → Werkzeugleiste der Bildansicht` oder das Systemmenü der Bildansicht (das Icon links oben) aus-/eingeblendet werden. Diese Einstellung ist nicht Ansicht spezifisch und gilt für alle Ansichten.
* Vorschaubilder werden jetzt wie die Bilddaten in einem Unterverzeichnis innerhalb des jeweiligen Patientenverzeichnisses gespeichert. Hierdurch ergibt sich eine drastische Reduzierung der Datenbankgröße, so dass Sicherungen kleiner sind und schneller angelegt werden.
* Das Neuanlegen und die Anzeige der Vorschaubilder der jeweiligen Ansichten wurde optimiert.
* Tastenkürzel
  + Um den in Windows-Umgebungen üblichen Tastenkürzel mehr zu entsprechen, wurden die Tastenkürzel Fernröntgen `F10` und DVT `F11` entfernt und sind jetzt über `Strg + F10` bzw. `Strg + F11` zu erreichen.
  + Geändert wurden außerdem
    * Historie – war `F8`, jetzt `Strg + F8`.
    * Suche – war `F9`, jetzt `Strg + F9`.
  + Die Taste `F11` wird jetzt ähnlich den meisten Browsern für den Wechsel zwischen Fenster und Vollbildansicht mit Entfernung der Titelleiste verwendet.
* Weitere kleinere Fehler wurden behoben.

# 10.2.104
* SIUCOM wird jetzt korrekt unterstützt.
* Fehlerhafte .bmp Bitmapdateien führen nicht länger zu einem Fehler im Programm.
* Ein Fehler der SLIDA Schnittstelle wurde behoben.
* Ein Fehler der TWAIN Schnittstelle bezüglich Videoaufnahmen wurde behoben.
* Weitere kleinere Fehler wurden behoben.

# 10.2.103
* Die `VDDS_MMI.ini` wird wieder korrekt aktualisiert.
* Befundübergaben mit Implantat und Krone werden jetzt korrekt übernommen.
* Im Röntgenkontrollbuch kann jetzt die Patientennummer auf Wunsch angezeigt und gedruckt werden.

# 10.2.102
* Das Schließen der Anwendung, während Serien bearbeitet werden, führt nicht mehr zu einem Absturz.
* Die Überprüfung, ob eine Datenbank migriert werden kann, wird jetzt noch vor der Lizenzüberprüfung durchgeführt.
* Ein Fehler wurde behoben, durch den der Brennvorgang nicht funktionierte, wenn noch kein anderweitiger Exportvorgang durchgeführt wurde.
* Ein Fehler wurde behoben, durch den das Sortieren der Patientenliste zu einem Absturz führte, wenn die Patientennummer mehr als 18 Zeichen hatte.
* Sicherungsaufgaben werden nun auch korrekt ausgeführt, wenn das System anstelle eines Neustarts aus dem Ruhemodus zurückkehrt.

# 10.2.101
* Die geplanten Sicherungsaufgaben werden nun auch nach einem Neustart des Servers korrekt ausgeführt.
* Die Überprüfung, ob eine Datenbank migriert werden kann, funktioniert nun wie vorgesehen.
* Die Ausgaben während der Migration wurden optimiert.
* Weitere kleinere Fehler wurden behoben.

# 10.2.100
* Bei der Daten-Migration aus der alten byzz-Software wurden kleinere Fehler beseitigt.
* Hinweise betreffend dem Zugriff auf Netzlaufwerke (UNC) wurden im `Server Konfigurator` eingefügt.
* Beim x-on Scan werden die Standard-Werte richtig gesetzt.
* Der Standard-Pfad zum Ez3D-i wird korrekt eingetragen.
* Die Bildübergabe von Röntgen-Aufnahmen zwischen Röntgen-Scanner und byzz nxt wurde überarbeitet.

# 10.2.99 - November 2019
* Ein Fehler wurde behoben, durch den beim Drucken die zuschaltbaren Textinformationen wie beim Export in die Bilder gezeichnet wurden.
* `Gendex VisualiX eHD` Sensoren werden jetzt unterstützt.
* Weitere kleinere Fehler wurden behoben.

# 10.2.98
* Aufnahmen, die über Aufnahmeaufträge erstellt werden, übernehmen jetzt anstatt des angemeldeten den ausführenden Arzt des Auftrages.
* `byzz Constancy`: Ist ein Benutzer der Gruppe Benutzer angemeldet, wird Konstanzaufnahmen jetzt anstatt des angemeldeten Benutzers immer ein Benutzer der Gruppe Arzt zugewiesen.

# 10.2.97
* `Server Konfigurator` - Wartung: Es können jetzt beliebig viele Sicherungsverzeichnisse angegeben und über einen Alias in `byzz Maintenance` zur Verfügung gestellt werden. Sicherungen können bei Bedarf somit wieder in verschiedenen Speicherorten abgelegt werden.
* `byzz Maintenance`:
  + Die Ablage der Sicherung wird jetzt über die Angabe eines Speicherortes (= ein Alias für ein Verzeichnis) definiert.
  + Sicherungen als auch die Wiederherstellung werden jetzt auch nach Speicherorten getrennt.
* Weitere kleinere Fehler wurden behoben.

# 10.2.96
* Im Login Dialog wird die Darstellung von zu langen Namen jetzt begrenzt.
* Geöffnete Bildparameter werden jetzt nicht mehr bei jedem Ansichtswechsel geschlossen, stattdessen bleiben diese geöffnet, sofern es sich bei der neuen Ansicht ebenfalls um eine Bildansicht handelt.
* Im Vollbildmodus konnte es vorkommen, dass das Fenster an den Rändern etwas abgeschnitten war – dies wurde behoben.
* `byzz Constancy`: Die Zeiteinheiten im Hauptfenster werden jetzt wieder korrekt dargestellt.
* Weitere kleinere Fehler wurden behoben.

# 10.2.95
* TransCrypt: Ein Fehler wurde behoben, durch den bestimmte Modell- und Dokumentendaten nicht versendet oder empfangen werden konnten.
* VDDS
  + Ein Fehler wurde behoben, durch den die `Control Center` Ansicht nicht aktualisiert wurde, nachdem ein neuer Patient übertragen wurde.
  + Ein Fehler wurde behoben, durch den ein Bild nicht angezeigt wurde.
  + Ein Fehler wurde behoben, durch den eine falsche Patientennummer angezeigt wurde.
* Ein Fehler wurde behoben, durch den die Konstanzprüfung Erinnerungseinstellung um einen Tag versetzt war.
* Waren noch keine Elemente im Katalog vorhanden, wurden falsche Wurzelknoten angezeigt – dies wurde behoben.
* Weitere kleinere Fehler wurden behoben.

# 10.2.94
* Der Aufnahmebestätigungsdialog kann jetzt in den Admin-Einstellungen deaktiviert werden.
* Geöffnete Bilder können jetzt in die Zwischenablage kopiert werden.
* Ein Fehler wurde behoben, der Dokumente immer mit einer Größe von 1KB anzeigte, wenn der Client nicht in derselben Domäne war, wie der Server.
* `byzz Constancy`
  + Uraufnahmen können unmittelbar nach der Erstellung wieder korrekt bearbeitet werden.
  + Ein Fehler beim Kopieren einer Aufnahme der zur Unbedienbarkeit der Oberfläche führte wurde behoben.
  + Der Druckdialog zum Drucken der Konstanzliste wurde überarbeitet.
  + Ein Abbruch des Login Vorgangs führt jetzt nicht mehr zum Absturz.
* TransCrypt Benachrichtigungen funktionieren wieder wie vorgesehen.
* Die Implantatliste der Bildansicht wird jetzt nach erfolgter Bearbeitung korrekt aktualisiert.
* Die Lupenfunktion der Hauptansicht funktioniert jetzt auch mit ungewöhnlichen Monitorkonstellationen und Bildschirmskalierungen.
* Drucken:
  + Für die Textoptionen kann jetzt ein Schriftgrad (klein, mittel, groß) gewählt werden.
  + In der Kopfzeile wird jetzt die Praxisadresse angezeigt, sofern diese hinterlegt ist. Anderenfalls wird die Adresse aus den Lizenzdaten genommen, sofern auch diese hinterlegt ist.
* Wenn das Programm lief und über eine Remotedesktopverbindung zugegriffen oder Bildschirmkonfigurationen (z.B. Ändern der Auflösung) vorgenommen wurden, konnte ein Fehler der Oberfläche zum Absturz führen – dies wurde behoben.
* Weitere kleinere Fehler wurden behoben.

# 10.2.93
* In der Bildansicht wurde links oben eine Schaltfläche hinzugefügt, die das Bild in die Ursprungsposition zoomen lässt, ohne dass der Zoommonitor geöffnet werden muss.
* Dokumentenansicht: Bei Doppelklick auf Bilder, Videos und Modelle wird jetzt der interne Viewer (ohne Zoomfunktion) geöffnet.
* Eine Schaltfläche für das `Control Center` wurde in der Werkzeugleiste der Hauptansicht hinzugefügt.
* Röntgenkontrollbuch:
  + Die Patientennummer kann jetzt optional hinzugeschaltet werden.
  + Beim Drucken wird jetzt die aktuelle Spaltensortierung beachtet.
* DVT Daten ohne entsprechende Datei-Endung werden jetzt korrekt importiert und korrigiert.
* Im Login-Dialog wird jetzt zusätzlich hinter jedem Namen die Benutzergruppe angezeigt.
* Weitere kleinere Fehler wurden behoben.

# 10.2.92
* Es wurden einige Datei-Zugriffsprobleme bei außerhalb von Domänen befindlichen Rechnern behoben.
* Dokumente: Umbenennen funktioniert jetzt wieder korrekt.
* Brennen: Ein Fehler bei der Erstellung von Abbildern im Dateisystem wurde behoben.
* Die Patientenliste wird jetzt natürlicher sortiert, so dass insbesondere die Sortierung nach Nummer ein besseres Ergebnis liefert.
* In der Patientenmaske wurde ein Fehler behoben, der in manchen Fällend verhinderte, dass die korrekte Praxis bzw. der korrekte Behandler gesetzt wird.
* Aktualisierung des Setups
  + Installation und Update: Falls vorhanden werden jetzt alle Datenbankverbindungen beachtet und alle zugreifbaren Datenbanken aktualisiert. Hierbei findet eine Validierung statt, die online überprüft, ob ein Wartungsvertrag vorliegt oder nicht. Falls dies nicht der Fall ist oder keine Internetverbindung möglich ist, muss für jede zu aktualisierende Datenbank (außer Demo Datenbanken) ein Aktualisierungscode eingegeben werden. Für die zur jeweiligen Datenbank zugehörige Postgres Administrationsdatenbank kann jetzt bei Bedarf das Passwort angegeben werden.
  + Deinstallation: Anmeldeinformationen für den Server Dienst werden jetzt korrekt aus dem System entfernt.
* `byzz Constancy`
  + Ein Fehler wurde behoben durch den Abweichungen zwischen Aufnahme und Zulassungsaufnahme trotzdem als gültig angenommen wurden.
  + Eine nachträgliche Gerätetypänderung ist jetzt nach Eingabe des Kennworts möglich.
* Erinnerungen zur Konstanzprüfung für inaktive Einrichtungen werden nicht länger angezeigt.
* Die Abschaltung der automatischen Drehung für Scanner funktioniert jetzt korrekt.
* Notizen: Der Cursor zur Texteingabe funktioniert jetzt korrekt.
* Export: Falls aus irgendwelchen Gründen Dateien nicht korrekt gelesen werden können, wird bereits der Start des Exportvorganges mit einer Meldung abgebrochen.
* Drucken: Es wird jetzt eine Schaltfläche angeboten über den Systemdialog zu drucken, der weitere Einstellungen erlaubt.
* Metadaten: In den Einstellungen können jetzt beliebige Schlüsselwortlisten für die Rechtfertigende Indikation verwendet werden. Ist keine Liste hierfür gesetzt, ist eine Schaltfläche sichtbar, die das Laden einer mitgelieferten Vorlage erlaubt.
* Weitere kleinere Fehler wurden behoben.

# 10.2.91
`Umstellung auf Client-Server Architektur`
* Umstellung der Softwarearchitektur
  + byzz nxt Server arbeiten jetzt als Hintergrunddienst mit alleinigem Zugriff auf die Datenbank und dienen als zentrale Verbindungsstelle aller Clients.
  + byzz nxt Clients verbinden sich nur noch mit dem Server Dienst und benötigen nicht länger Kenntnis der Datenbank.
  + Bei Neuinstallationen wird PostgreSQL in einer aktuellen Version verwendet.
  + Neues Konfigurationstool: `byzz nxt Server Konfigurator`
    * Serverseitige administrative Aufgaben wie Server Adresse und Port, Freigabe im Netzwerk, Datenbankverwaltung sowie die Festlegung des Sicherungsverzeichnisses werden hier durchgeführt. Zum Starten des Programms werden gehobene Rechte benötigt.
  + `byzz Maintenance`
    * Durch die Bereitstellung des Konfigurationstools entfällt die Angabe des Sicherungsverzeichnisses.
    * Für die Wiederherstellung werden jetzt alle gefundenen bisherigen Sicherungen in einer Liste angeboten.
* Im Zuge der Architekturumstellung wurden viele Oberflächenaktualisierungen und -anpassungen vorgenommen. Auf manchen Dialogen (z.B. Export) befinden sich daher Schaltflächen möglicherweise an einer anderen Position.
* Fensterpositionen und -größen beachten jetzt auch Monitorkonfigurationen mit unkonventionellen Auflösungen und Skalierungen.
* Es können jetzt Aufnahmeaufträge angelegt und an andere Arbeitsstationen gesendet werden. Genauere Informationen hierzu finden Sie im Handbuch.
* Administratoren können jetzt im `Control Center` eine Vorlage erstellen, die von jedem Benutzer verwendet werden kann.
* Auf Multimonitorsystemen kann jetzt für die Funktionen Bilder vergleichen, Lichttisch und Testbild der Zielmonitor angegeben werden.
* Die geöffnete Patientenschnellauswahl zeigt jetzt beim Überfahren mit der Maus dieselben Informationen, wie in der Patientenliste.
* `byzz Constancy`: Ein Fehler wurde behoben, durch den beim Drucken der Konstanzliste der Monat als nicht bestanden markiert wurde, obwohl die Aufnahmen als bestanden gekennzeichnet waren.
* x-on Scan Einstellungen: Es wurde eine Auswahl der Sensorauflösung zwischen 600 und 1200 DPI bereitgestellt.
* Änderungen der Logout Einstelllungen werden jetzt ohne Neustart übernommen.
* Export:
  + Die interne Verarbeitung wurde überarbeitet, so dass deutlich weniger Speicherplatz der C-Platte benötigt wird.
  + Zip Optionen werden jetzt für alle Export Typen (außer TransCrypt) angeboten. Als Passwort kann das Geburtsdatum des Patienten gewählt oder ein eigenes angegeben werden. Eigene Passwörter werden dabei auf Gültigkeit überprüft.
  + Jeder Export Typ verwendet jetzt seine eigenen Einstellungen. Beim Wechsel des Export Typs werden somit die zuletzt gemachten Optionen für diesen Typ gesetzt.
* Ein Absturz wurden behoben, der auftrat, wenn versucht wurde Dokumente zu öffnen, die im System keiner Anwendung zugeordnet werden.
* Ein Absturz wurde behoben, der auftrat, wenn versucht wurde auf Dateien zuzugreifen, auf die nicht länger zugegriffen werden darf (z.B. durch geänderte Netzwerkeinstellungen oder versehentlich geänderte Zugriffsrechte des Datenverzeichnisses auf dem Server).
* Weitere kleinere Fehler wurden behoben.

# 10.2.90
* Das Importverhalten für dentaleyepad wurde angepasst, so dass auch Bilder importiert werden, die zwar einer Ansicht, nicht jedoch einem Template zugeordnet werden können.

# 10.2.89 - Januar 2019
* Die Testbilderdarstellung innerhalb des Hauptfensters funktioniert wieder.
* Werden über den Dürr Scanner mehr Bilder geliefert als ursprünglich angefordert, werden diese nicht mehr verworfen, sondern mit den Einstellungen des letzten Bildes gespeichert.
* dentaleyepad wird jetzt unterstützt. Es kann jetzt innerhalb einer Serienansicht als Gerät ausgewählt und zur Live-Aufnahme verwendet werden. Weiterhin wurde ein Importdialog bereitgestellt, der den Import auch außerhalb der Serienaufnahme erlaubt.
* Weitere kleinere Fehler wurden behoben.

# 10.2.88 - Dezember 2018
* Die neue Funktionalität dentflow wurde eingefügt. Dieser geführte Workflow ermöglicht den verschlüsselten online-Datenaustausch von Modell- und Freecordervermessungsdaten zwischen Kunden und einem Labor.
* Röntgenkontrollbuch:
  + Die Spalte Ort zeigt wieder die Bezeichnungen DVT, OPG, Fernröntgen und Bissflügel an.
  + Patientenbilder einer anderen Praxis werden nicht mehr angezeigt.
* VDDS: Ein Fehler wurde behoben, bei dem jedes Mal eine Warnmeldung erschien, wenn der Behandler nicht mit übertragen wurde.
* Höhe und Breite von Kamerabildern werden jetzt in den Eigenschaften angezeigt.
* Die absolute Größe von Bildern (jedoch nicht bei DVTs) kann jetzt über das Systemmenü (über das Icon der linken oberen Ecke) des geöffneten Bildfensters zurückgesetzt werden.
* Bilder aus dem alten byzz können nach der Migration wieder an die PVS übertragen werden.
* Die Suche nach Dokumenten brachte trotz vorhandener Dokumente kein Ergebnis – dies wurde behoben.
* Weitere kleinere Fehler wurden behoben.

# 10.2.87 - Oktober 2018
* Zwei Fehler beim Verwenden von Großbuchstaben in Datenbanknamen wurden behoben.
* Ein neues Gerät (PaX-i Plus) wurde hinzugefügt.
* Das neu hinzugefügte TransCrypt Modul bietet die Möglichkeit zum verschlüsselten Datenaustausch. Für diesen Vorgang wird eine Registrierung bei www.securesend.de benötigt. Beachten Sie bitte außerdem, dass Sie hierfür auch Ihre byzz nxt Lizenz aktualisieren müssen, um diese Funktionalität freizuschalten.
* Export-Brennen: Nach dem Erstellen einer ISO Datei konnten keine weiteren mehr erstellt werden – dies wurde behoben.
* Weitere kleinere Fehler wurden behoben.

# 10.2.86
* Fernwartung: Es wird jetzt eine englischsprachige Variante von TeamViewer mitgeliefert, die bei anderen Spracheinstellungen als deutsch gestartet wird.
* Weitere kleinere Fehler wurden behoben.

# 10.2.85
* VDDS: Das Geburtsdatum übergebener Patienten wird jetzt geprüft. Liegt das Datum vor dem 01.01.1900 oder in der Zukunft wird eine Meldung ausgegeben, die Daten zuerst zu korrigieren.
* Konstanzaufnahmen erscheinen jetzt nicht mehr im Röntgenkontrollbuch.
* Ein Fehler beim Erstellen von .iso Dateien wurde behoben.
* Annotationen: Es wurden Optimierungen bei der Darstellung von Pfeilspitzen und Schriften vorgenommen.
* Es wurden mehrere kleine Fehler im Zusammenhang mit Aufnahmen über die c-on nxt Kamera behoben.
* Ein Fehler bezüglich der Belichtungszeit wurde behoben.
* Ein Fehler während der Migration bezüglich der Anzahl von PayPerUse Aufnahmen wurde behoben.
* Erinnerung zur Konstanzprüfung:
  + Inaktive Röntgeneinrichtungen werden jetzt nicht mehr beachtet.
  + In manchen Fällen wurde ein falsches Datum angezeigt – dies wurde behoben.
* Optionen:
  + Praxisverwaltung:
    * Angemeldete Benutzer können ihre Benutzergruppe jetzt nicht mehr ändern.
    * Es stehen jetzt Felder für die Adress- und Kontaktdateneingabe von Praxen zur Verfügung.
  + Allgemein:
    * Es wurde ein Schalter eingebaut, der in der Patientenansicht einen Button zur Erstellung und Anzeige eines QR-Codes für die wichtigsten Patientendaten bereitstellt.
    * Es wurde ein Schalter eingebaut, der das Verstecken von Patientennamen in den Hauptfenstern ermöglicht.
  + Buttons der pa-on Ansicht können jetzt ausgeblendet werden (auch wenn nicht mehr sichtbar, bleibt die 01-Ansicht derzeit die Standardansicht).
* Ein Fehler verursachte eine zusätzliche Speicherung von Dokumenten in der Datenbank – dies wurde behoben.
* `byzz Maintenance`: Ein Fehler beim Wiederherstellen von Datenbanken deren Name Großbuchstaben enthielt wurde behoben.
* Suche:
  + Suchvorgänge erfordern jetzt immer mindestens ein Kriterium.
  + Werden mehr als 250 Bilder gefunden, werden nur die ersten 250 Ergebnisse angezeigt.
  + Suchvorgänge beziehen jetzt nicht mehr Ergebnisse aus Katalogen mit ein.
* Weitere kleine Fehler wurden behoben.

# 10.2.83
* Bildüberlagerung: Zusätzlich zur Möglichkeit per Doppelklick (links – Position; rechts – Skalierung) die Transformation zurückzusetzen, wurde ein Zurücksetzen-Button eingefügt.
* Ein Fehler wurde behoben, der beim Öffnen mehrerer Bilder gleichzeitig einige der Bilder in falscher Größe anzeigte.
`byzz Constancy`: Ein Fehler beim Ändern von Helligkeit und Kontrast wurde behoben.
* Aufnahmeparameter: Nach Eingabe eines Wertes öffnet sich das Eingabefenster des nächsten Parameters (dies gilt nicht für das DAP).
* Aufnahmebestätigungsfenster: Ein Tooltip erscheint jetzt, wenn sich der Mauszeiger über dem OK-Button befindet und dieser deaktiviert ist.
* Ein Fehler wurde behoben, der aus dem alten byzz migrierte Bilder verzerrt darstellte.
* Weitere kleinere Fehler wurden behoben.

# 10.2.82
* VDDS: Gleiche Patienten aus verschiedenen Praxen können jetzt übergeben werden.
* InfoDots können jetzt auch ohne Zahnbezug angelegt werden.
* Mehrere kleinere Fehler wurden behoben.

# 10.2.81
* Dokumente:
  + Ein Fehler beim Verschieben von Verzeichnissen wurde behoben.
  + Das Kontextmenü über die rechte Maustaste wird jetzt auch in der Kachelansicht angezeigt.
  + Umbenennen funktioniert jetzt auch in der Kachelansicht.
  + Aus Sicherheitsgründen kann das Anlegen, Umbenennen, Löschen und Verschieben von Ordnern nur noch von einem Administrator vorgenommen werden.
  + Die Dokumentenansichten unterstützen jetzt Mehrfachauswahl. Jedoch steht derzeit noch kein Auswahlrahmen zur Verfügung und wird in einer der nächsten Versionen bereitgestellt. Vorläufig können mehrere Elemente an- oder abgewählt werden, indem die Strg-Taste beim Linksklick verwendet wird.
  + Über Geräteeinstellungen-Dokumente-Twain stehen jetzt Optionen zur PDF Erstellung zur Verfügung, so dass bereits beim Einscannen einzelner oder mehrerer Bilder PDF-Dokumente erstellt werden können.
  + Sofern es sich ausschließlich um Bilder und PDF Dokumente handelt, können alle aktuell ausgewählten Elemente nach Eingabe eines Namens für die PDF Datei zu einem PDF Dokument zusammengefasst werden. Die Reihenfolge der Seiten entspricht hierbei der Reihenfolge der Auswahl der Dokumente. Das neue PDF Dokument wird unter folgenden Gesichtspunkten erstellt:
    * Ein Bild entspricht einer Seite.
    * Die Seitengröße und –Ausrichtung entspricht der des Bildes.
    * PDF Dokumente werden entsprechend der Auswahlreihenfolge einge-fügt.
  + Drag & Drop zu externen Anwendungen funktioniert jetzt wie vorgesehen.
* Export-Per Email verschicken: Als Passwort kann jetzt auch der Nachname des Patienten verwendet werden.
* Optionen-Kleinröntgen: Röntgenparameter für Einrichtungen können jetzt voreingestellt werden.
* Weitere kleine Fehler wurden behoben.

# 10.2.80
`Änderungen hinsichtlich DSGVO`
* Zahnauswahl mit Hilfe des Zahnschemas: Da sich für eine nicht unerhebliche Anzahl an Personen die korrekte Benutzung der Zahnauswahl nicht vollständig erschloss, wurde diese folgendermaßen angepasst:
  + Zahngruppen (Bissflügel, Quadranten, etc.) stehen weiterhin für sich alleine, d.h. diese können keine Nebenzähne haben oder selbst als Nebenzähne fungieren.
  + Die Zahnauswahl per Drag and Drop (aufziehen eines Rechtecks) über die Zähne wurde beibehalten. Dabei wird wie bisher versucht, den Hauptzahn (mit Orange markiert) über den Mittelpunkt des Rechtecks zu ermitteln.
  + Ein Linksklick auf einen bereits markierten Nebenzahn macht diesen zum Hauptzahn und den bisher markierten Hauptzahn zu einem Nebenzahn.
  + Ein Linksklick auf einen nicht markierten Zahn entfernt jedwede bisherige Markierungen und setzt den angeklickten Zahn als Hauptzahn.
  + Ein Rechtsklick auf einen markierten Nebenzahn hebt die Markierung des Nebenzahnes auf.
  + Ein Rechtsklick auf einen nicht markierten Zahn setzt die Markierung als Nebenzahn.
* Änderungen hinsichtlich der kommenden `DSGVO`:
  + Da Administratoren jegliche Rechte haben, können ab sofort Benutzer der Benutzergruppe Administrator nicht mehr für den Standard Login verwendet werden. Ist dies der Fall, gilt folgendes:
    * Normaler Start: Der Standard Login wird zurückgesetzt und das Login Fenster erscheint.
    * Start über VDDS: Der Benutzer wird auf die Benutzergruppe Arzt heruntergestuft und das Programm startet normal. Handelt es sich hierbei um den Administrator (was normalerweise nie der Fall sein sollte), muss der Benutzer in der PVS angepasst werden, ansonsten wird das Fenster jedes Mal erscheinen und im Anschluss das Login Fenster angezeigt.
In allen Fällen wird zusätzlich ein Hinweis angezeigt.
* Einstellungen:
  + Admin: Die Option „Kleinröntgenaufnahmen benötigen Aufnahmeparameter“ wurde hinzugefügt. Ist diese aktiviert, müssen nach der Aufnahme im Aufnahmebestätigungsfenster die Werte Spannung, Strom, Belichtungszeit sowie die Röntgeneinrichtung gesetzt sein, anderenfalls kann das Fenster nicht geschlossen werden (ein entsprechender Hinweis wird angezeigt, wenn versucht wird, das Fenster mit X zu schließen).
  + Export: Dateinamen können jetzt angepasst werden. Eine genaue Beschreibung der zur Verfügung stehenden Optionen finden Sie ebenfalls hier.
  + Allgemein: Logdateien können jetzt über den Button „Log Dateien exportieren“ als Zip-Datei exportiert werden.
  + Kamera - Live Import: Die Option „Nicht importierte Bilder nach Importvorgang löschen“ wurde hinzugefügt. Ist diese aktiviert werden nach dem Importvorgang alle angezeigten Elemente des Import-Fensters gelöscht, sofern diese nicht für den Import markiert wurden.
* FrameViewer: Wird während der Benutzung des FrameViewer-Tools die rechte Maustaste gedrückt, wird ein Auswahldialog angezeigt, der Optionen zum Speichern des gesamten Bildes inklusive der sichtbaren FrameViewer Elemente, oder lediglich des Inhalts des FrameViewers anbietet.
* Wurde byzz nxt während einer Serienbearbeitung geschlossen, kam es zu einem Absturz – dies wurde behoben.
* `byzz Maintenance`:
  + Die Wiederherstellung verwendet jetzt die aktuellen Standard-Verbindungseinstellungen und nicht mehr generell den Namen „byzz“ als Datenbank.
  + Zwei Fehler, die automatische Inkrementelle und vollständige Backups verhinderten wurden behoben.
* Die innerhalb von byzz nxt vorgenommenen Druckereinstellungen überschreiben jetzt nicht mehr die Windows-Druckereinstellungen des aktuellen Benutzers.
* Die Länderauswahl in der Patientenmaske zeigt die Länder jetzt korrekt an.
* 3D Datensätze werden jetzt korrekt von Ez3D-i geöffnet.
* Annotationen:
  + Annotationen bei gespiegelten OPGs werden jetzt korrekt in der Bildvorschau angezeigt.
  + Unter bestimmten Umständen arbeitete die Skalierung von Schriften nicht wie vorgesehen – dies wurde behoben.
* Patientenauswahl: Ein selten auftretender Fehler beim gleichzeitigen Doppelklicken der Maus und Drücken der Steuerungstaste wurde behoben.
* Werden Vorschaubilder nicht durch Aufziehen eines Rahmens sondern einzeln nacheinander markiert, wird jetzt bei Aktivierung des Bildvergleichs die Reihenfolge der Bilder beachtet.
* Bildparameter: Die Uhrzeit kann jetzt ebenfalls angepasst werden.
* Modelldaten: Wurden keinerlei Änderungen vorgenommen, wird das Vorschaubild nicht mehr neu erzeugt.
* Röntgenkontrollbuch: Die Option OPG/Fernröntgen wurde separiert in zwei einzelne Optionen.
* Die Möglichkeiten zum Im- und Export des Katalogs wurden hinzugefügt.
* Die Vorschaubildinformation zeigt jetzt bei DVT Aufnahmen unter FoV nicht mehr die Bild- sondern die Volumengröße an.
* Das „Relative Dichte“ Werkzeug arbeitet jetzt auch bei gedrehten Bildern korrekt.
* Das Kontextmenu der Bildbearbeitung wurde neu arrangiert und bietet jetzt ebenfalls die Möglichkeit die Arbeitsposition zu speichern.
* Weitere kleine Fehler wurden behoben.

# 10.2.78 - Februar 2018
* Eine neue Variante zum Anpassen der Programmoptik wurde implementiert. Hieraus ergibt sich ein einheitliches neues Design. Die Möglichkeit zur Anpassung durch den Benutzer wird zu einem späteren Zeitpunkt zur Verfügung gestellt.
* Die automatische Drehung bei Scannern ist jetzt standardmäßig ausgeschaltet.
* Mit der Log-Stufe „Ausführlich“ werden jetzt VDDS Log-Ausgaben detaillierter wiedergegeben.
* VDDS: Es wurde die Option „Nur Indikationszahn über VDDS senden“ hinzugefügt.
* Annotationen:
  + Messwerte werden jetzt sofort aktualisiert, wenn die absolute Größe geändert wird.
  + Messstrecken werden jetzt hervorgehoben, wenn sich der Mauszeiger über einem bestimmten Streckenabschnitt in der Streckenabschnittsliste befindet.
  + InfoDots haben jetzt immer die korrekte Farbe.
  + Das Tool „Freie Drehung“ kann jetzt wieder aktiviert werden.
  + Das Tool „Relative Dichte“ kann jetzt wieder aktiviert werden.

# 10.2.77
* Zwei Fehler bezüglich des Stoppens und Abbrechens von Aufnahmen mit x-on nxt Sensoren wurde behoben.
* `Control Center`:
  + Die Vorschaubilder zeigen jetzt auch Annotationen.
  + Änderungen werden jetzt nach dem Schließen der Bildansicht sofort dargestellt.
* Mehrere kleine Probleme im Zusammenhang mit Annotationen und Schriften wurden behoben.
* Bilder können jetzt auf Wunsch ebenfalls mit Annotationen ausgedruckt werden.
* Ein Fokusproblem beim Schließen der Bildansicht wurde behoben.
* Ein VDDS-Login Problem im Zusammenhang mit einem neuen Behandler wurde behoben.

# 10.2.76
* Weitere kleine Fehler bezüglich Morita Geräten wurden behoben.
* In sehr seltenen Fällen, in denen auf einem Server bereits eine Zwischenversion von Postgres installiert war, wurde die Postgres Installation nicht korrekt erkannt – dies wurde behoben.
* `byzz Maintenance`: Sicherungsaufgaben können jetzt wieder erstellt werden.
* Das FrameViewer Tool enthält jetzt eine schematische Visualisierung (Fortschrittsbalken) der Bukkal-Lingual Position des aktuell sichtbaren Bildes.
* Ein Aktualisierungsproblem mit Thumbnails von neu aufgenommen Bilder wurde behoben.

# 10.2.75
* LiveVideo Vorschaubilder werden im `Control Center` wieder korrekt angezeigt.
* Bild-Ansicht und Annotationen:
  + Ein Fehler im Zusammenhang mit einer leeren Implantat Liste wurde behoben.
  + Annotations-Buttons werden jetzt deaktiviert, wenn die Annotations Anzeige ausgeschaltet wird.
  + Bilder werden jetzt nicht mehr mit gehaltener linker Maustaste verschoben – es muss jetzt zusätzlich die Steuerungstaste gehalten werden.
  + Mit gedrückter linker Maustaste wird jetzt eine Lasso-Funktion aktiviert, mit der mehrere Annotationen ausgewählt werden können. Hiermit ausgewählte Annotationen können nur gelöscht werden. Zum Aktivieren muss weiterhin jede Annotation einzeln angeklickt werden.
  + Es kann jetzt nicht mehr über die maximale Bildgröße hinaus rausgezoomt werden. Derzeitig gibt es hier noch ein paar Unschönheiten im Zusammenhang mit Änderungen der Fenstergröße. Falls das Bild aus dem Zoombereich verschwindet oder anderweitige Probleme auftreten, kann das Bild über den Zoommonitor und dem dortigen „Home“-Button (dicker Pfeil nach oben) wieder in den sichtbaren Bereich geholt werden.
* Die FrameViewer Funktion wurde überarbeitet.
* Geräteeinstellungen-Kamera-Video: Die Einstellungen werden jetzt beim Betreten der jeweiligen Kameraansicht korrekt aktualisiert.
* In der Kameraansicht wird jetzt gespeichert, welche Kamera zuletzt verwendet wurde.
* Das automatische Ausloggen wird nur noch initiiert, wenn ausschließlich das Hauptfenster und keine weiteren Fenster geöffnet sind.
* PayPerUse: Es wurden weiterhin Warnmeldungen mehr ausgegeben, wenn der Unlimited Status erreicht wurde – dies wurde behoben.
* Kopiervorgänge (von Bilddaten) über Steuerung-C aus Fremdprogrammen und Einfügen ins byzz zeigte leere Vorschaubilder an – dies wurde behoben.
* Um den Vorgang zu verdeutlichen erscheint die Hinweismeldung beim Öffnen von Patienten auf einem farblich abgesetzten Hintergrund.
* Veraltete Setup-Dateien die möglicherweise im Server-byzzSetup Ordner verblieben sind, führen nicht mehr zu einem Zustand, in dem byzz nicht mehr gestartet werden kann.
* Die Anzeige und Speicherung des Pfades zur VCapture Software funktioniert jetzt richtig.
* Drag & Drop in den Katalog funktioniert jetzt wieder korrekt.
* Der VDDS-Import kann jetzt bei geladenem Patienten aus jeder Ansicht heraus gestartet werden.
* Ein Fehler im Zusammenhang mit Morita-Geräten wurde behoben.
* Weitere kleinere Fehler wurden behoben.

# 10.2.74
* Es wurden leichte Performanceoptimierungen in den Bildansichten und im `Control Center` vorgenommen.
* Einige Controls wurden überarbeitet.
* Mit als Bildtyp Fernröntgen markierte Bilder werden jetzt bei der Migration korrekt übernommen.
* Das Laden von Bildern ist jetzt vorerst auf eine Bildgröße von maximal 32 Megapixeln beschränkt (entspricht maximalen Auflösungen von z.B. 7000 * 4793 oder 6000 * 5592). Beim Versuch größere Bilder zu importieren, wird ein entsprechender Hinweis angezeigt.
* Benutzer können sich jetzt ausloggen (`Datei → Ausloggen`). Zusätzlich wurde in den Admin Einstellungen die Möglichkeit hinzugefügt, dass das Programm bei längerer Untätigkeit den aktuellen Benutzer automatisch ausloggt (nach einer bis max. 720 Minuten).
* Es wurde ein Informationssystem eingebaut, dass in der Statusleiste Meldungen von byzz nxt einsehbar macht (erscheint als „i“ in der Statusleiste). Es wird hierbei in permanente und löschbare Meldungen unterschieden, wobei die Anzahl der löschbaren Meldungen auf 10 beschränkt ist. Derzeit gibt es nur eine permanente Meldung, wenn in einer Ansicht versteckte Bilder existieren. Löschbare Meldungen sind Beispielsweise Informationen, dass Bilder kopiert, verschoben, gelöscht oder importiert wurden. Diese Meldungen sind derzeit sehr einfach gehalten und werden zu einem späteren Zeitpunkt präzisiert.
* Es wurden Abnahme Protokolle für Vatech Geräte hinzugefügt. Diese sind aus dem Programm heraus aufrufbar (`Hilfe → Protokolle → Abnahme xxx`).
* Der Start des Scanvorgangs aus der Dokumentenansicht funktioniert jetzt wieder korrekt.
* Die Übernahme der Lizenzen bei Migrationsstart funktioniert jetzt wieder korrekt.
* Implantatgrößen können jetzt mit der Maus verändert werden.
* Ist beim Import die externe Speicherung aktiviert, wird jetzt überprüft, ob der Speicherpfad korrekt gesetzt ist.
* Neue DVTs werden in der Ansicht nicht mehr hinter bereits vorhandenen platziert.
* Die Sortierung der Patientenliste wird jetzt korrekt gespeichert.
* Brennen in byzz nxt 3D führte in einigen Fällen zu einem Absturz, wenn die Option „Auswerfen nach dem Brennen“ aktiviert war – dies wurde behoben.
* Ein Fehler beim Aktivieren des Scanvorgangs in der Dokumentenansicht wurde behoben.
* Es wird jetzt eine Option zum Drehen von x-on Scan Aufnahmen angeboten.
* Schrift- und Liniengrößen von Messungen werden jetzt richtig skaliert.
* `byzz Constancy`: Aufnahmeparameter werden jetzt auch für Konstanzaufnahmen angezeigt.
* Alle Zähne inklusive Bissflügel (nicht nur der Hauptzahn) werden jetzt per VDDS übergeben.
* Die Datenpfade für neue Vatech Geräte wurden aktualisiert.

# 10.2.73
* Der Druckvorgang für die Patientenstatistik wurde überarbeitet.
* Der Ausdruck des Röntgenkontrollbuches enthält jetzt nicht mehr die Spalten Testblock, behandelnder Arzt und beauftragender Arzt.
* Die Anzeige der Nachkommastellen in den Aufnahmeparametern wurde überarbeitet.
* MultiFrame Bilder haben jetzt dasselbe Icon Overlay wie MultiFile Bilder.
* Die x-on Scan Treiber wurden aktualisiert.
* In den Geräteeinstellungen wurde vielen Geräten die Option zur Durchführung der Konstanzprüfung hinzugefügt.

# 10.2.72
* Der Druckvorgang für das Röntgenkontrollbuch und die Patientenliste wurde überarbeitet.
* MultiFrame Bilder beginnen über den FrameViewer jetzt mit einem Bild aus der Mitte der Bildserie.
* Es wurde eine konfigurierbare Erinnerungsfunktion für die Konstanzprüfung eingebaut.
* Weitere kleinere Fehler wurden behoben.

# 10.2.71
* VDDS:
  + Ein Fehler bei der Patientenübergabe wurde behoben.
  + Der Absturz bei der Bildübergabe, wenn ein Bild nicht vorhanden ist, wurde behoben.
* Der Kaufdatumstext im PayPerUse Protokoll wurde korrigiert.

# 10.2.70
* MultiFrame Bilder können jetzt aufgenommen und importiert werden.
* Ein Fehler bei der Anzeige und Bearbeitung der Notizen wurde behoben.

# 10.2.69
* Alle Hauptansichten außer Kleinröntgen erlauben jetzt das Verschieben von Vorschaubildern über den unteren Rand hinaus.
* Neu importierte oder aufgenommene Bilder werden beim Einfügen in die Ansicht speziell markiert, so dass diese jetzt besser zu identifizieren sind. Diese Markierung wird mit der ersten Selektionsänderung am jeweiligen Vorschaubild oder bei einem Ansichtswechsel wieder aufgehoben.
* MultiFrame Bilder werden jetzt unterstützt. Gleichzeitig wurde für diese und auch MultiSlice Bilder die Möglichkeit eingeführt über das Tool „Frame Viewer“ in einem mit der Maus verschiebbaren Bereich über die anderen Schichten zu scrollen.
* Das Neueinfügen von Bildern in Ansichten wurde überarbeitet.
* Es wird jetzt auch ein Hinweis angezeigt, wenn Dokumente und Modelldateien nicht gefunden werden können.
* Einige Fehler der Milchzahnansicht wurden behoben.
* Ein Exportfehler in `byzz Constancy` wurde behoben.
* Ein Anzeigefehler in den VDDS-Optionen wurde behoben.
* Ein kleinerer Fehler in den DVT-Optionen wurde behoben.

# 10.2.68
* Ein Fehler beim Speichern von Kleinröntgenaufnahmen (Drehung um 90°) wurde behoben.
* Bissflügel zeigen im Aufnahmemodus jetzt ihren Index in der Reihenfolge der Aufnahmen an.

# 10.2.67
* `Control Center`
  + „Ansicht aktualisieren“ (F5) aktualisiert jetzt korrekt.
  + Ober- und Unterkiefer Platzierungen erscheinen jetzt in der richtigen Kachel.
* Ein Fehler der Trophy Implementierung wurde behoben.
* Morita wurde implementiert.
* Exportieren-Senden:
  + Ein Fehler in der Berechnung der Anzahl der zu verschickenden Dateien wurde behoben.
  + Verschicken an Partner erstellt jetzt immer eine zip-Datei.
* Die Patientenbildaufnahme in der Patientenmaske wurde wiederhergestellt. Mit Klick auf das Patientenbild, bzw. dessen Platzhalter wird die Aufnahme gestartet (Voraussetzung: In den Geräteeinstellungen-Video wurde bereits eine Kamera eingetragen).
* x-on nxt Treiber Dateien wurden neu signiert.
* Drucken aus der Bildansicht funktioniert jetzt wieder korrekt.
* Bei vielen Geräteeinstellungen wurde eine Option zum Verwenden der Bildausrichtung hinzugefügt.
* Brennvorgänge geben Statusmeldungen wieder korrekt aus.
* Gespeicherte Röntgenparameter werden jetzt bei Mehrfachaufnahmen korrekt gesetzt.
* Die erweiterte Suche sucht jetzt standardmäßig wieder als „Und“-Suche. Eine Option zum Abschalten wurde der Oberfläche hinzugefügt.
* Das Handbuch wurde aktualisiert.
* Die Hilfe wurde aktualisiert.

# 10.2.66
* Ein Absturz der erweiterten Suche bei Benutzung des Patientenkriteriums wurde behoben.
* Ein Fehler der im Zusammenhang mit einem Rechtsklick auf DVT Bildern auftrat wurde behoben.
* Das Kopieren von DVTs zu anderen Patienten kopiert jetzt auch nicht-Serien-Elemente korrekt.
* Ein Fehler bei der Datenübertragung im Zusammenhang mit Z1 wurde behoben.
* PayPerUse Einstellungen werden jetzt bei der Migration korrekt übernommen.
* pa-on Ansicht:
  + Die Konfiguration der Ansicht bietet unabhängig vom Hauptprogramm andere Sprachen als Auswahl an, jedoch zeigte eine Änderung nur bei den Sprachen Deutsch, Englisch und Englisch (USA) Wirkung. Dies wurde behoben (die Umstellung der Sprache zeigt nach wie vor jedoch keine Meldung und benötigt einen Neustart des Programms).
  + Ein Darstellungsfehler in verschiedenen Unteransichten wurde behoben.
* Dokumente können jetzt ebenfalls per VDDS übertragen werden.
* Die Hintergrund-Einstellungen der Historie arbeiten jetzt korrekt.
* Die `Control Center`-Einstellungen enthalten jetzt eine Option zur (De-)Aktivierung der exakten Bildzuweisung zu entsprechenden Zahn-Elementen.

# 10.2.65 - Juni 2017
* Das unmittelbare Einloggen nach einer Neuinstallation in den in der neuen Lizenz angelegten Benutzer konnte zu einem Absturz führen – dies wurde behoben (dieser Fehler betrifft nur die Versionen 10.2.62 und neuer).
* Das Fehlen der Standard Ausrichtung des Milchzahnes 75 wurde behoben.
* Ein Anzeigefehler in der PayPerUse Geräte-Lizenzierung wurde behoben.
* Die Anwendung des „Entsprenkeln“ Filters führt nicht mehr zu einem Absturz. Die Funktionsweise ist derzeitig jedoch für bestimmte Farbbilder noch fehlerhaft – dies wird zu einem späteren Zeitpunkt behoben.

# 10.2.64
* Ein Fehler beim Migrieren von Bildern, die den „Entsprenkeln“-Filter verwenden wurde behoben.
* Aufnahmen von Milchzähnen in den Quadranten 3 und 4 konnten einen Absturz verursachen. Dies wurde behoben.
* Ein Ansichten Fehler bei per VDDS übertragenen Patienten wurde behoben.
* Die Felder Anrede und Status in der Patientenansicht funktionieren wieder korrekt.

# 10.2.63
* Die Einheitenanzeige im Messfenster funktioniert jetzt korrekt.
* Ein Fehler beim Ändern der Hintergrund-Einstellungen der Ansichten wurde behoben.
* Vorschaubilder können unmittelbar nach dem Import wieder verschoben werden.

# 10.2.62
* Es wurde eine veraltete Kernkomponente gegen eine aktuelle ausgetauscht. Hierdurch ergeben sich u.a. auch einige optische Änderungen. Die Themes-Funktionalität wurde deswegen vorübergehend entfernt und wird zu einem späteren Zeitpunkt wieder hinzugefügt.
* Die Vorschaubildgrößen verhalten sich jetzt innerhalb einer Ansicht einheitlich und können über einen Regler in der Statusleiste am unteren Bildschirmrand in Echtzeit angepasst werden.
* Die Sichtbarkeit der folgenden Bereiche kann jetzt über das Ansichtmenü und die Buttons der Statusleiste geschalten werden: Menüleiste, Werkzeugleiste, Navigationsbe-reich auf der linken Seite.
* Exportdialog:
  + Größere Videodateien können jetzt gebrannt werden.
  + Die Option der Brenngeschwindigkeit wird jetzt automatisch (de-)aktiviert, je nachdem, ob sich ein Medium im Laufwerk befindet, eingelegt oder entfernt wird.
  + Der E-Mail Versand bietet jetzt die Option E-Mails als .zip Datei zu verschicken und diese mit einem Passwort zu versehen. Der Versand ist dabei standardmäßig auf 10 MB und maximal 10 Dateien pro Email limitiert. Dies kann über die Einstellungen im Reiter Export angepasst werden.
  + Es wurde eine weitere Option „Mit Cryptshare verschicken“ hinzugefügt.
  + Der Versand per E-Mail als auch mit Cryptshare bietet die Möglichkeit einen Partner auszuwählen, der über die Praxiseinstellungen (s.u.) definiert werden kann.
* Praxiseinstellungen:
  + Das Bearbeiten von Praxen und Benutzern entfernt nicht mehr die letzte Auswahl von Praxen und Benutzern.
  + Als Benutzer können jetzt auch Partner ausgewählt werden (und müssen auch wie jeder andere Benutzer erst Praxen zugewiesen werden). Partner werden im Exportdialog mit gewähltem E-Mail Versand als Zielpartner angeboten. Hierbei wird die in den Benutzer Einstellungen festgelegte E-Mail Adresse sowie das Passwort verwendet.
  + Das Bearbeiten von Praxen und Benutzern wurde in modale Dialoge ausgelagert.
* Setup:
  + Das Erscheinungsbild des Setups wurde überarbeitet.
  + Adobe Acrobat Reader kann jetzt am Ende des Setup-Vorgangs installiert werden, wenn dieser auf dem Zielsystem nicht gefunden wurde.
  + Die byzz Deinstallation bietet jetzt am Ende die Option zum Löschen aller Einstellungen. Dies betrifft jedoch nicht die mit `byzz Maintenance` gemachten Sicherungseinstellungen.
* Patientenmaske:
  + Der Darstellungsfehler des Kalenders wurde behoben.
  + Ein händisch eingegebenes Geburtsdatum kann jetzt nicht mehr weiter in der Vergangenheit als 01.01.1900 oder in der Zukunft liegen.
* Die Bildparameter können nur noch in bestimmten Ansichten angezeigt werden.
* `Control Center`
  + Die Speicherung der Beschreibung der Kacheln wurde überarbeitet. Änderungen in der Logik benötigen jetzt kein Zurücksetzen der Oberfläche mehr.
  + In den Einstellungen wurde ebenfalls der Punkt `Control Center` eingeführt. Hier werden alle möglichen Kacheln aufgelistet sowie die Möglichkeit bereitgestellt, Prozess-Kacheln zu erzeugen, die einen bestimmten Prozess überwachen und dessen Hauptfenster anzeigen. Hierzu kann einfach per Drag and Drop eine .exe Datei auf die Oberfläche gezogen und fallen gelassen werden (das zugehörige Programm muss dazu jedoch bereits laufen!). Zum jetzigen Zeitpunkt wird nur die Neuerzeugung angeboten. Eine Änderung ist nicht möglich, man kann jedoch erzeugte Prozess Kacheln löschen und neu anlegen. Weitere Optionen werden im Laufe der Zeit hinzugefügt.
  + Die Dokumente-Kachel zeigt jetzt Elemente an. Handelt es sich um darstellbare Bilder, werden diese angezeigt. Nicht darstellbare Dokumente werden mit einem Platzhaltersymbol angezeigt.
* Zahnschema:
  + Die Anzeige des Schemas für Kleinröntgenbilder wurde um Bissflügelbuttons erweitert.
  + Für Videobilder werden außerdem zusätzliche Auswahlbuttons für Quadranten, Kiefer sowie für En face und Smile angeboten.
  + Nachträgliche Zahnänderungen für Kleinröntgen und Kamera erfordern jetzt die Angabe eines Hauptzahnes (= Ortsbezeichnung). Dieser wird beim Setzen der Bissflügel-, Quadranten-, Kiefer-, Smile- und En face – Buttons automatisch gesetzt. Explizite Zahnzuweisungen erlauben beliebig viele Zähne und benötigen zusätzlich den Hauptzahn. Dieser wird hierbei mit Klick über die rechte Maustaste gesetzt.
* Um den Speicher etwas weniger zu belasten, werden die Vorschaubilder mit steigender Anzahl im Importdialog stufenweise in der Auflösung verringert.
* Die Serienübersicht erstellt jetzt beim ersten Aktivieren Vorschaubilder aller vorhandenen Serienansichten. Jedes weitere Aktivieren sollte danach deutlich schneller reagieren.
* Die Darstellungsoptionen für die Hintergründe der jeweiligen Ansichten wurden überarbeitet und funktionieren jetzt korrekt.
* Auf zweitem Bildschirm anzeigen („Duplikatfenster“):
  + Diese Funktionalität wurde überarbeitet und kann jetzt jedes geöffnete Bild abhängig von der Auswahl anzeigen. Außerdem kann der Katalog ebenfalls als Quellfenster verwendet werden.
  + Ist kein Bild geöffnet, wird die Hauptansicht angezeigt.
  + Wird die Maus auf dem Fenster an den oberen Bildschirmrand bewegt, erscheint ein Menü, das die folgenden Optionen anbietet:
  + Anzeigen einer Liste aller möglichen Quellfenster.
  + Vollbildmodus umschalten.
  + Fenster schließen.
  + Geöffnete Bilder können jetzt in der Werkzeugleiste mit einem weiteren Button „Auf zweitem Bildschirm anzeigen“ versehen werden (standardmäßig nicht gesetzt – muss erst über die Toolbareinstellung hinzugefügt werden). Mit Klick auf den Button wird das Duplikatfenster gestartet (sofern es nicht schon sichtbar ist) und das Bild angezeigt.
* Aufnahmeparameter werden jetzt pro Gerätetyp und Zahn gespeichert.
* Der Aufnahmebestätigungsdialog wurde überarbeitet und zeigt jetzt nicht nur die Bildparameter, sondern eine Liste aller gemachten Aufnahmen. Jede Aufnahme muss dabei zumindest einmal angeklickt worden sein, um die Aufnahme zu bestätigen. Ansonsten kann das Fenster nur mit X geschlossen werden (entspricht keiner Änderung).
* Bildvergleich:
  + Der Bildvergleich wird jetzt in einem extra Fenster angezeigt (bietet ansonsten jedoch noch keine weiteren Neuerungen – dies erfolgt zu einem späteren Zeitpunkt).
  + Es wurde zusätzlich eine weitere Variante des Vergleichs hinzugefügt. Im Vergleichsfenster können mehrere Bilder ausgewählt werden. Werden hierbei genau zwei Bilder ausgewählt, wird im Fenstermenü (erscheint, wenn sich die Maus im oberen Bereich des Fensters befindet) der Überlagerungsbutton aktiv. Mit Klick auf diesen wird der Überlagerungsmodus aktiviert, in welchem die Transparenz des oberen Bildes über einen Regler am rechten Bildschirmrand stufenlos angepasst werden kann. Zusätzlich kann auf der linken Seite jeweils ein Bild als aktiv ausgewählt werden. Das aktive Bild kann im Überlagerungsbereich des Fensters mit gedrückter linker Maustaste verschoben und mit dem Mausrad gezoomt werden. Ein Doppelklick mit linker Maustaste setzt die Verschiebung zurück. Ein Doppelklick mit rechter Maustaste setzt den Zoom zurück. Mit einem Klick auf den Vergleichsbutton im Fenstermenü kann wieder zum Bildvergleich gewechselt werden.
* Die Optik einiger Dialoge wurde angepasst.
* Es wurde eine kontextsensitive Hilfe implementiert. Je nachdem welches Fenster, bzw. welches Eingabefeld oder Bereich einer Ansicht fokussiert ist (d.h. mit dem Mauszeiger angeklickt wurde), erscheint mit Tastendruck auf F1 der korrespondierende Hilfe-Eintrag der Hilfedatei.
* Nicht unterstützte Sprachen werden in den Einstellungen nicht mehr angezeigt.
* Die Patientenmaske wird jetzt korrekt aktualisiert, wenn kein Patient geöffnet war und ein anderer Benutzer angemeldet wird.
* Escape schließt ein Bildfenster nicht mehr, wenn dieses nicht im Vollbildmodus ist. Stattdessen wurde diese Funktion so angepasst, dass Fenster im Vollbild bzw. maximiert nun zurück in den Fenstermodus wechseln.
* Dokumentenansicht:
  + Dokumente können jetzt ebenfalls zu anderen Patienten kopiert und verschoben werden.
  + Analog wie im `Control Center` werden auch hier in der Kachelansicht entsprechend dem Dateityp Vorschaubilder angezeigt.
  + Die Kachelansicht erlaubt jetzt ebenfalls die Größeneinstellung über den Slider in der Statusbar am unteren Bildschirmrand.
* `byzz Maintenance`, `byzz Migrator` und `byzz Constancy` zeigen jetzt einen Button, von dem aus der TeamViewer direkt gestartet werden kann.
* `byzz Constancy`:
  + Der Ausdruck der Konstanzliste enthält jetzt alle Werte.
  + Nicht mehr aktive Röntgeneinrichtungen können jetzt ausgeblendet werden.
* Das Röntgenkontrollbuch enthält jetzt einen Button zum Filtern auf Elemente mit leeren Einträgen, d.h. wenn entweder die Spannung, der Strom oder die Belichtungszeit 0 ist.
* Die Bildparameter für den Import enthalten in der Datumsauswahl jetzt ein Element für das heutige Datum.
* Drag & Drop funktioniert jetzt für neuere Microsoft Word Versionen.
* DICOM Bilder ohne Signatur werden jetzt importiert( z.B. Morita Aufnahmen)
* Weitere kleine Fehlerbehebungen.

# 10.2.42 - Januar 2017
* Dateinamen werden jetzt beim Brennen auf einen Datenträger korrekt benannt.
* Kopieren von bestimmten 16 Bit Bildern mit Strg+C und Strg+V in eine andere Ansicht funktionierte u.U. nicht – dies wurde behoben.
* Screenshots aus byzz 3D werden jetzt korrekt in byzz nxt gespeichert.
* Die manuelle Patientenerstellung erlaubt jetzt nur noch einen Datumsbereich vom 01.01.1900 bis zum aktuellen Datum.
* Wurde während des Server-Setups ein Datenpfad auf einem nicht zugreifbaren Laufwerk angegeben oder hat der aktuelle Benutzer nicht genügend Rechte, brach das Setup mit einer kryptischen Fehlermeldung ab. Diese Fehlermeldung wurde etwas erweitert und zeigt jetzt in der ersten Zeile eine Klartextmeldung an.
* Der Speicherverbrauch beim Drucken des Röntgenkontrollbuches wurde optimiert.
* Messungen:
  + Messungen die zu Referenzmessungen werden können akzeptieren kein Minus mehr in der Eingabe.
  + Messungen akzeptieren jetzt Punkt und Komma in der Eingabe.
* VDDS:
  + Verschiedene Praxen mit gleichen Patientennummern werden jetzt korrekt behandelt.
  + VDDS-Einstellungen:
    * Es kann jetzt optional angegeben werden, dass farbige Röntgenbilder als Analyseergebnis übergeben werden.
    * Es kann jetzt optional angegeben werden, dass DVT Serien nicht mehr übergeben werden.
  + Administrations-Einstellungen:
    * Es kann jetzt optional angegeben werden, dass beim Start über VDDS ein Standard-Login verwendet wird.

# 10.2.41 - Dezember 2016
`Ursprünglicher Release`
