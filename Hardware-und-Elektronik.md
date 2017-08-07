# Inhalt
- [Schaltung](#schaltung)
  - [Spannungsversorgung](#Spannungsversorgung)
  - [Analogteil](#Analogteil)
    - [Eingang](#Eingang)
    - [Ausgang](#Ausgang)
  - [Digitalteil](#Digitalteil)
    - [Microcontroller Atmel ATmega 328P](#Microcontroller-Atmel-ATmega-328P)
      - [Takterzeugung](#Takterzeugung)
      - [I/O-Ports](#IO-Ports)
    - [MicroSD-Card-Modul](#MicroSD-Card-Modul)
    - [LCD-Anzeige](#LCD-Anzeige)
- [Schaltplan](#Schaltplan)
- [Leiterplattenlayout](#Leiterplattenlayout)

## Schaltung
### Spannungsversorgung
Die gesamte Schaltung wird mit einer einzelnen Spannungsquelle versorgt. Da ich die KCs nicht verändern möchte und die Schaltung auch zum Beispiel am KC85/3 funktionieren soll, der seine internen Spannungen nicht über einen Userport zur Verfügung stellt, wie der Z9001, habe ich mich für eine externe Versorgung entschieden. Ich benutze dafür ein altes Steckernetzteil das etwa 8V relativ glatten Gleichstrom mit bis bis zu 300mA liefert.

Die Schaltung auf der Platine wird durchgängig mit 5V versorgt. Die Stabilisierung erfolgt mit einem MCP1702-5002 Low-Drop-Festspannungsregler im TO-92 Gehäuse. Damit ist ein weiter Bereich an Eingangsspannungen möglich.

### Analogteil
#### Eingang
Beim Entwurf des Analogteils habe ich mich stark an der Schaltung des Kassettenports des Z9001 angelehnt.

Die Schaltung besteht aus einem Schmitt-Trigger, der mit einem LM358 realisiert wurde. Zwei antiparallel geschaltete Dioden sorgen dafür, dass keine zu großen Spannungsdifferenzen zwischen den beiden Eingängen des OPVs auftreten.

Ein wichtiges Designziel war es, die Spannungsversorgung aus einer einfachen Spannungsquelle zu realisieren. Der LM358 ist kein Rail-to-Rail-OPV, kann aber Signale zwischen 0V und (VCC-2V) verarbeiten. Er kann mit einfacher Stromversorgung ab 3V betrieben werden. Bei 5V ist seine maximale Ausgangsspannung 3,5V (VCC-1,5V), was dem Atmel µC als High-Pegel genügt, der Atmel hat an allen Ports Schmitt-Trigger-Eingänge. Die minimale Ausgangsspannung des LM358 liegt unter 20mV.

Um nicht hart an der unteren Grenze der Eingangsspannunge arbeiten zu müssen, hab ich mit dem zweiten OPV im Gehäuse des LM358 eine virtuelle Masse erzeugt. Deren Potential liegt nicht auf VCC/2 sondern bei etwa bei 1,65V, was etwa in der Mitte des empfohlenen Eingangsspannungsbereichs liegt.

Der Eingang wird über einen 100kOhm Widerstand mit der virtuellen Masse verbunden, um sicherzustellen, dass dieser auf einem definierten Potential liegt.

Die Schaltung habe ich in [LTSpice](http://www.linear.com/designtools/software/#LTspice) simuliert:  
[![](LTSpice/Cass2sd_ltspice_schematic.png)](LTSpice/Cass2sd_ltspice_schematic.png)  
[![](LTSpice/Cass2sd_ltspice_plot.png)](LTSpice/Cass2sd_ltspice_plot.png)

Die LTSpice-Dateien befinden sich im GitHub-Repository.

#### Ausgang
Nach einigen Versuchen mit einer Ausgangsschaltung analog zu Z9001 oder KC85/3, die zu mehr oder weniger häufigen Übertragungsfehlern führten, hab ich mich entschlossen, den Ausgangsport des µC ohne weitere Bauelement direkt mit dem Kassettenport zu verbinden. Der Störabstand des Signals ist damit sehr hoch und die Eingangsschaltung der KCs wertet nur Polaritätswechsel und keine absoluten Spannungen aus. Sie kommt mit den hohen Signalpegeln klaglos zurecht.

### Digitalteil
#### Microcontroller Atmel ATmega 328P
Der Atmel Atmega 328P ist ein sehr weit verbreiteter 8-bit µC. Er findet im Arduino Uno Verwendung, ist sehr leicht zu bekommen und preiswert sowie im einfach zu verwendeten DIL-Gehäuse erhältlich.

##### Takterzeugung
Im Schaltplan und auf der Platine sind *optional* ein Quarz und die beiden Lastkondensatoren für die Takterzeugung vorgesehen. Die Bestückungsoption habe ich vor allem dafür vorgesehen, falls eventuelle Latenzproblem mit einer erhöhten Taktrate gelöst werden sollen. Es können bis zu 20MHz Quarze verwendet werden.

Der 328 hat einen relativ stabilen internen 8MHz-Taktgenerator, der ab Werk auf 8MHz +/-10% kalibriert ist. Dies ist für die Zwecke von Cass2SD völlig ausreichend, da hier Zeitdifferenzen von 50% gemessen werden müssen und die Auflösung der Zeitmessung bei 8µs liegt.

Ferner kann der interne RC-Generator des 328P auf 1% genau kalibriert werden.

##### I/O-Ports
Die Eingänge der Ports des 328P sind durchgängig als Schmitt-Trigger ausgelegt, die laut Datenblatt über 2,6V (VCC=5V) einen High-Pegel und unter 2,1V (VCC=5v) einen Low-Pegel erkennen. Der Bereich dazwischen ist die Hysterese, so dass es keinen undefinierten Bereich gibt.

Diese Eigenschaft kommt sowohl beim Signal aus dem OPV zum Tragen, das zwischen 0V und 3,5V pendelt, als auch bei den Signalen aus dem MicroSD-Card-Modul, das 3,3V Logikpegel ausgibt.

Der Dreh-Encoder (Inkrementalgeber) und sein Taster sind als einfache Schalter gegen Masse geschaltet. Der ATmega hat einzeln aktivierbare interne Pull-Up-Widerstände, die für einen High-Pegel bei nicht geschlossenem Schalter sorgen.

#### MicroSD-Card-Modul
![](Board/SODIAL_MicroSD.jpg)
Das Modul der Firma SODIAL ist bei Amazon für unter 2€ pro Stück erhältlich. Es enthält bereits einen eigenen 3,3V Spannungswandler (SD-Karten benötigen 3,3V) und Pegelwandler. Es werden nur die für SPI-Betrieb nötigen Signale herausgeführt.

Leider ist kein Statussignal für das Vorhandensein einer Karte im Slot vorhanden. Daher kann kein Hotswap unterstützt werden, das heißt beim Kartenwechsel muss Cass2SD vom Strom getrennt werden.

Die abgwinkelte Pfostenleiste habe ich entlötet und durch eine gerade nach unten weisende ersetzt.

#### LCD-Anzeige
![](Board/LCD1602.jpg)
Diese Modul ist ebenfalls für unter 2€ bei Amazon zu finden. Meine Version hat ein blaues Display mit weißer Hintergrundbeleuchtung. Der HD44780-Controller in diesem Display hat den Nachteil, dass er relativ viele Signalleitungen und ein relativ genaues Timing bei der Ansteuerung erfordert (er wurde in den 80er Jahren herausgebracht). Im vorliegenden Fall sind die I/O-Ports am µC jedoch nicht knapp, so dass das hier keine Einschränkung darstellt.

## Schaltplan
Die Schaltplan-Datei befindet sich im Code-Bereich im Eagle-Verzeichnis.
[![](Board/Cass2SD_schematic.png)](Board/Cass2SD_schematic.png)

## Leiterplattenlayout
Die Board-Datei befindet sich im Code-Bereich im Eagle-Verzeichnis.
[![](Board/Cass2SD_board.png)](Board/Cass2SD_board.png)

Die von Eagle erzeugte [Stückliste kann hier herunter geladen werden.](Board/Cass2SD_partlist.txt)