# Inhalt
- [Kassettenport - Ausgang](#kassettenport---ausgang)
  - [Z9001](#z9001)
  - [KC85/3](#kc853)
- [Kassettenport - Eingang](#kassettenport---eingang)
  - [Z9001](#z9001-1)
  - [KC85/3](#kc853-1)
  - [Geracord GC6010](#geracord-gc6010---typischer-ddr-kassettenrecorder-der-mit-kcs-benutzt-wurde-hatte-ich-selbst)

# Kassettenport - Ausgang
## Z9001
![](Kassettenports-der-KCs/Z9001_Kassettenausgang.PNG)

Die etwa 3.2V aus dem TTL-Ausgang des DL074 werden mit einem Spannungsteiler auf 13k/470R auf etwa 100mV geteilt. Der Widerstand R27 von 33k bildet mit der Eingangsimpedanz der Verstärkerstufe einen weiteren Spannungsteiler, der das an sich schon recht kleine Signal weiter abschwächt.

Das macht das Design eines möglichst störsicheren, zuverlässigen Eingangsteils für Cass2SD leider ein bisschen schwieriger. Der genaue Zweck von R27 ist mir nicht klar. Er stört eigentlich nur.

Dafür fehlt ein Trennkondensator, der den Gleichspannungsanteil abtrennt. Der ist allerdings in jeder Eingangsstufe eine Kassettenrekorders vorhanden.

## KC85/3
![](Kassettenports-der-KCs/KC85-3_Kassettenausgang.PNG)

Beim KC85/3 wird der TTL-Pegel am Ausgang des FlipFlops um den Faktor 11 geteilt, was zu etwa 300mV Ausgangspegel führt. Ein Kondensator von 100nF trennt den Gleichspannungsanteil ab. Die Ausgangsimpedanz ist hier wesentlich höher als beim Z9001.
 
# Kassettenport - Eingang
## Z9001
![](Kassettenports-der-KCs/Z9001_Kassetteneingang.PNG)

Der OpenCollector OPV B761 ist hier als klassischer Schmitt-Trigger geschaltet. Am Eingang befinden sich zwei RC-Glieder, die als einfache Filter nicht benötigte Frequenzen ausfiltern. Die Gatterschaltung nach dem OPV erzeugt für jede Flanke, egal ob H-L oder L-H, einen kurzen Spike der über den Strobe-Eingang des PIOs U855 einen Interrupt auslöst.

## KC85/3
![](Kassettenports-der-KCs/KC85-3_Kassetteneingang.PNG)

Der Eingangsverstärker des KC85/3 ist aufwändiger als beim Z9001. Das Signal wird erst über einen zweistufigen diskreten Verstärker angehoben, bevor es wieder einem B2761 OC OPV, geschaltet als Komparator zugeführt wird.

## Geracord GC6010 - Typischer DDR-Kassettenrecorder, der mit KCs benutzt wurde (hatte ich selbst)
![](Kassettenports-der-KCs/Eingang_Geracord_6010.PNG)

Der Eingang des Geracord war tatsächlich sehr niederohmig, wie man an diesem Ausschnitt des Schaltplanes sehen kann. Ein 6,8k ist direkt parallel zum Eingang geschaltet.