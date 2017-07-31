# Bedienphilosophie:
- Nach dem Einschalten und Erkennen der SD-Karte wird das Label, der verfügbare Speicherplatz in MByte
  und der Dateisystemtyp angezeigt.
- Mittels Drehimpulsgeber können nacheinander die Dateien im Verzeichnis angezeigt werden.
- Es wird der Dateiname mit Erweiterung und die Dateigröße angezeigt.
- Aufgrund der beschränkten Anzeigekapazität des Displays kann immer nur eine Datei angezeigt werden.
- Unterverzeichnisse werden als solche gekennzeichnet indem anstatt der Dateigröße "[DIR]" angezeigt wird.
- In jedem Unterverzeichnis wird "[..]" angezeigt, so dass wieder zum nächsthöheren Verzeichnis navigiert werden kann.
- Der Taster im Drehimpulsgeber dient zum Auslösen von Aktionen, abhängig davon was gerade angezeigt wird:
  - **Datei:** Datei wird wiedergegeben (zum KC gesendet).
  - **Verzeichnis:** Wechsel in dieses Verzeichnis
  - **[..]:** Wechsel in nächsthöhere Verzeichnisebene
  - **Sendefortschritt:** Abruch des Sendevorganges
  - **Empfangsfortschritt:** keine Aktion
  - **Startanzeige:** keine Aktion
- Wird etwa 2 Sekunden keine Eingabe getätigt und gerade ein Datei angezeigt, so ändert sich die Anzeige.
  Es werden falls möglich Informationen aus dem FCB der Datei angezeigt, wie Dateiname, Dateityp und Blockanzahl.
- Die **Wiedergabe** der aktuell angezeigten Datei wird automatisch gestartet, falls
  - ein **Z9001, KC85/1, KC87** eine Folge von mehreren Trennbits (Spaces) auf seinem Wiedergabekanal sendet.
  - ein **KC85/3** einen entsprechenden Pegel an Pin 5 der Diodenbuchse anlegt.
- Die **Aufnahme** wird automatisch gestartet nachdem mindestens 5306 Eins-Bits (also ein Dateivorton) erkannt wurden.
  - Gespeichert wird die Aufnahme im aktuell ausgewählten Verzeichnis.
  - Der Dateiname wird aus dem Dateinamen ohne Erweiterung im FCB der empfangenen Datei und der Erweiterung ".TAP" gebildet.
  - Falls eine Datei mit demselben Namen schon existiert, wird sie ohne Rückfrage überschrieben.
