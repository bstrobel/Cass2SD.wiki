Während der Implementation stellte ich sehr schnell fest, dass es nicht reicht, einfach die Timings und die kurzen Protokollbeschreibungen, die im Internet zu finden als Arbeitsgrundlage zu nehmen.

Das reale Verhalten der KCs weicht teilweise signifikant ab, wodurch unerklärtliche Phänomene auftraten. Aus diesem Grund habe ich mit einem Digitalen Speicheroszilloskop (Rigol DS1054Z 4 Kanäle, 50MHz) und einem Salaea Logic Analyzer (8 Ports, 24MSamples/s) untersucht, welche Signale die KCs tatsächlich am Kassettenport ausgeben.

# Inhalt
- [Zusammenfassung der Erkenntnisse](#zusammenfassung-der-erkenntnisse)
- [Messung der Timings für 1-, 0- und Trennzeichen](#messung-der-timings-f%C3%BCr-1--0--und-trennzeichen)
  - [Z9001](#Z9001)
  - [KC85/3](#kc853)
- [Letztes Trennzeichen "unvollständig"](#letztes-trennzeichen-unvollst%C3%A4ndig)
- [Überlange Trennzeichen zwischen den Blöcken](#%C3%9Cberlange-trennzeichen-zwischen-den-bl%C3%B6cken)

# Zusammenfassung der Erkenntnisse

Das reale Timing entspricht nicht exakt der Dokumentation. Die Abweichung ist auch nicht prozentual gleich.

Ich gehe davon aus, dass die Exemplarstreuungen der Quarze in den Takrgeneratoren sehr gering sind. Somit sind diese ausgemessenen Werte für die KCs repräsentativ:

| Zeichen      | Timing Z9001 | Timing KC85/3 | laut Dokumentation |
|--------------|-------------:|--------------:|-------------------:|
| Trennzeichen | 1750µs       | 1820µs        | 1677µs             |
| 1-Bit        |  920µs       | 980µs         | 833µs              |
| 0-Bit        |  500µs       | 540µs         | 417µs              |

Letztlich muss der KC mit einer großen Bandbreite der Abspielgeschwindigkeit der damaligen Kassettenrecorder zurechtkommen, also recht große Abweichungen von der Norm tolerieren.

Die Timings der Trennzeichen sind davon abweichend:
- Trennzeichen am Ende eines Blocks (also diejenigen, die das Prüfsummen-Byte abschließen und vor dem Block-Vorton des nächsten Blocks kommen) können eine bis zu 110ms lange zweite Halbwelle haben.
- Die Zweite Halbwelle des allerletzten Trennzeichens einer Übertragung hat keine Begrenzung, ist also "unendlich".

# Messung der Timings für 1-, 0- und Trennzeichen

## Z9001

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

Das habe ich tatsächlich gemessen:

Trennzeichen Periodendauer 1,750ms (571Hz) -> (laut Doku 1,670ms bzw 1,600ms/625Hz):  
![](Was-KCs-ueber-den-Draht-senden/Oszi_Z9001_Out_Space.png)

1-Bit Periodendauer 920µs (1,087kHz) -> (laut Doku 833µs bzw. 800µs/1250Hz):  
![](Was-KCs-ueber-den-Draht-senden/Oszi_Z9001_Out_One.png)

0-Bit Periodendauer 500µs (2kHz) > (laut Doku 417µs bzw. 400µs/2500Hz):
![](Was-KCs-ueber-den-Draht-senden/Oszi_Z9001_Out_Zero.png)

## KC85/3

Im Systemhandbuch des KC85/3 werden folgende Timings angegeben:
- 0-Bit: 2400Hz (->417µs)
- 1-Bit: 1200Hz (->833µs)
- Trennzeichen: 600Hz (->1667µs)

Meine Messungen:

Trennzeichen Periodendauer 1,820ms (549,4Hz)  -> (laut Doku 1,666ms/600Hz):
![](Was-KCs-ueber-den-Draht-senden/Oszi_KC853_Out_Space.png)

1-Bit Periodendauer 980µs (1,020kHz) -> (laut Doku 833µs/1200Hz!):  
![](Was-KCs-ueber-den-Draht-senden/Oszi_KC853_Out_One.png)

0-Bit Periodendauer 540µs (1,852kHz) > (laut Doku 417µs/2400Hz!):
![](Was-KCs-ueber-den-Draht-senden/Oszi_KC853_Out_Zero.png)

# Letztes Trennzeichen "unvollständig"

Bei beiden KCs ist die zweite Halbwelle des allerletzten Trennzeichens einer Übertragung "unendlich" lang.

Letztes Trennzeichen beim Z9001:  
![](Was-KCs-ueber-den-Draht-senden/Oszi_Z9001_Out_End_High.png)

Letztes Trennzeichen beim KC85/3:  
![](Was-KCs-ueber-den-Draht-senden/Oszi_KC853_Out_Last_Space_Incomplete.png)

Das ist natürlich formal richtig. Für die Datenübetragung ist es aber von Nachteil. Die KCs selbst haben damit ein Problem, denn machnmal fehlt der "finale Knackser", der dann das letzte Trennzeichen und damit die Übetragung beendet.

Ich denke, es wäre ein leichtes gewesen, das Ende der Übertragung durch 2 oder mehr Trennzeichen in Folge anzuzeigen. Fast 35 Jahre nach der Entwicklung sind solche Überlegungen jedoch müsig. Auf jeden Fall muss Cass2SD damit umgehen können.

# Überlange Trennzeichen zwischen den Blöcken

Trennzeichen, die das letzte Byte eines Blockes vom ersten 1-Bit des Vortons des nächsten Blockes trennen,
haben eine weit außerhalb der Norm liegende Länge der zweiten Halbwelle. Die Länge dieser zweiten Halbwelle ist
dabei nicht konstant, sondern schwankt auch in gewissen Grenzen.

Diese Verhalten wird dann zum Problem, wenn eine Timeoutautomatik, die die "unendliche" zweite Halbwelle des
letzten Trennzeichen und damit das Ende der Übertragung erkennen soll, einen zu kleinen Wert annimmt. Ich hatte anfangs
damit zu kämpfen, dass Cass2SD die Aufnahme immer nach dem ersten Block abbrach. Erst als ich mir nochmals den gesamten
Signalverlauf im Logikanalysator anschaute, fielen mir diese überlangen Trennzeichen auf.

Beim Z9001 sind diese zu langen Halbwellen nur etwa 3800µs lang (die Zeit variiert etwas). Aus diesem Grund sind sie mir auch zuerst nicht aufgefallen:  
[![](Was-KCs-ueber-den-Draht-senden/Z9001_Long_Space_Between_Blocks.PNG)](Was-KCs-ueber-den-Draht-senden/Z9001_Long_Space_Between_Blocks.PNG)

Beim KC85/3, mit dem ich mich erst beschäftigt hatte, nachdem Cass2SD mit dem Z9001 zuverlässig lief, liegen sie im Bereich von über 100ms und sind damit wesentlich länger.

Hier sind sie schon bei entsprechenden Einstellungen im normalen Oszillogram zu sehen:  
![](Was-KCs-ueber-den-Draht-senden/Oszi_KC853_Out_Long_Spaces_Between_Blocks.png)

Hier ein solches Trennzeichen vergrößert und ausgemessen:  
![](Was-KCs-ueber-den-Draht-senden/Oszi_KC853_Out_Long_Spaces_Between_Blocks_measured.png)