# Dateiformate:
- Meine Erkenntnisse hinsichtlich der Dateiformate basieren größtenteils auf Informationen von
  [Volker Pohlers Seite](https://hc-ddr.hucki.net/wiki/doku.php/z9001:kassettenformate) und dem Pascal-Quellcode
  seiner angepassten KCLOAD Version. _And dieser Stelle ein herzliches Dankeschön an Volker für sein informative und gut
  gepflegte Seite!_
- **Gespeichert** wird im verbreiteten TAP-Format mit folgenden Eigenschaften:
  - 16 Byte Header: "[0xC3]KC-TAPE by AF. "
  - Die vom KC gesendeten Blocknummern werden immer mitgespeichert.
  - Die Prüfsumme wird nicht mitgespeichert.
  - Ein Block in der Datei ist damit immer 129 Byte lang.
  - Eine Datei ist immer 16 Bytes + 129 Bytes * Blockanzahl groß.
  - Ziel war es, die Daten so zu speichern, dass sie bei der Wiedergabe wieder genauso hergestellt werden können.
- Die **Wiedergabe** wurde möglichst fehlertolerant gestaltet, was aber angesichts der langen Historie und der vielen entstandenen
  und nicht standardisierten Formate nicht immer erfolgreich funktioniert.
  - Jede Datei wird zuerst auf den TAP-Header überprüft. Wird dieser gefunden, so wird von folgenden Bedingungen ausgegangen:
    - Der erste Block enthält einen gültigen Standard-FCB oder BASIC-FCB.
	- Blocknummern sind enthalten.
	- Blockprüfsummen sind nicht enthalten.
  - Falls kein TAP-Header gefunden wird, wird zuerst die gesamte Datei überprüft, ob sie fortlaufende Blocknummern enthält.
    Außerdem wird versucht, einen Standard oder einen BASIC-FCB im ersten Block zu finden. Generell funktioniert diese Erkennung
	nicht immer korrekt. Dann sollte die Datei eventuell in einem Hex-Editor angepasst werden.
