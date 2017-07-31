# Aufbau eines Bytes im Datenstrom
- Die Übetragung erfolgt Byte-weise.
- Die 8 Bits jedes Bytes werden in der Reihenfolge vom niederwertigsten zum höchstwertigsten Byte übetragen (LSB first).
- Nach den 8 Bits eines Bytes folgt immer ein Trennzeichen.

![](Uebertragungsprotokoll/Protokoll-Bits_And_Bytes.PNG)

# Bytes und Blocks
- Jeweils 128 Bytes der Quelldaten werden in einem Block zusammengefasst.
- Den 128 Bytes Nutzdaten wird im Block ein Byte vorangestellt, das die Blocknummer enthält. Der Wertebereich der Blocknummern liegt damit zwischen 0 und 255.
- Nach den 128 Bytes folgt ein Byte mit einer 8 Bit Prüfsumme. Die Prüfsumme wird durch einfaches Aufaddieren der 128 Byte Nutzdaten ermittelt. Nur die niederwertigen 8 Bit der Prüfsumme werden gesendet bzw. berücksichtigt.
- Jeder Block wird durch einen Vorton aus einer bestimmten Anzahl 1-Bits eingeleitet, die ebenfalls durch ein Trennzeichen abgeschlossen werden.
-- Der 1. Block einer Datei wird mit 6000 1-Bits eingeleitet.
-- Folgende Blöcke werden durch 160 1-Bits eingeleitet.
-- In einigen Fällen wird der letzte Block (der oft die Blocknummer 255 zugewiesen bekommt) mit 5296 1-Bits eingeleitet.

![](Uebertragungsprotokoll/Protokoll_Vorton.PNG)
![](Uebertragungsprotokoll/Protokoll_Vortonlaengen.PNG)
