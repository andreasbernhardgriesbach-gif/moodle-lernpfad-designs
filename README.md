# Moodle-Lernpfad in drei Designs

Ein erfundener Lernpfad rund um eine Abfüllanlage, dreimal anders gestaltet: als Schrittkette, als Förderband und mit Kacheln. Jeder der fünf Schritte ist eine Moodle-Aufgabe. Nach der Abgabe wird die Lösung sichtbar und der nächste Schritt öffnet sich. Es braucht kein Plugin und kein Skript.

| Schrittkette | Förderband | Kacheln |
| --- | --- | --- |
| ![Schrittkette, zwei von fünf Schritten erledigt](bilder/schrittkette.png) | ![Förderband, zwei von fünf Flaschen voll](bilder/foerderband.png) | ![Kacheln, zwei von fünf Schritten erledigt](bilder/kacheln.png) |

Dazu gibt es ein [interaktives PDF zur Abfüllanlage](interaktives-pdf) mit Animation und automatischer Prüfung.

## Ausprobieren mit der Kurssicherung (empfohlen)

1. Eine Datei aus [kurssicherungen](kurssicherungen) herunterladen.
2. In Moodle über «Kurs wiederherstellen» als **neuen Kurs** einspielen. Dazu braucht es die entsprechende Berechtigung und Moodle 4.5 oder neuer.
3. Den Kurs als Testperson durchspielen.

Die Voraussetzungen und Links sind bereits eingestellt. Die Texte in den Aufgaben und Lösungen sind Platzhalter.

## Von Hand einbauen mit dem HTML

1. Fünf Aufgaben anlegen. Abschlussbedingung: Es muss etwas abgegeben werden. Ab Aufgabe 2 gilt als Voraussetzung, dass die vorherige Aufgabe abgeschlossen ist.
2. Fünf Textseiten mit den Lösungen anlegen. Voraussetzung: Die zugehörige Aufgabe ist abgeschlossen.
3. Sechs Textfelder anlegen und im Editor über die Quellcode-Ansicht je eine Datei aus [html](html) einfügen.
4. `LINK-AUFGABE-1` bis `LINK-AUFGABE-5` und `LINK-LOESUNG-1` bis `LINK-LOESUNG-5` durch die Adressen aus dem eigenen Kurs ersetzen.
5. Bei jedem Textfeld die Voraussetzungen setzen und so einstellen, dass es sonst ganz verborgen ist:

| Datei | Aufgabe abgeschlossen | Aufgabe nicht abgeschlossen |
| --- | --- | --- |
| `stand-0-von-5.html` | keine | 1 |
| `stand-1-von-5.html` | 1 | 2 |
| `stand-2-von-5.html` | 2 | 3 |
| `stand-3-von-5.html` | 3 | 4 |
| `stand-4-von-5.html` | 4 | 5 |
| `stand-5-von-5.html` | 5 | keine |

So sehen die Lernenden immer genau ein Textfeld, und zwar das zu ihrem Stand.

## Gut zu wissen

- Müssen Lernende ihre Abgabe zusätzlich bestätigen (Einstellung in der Aufgabe), geht es erst nach dieser Bestätigung weiter.
- Der Moodle-Editor entfernt `<style>`-Blöcke. Darum stehen alle Stile direkt an den Elementen.
- [vorschau/lernpfad-drei-designs.html](vorschau/lernpfad-drei-designs.html) zeigt den ersten Entwurf mit Skript. Diese Datei ist nur zum Anschauen im Browser und lädt Schriften von Google.

## Stand der Prüfung

Getestet am 23.12.2026 in einem frischen Moodle 4.5.17 mit dem Standarddesign Boost und erfundenen Lernenden: ganzer Durchlauf in allen drei Designs, Einfügen über den Editor, Bildschirmbreiten 375 und 720 Pixel, Wiederherstellen der Sicherungen. Nicht getestet: andere Moodle-Designs, die Moodle-App und der Einsatz im Unterricht. Ohne Gewähr.

## Lizenz

© 2026 Andreas Griesbach. Lizenziert unter [Creative Commons Namensnennung 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.de).

Sie dürfen die Inhalte nutzen, verändern und weitergeben, auch kommerziell. Nennen Sie dabei den Namen, verlinken Sie die Lizenz und geben Sie an, ob Sie etwas geändert haben. Vorschlag: «Moodle-Lernpfad in drei Designs, Andreas Griesbach, CC BY 4.0».

Entwickelt mit KI-Unterstützung (Claude). Schule und Kurs sind erfunden.
