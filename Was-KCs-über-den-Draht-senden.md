Wie sieht es nun in der Realität aus? Ich habe die Signal direkt am Ausgang mit meinem Oszi ausgemessen.
# Z9001
Trennzeichen Periodendauer 1,750ms (571Hz) -> (laut Doku 1,670ms!):  
![](Was-KCs-ueber-den-Draht-senden/Oszi_Z9001_Out_Space.png)

0-Bit Periodendauer 500µs (2kHz) > (laut Doku 417µs!):  
![](Was-KCs-ueber-den-Draht-senden/Oszi_Z9001_Out_Zero.png)

1-Bit Periodendauer 920µs (1,087kHz) -> (laut Doku 833µs!):  
![](Was-KCs-ueber-den-Draht-senden/Oszi_Z9001_Out_One.png)

Aufnahmevorton aus 1-Bits 920µs (1,087kHz):  
![](Was-KCs-ueber-den-Draht-senden/Oszi_Z9001_Out_One_Vorton.png)

Ein vollständiges Byte:  
![](Was-KCs-ueber-den-Draht-senden/Oszi_Z9001_Out_Byte.png)

In der auf [Ulrich Zanders Seite verfügbaren, digitalisierten Version der Funktionsbeschreibung](http://www.sax.de/~zander/z9001/doku/z9_fub.pdf) im Abschnitt *3.6. Kassetteninterface* ist das
Timing des Signals wie folgt beschrieben:
- Trennzeichen (dort inkorrekterweise als Vorton bezeichnet): 1,67ms
- 0-Bit: 833µs
- 1-Bit: 417µs

Die Dokumentation ist hier leider falsch. Die 0-Bits sind die kürzesten, die 1-Bits sind doppelt solang wie die 0-Bits und die Trennzeichen sind wiederum doppelt solang wie die 1-Bits.

In der ebenfalls auf [Ulrichs Seite zu findenden Systembeschreibung](http://www.sax.de/~zander/z9001/z9_os.pdf) im Abschnitt *2.3.5 Kassettenaufzeichnung* ist die Zuordnung richtig und die angegebenen Werte etwas anders:
- 0-Bit: 2500Hz (->400µs)
- 1-Bit: 1250Hz (->800µs)
- Trennzeichen: 625Hz (->1600µs)

Das reale Timing entspricht nicht exakt der Dokumentation. Die Abweichung ist auch nicht prozentual gleich. Der Takt meines Z9001 ist noch immer exakt, das habe ich ueberprüft.

Ich gehe davon aus, dass die Exemplarstreuungen der Quarze sehr gering sind. Somit sind diese ausgemessenen Werte für den Z9001 repräsentativ:
- Trennzeichen: 1750µs
- 1-Bit: 920µs
- 0-Bit: 500µs

# KC85/3
Trennzeichen Periodendauer 1,820ms (549,4Hz)  -> (laut Doku 1,666ms/600Hz):
![](Was-KCs-ueber-den-Draht-senden/Oszi_KC853_Out_Space.bmp)

# Fazit
Letztlich muss der KC mit einer recht großen Toleranz der Abspielgeschwindigkeit der damaligen Kassettenrecorder zurechtkommen, er muss also recht große Abweichungen von der Norm akzeptieren.