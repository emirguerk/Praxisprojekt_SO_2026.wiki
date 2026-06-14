Um die Ergebnisse und die Nutzbarkeit zu untersuchen wurde zu jedem POC folgende Änderungen Codetechnisch gemacht: [POC-Commit](https://github.com/emirguerk/Praxisprojekt_SO_2026/commit/03d8041a8ca453f4b8493f32fc30e8bc39251fb7)

Die POCs wurden in einem tag branch daraufhin gespeichert: [POC-Tag](https://github.com/emirguerk/Praxisprojekt_SO_2026/releases/tag/Proof-of-Concept)

## POC: Kann man ApexCharts Diagramme als Bild in Word Online einfügen

### Beschreibung

Dieser POC testet den zentralen Einfügen Workflow des Add-ins. Ein mit ApexCharts gerendertes Diagramm wird zu Base64 konvertiert und anschließend über insertInlinePictureFromBase64() in Word Online eingefügt. Getestet wird ob das von ApexCharts erzeugte Base64 Format mit Word Online kompatibel ist und ob das eingefügte Bild korrekt und in ausreichender Qualität dargestellt wird.

### Ziel

Es soll herausgefunden werden ob ein mit ApexCharts erstelltes Diagramm ohne zusätzliche Konvertierungsschritte direkt über Office.js in ein Word Online Dokument eingefügt werden kann, und ob das Ergebnis in Bildqualität und Größe den Erwartungen entspricht.

### Exit-Kriterien

* `ApexCharts` liefert ein gültiges Base64-kodiertes Bild
* Das Base64 Bild wird über `insertInlinePictureFromBase64()` ohne Fehler in Word Online eingefügt
* Das eingefügte Diagramm ist klar lesbar. Beschriftungen, Achsen und Farben sind erkennbar

### Fehlerkriterien

* `ApexCharts` liefert ein Format das von `insertInlinePictureFromBase64()` nicht akzeptiert wird
* Das eingefügte Bild ist unscharf, verpixelt oder in falscher Auflösung dargestellt

### Fallbacks

* Liefert `ApexCharts` kein für Word Online kompatibles Format, wird stattdessen über ein Canvas Element gerendert und mit `canvas.toDataURL('image/png')` in ein PNG Base64 umgewandelt. Dieses Base64 wird anschließend wie gewohnt über `insertInlinePictureFromBase64()` eingefügt.

### Ergebnis

Der POC war erfolgreich. ApexCharts liefert ein Base64-kodiertes PNG, das von `insertInlinePictureFromBase64()` direkt und ohne zusätzliche Konvertierungsschritte akzeptiert wird. Das Diagramm ist nach dem Einfügen im Word-Online-Dokument sichtbar.

<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/d9fa964c-2e28-4b99-92dc-4115e28f8200" />

### Nutzbarkeit

Im Add-in kann mit dem Diagramm interagiert werden. Sobald es in das Word-Dokument eingefügt wird, handelt es sich um ein statisches Bild. Eine nachträgliche Interaktion mit dem Diagram ist nicht mehr möglich. Dies ist eine Grenze von `insertInlinePictureFromBase64()`, da die Methode ausschließlich Standbilder in das Dokument einbetten kann und Office-js keine Möglichekit bietet echte Diagramme in ein Word Online Dokument einzubinden. Zusätzlich ist zu beachten dass bei einer kleinen Add-in-Fenstergröße mit vielen Datenpunkten, Spalten oder Reihen die Werte im Diagramm sehr klein werden und sich gegenseitig überschneiden können. Dies beeinträchtigt die Lesbarkeit des Diagramms

<img width="235" height="179" alt="image" src="https://github.com/user-attachments/assets/d947f819-8916-41c4-a19a-78f03eeb2006" />


---

## POC: Cursor-Position mit `context.document.getSelection()` ermitteln

### Beschreibung

Damit ein Diagramm an der richtigen Stelle im Dokument eingefügt werden kann, muss das Add-in zunächst wissen wo sich der Cursor des Nutzers aktuell befindet. Dieser POC testet die Methode context.document.getSelection() die laut Dokumentation die aktuelle Auswahl der Cursor-Position im Dokument zurückgibt.

### Ziel

Es soll herausgefunden werden ob getSelection() zuverlässig die aktuelle Cursor-Position liefert und ob diese Position als Einfügepunkt für ein Diagramm genutzt werden kann.

### Exit-Kriterien

* `getSelection()` liefert ein Range-Objekt zurück das die aktuelle Cursor-Position oder Auswahl repräsentiert
* Das zurückgegebene Range-Objekt kann anschließend als Einfügepunkt für `insertInlinePictureFromBase64()` verwendet werden

### Fehlerkriterien

* `getSelection()` wirft einen Fehler oder gibt ein ungültiges Range-Objekt zurück
* Das zurückgegebene Range-Objekt kann nicht als Einfügepunkt für ein Bild verwendet werden

### Fallbacks

* Wird keine gültige Cursor-Position gefunden, wird das Diagramm stattdessen über `Word.InsertLocation.end` am Ende des Dokuments eingefügt. Der Nutzer wird durch eine Hinweismeldung darüber informiert dass das Diagramm nicht an der erwarteten Stelle, sondern am Dokumentende eingefügt wurde.

### Ergebnis

Der POC war erfolgreich. `getSelection()` liefert ein gültiges Range-Objekt zurück, das die aktuelle Cursor-Position im Dokument repräsentiert. Das Diagramm wird an der Stelle eingefügt, an der sich der Cursor zum Zeitpunkt des Einfügens befindet.

### Nutzbarkeit

Das Einfügen an der Cursor-Position funktioniert zuverlässig. Die Office.js API unterstützt jedoch keine Mehrfachauswahl, sodass ein Diagramm immer nur an genau eine Stelle gleichzeitig eingefügt werden kann. Möchte ein Nutzer dasselbe Diagramm an mehreren Stellen im Dokument platzieren, muss der Einfügevorgang mehrfach manuell wiederholt werden.

---

## POC: Bild mit insertInlinePictureFromBase64() einfügen

### Beschreibung

Damit ein erstelltes Diagramm in das Word Online Dokument übernommen werden kann, muss es als Base64-kodiertes Bild eingefügt werden. Dieser POC testet die Methode `insertInlinePictureFromBase64()`. Getestet wird ob ein gültiges Base64 Bild erfolgreich als InlinePicture im Dokument eingefügt wird.

### Ziel

Es soll herausgefunden werden ob ein Base64 Bild zuverlässig an der vorher ermittelten Cursor-Position eingefügt werden.

### Exit-Kriterien

* Ein gültiges Base64 Bild wird erfolgreich als InlinePicture an der angegebenen Position eingefügt
* Die Option Word.InsertLocation.end funktioniert zuverläContentControlsssig als Einfügeposition

### Fehlerkriterien

* `insertInlinePictureFromBase64()` wirft einen Fehler bei einem gültigen Base64 Bild
* Das eingefügte Bild wird fehlerhaft dargestellt, zum Beispiel falsche Größe oder verpixelt

### Fallbacks

* Schlägt das Einfügen an der ermittelten Cursor-Position fehl, wird ein zweiter Versuch unternommen das Bild über Word.InsertLocation.end am Ende des Dokuments einzufügen.
* Schlägt das Einfügen des Bildes nach wiederholten Versuchen fehl, zum Beispiel weil Office.js einen Fehler wirft, wird der Einfügevorgang abgebrochen und das Dokument bleibt unverändert. Der Nutzer wird über eine Fehlermeldung informiert dass das Diagramm nicht eingefügt werden konnte.

### Ergebnis

Der POC war erfolgreich. Das Base64-kodierte Bild wird über `insertInlinePictureFromBase64()` ohne Fehler eingefügt und ist im Word-Online-Dokument klar sichtbar.

### Nutzbarkeit

Das eingefügte Diagramm verhält sich wie ein echtes Word-Bild. Es kann in der Größe angepasst, verschoben, angepasst werden. Bei einer Skalierung ist das Bild minimal verpixelt, die jedoch das nicht unschärfer machen und die Lesbarkeit des Diagramms nicht beeinträchtigen.
Bei Donut-Diagrammen mit vielen Elementen kann die Legende am unteren Rand leicht abgeschnitten sein. Die Grenze betrifft ApexCharts. Da es nur eine minimaler Schnitt ist, ist das Gesamtbild immernoch ein Donutdiagramm und somit akzeptabel.

<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/d960775d-a9ac-4673-8045-a7990fb45917" />

Zusätzlich ist zu beachten dass bei einem weißen Diagrammhintergrund und weißen Beschriftungen die Werte im eingefügten Bild nicht mehr lesbar sind, wenn es sich um eine mobile UI Ansicht handelt. In einem Donutdiagramm werden Beschriftungen abgeschnitten, wenn man in einer mobilen Ansicht versucht ein Diagramm zu erzeugen, wodurch Inhalt und Context Angaben im Diagram verloren gehen.

<img width="500" height="150" alt="image" src="https://github.com/user-attachments/assets/0aeb0197-04af-4cf6-b244-a092cec7ce81" />


Außerdem erscheint eine Scrollbar auf dem Bild welche sich nicht anklicken lässt und dem Nutzer verwirrend wird, weil der Nutzer versuchen wird mit der Scrollabr zu interagieren.

<img width="500" height="150" alt="image" src="https://github.com/user-attachments/assets/47695f17-eccc-4945-87a5-59f4cadc8c82" />

Aus diesen Erkenntnissen sollte man mitnehmen, dass eine mobile Ansicht Eingrschänkter sein muss wenn man ein Diagramm erzeugen will. Ansonsten wirkt das Bild beim einfügen sehr instabil, es fehlen Inhalte oder eine Scrollbar erscheint mit der man nicht interagieren kann.

---

## POC: Metadaten eines Diagramms mit `customXmlParts` und `ContentControls` speichern

### Beschreibung

Damit ein Nutzer ein bereits eingefügtes Diagramm später wieder öffnen und bearbeiten kann, müssen die zugrunde liegenden Tabellendaten irgendwo im Dokument gespeichert werden. Dieser POC testet ob context.document.customXmlParts.add() und insertContentControl() in Word Online verfügbar sind und ob sich damit Tabellendaten zu einem Diagramm speichern und später wieder zuordnen lassen.

### Ziel

Es soll herausgefunden werden ob die zugrunde liegenden Daten eines Diagramms im Dokument persistent gespeichert werden können, sodass das Add-in sie beim erneuten Öffnen wiederfinden und zur Bearbeitung laden kann.

### Exit-Kriterien

* Ein `ContentControl` kann einem InlinePicture eindeutig zugeordnet werden, sodass mehrere Diagramme im Dokument unterscheidbar bleiben
* `context.document.customXmlParts.add()` ist in Word Online ausführbar
* Die gespeicherten Daten können über `customXmlParts.getItem()` zuverlässig wieder ausgelesen werden

### Fehlerkriterien

* `customXmlParts.add()` wirft einen Fehler
* Mehrere ContentControls oder XML Parts mit demselben Tag lassen sich nicht eindeutig einem bestimmten Diagramm zuordnen
* Die Dateigröße des Dokuments steigt durch gespeicherte Metadaten signifikant an

### Fallbacks

* Können mehrere ContentControls mit demselben Tag nicht unterschieden werden, generiert das Add-in automatisch eine eindeutige ID die als Tag gesetzt wird. Für alle tags soll das gemacht werden. Anschließend soll nochmal versucht werden das ausgewählte Diagramm zu öffnen im Add-in.
* Schlägt `customXmlParts.add()` fehl, wird das Diagramm trotzdem normal eingefügt, aber ohne gespeicherte Metadaten. Der Nutzer erhält eine Information, dass das Diagramm wurde eingefügt,aber eine spätere Aktualisierung über das Add-in ist für dieses Diagramm nicht möglich.

### Ergebnis

Ein `ContentControl` kann einem eingefügten Bild zugeordnet und mit einem eindeutigen Tag versehen werden, sodass mehrere Diagramme im Dokument unterscheidbar bleiben. Ähnlich verhält sieht es sich mit customXmlParts aus. Dabei werden Diagramm Daten im Dokument selbst als custom XML gespeichert und bleiben damit persistent erhalten. In Konbination mit ContentControls und customsXmlParts ist es möglich für ein beliebiges eingefügtes Bild Daten abzuspeichern und später wieder aufzurufen.

### Nutzbarkeit

Da der ContentControl versteckt werden kann, ist er für den Nutzer nicht sichtbar und das Dokument wirkt unverändert. Solange das Bild nicht gelöscht wird, bleibt der zugehörige ContentControl mit seinem Tag erhalten. Der Nutzer bemerkt nicht dass dem Bild ein ContentControl zugeordnet ist und interagiert weiterhin mit einem ganz normalen Word-Bild. Wird jedoch ein Bild mit ContentControls im Dokument gelöscht, bleiben die zugehörigen customXmlParts weiterhin im Dokument bestehen und werden nicht automatisch entfernt. Um Einträge auch aus dem customXmlParts zu bereinigen, muss der Nutzer aufgefordert werden das Dokument einmal zu synchronisieren, damit das Add-in die nicht mehr benötigten customXmlParts gezielt löschen kann. Bei einer großen Anzahl an gespeicherten customXmlParts kann dies die Ladezeit des Dokuments negativ beeinflussen.

---

## POC: Bestehendes Bild ersetzen ohne Eigenschaften zu verlieren

### Beschreibung

Beim Aktualisieren eines Diagramms soll das bestehende Bild im Dokument durch ein neues ersetzt werden, ohne dass der Nutzer vorgenommene Anpassungen wie Größe, Alt-Text oder Titel erneut vornehmen muss. Das POC testet ob beim Ersetzen die Eigenschaften width, height, altTextDescription und altTextTitle des alten Bildes auf das neue Bild übertragen werden können.

### Ziel

Es soll herausgefunden werden ob die relevanten Eigenschaften eines bestehenden Bildes vor dem Ersetzen ausgelesen und nach dem Einfügen des neuen Bildes wiederhergestellt werden können, und welche Eigenschaften dabei unwiederbringlich verloren gehen.

### Exit-Kriterien

* width, height, altTextDescription und altTextTitle des alten Bildes können vor dem Ersetzen erfolgreich ausgelesen werden
* Diese Eigenschaften können nach dem Einfügen des neuen Bildes erfolgreich auf das neue Bild übertragen werden

### Fehlerkriterien

* Eine oder mehrere der Eigenschaften können nicht ausgelesen oder nicht auf das neue Bild übertragen werden

### Fallbacks

* Können Eigenschaften nicht automatisch übertragen werden, wird das neue Bild trotzdem eingefügt ohne übernommene Formatierungen. Dabei wird der Nutzer informiert.

### Ergebnis

Die Eigenschaften `width, height, altTextDescription und altTextTitle` des bestehenden Bildes können vor dem Ersetzen erfolgreich ausgelesen und auf das neu eingefügte Bild übertragen werden.

### Nutzbarkeit

Die Übertragung der Formatierungseigenschaften ist auf `width, height, altTextTitle und altTextDescription` beschränkt. Weitergehende Formatierungen wie Rotation, Drehung oder individuelle Styling-Anpassungen werden von der Office.js API nicht unterstützt und gehen beim Ersetzen unwiederbringlich verloren. Der Nutzer muss darauf hingewiesen werden dass diese Anpassungen nach einer Aktualisierung des Diagramms manuell erneut vorgenommen werden müssen.