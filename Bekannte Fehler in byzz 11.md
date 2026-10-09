Folgende Fehler sind erst in der **11.1.10** behoben und betreffen die Versionen bis **11.1.9**.

---

## Nach dem Update ist als Server Service User immer der Netzwerkdienst gesetzt

**>> Bitte unbedingt beachten <<**

Seht bitte **VOR** dem Update einer älteren Version auf byzz 11 in den Diensten nach, mit welchem User der Server Service angemeldet ist. Ist es nicht `Netzwerkdienst`, notiert euch den Benutzer und setzt diesen nach der Aktualisierung händisch neu (hierzu wird in den meisten Fällen auch das zugehörige Passwort benötigt).

---

## Fehlermeldung beim Start von byzz

In seltenen Fällen kann es vorkommen, dass unmittelbar beim Start eine Fehlermeldung hochkommt, die das Wort 

> PerformanceCounter

enthält. In diesem Fall sind die PerformanceCounter von Windows defekt, lassen sich aber leicht reparieren. Folgende Vorgehensweise hierzu:

* Die Eingabeaufforderung von Windows **als Administrator** öffnen (Windows-Taste drücken, dann einfach nacheinander die Buchstaben **c m d** eingeben und **Als Administrator öffnen** auswählen).
* Ins Verzeichnis **C:\Windows\System32** navigieren (wenn nicht schon vorausgewählt).
* Folgenden Befehl ausführen: lodctr /r

> Falls der Server Dienst nicht startet und in dessen Log das Wort PerformanceCounter ebenfalls enthalten ist, dasselbe Prozedere auch hier durchführen.

---

## Fehlermeldung beim Betreten einer Bildansicht (auch ControlCenter)

Enthält die Fehlermeldung Worte wie:

> GlobalExceptionHandler

und/oder

> ProblemDetailsException: .NET number values such as positive and negative infinity cannot be written as valid JSON.

sieht die Vorgehensweise folgendermaßen aus:

* pgAdmin öffnen.
* Die byzz Datenbank auswählen.
* Befehlsfenster (Query Tool) öffnen.
* Folgendes Script einfügen:
  ```
  update images set current=0 where current='NaN';
  update images set dap=0 where dap='NaN';
  update images set exposuretime=0 where exposuretime='NaN';
  update images set voltage=0 where voltage='NaN';
  ```
* Ausführen.
