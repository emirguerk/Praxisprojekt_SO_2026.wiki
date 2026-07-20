Die folgenden Nutzungsszenarien beschreiben wie ein Nutzer eine konkrete Aufgabe mit dem Add-in erledigt. Als Grundlage dient die Gliederung aus dem Buch "[Basiswissen Usability und User Experience](https://content-select.com/media/moz_viewer/63fefb01-55dc-4381-873e-004bac1b0009)". Diese Gliederung wird mit weiteren relevanten Aspekten erweitert.

## Diagramm erstellen

**Nutzer:** Primäre Benutzer

**Aufgabe:** Daten in eine Tabelle eingeben und ein Diagramm erstellen

**Ziel:** Ein fertiges Diagramm aus tabellarischen Daten erstellen das in einer Vorschau sichtbar ist

**Vorbedingung:** Das Add-in ist in Word Online aktiv

**Schnittstelle:** Ribbon Butten - Neues Diagramm erstellen

**Ablauf mit Bezug auf Nutzungsanforderungen:**

1. Der Nutzer startet den Workflow und das Add-in lädt und zeigt danach in einem Fortschrittsindikator im welchem Workflow mach sich gerade befindet <ul><li>Die primären Benutzer müssen anhand des Ladeindikators erkennen können, dass ihre Aktion erfolgreich gestartet wurde und der Vorgang noch läuft.</li><li>Die primären Benutzer müssen erkennen können, welche Schritte bereits abgeschlossen sind und welche noch folgen.</li><li>Der Nutzer sieht einen Fortschrittsindikator der zeigt welche Schritte bereits abgeschlossen sind und welche noch folgen.</li></ul>

2. Der Nutzer sieht ein einfache Tabelle und gibt seine Daten ein und direkt daneben das aktuelle Diagramm <ul><li>Die primären Benutzer müssen in einer vertrauten Tabelle Daten in Zeilen und Spalten eingeben, bearbeiten.</li></ul>

3. Der Nutzer will zum nächsten Schritt navigiert werden. <ul><li>Die primären Benutzer müssen zwischen den Schritten vor- und zurücknavigieren können, ohne bereits eingegebene Daten zu verlieren.</li></ul>

4. Das System validiert die Tabelleneingaben bevor der Nutzer zum nächsten Schritt navigiert wird

5. Wenn eine Fehlermeldung erscheint geht es weiter mit **2.**, ansonsten mit **6.** <ul><li>Die primären Benutzer müssen erkennen können, dass das Erstellen des Diagramms blockiert wird solange fehlerhafte Daten vorhanden sind.</li></ul>

6. Sind alle Daten gültig wird der Nutzer zum nächsten Schritt navigiert. Es startet der Vorschau Workflow -> [Diagramm Vorschau](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Workflows-Nutzungszenarien#diagramm-vorschau)

**Alternativszenarien:**

* **1. a:** Wenn im Dokument Diagramme entfernt wurden muss der Nutzer das Dokument mit den Add-in Syncen, damit das Add-in auf dem aktuellen Stand ist, welche Diagramme noch zur Verfügung stehen oder aus dem Dokument entfernt wurden. Der Workflow wird beendet. <ul><li>Die primären Benutzer müssen erkennen können dass nach dem Entfernen eines Diagramms aus dem Dokument das Add-in aktualisiert werden muss und das entfernte Diagramm nicht mehr zur Bearbeitung angezeigt wird.</li></ul>

  **1. b:** Wenn das Add-in gestartet wurde aus dem [Workflow Diagramm aktuallisieren](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Workflows-Nutzungszenarien#diagramm-aktuallisieren) kommt, lädt das Add-In die Daten aus einem bestehenden Diagramm

* **2. a:** Wenn der Nutzer den Diagramm Typen ändern will, soll die UI einen Lade screen anzeigen und der neue Diagram Typ soll danach sichtbar sein. Wenn die Tablle invalide Einträge aufweist soll es weiter gehen mit 4. a.<ul><li>Die primären Benutzer müssen den Diagrammtyp direkt im Add-in auswählen und wechseln können.</li><li>Die primären Benutzer müssen anhand des Ladeindikators erkennen können, dass ihre Aktion erfolgreich gestartet wurde und der Vorgang noch läuft.</li></ul>

  **2. b:** Wenn sich das aktuelle Diagramm nicht neu rendert, wenn sich Daten verändern, kann der Nutzer ein Update View Button betätigen um die aktuelle Ansicht zu aktuallisieren. Wenn die Tablle invalide Einträge aufweist soll es weiter gehen mit 4. a.

  **2. - 3. a:** Der Nutzer will die Vorschau in ausreichender Größe sehen, um besser beurteilen zu können. Dazu klickt er auf ein Zoomen-Button <ul><li>Die primären Benutzer müssen die Vorschau in einer ausreichenden Größe öffnen können, um Details wie Beschriftungen und Achsen beurteilen zu können.</li></ul>

  **2. - 4. a:** Wenn der Nutzer Hilfe braucht, kann er diese anfordern. Es startet der Hilfe Workflow -> [HILE](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Workflows-Nutzungszenarien#hilfe) <ul><li>Die primären Benutzer müssen in jedem Schritt der Diagrammerstellung eine Hilfe erkennen und aufrufen können</li><li>Die Hilfe darf den Diagrammerstellungsprozess nicht blockieren.</li></ul>

  **2. - 4. b:** Der Nutzer möchte den Workflow abbrechen <ul><li>Die primären Benutzer müssen beim erstellen oder einfügen eines Diagramms eine Abbruchmöglichkeit erkennen und auswählen können.</li></ul>

* **4. a:** Der Nutzer gibt ungültige Daten ein und es erscheint eine Fehlermeldung. Die Fehlerquelle wird rot markiert. <ul><li>Die primären Benutzer müssen anhand der Fehlermeldung erkennen können, wie der Fehler behoben werden kann.</li><li>Die primären Benutzer müssen eine Fehlermeldung neben der fehlerhaften Datenzelle erkennen können, um den Fehler identifizieren zu können.</li></ul>

**Ergebnis:** Alle Daten sind gültig und der Nutzer kann mit dem nächsten Schritt den Diagramm Vorschau Workflow starten.

## Diagramm Vorschau

**Nutzer:** Primäre Benutzer

**Aufgabe:** Diagramm Vorschau anzeigen und anpassen

**Ziel:** Das erstellte Diagramm in der Vorschau beurteilen und anpassen können, bevor es ins Dokument eingefügt wird

**Vorbedingung:** Der [Diagramm Erstellen Workflow](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Workflows-Nutzungszenarien#diagramm-erstellen) wurde erfolgreich abgeschlossen und alle Daten sind gültig

**Schnittstelle:** Weiter/Zurück - Button

**Ablauf mit Bezug auf Nutzungsanforderungen:**

1. Der Nutzer startet den Workflow und das Add-in lädt und zeigt danach in einem Fortschrittsindikator im welchem Workflow mach sich gerade befindet <ul><li>Die primären Benutzer müssen anhand des Ladeindikators erkennen können, dass ihre Aktion erfolgreich gestartet wurde und der Vorgang noch läuft.</li><li>Die primären Benutzer müssen erkennen können, welche Schritte bereits abgeschlossen sind und welche noch folgen.</li><li>Der Nutzer sieht einen Fortschrittsindikator der zeigt welche Schritte bereits abgeschlossen sind und welche noch folgen.</li></ul>

2. Der Nutzer sieht die Vorschau des Diagramms und kann das Aussehen individuell anpassen. <ul><li>Die primären Benutzer müssen den Diagrammtyp direkt im Add-in auswählen und wechseln können.</li><li>Die primären Benutzer müssen das Aussehen des Diagramms direkt im Add-in anpassen können</li></ul>

3. Das System zeigt ob das Diagramm seit der letzten Vorschau verändert wurde. Falls ja wird die Vorschau automatisch aktualisiert. Wenn der Nutzer das Diagramm weiter bearbeiten will, dann geht es weiter mit **2.**, ansonsten geht es weiter mit **4.** <ul><li>Jede Anpassung muss innerhalb der Vorschau sichtbar sein.</li><li>Die Vorschau muss unmittelbar nach einer Änderung der Daten aktualisiert werden.</li></ul>

4. Der Nutzer will das Diagramm einfügen und klickt auf den Einfügen Button. [Einfügen Workflow Startet](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Workflows-Nutzungszenarien#diagramm-einf%C3%BCgen)

**Alternativszenarien:**

* **1. a:** Wenn der Worklfow aus Diagramm aktuallisieren kommt und der Nutzer bereits eine Vorschau erstellt hatte werden diese Anpassungen geladen <ul><li>Die primären Benutzer müssen zwischen den Schritten vor- und zurücknavigieren können, ohne bereits eingegebene Daten zu verlieren.</li></ul>

* **2. - 3. a:** Der Nutzer will die Vorschau in ausreichender Größe sehen, um besser beurteilen zu können. Dazu klickt er auf ein Zoomen-Button <ul><li>Die primären Benutzer müssen die Vorschau in einer ausreichenden Größe öffnen können, um Details wie Beschriftungen und Achsen beurteilen zu können.</li></ul>

  **2. b:** Wenn der Nutzer den Diagramm Typen ändern will, soll die UI einen Lade screen anzeigen und der neue Diagram Typ soll danach sichtbar sein. <ul><li>Die primären Benutzer müssen den Diagrammtyp direkt im Add-in auswählen und wechseln können.</li><li>Die primären Benutzer müssen anhand des Ladeindikators erkennen können, dass ihre Aktion erfolgreich gestartet wurde und der Vorgang noch läuft.</li></ul>

* **2. - 4. a:** Der Nutzer möchte zurück zum Workflow Diagramm erstellen und klickt auf zurück-button <ul><li>Die primären Benutzer müssen zwischen den Schritten vor- und zurücknavigieren können, ohne bereits eingegebene Daten zu verlieren.</li></ul>

  **2. - 4. b:** Wenn der Nutzer Hilfe braucht, kann er diese anfordern. Es startet der Hilfe Workflow -> [HILE](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Workflows-Nutzungszenarien#hilfe) <ul><li>Die primären Benutzer müssen in jedem Schritt der Diagrammerstellung eine Hilfe erkennen und aufrufen können</li><li>Die Hilfe darf den Diagrammerstellungsprozess nicht blockieren.</li></ul>

  **2. - 4. c:** Der Nutzer möchte den Workflow abbrechen <ul><li>Die primären Benutzer müssen beim erstellen oder einfügen eines Diagramms eine Abbruchmöglichkeit erkennen und auswählen können.</li></ul>

* **3. a:** Wenn sich das aktuelle Diagramm nicht neu rendert, wenn sich Daten verändern, kann der Nutzer ein Update View Button betätigen um die aktuelle Ansicht zu aktuallisieren.

**Ergebnis:** Das Diagramm ist nach den Wünschen des Nutzers angepasst und der Nutzer kann mit dem Einfügen Workflow fortfahren.

## Diagramm einfügen

**Nutzer:** Primäre Benutzer

**Aufgabe:** Diagramm an der Cursor Stelle einfügen

**Ziel:** Das fertig erstellte Diagramm ist vollständig in das Dokument eingefügt worden.

**Vorbedingung:** Der [Diagramm Vorschau Workflow](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Workflows-Nutzungszenarien#diagramm-vorschau) wurde erfolgreich abgeschlossen und alle Daten sind gültig

**Schnittstelle:** Einfügen-Button

**Ablauf mit Bezug auf Nutzungsanforderungen:**

1. Der Nutzer startet den Workflow und das Add-in lädt und zeigt danach in einem Fortschrittsindikator im welchem Workflow mach sich gerade befindet <ul><li>Die primären Benutzer müssen anhand des Ladeindikators erkennen können, dass ihre Aktion erfolgreich gestartet wurde und der Vorgang noch läuft.</li><li>Die primären Benutzer müssen erkennen können, welche Schritte bereits abgeschlossen sind und welche noch folgen.</li><li>Der Nutzer sieht einen Fortschrittsindikator der zeigt welche Schritte bereits abgeschlossen sind und welche noch folgen.</li></ul>

2. Diagramm wird an der Stelle des Cursors eingefügt und die View verschiebt sich zum eingefügtem Diagramm <ul><li>Die primären Benutzer müssen erkennen können, dass das Diagramm erfolgreich an der richtigen Stelle im Dokument eingefügt wurde.</li><li>Die primären Benutzer müssen das fertige Diagramm direkt aus dem Add-in in ihr Word Online Dokument einfügen können.</li></ul>

3. Im Add-in erscheint eine Bestätigungsmeldung für 5 Sekunden. <ul><li>Die primären Benutzer müssen nach dem Einfügevorgang eine sichtbare Bestätigungsmeldung erkennen können, die ihnen mitteilt ob das Diagramm erfolgreich eingefügt oder aktuallisiert wurde.</li><li>Die Bestätigungsmeldung muss mindestens 5 Sekunden sichtbar bleiben bevor sie automatisch verschwindet.</li></ul>

**Alternativszenarien:**

 **2. a:** Wenn es sich um eine Aktualisierung handelt startet der Workflow [Diagramm Bild-Eigenschaften beibehalten](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Workflows-Nutzungszenarien#diagramm-bild-eigenschaften-beibehalten)

 **2. b:** Das Einfügen schlägt fehl weil Office.js einen Fehler wirft <ul><li>Die primären Benutzer müssen Fehlermeldungen verfügbar haben um wissen zu können was nicht funktioniert hat und wie sie das Problem beheben können.</li></ul>

 **1. - 3. a:** Der Nutzer möchte den Workflow abbrechen und kommt zurück auf [Diagramm Vorschau Workflow - Schritt 2](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Workflows-Nutzungszenarien#diagramm-vorschau) <ul><li>Die primären Benutzer müssen beim erstellen oder einfügen eines Diagramms eine Abbruchmöglichkeit erkennen und auswählen können.</li></ul>

**Ergebnis:** Das Diagramm wurde erfolgreich in das Dokument eingefügt.

## Diagramm aktuallisieren

**Nutzer:** Primäre Benutzer

**Aufgabe:** Der Nutzer will ein eingefügtes Diagramm aktuallisieren

**Ziel:** Diagramm ist erfolgreich aktuallisert und ersetzt im Dokument

**Vorbedingung:** Das Add-in ist in Word Online aktiv und es existiert ein eingefügtes Diagramm im Dokument

**Schnittstelle:** Ribbon Butten - Diagramm aktualisieren

**Ablauf mit Bezug auf Nutzungsanforderungen:**

1. Der Nutzer startet den Workflow und das Add-in lädt <ul><li>Die primären Benutzer müssen anhand des Ladeindikators erkennen können, dass ihre Aktion erfolgreich gestartet wurde und der Vorgang noch läuft.</li></ul>

2. Das Add-In lädt Informationen aus dem Diagramm und startet den [Workflow Diagramm erstellen](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Workflows-Nutzungszenarien/#diagramm-erstellen) <ul><li>Die primären Benutzer müssen ein bereits eingefügtes Diagramm im Add-in öffnen und direkt bearbeiten können, ohne es zuerst löschen zu müssen.</li><li>Die primären Benutzer müssen die zugrunde liegenden Daten eines Diagramms direkt im Add-in öffnen und bearbeiten können.</li></ul>

**Alternativszenarien:**

* **1. a:** Wenn im Dokument Diagramme entfernt wurden muss der Nutzer das Dokument mit den Add-in Syncen, damit das Add-in auf dem aktuellen Stand ist, welche Diagramme noch zur Verfügung stehen oder aus dem Dokument entfernt wurden. Der Workflow wird beendet
 <ul><li>Die primären Benutzer müssen erkennen können dass nach dem Entfernen eines Diagramms aus dem Dokument das Add-in aktualisiert werden muss und das entfernte Diagramm nicht mehr zur Bearbeitung angezeigt wird.</li></ul>

**Ergebnis:** Das Add-In hat erfolgreich die Daten aus einem bestehenden Diagramm auslesen können und hat den startet den [Workflow Diagramm erstellen](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Workflows-Nutzungszenarien#diagramm-erstellen)

## Diagramm Bild-Eigenschaften beibehalten

**Nutzer:** Primäre Benutzer

**Aufgabe:** Der Nutzer will ein Diagramm aktualisieren ohne bestehende Bildeigenschaften zu verlieren

**Ziel:** Ein eingefügtes Diagramm soll ersetzt werden ohne bestehende Bildeigenschaften zu entfernen

**Vorbedingung:** Der Einfügen Workflow wurde gestartet und es handelt sich um eine Aktualisierung eines bestehenden Diagramms.

**Schnittstelle:** Einfüge-Button

**Ablauf mit Bezug auf Nutzungsanforderungen:**

1. Es erscheint eine Frage an den Nutzer: "Möchten Sie die bestehenden Formatierungen wie  Alt-Texte, Beschreibungen und Größen beibehalten? Wenn Sie bestätigen gehen alle anderen Eigenschaften verloren." <ul><li>Die primären Benutzer müssen beim Aktualisieren eines Diagramms erkennen können, dass bestehende Formatierungen wie Alt-Texte, Beschreibungen und Größen erhalten bleiben können. Drehungen gehen verloren.</li></ul>

2. Wenn Ja, wird das bestehende Diagramm im Dokument ersetzt und die bestehenden Formatierungen werden nicht entfernt

3. Im Add-in erscheint eine Bestätigungsmeldung für 5 Sekunden. <ul><li>Die primären Benutzer müssen nach dem Einfügevorgang eine sichtbare Bestätigungsmeldung erkennen können, die ihnen mitteilt ob das Diagramm erfolgreich eingefügt oder aktuallisiert wurde.</li><li>Die Bestätigungsmeldung muss mindestens 5 Sekunden sichtbar bleiben bevor sie automatisch verschwindet.</li></ul>

**Alternativszenarien:**

* **2. a:** Wenn Nein, wird das Dokument ersetzt und die bestehenden Formatierungen werden entfernt und ignoriert

  **2. c:** Das Einfügen schlägt fehl weil Office.js einen Fehler wirft <ul><li>Die primären Benutzer müssen Fehlermeldungen verfügbar haben um wissen zu können was nicht funktioniert hat und wie sie das Problem beheben können.</li></ul>

**Ergebnis:** Das bestehende Diagramm wurde erfolgreich ersetzt und Formatierungen wurden nach Wunsch beibehalten oder ignoriert.

## Hilfe

**Nutzer:** Primäre Benutzer

**Aufgabe:** Der Nutzer hat Probleme beim erstellen eines Diagramms und fordert Hile an

**Ziel:** Der Nutzer sieht ein Beispiel, wie man ein Diagramm erstellt

**Vorbedingung:** Add-in ist aktiv und Worklfow Diagramm erstellen oder Diagramm vorschaue hat gestartet

**Schnittstelle:** Hilfe-Button

**Ablauf mit Bezug auf Nutzungsanforderungen:**

1. Der Nutzer startet den Workflow und das Add-in lädt <ul><li>Die primären Benutzer müssen anhand des Ladeindikators erkennen können, dass ihre Aktion erfolgreich gestartet wurde und der Vorgang noch läuft.</li></ul>

2. Das Add-in öffnet die Hilfe ohne den aktuellen Workflow zu unterbrechen oder zu blockieren. <ul><li>Die Hilfe darf den Diagrammerstellungsprozess nicht blockieren.</li></ul>

3. Es erscheint eine Hilfe Seite für Workflow Diagramm erstellen <ul><li>Die primären Benutzer müssen in jedem Schritt der Diagrammerstellung oder bei Hilfen nur die für diesen Schritt relevanten Optionen erkennen können.</li></ul>

4. Der Nutzer möchte den Workflow beenden und schließt die Hilfe Seite. Der Nutzer macht weiter in [Diagramm erstellen Workflow - Schritt 2](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Workflows-Nutzungszenarien#diagramm-erstellen) <ul><li>Die primären Benutzer müssen beim erstellen oder einfügen eines Diagramms eine Abbruchmöglichkeit erkennen und auswählen können.</li></ul>

**Alternativszenarien:**

* **3. a:** Es erscheint eine Hilfe Seite für Workflow Diagramm Vorschau

* **4. a:** Der Nutzer möchte den Workflow beenden und schließt die Hilfe Seite. Der Nutzer macht weiter in [Diagramm Vorschau Workflow - Schritt 2](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Workflows-Nutzungszenarien#diagramm-vorschau) 

**Ergebnis:** Der Nutzer bekommt eine relevante Hilfe Seite mit wichtigen Informationen

## Add-in lokal aufsetzen

**Nutzer:** Sekundäre Benutzer

**Aufgabe:** Der Nutzer will das Add-in lokal aufsetzen, verstehen und weiterentwickeln

**Ziel:** Das Add-in eigenständig lokal starten und als Grundlage für eigene Projekte nutzen

**Vorbedingung:** Der Entwickler hat Zugriff auf das GitHub Repository und hat Node.js installiert

**Schnittstelle:** GitHub Repository

**Ablauf mit Bezug auf Nutzungsanforderungen:**

1. Der Sekundäre Benutzer öffnet das GitHub Repository und liest die README-Datei <ul><li>Die sekundären Benutzer müssen in der README-Datei alle notwendigen Schritte zur Installation und zum lokalen Starten des Add-ins erkennen und nachvollziehen können.</li><li>Jeder Installationsschritt muss mit wenigen Sätzen beschrieben sein um die Lesbarkeit zu gewährleisten.</li></ul>

2. Der Sekundäre Benutzer folgt der Installationsanleitung und setzt die lokale Entwicklungsumgebung auf <ul><li>Die lokale Entwicklungsumgebung muss mit wenigen Befehlen startbar sein.</li></ul>

3. Der Sekundäre Benutzer startet das Add-in lokal und testet es in Word Online <ul><li>Die sekundären Benutzer müssen das Add-in lokal starten, testen und weiterentwickeln können.</li></ul>

4. Der Sekundäre Benutzer öffnet den Code und schaut sich die Struktur an <ul><li>Die sekundären Benutzer müssen einzelne Komponenten des Codes erkennen und gezielt anpassen können, ohne den gesamten Code verstehen zu müssen.</li></ul>

**Alternativszenarien:**

* **4. a:** Der Sekundäre Benutzer versteht eine Funktion nicht und sucht nach mehr Kontext in den Kommentaren <ul><li>Jede große Komponente im Code muss mit mindestens einem Kommentar versehen sein der erklärt was sie tut.</li></ul>

  **4. b:** Der Sekundäre Benutzer findet keine passende Komponente und öffnet eine Grafik als Übersicht des Repositorys um die Struktur besser zu verstehen <ul><li>Eine Grafik im Repository muss beschreiben wie das Repository grafisch aufgebaut ist</li></ul>

**Ergebnis:** Der Sekundäre Benutzer hat das Add-in erfolgreich lokal aufgesetzt, den Code verstanden und kann ihn gezielt anpassen.
