# Inhaltsverzeichnis

1. [Übersicht](#übersicht)
1. [Ablauf](#ablauf)
1. [Informationen für IT-Betreuer](#informationen-für-it-betreuer)


# Übersicht

Der Installationsprozess gliedert sich grob folgendermaßen:
* Vorbereitung (Sprachauswahl, Installationsart, Download und Installation benötigter Programmvoraussetzungen).
* Einstellungen für die Installation.
* Installation der Software.

Der Übergang zwischen den einzelnen Punkten findet hierbei fließend statt.

# Ablauf

1. Entpacken Sie die .zip Datei (z.B. `byzz11.1.0.zip`) in einen beliebigen Ordner und starten Sie die dort enthaltene `byzz.setup.exe`.
1. Das Setup startet zunächst mit einem Sprachauswahldialog. Wählen Sie hier die gewünschte Sprache, indem Sie auf die entsprechende Fahne klicken.
1. Im folgenden Dialog klicken Sie auf den entsprechenden Button und wählen zwischen den beiden grundlegenden Installationsarten:
   * **Client + Server** (auch für Einzelplatzinstallationen)  
   Auf dem Zielsystem werden sowohl das Programm als auch die Datenbank und der Server Dienst installiert.
   * **Client**  
   Auf dem Zielsystem wird nur das Programm installiert.
1. Anschließend ermittelt das Setup die erforderlichen Programmvoraussetzungen, lädt diese automatisch aus dem Internet herunter und installiert sie.
1. Nach erfolgreicher Installation der Programmvoraussetzungen erscheint der Willkommensdialog.
1. Im nächsten Dialog müssen Sie die Lizenzbedingungen bestätigen, um fortfahren zu können.
1. Anschließend geben Sie das Installationsverzeichnis an (wir empfehlen die Vorgabe zu übernehmen). Für die Client + Server Installationsart geben Sie zusätzlich das Verzeichnis für die Daten (Bilder, Dokumente, etc…) an.
1. **[Nur für Client + Server]** Ist bisher keine gültige Postgres Installation vorhanden, wird im nächsten Dialog der Datenbankpfad (hier verwaltet die Postgres Datenbank ihre Daten) angegeben (wir empfehlen auch hier die Vorgabe zu übernehmen) und die Datenbankinstallation gestartet.
1. **[Nur für Client + Server]** Nach erfolgreichem Abschluss der Datenbankinstallation erscheint der Auswahl Dialog, in dem Sie die entsprechende Datenbank auswählen.
1. **[Nur für Client + Server]** Im nächsten Dialog zeigt das Setup an, dass bisher keine byzz Datenbank gefunden wurde (die Ampel steht auf rot) und diese erstellt wird. Klicken Sie einfach auf Weiter.
1. Falls Sie spezielle Geräte der Firma orangendental besitzen, können Sie im folgenden Dialog angeben, ob für diese benötigte Treiber bzw. Softwareteile installiert werden sollen.
1. Im nachfolgenden Dialog wird ihnen eine Zusammenfassung der getätigten Einstellungen angezeigt und mit Klick auf Installieren die Installation gestartet.
1. Während der Installation wird eine Fortschrittsanzeige dargestellt.
1. Im Anschluss nach der Installation wird die Datenbank eingerichtet. Der Abschluss-Dialog zeigt an, ob die Installation erfolgreich verlaufen ist oder nicht. Im Falle der Client Installation können Sie noch wählen, ob byzz gestartet werden soll (Standard) oder nicht. Bei einer Client + Server Installation wird immer der Server Configurator gestartet.

# Informationen für IT-Betreuer

Grundsätzlich unterscheiden wir zwei Arten von Netzwerken:
* Domänennetzwerke.
* Netzwerke mit Arbeitsgruppen.

## Hinweise für Domänennetzwerke

* Verwenden Sie für das Datenverzeichnis niemals gemappte Laufwerke von Windows! Das führt in vielen Fällen zu Problemen bei den Berechtigungen.
* Wird das Datenverzeichnis beispielsweise auf eine NAS ausgelagert, muss der Domänenadministrator eine Freigabe für dieses Verzeichnis erstellen, für die alle Client-Rechner sowie der Server Lese- und Schreibberechtigungen haben.
* Bei der Installation werden die passenden Regeln in der Windows-Firewall eingefügt. Diese dürfen nicht verändert oder gelöscht werden.

## Hinweise für Netzwerke mit Arbeitsgruppen

Der byzz-Server-Service muss im Kontext eines Benutzers ausgeführt werden, der Zugriffsberechtigungen für das Datenverzeichnis besitzt. Am besten wird ein eigener Benutzer für byzz angelegt, der auf allen benötigten Rechnern über die entsprechenden Rechte verfügt.