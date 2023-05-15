Erkundigen Sie sich bitte bei Ihrem Depot- oder IT-Berater über die nötigen Hardware-Voraussetzungen. byzz nxt stellt, abhängig vom Einsatzzweck, nachfolgende Mindestanforderungen an das Computer-System.

---

# Inhaltsverzeichnis
1. [Minimalanforderungen](#Minimalanforderungen)
   1. [Client](#Client)
   1. [Server](#Server)
1. [Empfohlene Ausstattung](#EmpfohleneAusstattung)
   1. [Client](#Client)
   1. [Server](#Server)
   1. [Im Server- / Clientbetrieb](#ImServer-/Clientbetrieb)
1. [Betriebssystem](#Betriebssystem)
1. [Drucker](#Drucker)
1. [Anforderungen Terminalserver](#AnforderungenTerminalserver)
   1. [Voraussetzung Server](#VoraussetzungServer)
   1. [Voraussetzung Client](#VoraussetzungClient)
   1. [Ablauf](#Ablauf)

---

# Minimalanforderungen:
## Client:
* 4 GB Arbeitsspeicher
* 2 GB freier Speicherplatz auf der Festplatte
* Dual Core CPU
* DX10 Grafikkarte mit 512 MB
* **ATI/AMD:** Ab Radeon HD 4650 und höher
* **NVIDIA:** ab 8000er Serie (ab 8400 GS), 9000er Serie (ab 9400 GT), oder höhere Serien
* Bildschirmauflösung: 1280x720

### Server:
* 4 GB Arbeitsspeicher
* 500 GB freier Speicherplatz auf der Festplatte (hängt ab von dem Umfang des erworbenen byzz nxt
Pakets, der Anzahl der Patienten und der Art der Daten). Werden die Patienten-Daten auf einem
anderen Speichersystem (z.B. NAS) ausgelagert, benötigt der Server ein Minimum von 4 GB freien
Speicherplatz auf der Festplatte.
* Dual Core CPU

# Empfohlene Ausstattung:
## Client:
* Quad Core CPU
* DX11 Grafikkarte mit 2 GB oder mehr
* Bildschirmauflösung: 1920x1080 (Full-HD)
* SSD Festplatte

## Server:
* Quad Core CPU
* SSD Festplatte
* Image-Server (NAS) optional möglich

## Im Server- / Clientbetrieb:
* Netzwerk mit 1 GBit oder höher.

# Betriebssystem:
* **Windows 8.1, 10, 11** [32 oder 64 Bit – Bitte beachten: unter 64 Bit sind nicht alle Hardwareansteuerungen möglich]
* **Wichtig:** byzz nxt kann nicht auf einem Betriebssystem installiert werden, in dem nur Anwendungen aus
dem Microsoft/Windows Store hinzugefügt werden können (z.B. Windows 10 S welches beispielsweise auf
dem Microsoft Surface G* eingesetzt wird).
* Server-Betriebssystem: **Windows Server 2012, 2016, 2019, 2022**
* Alle installierten Betriebssysteme müssen aktuell gepflegt sein (neueste veröffentlichte Patches/Updates)
Weitere Informationen: https://docs.microsoft.com/de-de/windows/release-information/

## Drucker:
* byzz nxt unterstützt alle Microsoft Windows kompatiblen Drucker und DICOM-Drucker.

**Hinweis:**
Bitte beachten Sie, dass wir einen ordnungsgemäßen Betrieb von byzz nxt auf einem Arbeitsplatz nur auf nativ installierten Microsoft Windows-Betriebssystemen [Windows 8.1 / 10 / Server 2012 / Server 2016 / Server 2019] gewährleisten können [Beispiele für nicht native Systeme: virtuelle Maschinen, Parallels, Virtualbox, Wine, Boot Camp, etc.].

# Anforderungen Terminalserver
Wird geplant byzz nxt auf einem Terminalserver zu betreiben, müssen für den Betrieb zusätzlich folgende
Anforderungen erfüllt sein:

## Voraussetzung Server:
- Genügend Arbeitsspeicher für die mögliche Anzahl an Sessions (gleichzeitig verbundene PCʼs).
- Terminalserver-Rolle installiert und auch genügende Anzahl an möglichen Usern lizenziert (ACHTUNG! Hohe
Kosten).
- Freigaben und Erreichbarkeit im Netzwerk der Praxis vorhanden.
- byzz nxt als Einzelplatzversion (Server+Client) installiert und genügend Benutzer lizenziert (sinnig ist die
gleiche Anzahl wie die beim Terminalserver gekauften Sessions).
- Wird eine terminalfähige PVS eingesetzt, muss kontrolliert werden, ob die Zugriffs-Berechtigungen auf die
VDDS_MMI.ini im Windows-Verzeichnis des Terminalservers auch für den Remotedesktop-Betrieb richtig
gesetzt sind.

##  Voraussetzung Client:
- Terminalprogramm installiert - z.B. Remotedesktop-Verbindung (Standard bei Windows-Systemen).
- Zugang zum Netzwerk der Praxis und ausreichende Berechtigungen des angemeldeten Benutzers.

## Ablauf:
Sie verbinden sich mit dem entsprechenden Terminalserver und bekommen über das Terminalprogramm Ihren
Bildschirm der Serversession angezeigt. Hier können Sie nun ganz normal byzz nxt starten. Wenn Sie eine
terminalfähige PVS einsetzen, dann können Sie, wie wenn es ein regulärer PC wäre, den Patienten via PVS in byzz nxt aufrufen.

Für jede Terminalverbindung wird im Server eine Session mit eigenem Arbeitsspeicher erstellt. Die
Terminalfähigkeit erlaubt es byzz nxt, mehr als einmal auf dem gleichen PC gestartet zu werden. Die einzelnen Sessions sind getrennt, so dass man im Idealfall gar nicht mitbekommt wie viele Benutzer gerade mit dem Programm arbeiten.

Sollten extreme Verzögerungen beim Betrieb von byzz nxt und den Zusatzprogrammen auftreten, ist eventuell der Arbeitsspeicher oder die Kernanzahl der Prozessoren des Servers zu klein dimensioniert.