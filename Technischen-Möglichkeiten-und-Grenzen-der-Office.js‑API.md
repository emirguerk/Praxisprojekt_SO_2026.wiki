Im folgenden werden Technische Möglichkeiten und Grenzen der Office.js-API untersucht:

| Was passiert im Workflow? | Was wird technisch gebraucht? | Technische Möglichkeit | Technische Grenze |
|---------------------------|-------------------------------|------------------------|-------------------|
| Add-in startet und lädt | Add-in(Office.js) initialisieren | - | - |
| Bild an Cursor-Stelle einfügen | Office.js Methode zum Einfügen | - | - |
| View verschiebt sich zum eingefügten Bild | Scrollen zum eingefügten Diagramm | - | - |
| Daten eines bestehenden Diagramms auslesen | Metadaten am eingefügtem Bild speichern und auslesen | - | - |
| Bestehendes Bild ersetzen ohne Eigenschaften zu verlieren | Bild ersetzen und an derselben Stelle mit übernommenen Eigenschaften einfügen| - | - |
| Einfügen schlägt fehl | Office.js Fehler abfangen und behandeln | - | - |
| Kontextbezogene Hilfeseite anzeigen | Aktuellen Schritt erkennen und passende Hilfe laden | - | - |