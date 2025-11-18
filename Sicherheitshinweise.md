# Allgemein

Grundsätzlich sollte byzz, wie jede andere Software auch, außschließlich im geschützten Praxisnetzwerk laufen. Weiterhin sollte die Serverinstallation von byzz auf dedizierten Servern laufen, auf die nur ausgewiesene Personen Zugriff haben.

# System- und Netzwerkumgebung

## Aktualität der Systeme
Server- und Client-Betriebssysteme sollten regelmäßig mit aktuellen Windows-Updates und Sicherheitspatches versorgt werden.

## Netzwerkschutz
Das Serversystem sollte durch eine Firewall abgesichert sein. Es sollten ausschließlich die für die Softwarekommunikation erforderlichen Ports geöffnet sein.
Der PostgreSQL-Port sollte nicht für Clients oder externe Systeme erreichbar sein (Ausnahmen gelten lediglich für Multi-Standort-Installationen mit gesicherter Verbindung).

## Virenschutz
Auf allen Systemen sollten aktuelle Antiviren- bzw. Endpoint-Security-Lösungen eingesetzt werden.

## Ausnahmen für Virenscanner
Anti-Viren Programme können manchmal sehr agressiv vorgehen. Es kann daher leider nicht immer ausgeschlossen werden, dass sogar Dateien der Datenbank oder des Programmes nicht doch einmal in Quarantäne verschoben werden. Weiterhin kann, je nach Virenscanner, auch die Performance beeinträchtigt sein.

Wir empfehlen nach Bedarf folgende Verzeichnisse mit Ausnahmen zu versehen:

| Verzeichnis | Inhalt | Client | Server
| - | - | :-: | :-: |
| **C:\ProgramData\byzz nxt** | Lokale Einstellungen und Logdateien der Software. | x | x |
| **C:\Program Files\byzz nxt** | Programmdateien der Software. | x | x |
| **C:\Program Files\PostgreSQL\18\bin** | Programmdateien von Postgres. |  | x |
| **C:\PostgresDB\18\Data** | Enthält die Datenbank Dateien von Postgres. |  | x |
| **C:\byzznxtData** | Dokumente und Bilder der Software. |  | x |

Beachten Sie bitte, dass es sich hierbei um die Standardpfade handelt und Sie diese gegebenenfalls für ihr System anpassen müssen.

## Fernzugriff
Remotezugriffe auf den Server sollten ausschließlich über gesicherte Verbindungen (z. B. VPN) erfolgen. Mitarbeiter von orangedental verwenden im Normalfall die mit byzz mitgelieferte Fernwartungssoftware TeamViewer und weichen nur in speziellen Fällen auf andere Software aus.

# Benutzerkonten und Berechtigungen

## Rollen- und Rechtekonzept
Benutzerkonten sollten nach dem Prinzip der minimalen Rechte vergeben werden. Administrationsrechte sollten auf das notwendige Maß beschränkt sein. In byzz finden Sie im Reiter Praxisverwaltung der Einstellungen die entsprechenden Möglichkeiten zur Verwaltung.

## Kennwortrichtlinien
Kennwörter sollten stark sowie individuell sein und regelmäßig geändert werden. Passwörter für System- oder Datenbankkonten sollten nicht gemeinsam verwendet werden oder im Klartext hinterlegt sein. Eine detailierte Beschreibung zur Änderung des Datenbankpasswortes finden Sie am Ende dieses Dokumentes.

# Datensicherung

## Regelmäßige Backups
Es sollten regelmäßige, automatisierte Backups der Datenbank erstellt werden. Die Sicherungen sollten auf einem separaten, geschützten System gespeichert und im Optimalfall auf Wiederherstellbarkeit geprüft werden. 

Über den Konfigurator können Sie Datensicherungen aller relevanten Daten vornehmen. Falls Sie Sicherungen selber vornehmen wollen, gehören die folgenden Verzeichnisse in den Sicherungsprozess:

| Verzeichnis | Inhalt |
| - | - |
| **C:\PostgresDB\18\Data** | Enthält die Datenbank Dateien von Postgres. Diese enthalten ihrerseits u.a. alle Patientendaten, Informationen zu allen Dokumenten (Bilder) und deren Zuordnungen, Informationen zu den Ansichten, etc.  |
| **C:\byzznxtData** | Dokumente und Bilder. Auch Thumbnails werden hier gespeichert (werden neu erzeugt, wenn nicht vorhanden). |

# Datenbank

## Systemänderungen
Änderungen an der Datenbankkonfiguration sollten ausschließlich durch den Hersteller oder autorisiertes Fachpersonal erfolgen.

## Änderung des Passwortes des PostgreSQL Datenbankbenutzers
Sie können jederzeit wie nachfolgend beschrieben das Passwort für den Datenbankbenutzer ändern:

### Ändern des Passwortes in pgAdmin
* Öffnen Sie pgAdmin4.
* Klappen Sie den Knoten Ihres verwendeten Postgres-Systems auf (z.B. PostgreSQL 18).
* Klappen Sie den Knoten Ihrer verwendeten Datenbank auf (Standard: byzz).
* Klappen Sie den Knoten Login/Group Roles auf.
* Klicken Sie rechts auf den Benutzer byzz und wählen Properties aus.
* Wechseln Sie auf den Reiter Definition.
* Geben Sie ein neues Passwort ein.
* Mit Klick auf Save übernehmen Sie das neue Passwort und schließen den Dialog.

### Anwenden des neuen Passwortes im Server Konfigurator
* Starten Sie den byzz Server Konfigurator.
* Wechseln Sie auf den Reiter Datenbanken.
* Für alle Datenbankverbindungen, die den Benutzer byzz verwenden:\
  Wechseln Sie über das Stiftsymbol in den Bearbeitungsmodus und geben Sie in den Verbindungseinstellungen für die Benutzerdatenbank das neue Passwort an.
* Starten Sie den Service neu.