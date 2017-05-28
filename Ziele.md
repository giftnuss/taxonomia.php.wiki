## Was soll taxonomia.php einmal können?

### Automatisch Informationen aus Dokumenten extrahieren

* Der Titel des Dokuments kann eventuell gefunden werden, wenn die Schriftgröße mit berücksichtigt wird. Dazu  liefert pdfMiner die nötigen Informationen im XML Format. Da der Titel viel über den Inhalt, verrät könnte maschinelles Lernen den Prozess sicher einmal auch halbwegs zuverlässig automatisieren, aber das ist eher ein langfristiges Ziel. Kurzfristig werden die extrahierten Vorschläge für den Titel zur Bestätigung angezeigt. Der Titel kann auch einfach eingegeben werden.

* Für das Erscheinungsjahr können per regulärem Ausdruck Vorschläge gemacht werden.

* Für Autoren könnte eine Extraktion mit Namenslisten funktionieren.

### Topics extrahieren um neue Taxonomien aufbauen zu können

Das ist auf jeden Fall eine komplexere Materie als gedacht. Möglichkeiten gibt es ein paar: [Mallet](https://github.com/mimno/Mallet.git), [Voyant](https://github.com/sgsinclair/Voyant) ... .

### Dokumentenanzeige

Wie bereits erwähnt wird eine angepasste Version von viewer.js verwendet werden. Das bietet auf jeden Fall die Möglichkeiten, es so zu bauen wie es mir gefällt. Annotationen und Lesezeichen sind dann als nächster Schritt ebenfalls integrierbar. Die Dokumentenanzeige soll Schritt für Schritt auch zu einem Schreibwerkzeug werden.

### Suchfunktion

Das scheint vom Entwicklungsaufwand nicht zu kompliziert zu sein, da es Elasticsearch gibt. Eventuell werden die erzeugten Daten aber auch schon sinnvolle Suchfunktionen ermöglichen. 