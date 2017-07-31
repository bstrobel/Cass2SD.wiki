# Inhalt
- [Aufbau eines Bytes im Datenstrom](#aufbau-eines-bytes-im-datenstrom)
- [Bytes und Blocks](#bytes-und-blocks)
- [Messung der Vortonlängen mit Hilfe des Logikanalysators](#messung-der-vortonl%C3%A4ngen-mit-hilfe-des-logikanalysators)
# Aufbau eines Bytes im Datenstrom
- Die Übetragung erfolgt Byte-weise.
- Die 8 Bits jedes Bytes werden in der Reihenfolge vom niederwertigsten zum höchstwertigsten Byte übetragen (LSB first).
- Nach den 8 Bits eines Bytes folgt immer ein Trennzeichen.

[![](Uebertragungsprotokoll/Protokoll-Bits_And_Bytes.PNG)](Uebertragungsprotokoll/Protokoll-Bits_And_Bytes.PNG)

# Bytes und Blocks
- Jeweils 128 Bytes der Quelldaten werden in einem Block zusammengefasst.
- Den 128 Bytes Nutzdaten wird im Block ein Byte vorangestellt, das die Blocknummer enthält. Der Wertebereich der Blocknummern liegt damit zwischen 0 und 255.
- Nach den 128 Bytes folgt ein Byte mit einer 8 Bit Prüfsumme. Die Prüfsumme wird durch einfaches Aufaddieren der 128 Byte Nutzdaten ermittelt. Nur die niederwertigen 8 Bit der Prüfsumme werden gesendet bzw. berücksichtigt.
- Jeder Block wird durch einen Vorton aus einer bestimmten Anzahl 1-Bits eingeleitet, denen ein Trennzeichen gefolgt.
  - Der 1. Block einer Datei wird mit 6000 1-Bits eingeleitet.
  - Folgende Blöcke werden durch 160 1-Bits eingeleitet.
  - In einigen Fällen wird der letzte Block (der oft die Blocknummer 255 zugewiesen bekommt) mit 5296 1-Bits eingeleitet.

[![](Uebertragungsprotokoll/Protokoll_Vorton.PNG)](Uebertragungsprotokoll/Protokoll_Vorton.PNG)

# Messung der Vortonlängen mit Hilfe des Logikanalysators
Um zu überprüfen, ob die in der Literatur angegebenen Vortonlängen tatsächlich der Realität entsprechen, habe ich den LA bemüht.

Das manuelle Auszählen aller 6000 Perioden des Vortons ist natürlich keine Option. Deshalb habe ich die Periodenlänge eines 1-Bits im Vorton bestimmt (0,9242ms, zu sehen im ersten Diagramm unten) und die Messmarke A1 auf den Beginn des ersten 1-Bits gesetzt. Die Messmarke A2 habe ich auf das Ende des letzten 1-Bits im Vorton gesetzt (zweites Diagramm). Der LA zeigt die Differenz zwischen den beiden Marken mit 5,5731s an. Daraus ergibt sich eine Anzahl von 5965 Perioden.

Im dritten Diagramm habe ich dasselbe für den einfachen Blockvorton durchgeführt und bin auf 159 Perioden gekommen.

[![](Uebertragungsprotokoll/Protokoll_Vortonlaengen.PNG)](Uebertragungsprotokoll/Protokoll_Vortonlaengen.PNG)

Vermultich dadurch, dass die KCs die Timings mit CTC und CPU erzeugen, welche auch noch andere Aufgaben zu erfüllen haben (andere Interrupts wie der System-Timer müssen auch bedient werden), gibt es eine gewisse Schwankungsbreite der Periodendauer. Das ist sehr gut im letzten Diagramm zu erkennen.

Das ist somit auch der Grund, warum mit dieser Methode nicht genau 6000 bzw. 160 Vorton-Bits ermittelt werden. Trotzdem gehe ich davon aus, dass diese Angaben stimmen.