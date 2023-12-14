# Allgemeine Hinweise
Installationen in Kliniken erfordern aufgrund des komplexeren Umfeldes gesonderte Vorbereitungen. Die nachfolgende Checkliste dient daher als Leitfaden für alle beteiligten Personen.

## Unterstützung durch Administratoren
Administratoren müssen entweder vor Ort oder telefonisch erreichbar sein **(Telefonnummer vorab übermitteln!)**. Insbesondere:
* Netzwerk-Administrator(en)
* [PACS](https://de.wikipedia.org/wiki/Picture_Archiving_and_Communication_System) / [RIS](https://de.wikipedia.org/wiki/Radiologieinformationssystem) Administrator(en)

## Zugriff und Rechte
* Remotezugriff von Außerhalb per [Teamviewer](https://de.wikipedia.org/wiki/Teamviewer) auf Server und Clients **(ID und Passwort vorab übermitteln!)**.
* Freigaben und Erreichbarkeit von Server und Clients im Netzwerk der Klinik vorhanden.
* Zugriff auf Ablageort für Installationsdateien auf Server (ggf. Bereitstellung von Links für Upload).
* Administrationsrechte für Server-Installationen.
* Administrationsrechte für Client-Installationen.
* Der am Server angemeldete User muss Administrationsrechte für den SQL-Server haben ODER das Password für `sa` (Name des System Administrators in SQL Server) muss bekannt sein.


## Sonstiges
* Alle installierten Betriebssysteme müssen aktuell gepflegt sein (neueste veröffentlichte Patches/Updates).
* Die [Systemanforderungen](Systemanforderungen) für byzz clinic wurden zur Kenntnis genommen und sind am Tag der Installation erfüllt.
* Bei Upgrade einer vorhandenen byzz Version die Klinik darüber informieren, dass am Tag der Installation keine Röntgenaufnahmen möglich sind.