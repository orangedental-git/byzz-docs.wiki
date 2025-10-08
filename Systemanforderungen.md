<!-- ignoreareastart -->
# Inhaltsverzeichnis
1. [Systemanforderungen ab Version 11.0.0](#systemanforderungen-ab-version-1100)
1. [Systemanforderungen ältere Versionen](#systemanforderungen-für-ältere-versionen) <!-- -->
1. [Allgemeine Anforderungen und Hinweise](#allgemeine-anforderungen-und-hinweise)
1. [Anforderungen Terminalserver](#anforderungen-terminalserver)
1. [Voraussetzungen für Installationen in Kliniken](#voraussetzungen-für-installationen-in-kliniken)
1. [Allgemeine Hinweise für Systemadministratoren](#allgemeine-hinweise-für-systemadministratoren)
<!-- ignoreareaend -->

<!--
===============================================================================
VERSION 11.0.0
===============================================================================
-->
# Systemanforderungen ab Version 11.0.0

## Betriebssystem
* Desktop-Betriebssystem: [Windows 10](https://de.wikipedia.org/wiki/Microsoft_Windows_10) (nur 64 Bit), [11](https://de.wikipedia.org/wiki/Microsoft_Windows_11)
* Server-Betriebssystem: [Windows 2016](https://de.wikipedia.org/wiki/Windows_Server_2016), [2019](https://de.wikipedia.org/wiki/Windows_Server_2019), [2022](https://de.wikipedia.org/wiki/Windows_Server_2022), [2025](https://de.wikipedia.org/wiki/Windows_Server_2025)

**Hinweise**
* Die Software kann nicht auf einem Betriebssystem installiert werden, auf dem nur Anwendungen aus dem Microsoft/Windows Store hinzugefügt werden können (z.B. [Windows 10 S](https://support.microsoft.com/de-de/windows/h%C3%A4ufig-gestellte-fragen-zu-windows-10-und-windows-11-im-s-modus-851057d6-1ee9-b9e5-c30b-93baebeebc85#WindowsVersion=Windows_10) welches auf dem Microsoft Surface Go eingesetzt wird).
* Betriebssysteme sollten weitestgehend aktuell gepflegt sein (neueste veröffentlichte Patches/Updates). Weitere Informationen: [https://docs.microsoft.com/de-de/windows/release-information/](https://docs.microsoft.com/de-de/windows/release-information/.)
* Ein Betrieb auf nicht nativen Microsoft Windows-Systemen (z. B. in virtuellen oder emulierten Umgebungen) ist grundsätzlich möglich. Bitte beachten Sie, dass vereinzelt technische Einschränkungen (z. B. Performance, Arbeitsspeicher) auftreten können und zusätzlicher Administrationsaufwand erforderlich werden kann. Beispiele für nicht native Systeme: Hyper V, VMware, Parallels, VirtualBox, Wine.

## Minimalanforderungen
* 8 GB Arbeitsspeicher
* Dual Core CPU
* `DirectX 11.1` Grafikkarte mit `2 GB`
  * **AMD:** [Radeon R300 Serie](https://de.wikipedia.org/wiki/AMD-Radeon-R300-Serie) oder höher
  * **NVIDIA:** [GeForce 900 Serie](https://de.wikipedia.org/wiki/Nvidia-GeForce-900-Serie) oder höher
  * **Intel:** [Skylake Mikroarchitektur](https://de.wikipedia.org/wiki/Intel-Skylake-Mikroarchitektur) oder höher (siehe auch [Intel-Core-i-Serie](https://de.wikipedia.org/wiki/Intel-Core-i-Serie))
* Bildschirmauflösung: 1280x1024
* Client-Installation: 2 GB freier Speicherplatz auf der Festplatte
* Client-Server-Installation: 500 GB freier Speicherplatz auf der Festplatte (hängt von dem Umfang des erworbenen Softwarepakets, der Anzahl der Patienten und der Art der Daten ab). Werden die Patienten-Daten auf einem anderen Speichersystem (z.B. [NAS](https://de.wikipedia.org/wiki/Network_Attached_Storage)) ausgelagert, benötigt der Server ein Minimum von 4 GB freien Speicherplatz auf der Festplatte.

## Empfohlene Ausstattung
* 16 GB Arbeitsspeicher oder mehr
* Quad Core CPU oder besser
* `DirectX 11.2` Grafikkarte mit 4 GB oder mehr
* Bildschirmauflösung: 1920x1080 (Full-HD) oder mehr
* SSD Festplatte
* Ausreichend Speicherplatz, um Patientendaten für die nächsten Jahre ablegen zu können

<!-- ignoreareastart -->
# Systemanforderungen für ältere Versionen

<!--
===============================================================================
VERSION 10.2.152
===============================================================================
-->
<details>
<summary>Systemanforderungen ab 10.2.152</summary>

* Wie 10.2.142 jedoch mit zusätzlicher Unterstützung des Betriebssystems **Windows Server 2025**.
---
</details>

<!--
===============================================================================
VERSION 10.2.142
===============================================================================
-->
<details>
<summary>Systemanforderungen ab 10.2.142</summary>

## Betriebssystem
* Desktop-Betriebssytem: **Windows 8.1, 10, 11** (32 und 64 Bit) – Bitte beachten: unter 64 Bit sind `nicht` alle Hardwareansteuerungen möglich.
* Server-Betriebssystem: **Windows Server 2012, 2016, 2019, 2022**

## Minimalanforderungen
### Client
* 4 GB Arbeitsspeicher
* 2 GB freier Speicherplatz auf der Festplatte
* Dual Core CPU
* `DirectX 10` Grafikkarte mit 512 MB
* **ATI/AMD:** Ab Radeon HD 4650 oder höher
* **NVIDIA:** ab 8000er Serie (ab 8400 GS), 9000er Serie (ab 9400 GT), oder höhere Serien
* Bildschirmauflösung: 1280x720

### Server
* 4 GB Arbeitsspeicher
* 500 GB freier Speicherplatz auf der Festplatte (hängt ab von dem Umfang des erworbenen Softwarepakets, der Anzahl der Patienten und der Art der Daten). Werden die Patienten-Daten auf einem anderen Speichersystem (z.B. NAS) ausgelagert, benötigt der Server ein Minimum von 4 GB freien Speicherplatz auf der Festplatte.
* Dual Core CPU

## Empfohlene Ausstattung
### Client
* Quad Core CPU oder besser
* `DirectX 11` Grafikkarte mit 2 GB oder mehr
* Bildschirmauflösung: 1920x1080 (Full-HD)
* SSD Festplatte

### Server
* Quad Core CPU oder besser
* SSD Festplatte
* Image-Server (NAS) optional möglich
---
</details>

<!--
===============================================================================
VERSION 10.2.121
===============================================================================
-->
<details>
<summary>Systemanforderungen ab 10.2.121</summary>

## Betriebssystem
* Desktop-Betriebssytem: **Windows 8.1, 10** (32 und 64 Bit) – Bitte beachten: unter 64 Bit sind `nicht` alle Hardwareansteuerungen möglich.
* Server-Betriebssystem: **Windows Server 2012, 2016, 2019**

## Minimalanforderungen
### Client
* 4 GB Arbeitsspeicher
* 2 GB freier Speicherplatz auf der Festplatte
* Dual Core CPU
* `DirectX 10` Grafikkarte mit 512 MB
* **ATI/AMD:** Ab Radeon HD 4650 oder höher
* **NVIDIA:** ab 8000er Serie (ab 8400 GS), 9000er Serie (ab 9400 GT), oder höhere Serien
* Bildschirmauflösung: 1280x720

### Server
* 4 GB Arbeitsspeicher
* 500 GB freier Speicherplatz auf der Festplatte (hängt ab von dem Umfang des erworbenen Softwarepakets, der Anzahl der Patienten und der Art der Daten). Werden die Patienten-Daten auf einem anderen Speichersystem (z.B. NAS) ausgelagert, benötigt der Server ein Minimum von 4 GB freien Speicherplatz auf der Festplatte.
* Dual Core CPU

## Empfohlene Ausstattung
### Client
* Quad Core CPU oder besser
* `DirectX 11` Grafikkarte mit 2 GB oder mehr
* Bildschirmauflösung: 1920x1080 (Full-HD)
* SSD Festplatte

### Server
* Quad Core CPU oder besser
* SSD Festplatte
* Image-Server (NAS) optional möglich
---
</details>

<!--
===============================================================================
VERSION 10.2.89
===============================================================================
-->
<details>
<summary>Systemanforderungen ab 10.2.89</summary>

## Betriebssystem
* Desktop-Betriebssytem: **Windows 7 Service Pack 1, 8.1, 10** (32 und 64 Bit) – Bitte beachten: unter 64 Bit sind `nicht` alle Hardwareansteuerungen möglich.
* Server-Betriebssystem: **Windows Server 2008 R2, 2012, 2016**

**Achtung**: Bestimmte Funktionalitäten in Windows 7 / Server 2008 R2 sind in Bezug auf neuere Prozessoren eingeschränkt. Dies betrifft insbesondere Windows-Update sowie neuere .NET Installationen wie sie auch von der Software benötigt werden. Die Software kann daher unter Windows 7 / Server R2 nicht installiert werden, wenn Prozessoren folgender Bauart verwendet wurden:
  + Intel-Prozessor „Intel Core“ der siebten Generation (oder neuer)
  + AMD-Prozessor „Bristol Ridge“ der siebten Generation (oder neuer)
  + Qualcomm-Prozessor „8996“ oder eine neuere Generation

## Minimalanforderungen
### Client
* 4 GB Arbeitsspeicher
* 2 GB freier Speicherplatz auf der Festplatte
* Dual Core CPU
* `DirectX 10` Grafikkarte mit 512 MB
* **ATI/AMD:** Ab Radeon HD 4650 oder höher
* **NVIDIA:** ab 8000er Serie (ab 8400 GS), 9000er Serie (ab 9400 GT), oder höhere Serien
* Bildschirmauflösung: 1280x720

### Server
* 4 GB Arbeitsspeicher
* 500 GB freier Speicherplatz auf der Festplatte (hängt ab von dem Umfang des erworbenen Softwarepakets, der Anzahl der Patienten und der Art der Daten). Werden die Patienten-Daten auf einem anderen Speichersystem (z.B. NAS) ausgelagert, benötigt der Server ein Minimum von 4 GB freien Speicherplatz auf der Festplatte.
* Dual Core CPU

## Empfohlene Ausstattung
### Client
* Quad Core CPU oder besser
* `DirectX 11` Grafikkarte mit 2 GB oder mehr
* Bildschirmauflösung: 1920x1080 (Full-HD)
* SSD Festplatte

### Server
* Quad Core CPU oder besser
* SSD Festplatte
* Image-Server (NAS) optional möglich
</details>

---
<!-- ignoreareaend -->

<!--
===============================================================================
Common
===============================================================================
-->
# Allgemeine Anforderungen und Hinweise

## Netzwerk im Server- / Clientbetrieb

### Technische Anforderung
Netzwerkgeschwindigkeit 1 GBit oder höher.

### Topologie und Zugriffsrechte
Die Software kann zwar in vielen Netzwerkkonstellation betrieben werden, jedoch kann dies im Bereich Zugriffsrechte bei diversen Konfigurationen durchaus aufwändig werden.

Grundsätzlich empfehlen wir den Betrieb der Software innerhalb eines reinen Domänennetzwerkes. Netzwerke mit Arbeitsgruppen bzw. gemischte Netzwerke (auch NAS- und [Docker](https://de.wikipedia.org/wiki/Docker_(Software))-Nutzung) sind möglich, hierbei muss jedoch beachtet werden, dass orangedental hierfür nur eingeschränkte Gewährleistung gibt und möglicherweise deutlicher manueller Aufwand nötig ist. Außerhalb von Domänennetzwerken müssen auf Server / Client / NAS gleiche Benutzer angelegt sein, die entsprechende Rechte haben.

Der Server Service wird standardmäßig als `Netzwerkdienst`, der zur Gruppe der `Authentifizierte Benutzer` gehört, betrieben. In Arbeitsgruppen (auch bei Verwendung einer NAS) muss dieser ggf. auf einen bestimmten Benutzer mit entsprechenden Zugriffsrechten geändert werden, da der Service, wie jeder Client, Zugriff auf den Datenpfad benötigt.

## Drucker
Unterstützt alle Microsoft Windows kompatiblen Drucker und DICOM-Drucker.

<!--
===============================================================================
Terminalserver
===============================================================================
-->
# Anforderungen Terminalserver
Wird geplant die Software auf einem Terminalserver zu betreiben, müssen für den Betrieb zusätzlich folgende
Anforderungen erfüllt sein:

## Voraussetzungen Server
* Genügend Arbeitsspeicher für die mögliche Anzahl an Sessions (gleichzeitig verbundene PCs).
* Terminalserver-Rolle installiert und auch genügende Anzahl an möglichen Usern lizenziert (ACHTUNG! Möglicherweise hohe Kosten).
* Freigaben und Erreichbarkeit im Netzwerk der Praxis vorhanden.
* Als Einzelplatzversion (Client + Server) installiert und genügend Benutzer lizenziert (sinnig ist die gleiche Anzahl wie die beim Terminalserver gekauften Sessions).
* Wird eine terminalfähige PVS eingesetzt, muss kontrolliert werden, ob die Zugriffs-Berechtigungen auf die VDDS_MMI.ini im Windows-Verzeichnis des Terminalservers auch für den Remotedesktop-Betrieb richtig gesetzt sind.

## Voraussetzungen Client
* Terminalprogramm installiert, z.B. Remotedesktop-Verbindung (Standard bei Windows-Systemen).
* Zugang zum Netzwerk der Praxis und ausreichende Berechtigungen des angemeldeten Benutzers.

## Ablauf einer Terminalsitzung
Sie verbinden sich mit dem entsprechenden Terminalserver und bekommen über das Terminalprogramm Ihren Bildschirm der Serversession angezeigt und können hier die Software normal starten. Wenn Sie eine terminalfähige PVS einsetzen, können Sie wie bei einem regulären PC, den Patienten via PVS in der Software aufrufen.

Für jede Terminalverbindung wird im Server eine Session mit eigenem Arbeitsspeicher erstellt. Die Terminalfähigkeit erlaubt es der Software, mehr als einmal auf dem gleichen PC gestartet zu werden. Die einzelnen Sessions sind getrennt, so dass man normalerweise gar nicht mitbekommt wie viele Benutzer gerade mit dem Programm arbeiten.

Sollten extreme Verzögerungen beim Betrieb von der Software und den Zusatzprogrammen auftreten, ist eventuell der Arbeitsspeicher oder die Kernanzahl der Prozessoren des Servers zu klein dimensioniert.

<!--
===============================================================================
Clinic
===============================================================================
-->
# Voraussetzungen für Installationen in Kliniken

## Betriebssystem
[Microsoft Windows Server 2019](https://de.wikipedia.org/wiki/Windows_Server_2019) oder höher.

## Datenbank
Falls statt der mitgelieferten PostgreSQL Microsoft SQL verwendet werden soll:

[Microsoft SQL Server 2019](https://de.wikipedia.org/wiki/Microsoft_SQL_Server#SQL_Server_2019) oder höher.

<!--
===============================================================================
Allgemeine Hinweise für Systemadministratoren
===============================================================================
-->
# Allgemeine Hinweise für Systemadministratoren

## Ausnahmen für Virenscanner
Anti-Viren Programme können manchmal sehr agressiv vorgehen. Es kann daher leider nicht immer ausgeschlossen werden, dass sogar Dateien der Datenbank oder des Programmes nicht doch einmal in Quarantäne verschoben werden. Weiterhin kann, je nach Virenscanner, auch die Performance beeinträchtigt sein.

Wir empfehlen nach Bedarf folgende Verzeichnisse mit Ausnahmen zu versehen:

| Verzeichnis | Inhalt | Client | Server
| - | - | :-: | :-: |
| **C:\ProgramData\byzz nxt** | Lokale Einstellungen und Logdateien der Software | x | x |
| **C:\Program Files\byzz nxt** | Programmdateien der Software | x | x |
| **C:\Program Files\PostgreSQL\18\bin** | Programmdateien von Postgres |  | x |
| **C:\PostgresDB\18\Data** | Enthält die Datenbank Dateien von Postgres |  | x |
| **C:\byzznxtData** | Dokumente und Bilder der Software |  | x |

Beachten sie bitte, dass es sich hierbei um die Standardpfade handelt und sie diese gegebenenfalls für ihr System anpassen müssen.

## Datensicherung

Mit byzz Maintenance können sie Datensicherungen aller relevanten Daten vornehmen. Falls sie Sicherungen selber vornehmen wollen, gehören die beiden letztgenannten Verzeichnisse der oberen Tabelle in den Sicherungsprozess:

| Verzeichnis | Inhalt |
| - | - |
| **C:\PostgresDB\18\Data** | Enthält die Datenbank Dateien von Postgres. Diese enthalten ihrerseits u.a. alle Patientendaten, Informationen zu allen Dokumenten (Bilder) und deren Zuordnungen, Informationen zu den Ansichten, etc...  |
| **C:\byzznxtData** | Dokumente und Bilder. Auch Thumbnails werden hier gespeichert (werden neu erzeugt, wenn nicht vorhanden). |