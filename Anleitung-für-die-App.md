Neben der bekannten Desktop-Applikation haben Sie mit byzz 11 eine weitere Möglichkeit, Bilder auf unterschiedlichsten Systemen und Platformen zu betrachten.

1. [Zugriff über Browser](#zugriff-über-browser)
1. [Zugriff über App](#zugriff-über-app)
1. [Login](#login)
1. [Patienten](#patienten)
1. [Hauptansicht](#hauptansicht)
1. [Bildansicht](#bildansicht)

Innerhalb Ihres Praxisnetzwerkes können Sie über jeden beliebigen Browser oder die entsprechende mobile App auf den Serverdienst von byzz 11 zugreifen und haben so die Möglichkeit, Bilder auch ohne die bisherige Desktop-Applikation zu betrachten.

# Zugriff über Browser

Öffnen Sie dazu auf einem beliebigen PC einen aktuellen Browser (z.B. Chrome, Firefox, Edge oder Safari) und geben Sie in die Adresszeile die Adresse des Servers ein, auf dem der byzz-Serverdienst läuft.

> Beispiel: http://\<servername\>:8100/app

Sie können sich auch ohne die Angabe von `/app` mit dem Server verbinden und starten auf der Root-Page von byzz:
![Screenshot der Root-Page von byzz.](./assets/images/root.jpg)
Über den oberen Button starten Sie die App (und gelangen anschließend zum [Login](#login)) und über den unteren den Download der Desktop-Applikation.

# Zugriff über App

Installieren Sie im ersten Schritt die byzz App aus dem Apple App Store (für iPad oder MacOS) oder aus dem Google Playstore (Android Pad). Gehen Sie dazu mit Ihrem Tablet oder MacOS in den jeweiligen Store und geben Sie dort in der Suche `orangedental` ein. Wählen Sie im nächsten Schritt die App `byzz` aus und installieren Sie diese auf Ihrem Gerät.

## Start der App

Sobald Sie die App das erste Mal starten, gelangen Sie in den Verbindungs-Screen. Geben Sie hier das Protokoll, den Servernamen sowie den Port an:

* Linke Box: Auswahl zwischen http (Standard) und https.
* Mittlere Box: Name des Servers auf dem der byzz Server Service läuft.
* Rechte Box: Der Port, unter dem der byzz Server Service läuft (Standard ist 8100).

Anschließend tippen Sie auf `Login`.

# Login

Im Login-Screen wählen Sie den gewünschten Benutzer aus und geben dessen Passwort an. Für den Fall, dass mehrere Praxen und/oder auch Abteilungen in der Praxisverwaltung von byzz eingerichtet wurden, erscheinen hier zusätzliche Felder, um die jeweilige Praxis/Abteilung auszuwählen.

Benutzer, die nicht zu den Administratoren gehören, können außerdem als Standardbenutzer festgelegt werden, so dass Sie den Login zukünftig überspringen können.

# Patienten

Nach dem erfolgreichen Login erscheint die Hauptansicht und die Patientenliste öffnet sich auf der linken Seite automatisch<sup>1</sup> oder wenn Sie auf "Patienten" in der linken oberen Ecke klicken/tippen.

Öffnen Sie einen Patienten, indem Sie diesen in der Liste auswählen. Hierdurch wird die Patientenliste automatisch geschlossen<sup>1</sup>. Geöffnete Patienten werden beim Öffnen in der Patientenliste orange hinterlegt. Durch Klick/Tippen auf den Patientennamen wird dieser wieder geschlossen.

Im Suche-Feld oberhalb der Liste können Sie die Liste hinsichtlich der Nummer, des Nach- oder Vornamens filtern (in dieser Reihenfolge) und so unnötig lange Scrollvorgänge reduzieren.

*<sup>1</sup> Dieses Verhalten kann in den Einstellungen geändert werden*.

# Hauptansicht

In der obersten Leiste der Hauptansicht wird rechts der Praxisname angezeigt. Mit Klick/Tipp auf diesen können Sie außerdem die [Einstellungen](#einstellungen) anpassen. Ein Klick/Tipp auf das Logo links oben öffnet die [orangedental Webseite](https://orangedental.de) über den Standardbrowser.

Sobald ein Patient geöffnet wurde, wird in der obersten Leiste links der Name des Patienten und sein Geburtsdatum angezeigt. Den größten Teil der Hauptansicht nehmen alle die zu diesem Patienten verfügbaren Bilder und Dokumente ein, die jeweils als Vorschaubild (Thumbnail) angezeigt werden, wobei die neuesten Dokumente immer an oberster Stelle stehen. Sie können über die verschiedenen Reiter die dargestellten Bilder entsprechend ihrem Bildtyp (Kategorie) einschränken.

Mit Klick/Tipp auf ein Bild gelangen Sie in die [Bildansicht](#bildansicht), die das ausgewählte Bild in einer Vollansicht darstellt.

## Einstellungen

Folgende Einstellungen und Aktionen können ausgeführt werden:

### Allgemein

* `Patientenliste nach Auswahl des Patienten schließen` sorgt dafür, dass die Patientenliste sofort 
geschlossen wird, sobald ein Patient ausgewählt wurde.
* `Patientenliste nach Schließen des Patienten öffnen` sorgt dafür, dass die Patientenliste sofort geöffnet wird, sobald ein Patient geschlossen wurde.
* `Datum auf Thumbnails anzeigen` stellt auf jedem Vorschaubild unten links das Erstelldatum des Bildes dar.
* `Navigationselemente sofort beim Öffnen des Bildes anzeigen` zeigt alle Oberflächenelemente beim Betreten der [Bildansicht](#bildansicht).
* `Suchfeld im Login einblenden` zeigt das Suchfeld für Benutzernamen im Login-Dialog.
* `Konstanzpatienten anzeigen` ist standardmäßig deaktiviert und sortiert Konstanzpatienten aus der Patientenliste aus.
* Über eine Flaggenauswahl werden Texte der App entsprechend der zugehörigen Sprache dargestellt.
* `Abmelden` loggt den aktuellen Benutzer aus und springt zurück zum [Login](#login).

### Erscheinungsbild

Hier können Sie aus einer Liste von Darstellungsmöglichkeiten der Oberflächen auswählen.

### Sprache

Über ein Flaggensymbol können Sie die Sprache der Texte auswählen. Derzeit verfügbar sind:

* Dänisch
* Deutsch
* Englisch
* Französisch
* Italienisch
* Portugiesisch
* Russisch
* Spanisch

### Konto

Zeigt den angemeldeten Benutzer und dessen Praxis an. Mit einem Tipp/Klick auf Abmelden wird der aktuelle Benutzer abgemeldet und die App springt wieder in den Login-Screen.

### Informationen

Hier werden die Versionen der App, des byzz Servers und die derzeitige URL zum byzz Server angezeigt.

### Hersteller

Hier wird der Firmenname angezeigt und ein Direktlink angeboten, der zur Webpräsenz der orangedental GmbH im Standardbrowser führt.

## Bildinformationen

Mit Klick/Tipp auf das `i` in der rechten oberen Ecke eines jeden Vorschaubildes öffnet sich auf der rechten Seite eine scrollbare Leiste, die die wichtigsten Informationen zum Bild und des Patienten (ganz unten) anzeigt.

Mit Klick/Tipp auf das `X` rechts oben oder in einen beliebigen Bereich außerhalb der Leiste wird diese wieder geschlossen.

Mit Klick/Tipp auf einen die Pfeile links/rechts (nur sichtbar, wenn mehr als ein Bild in der aktuellen Kategorie vorhanden ist) können Sie zum vorherigen/nächsten Bild navigieren.

# Bildansicht

In der Bildansicht werden standardmäßig zusätzliche Elemente und Informationen angezeigt<sup>1</sup>:
* Links oben: Pfeil nach links, um zurück zur [Hauptansicht](#hauptansicht) zu gelangen, sowie unmittelbar rechts daneben das Aufnahmedatum des Bildes.
* Mittig oben: Der Titel des Bildes, bzw. alternativ der Dateiname (ohne Endung), wenn kein Titel vorliegt.
* Rechts oben: Symbol zum Öffnen der [Bildinformationen](#bildinformationen).
* Vertikal mittig links und rechts: Pfeile, um entsprechend zum vorherigen oder nächsten Bild zu gelangen.
* Unten: Übersicht über alle Bilder, die zur aktuellen Kategorie gehören.

Mit einem einfachen Klick/Tipp blenden Sie alle Oberflächenelemente aus. Mit erneutem einfachen Klick/Tipp blenden Sie diese wieder ein.

*<sup>1</sup> Sie können außerdem in den Einstellung festlegen, ob die Oberflächenelemente und Informationen beim Öffnen der Bildansicht bereits sichtbar sind (Standard) oder nicht.*

## Navigation

Mit Klick/Tipp auf die Pfeile links/rechts gelangen Sie zum vorherigen/nächsten Bild der aktuellen Kategorie. Alternativ können Sie auch eine Wischbewegung nach links/rechts ausführen. Sobald der Anfang bzw. das Ende der Liste erreicht ist, wird mit dem nächsten Wisch bzw. dem nächsten Klick/Tipp auf einen der Pfeile zum Ende/Anfang der Liste gesprungen.

## Zoom

In der Vollansicht eines Bildes können Sie über das Mausrad (nach oben drehen), bzw. über die übliche 2-Finger Geste entsprechend zoomen. Mit Doppelklick/-tipp können Sie auf ein bestimmtes Level in das Bild zoomen.

Drehen Sie das Mausrad in die entgegensetzte Richtung, bzw. mit der entgegengesetzten 2-Finger Geste, zoomen Sie wieder raus. Ein Doppelklick/-tipp in stark gezoomte Bilder verläßt den Zoom-Modus ebenfalls.

## Bildausschnitt verschieben

In reingezoomten Bildern können Sie über die gedrückte, linke Maustaste bzw. mit aufgelegtem Finger und einer Wischbewegung den Bildausschnitt verschieben.