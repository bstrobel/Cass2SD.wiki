# Cass2SD Wiki
---
_Was schon lange für Autoradios gilt soll nun auch für unsere KCs gelten: Kassetten zu SD-Karten!_
---

## Eigenschaften und Ziele des Projekts

- Der alte Kassettenrecorder soll komplett ersetzt werden, ohne dass Veränderungen an den Computern vorgenommen werden müssen.
- Die Benutzeroberfläche soll einfach und bequem zu handhaben sein. Es sollen aber auch alle relevanten Funktionen und Informationen
  zur Verfügung stehen.
- Getestet wurde mit meinen beiden KCs, einem Z9001 (KC85/1.10) und einem KC85/3.
- Das Projekt wurde mit in meinem Bastelfundus vorhandenen Teilen umgesetzt, als da wären:
  - 8-bit Microcontroller ATMEL ATMega328P-PU
  - LCD 1602 (2 Zeilen zu 16 Zeichen mit HD44780-kompatiblem Controller)
  - LM358 Doppel-OPV für den Eingangsverstärker/Schmitt-Trigger
  - MicroSD Card Adapter für Arduino, welcher schon die notwendigen Pegelwandler von 3,3V auf 5V enthält, aber leider keine Erkennung,
  ob eine Karte gesteckt ist.
  - MCP1702-5002 Festspannungsregler im TO-92 Gehäuse
  - ALPS Drehimpulsgeber mit Taster in der Drehachse aus der EC11 Serie
- Als IDE habe ich AtmelStudio 7 und als Compiler den mitgelieferten avr-gcc genutzt.
- Programmiert und debugt habe ich den Atmel mit einem AVR Dragon.
- Programmiersprache ist C.
- Benutzte OpenSource-Bibliotheken - _meinen allerherzlichsten Dank an die Autoren, ohne deren Arbeit mein Projekt wohl nicht möglich gewesen wäre_:
  - Für die LCD-Anzeige-Routinen habe ich [die Bibliothek von Peter Fleury](http://homepage.hispeed.ch/peterfleury/avr-software.html#libs)  verwendet.
  - Für die FAT- und SD-Karten-SPI-Schnittstelle benutze ich die [FatFs-Bibliothek von Elm Chan](http://elm-chan.org/fsw/ff/00index_e.html)
- Was nicht geht:
  - Dateiliste sortieren. Der AVR hat einfach nicht genug Hauptspeicher dafür. Die Dateien werden genau in der
    Reihenfolge angezeigt, in der sie in der FAT gespeichert sind.
  - Verzeichnisse anlegen.
  - Dateien und Verzeichnisse löschen.  
	
## Dinge, die noch nicht erledigt wurden
- Kompletten Schaltplan zeichnen, da die Schaltung zum großen Teil bisher nur auf dem Steckbrett existiert.
- Leiterplatte entwerfen und fertigen lassen.
- Compilierte Dateien hochladen und Anleitung erstellen, wie sie in einen AVR geladen werden können.
- Möglichkeit implementieren um Einstellungen über ein Menü vorzunehmen und im EEPROM zu speichern.
- Möglichkeit Dateien und Verzeichnisse zu löschen.
- Möglichkeit Verzeichnisse mit einem Standardnamen anzulegen (DIR1, DIR2, ...).
- Noch mehr Details aus dem FCB anzeigen (Anfangs-, End-, Startadresse usw.).
- Weitere 8-Bit Computer unterstützen wie Z1013, Poly880 usw.

## Danksagungen/Thanks/Links
- [Volker Pohlers für deine sehr informative Seite zum Thema DDR-Computer](https://hc-ddr.hucki.net)
- [Ulrich Zander für deine sehr informative Seite vor allem zum Thema Z9001](http://www.sax.de/~zander/index2h.html)
- [Elm Chan for your high quality FatFs library](http://elm-chan.org/fsw/ff/00index_e.html)
- [Peter Fleury für deine LCD Bibliothek und die sehr nützlichen Ausgabefunktionen dazu](http://homepage.hispeed.ch/peterfleury/avr-software.html#libs)