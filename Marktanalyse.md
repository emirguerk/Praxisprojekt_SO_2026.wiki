## Vorgehen

Um den Workflow und die Benutzeroberfläche des Add-ins sinnvoll gestalten zu können, werden bestehende Tools untersucht die eine ähnliche Funktionalität anbieten. Ziel der Analyse ist es herauszufinden wie Anwendungen eine Diagrammerstellung ermöglichen. Dazu werden folgende Fragen untersucht:

**Einstieg und erster Eindruck:**

* Wie startet der Nutzer den Prozess der Diagrammerstellung?

**Diagrammtyp Auswahl:**

* Wie wählt der Nutzer den Diagrammtyp aus?
* Kann der Nutzer den Diagrammtyp nachträglich wechseln?

**Dateneingabe:**

* Wie gibt der Nutzer seine Daten ein?
* Was passiert wenn der Nutzer falsche Daten eingibt?

**Vorschau und Anpassung:**

* Gibt es eine Vorschau des fertigen Diagramms bevor es übernommen wird?
* Kann der Nutzer Farben, Beschriftungen oder Größe anpassen?

**Einfügen und Ergebnis:**

* Wie fügt der Nutzer das fertige Diagramm ein?
* Gibt es ein Feedback nach dem Einfügen?

**Gesamter Workflow:**

* Was ist Positiv aufgefallen?
* Was ist Negative aufgefallen?

Untersucht werden die folgenden Tools: **Google Docs, Datawrapper und Mermaid**.

***

## Google Docs Charts

Was sind Google Docs Charts: [siehe Link](https://support.google.com/docs/topic/1361474?hl=de&sjid=17704137852259076592-EU)

### Wie startet der Nutzer den Prozess der Diagrammerstellung?

In Google Docs startet der Nutzer den Prozess über das Einfügen-Menü in der Ribbon-Leiste. Dort hat der Benutzer zwei Möglichkeiten. Entweder verknüpft er ein bereits in Google Sheets erstelltes Diagramm direkt in das Dokument, oder er fügt ein neues Diagramm ein das automatisch mit Zufallswerten befüllt wird. Im zweiten Fall muss der Nutzer die Daten nachträglich in Google Sheets bearbeiten.

### Wie wählt der Nutzer den Diagrammtyp aus?

<img width="465" height="320" alt="{6874C3BA-BFF2-4BA6-8AD1-B84C11348838}" src="https://github.com/user-attachments/assets/dc2e57bd-f3dd-4eb3-aa4c-78cbb5ff4057" />

Der erste Weg ist das direkte Erstellen eines neuen Diagramms über das Einfügen-Menü wo der Nutzer zwischen Balken, Säulen und Kreisdiagramm wählen kann. Das Diagramm wird dann automatisch mit Zufallswerten erstellt und der Nutzer muss die Daten nachträglich in Google Sheets anpassen.

<img width="481" height="284" alt="{F3A943B4-0BB1-45A5-A06A-2C61E3264B26}" src="https://github.com/user-attachments/assets/f2f104bb-7a2e-4f36-a7a6-d6585a03e11c" />
<img width="174" height="369" alt="{5FDBA3F3-4527-4BE5-BECA-8DADD176CE8F}" src="https://github.com/user-attachments/assets/2db3097c-3d2d-499c-a537-8eacd0f94f35" />

Der zweite Weg ist das Einfügen eines bestehenden Diagramms aus Google Sheets. Dabei öffnet sich ein erstes Pop-up das alle vorhandenen Google Sheets Dateien auflistet werden ohne Vorschau. Der Nutzer muss blind eine Datei auswählen woraufhin sich ein zweites Pop-up öffnet das die in dieser Datei enthaltenen Diagramme mit einer kleinen Vorschau anzeigt werden. Entspricht keines der Diagramme den Erwartungen des Nutzers muss er zurückgehen und eine andere Datei auswählen und den Prozess wiederholen.

### Kann der Nutzer den Diagrammtyp nachträglich wechseln?

<img width="248" height="108" alt="{4804E242-2609-4AF2-AEB5-B183308020F8}" src="https://github.com/user-attachments/assets/a174365b-d956-4cfd-8466-09cbebf9807b" />

Ein nachträglicher Wechsel des Diagrammtyps ist in Google Docs nicht direkt möglich. Der Nutzer muss zunächst das Diagramm in Google Sheets öffnen, dort den Diagrammtyp ändern und anschließend die Verknüpfung in Google Docs aktualisieren um die Änderung zu übernehmen.

### Wie gibt der Nutzer seine Daten ein?

<img width="231" height="88" alt="image" src="https://github.com/user-attachments/assets/3460138a-c1d6-4250-8beb-4918b82f0bed" />

Die Dateneingabe erfolgt über eine einfache Tabelle mit Spalten und Reihen. Um ein Diagramm zu erstellen reicht bereits eine einzelne Spalte oder Reihe mit Werten aus.

### Was passiert wenn der Nutzer falsche Daten eingibt?

<img width="352" height="292" alt="image" src="https://github.com/user-attachments/assets/5cd5466c-e0a0-4c63-9ce8-46355a4b3962" />
<img width="273" height="259" alt="{A6977A95-BB93-4A35-8830-E716B6D05118}" src="https://github.com/user-attachments/assets/30addbf3-110f-43ea-88b7-c03d4fd42e8b" />

Gibt der Nutzer fehlerhafte oder ungültige Daten ein erscheint keine Fehlermeldung. Die betroffenen Daten werden im Diagramm ignoriert und nicht angezeigt. Der Nutzer erhält kein Feedback darüber was falsch ist.

### Gibt es eine Vorschau des fertigen Diagramms bevor es übernommen wird?

Nein, es wird lediglich das Diagramm eingefügt und man kann es in Echt-Zeit auf Google Sheets bearbeiten.

### Kann der Nutzer Farben, Beschriftungen oder Größe anpassen?

<img width="225" height="438" alt="{F9C476C0-A2F7-4574-9826-7060B15C74C1}" src="https://github.com/user-attachments/assets/d7ab090d-1b6f-4a4b-8f2a-bf56beaa1378" />

Es werden viele Anpassungsmöglichkeiten für Diagramme angeboten. Der Nutzer kann Farben, Schriftarten, Schriftgrößen, Formatierungen und weitere Eigenschaften des Diagramms anpassen. Die Anpassungen werden direkt in Google Sheets vorgenommen und über die Verknüpfung in Google Docs übernommen.

### Wie fügt der Nutzer das fertige Diagramm ein?

Der Nutzer wählt ein Diagramm aus Google Sheets aus und klickt auf Einfügen. Das Diagramm wird dann als Bild in das Google Docs Dokument eingefügt.

### Gibt es ein Feedback nach dem Einfügen?

<img width="315" height="45" alt="{1BDEE751-BF19-4E51-B060-32DBA96C5F9C}" src="https://github.com/user-attachments/assets/d37a51fa-52b3-4a25-aacb-174cd0d83f04" />

Nach dem Einfügen eines bestehenden Diagramms erscheint kein Feedback. Das Diagramm wird in das Dokument eingefügt. Wird jedoch ein neues Diagramm mit Zufallswerten erstellt erscheint unten links kurz ein Pop-up mit einem Link zur zugehörigen Google Sheets Datei wo der Nutzer die Daten bearbeiten kann.

### Was ist positiv aufgefallen?

* Die Dateneingabe erfolgt über eine einfache Tabelle die für die meisten Nutzer vertraut sind.
* Es reicht bereits eine einzelne Spalte oder Reihe um ein Diagramm zu erstellen.
* Die umfangreichen Anpassungsmöglichkeiten für Farben, Schriftarten und Formatierungen geben dem Nutzer viel Kontrolle über das Endergebnis
* Die kleine Vorschau beim Einfügen eines bestehenden Diagramms hilft dem Nutzer das richtige Diagramm zu identifizieren

### Was ist negativ aufgefallen?

* Der Prozess setzt voraus dass der Nutzer Google Sheets kennt und versteht.
* Beim Einfügen eines bestehenden Diagramms gibt es keine Vorschau des Dateiinhalts. Der Nutzer muss zuerst eine Datei auswählen um Vorschau zu erhalten
* Fehlerhafte Dateneingaben werden ignoriert ohne Fehlermeldung. Der Nutzer weiß nicht warum Daten fehlen
* Ein nachträglicher Wechsel des Diagrammtyps erfordert einen Wechsel zwischen Google Sheets und dann über eine Verknüpfung in Google Docs.
* Nach dem Einfügen eines bestehenden Diagramms gibt es kein Feedback

***

## Datawrapper

Was ist Datawrapper: [siehe Link](https://www.datawrapper.de/)

### Wie startet der Nutzer den Prozess der Diagrammerstellung?

<img width="140" height="129" alt="{F696B163-7AA8-487C-9D26-12D931463D52}" src="https://github.com/user-attachments/assets/225b7b1b-3bec-4261-a50c-41ab581e0084" />

Über eine Navigationsleiste kann man ganz einfach ein neues Diagramm erzeugen.

### Wie wählt der Nutzer den Diagrammtyp aus?

<img width="475" height="259" alt="{D31CAFFA-D2B0-476E-964B-FBDCCB5A9DE1}" src="https://github.com/user-attachments/assets/37c731fa-c735-44a3-a65e-87440e6cc6c6" />

Nachdem der Benutzer Daten in eine Tabelle eingetragen hat, kann im 3. Schritt das Diagramm angepasst werden. Dazu gehört auch, dass man ein Diagramm Typ auswählen kann.


### Kann der Nutzer den Diagrammtyp nachträglich wechseln?

<img width="424" height="445" alt="{DE902B79-20C3-4EE7-90A7-79BBF1B825E8}" src="https://github.com/user-attachments/assets/ce16991c-08a7-4fc6-9bf0-5f51f8b04762" />

Ein nachträglicher Wechsel des Diagrammtyps ist nach dem Export nicht möglich. Möchte der Nutzer Änderungen vornehmen muss er das Diagramm erneut in Datawrapper öffnen, dort anpassen und anschließend wieder herunterladen oder neu einbinden. Es gibt keine direkte Möglichkeit ein bereits exportiertes oder eingebettetes Diagramm nachträglich zu bearbeiten.

### Wie gibt der Nutzer seine Daten ein?

<img width="581" height="260" alt="{49179E7A-9ADF-41A7-9334-10EE988366F9}" src="https://github.com/user-attachments/assets/e457e7a2-1724-4aa1-ad71-51ea0dff6da0" />

Die Dateneingabe erfolgt über eine einfache Tabelle mit Spalten und Reihen. Um ein Diagramm zu erstellen reicht bereits eine einzelne Spalte oder Reihe mit Werten aus.

### Was passiert wenn der Nutzer falsche Daten eingibt?

<img width="126" height="369" alt="{588780AF-6265-4DB6-803A-5D9FC51DDBEA}" src="https://github.com/user-attachments/assets/92a0bde8-d2d2-419c-b239-d5786bc6bf17" />
<img width="463" height="331" alt="{9ADD70AB-1348-41C9-99CB-2F477AC341EB}" src="https://github.com/user-attachments/assets/248f93fa-b50e-4921-b081-3b10b073c44c" />

Datawrapper zeigt eine kurze Warnung dass bestimmte Daten nicht gelesen werden können. Geht der Nutzer jedoch zum nächsten Schritt weiter wird die betroffene Spalte einfach nicht im Diagramm angezeigt ohne weitere Fehlermeldung.

### Gibt es eine Vorschau des fertigen Diagramms bevor es übernommen wird?

Ja, es wird das Diagramm im 3.Schritt angezeigt und man kann es in bearbeiten.

### Kann der Nutzer Farben, Beschriftungen oder Größe anpassen?

<img width="393" height="482" alt="{6A4D508F-9E12-4BBB-9794-BE6AF4B42BF1}" src="https://github.com/user-attachments/assets/b80433f4-e4b5-486f-81ef-348db06314de" />

Es werden viele Anpassungsmöglichkeiten für Diagramme angeboten. Der Nutzer kann Farben, Schriftarten, Schriftgrößen, Formatierungen und weitere Eigenschaften des Diagramms anpassen.

### Wie fügt der Nutzer das fertige Diagramm ein? Gibt es ein Feedback nach dem Einfügen?

Es existiert kein Einfügen. Man ladet das Diagramm herunter und fügt es in eine Webseite ein.

### Was ist Positiv aufgefallen?

* Der Einstieg ist sehr einfach und erfolgt über die Navigationsleiste.
* Die Dateneingabe über eine einfache Tabelle ist vertraut.
* Der Prozess ist klar in Schritte gegliedert was den Workflow nachvollziehbar macht
* Es gibt eine Vorschau des Diagramms im dritten Schritt die dem Nutzer zeigt wie das Ergebnis aussieht bevor es exportiert wird
* Umfangreiche Anpassungsmöglichkeiten für Farben, Schriftarten und Formatierungen geben dem Nutzer viel Kontrolle

### Was ist negativ aufgefallen?

* Datawrapper ist kein Add-in und kann nicht direkt in Word Online integriert werden. Es ist nur für Powerpoint verfügbar. [Beweis](https://marketplace.microsoft.com/de-de/search/products?page=1&search=Datawrapper)
* Nach dem Export gibt es keine Möglichkeit das Diagramm nachträglich zu bearbeiten ohne den gesamten Prozess zu wiederholen
* Falsche Dateneingaben werden nur kurz angezeigt. Geht der Nutzer weiter erhält er keine weitere Fehlermeldung
* Es gibt keine direkte Einfüge Funktion in ein Word Online Dokument. Der Nutzer muss das Diagramm herunterladen und manuell einfügen

***

## Mermaid

Was ist Mermaid: [siehe Link]([Mermaid](https://marketplace.microsoft.com/en-us/product/office/WA200006214?tab=Overview)

### Wie startet der Nutzer den Prozess der Diagrammerstellung?

<img width="721" height="104" alt="image" src="https://github.com/user-attachments/assets/d61191df-1ff5-4925-b21f-7011833950a1" />
<img width="255" height="520" alt="{8E4C25D1-1F16-4105-AB52-0610D89CC76D}" src="https://github.com/user-attachments/assets/ad8a0a4c-83bf-4feb-bf94-d05a14d8d5d3" />

Im Word Online Einfügen Menü findet man das Add-in um eine Diagramm einzufügen. Dort kann mna eine neues Diagramm in Mermaid erstellen und in sein Dokument einfügen.

### Wie wählt der Nutzer den Diagrammtyp aus? Kann der Nutzer den Diagrammtyp nachträglich wechseln?

<img width="342" height="202" alt="image" src="https://github.com/user-attachments/assets/2b738cf8-d111-4dc7-a529-73f16f3b885f" />

In Mermaid erfolgt die Auswahl des Diagrammtyps nicht über eine Benutzeroberfläche sondern über einen Code Editor. Der Nutzer schreibt direkt im Code welchen Diagrammtyp er benötigt. Das setzt voraus dass der Nutzer die Mermaid Syntax kennt und versteht. Der Nutzer kann den Diagrammtyp nachträglich ändern indem er den Code im Editor anpasst. Über eine Benutzerschnittstelle "Update all diagrams" des Add-ins werden die Änderungen dann auf alle Diagramme angewendet.

### Wie gibt der Nutzer seine Daten ein? Was passiert wenn der Nutzer falsche Daten eingibt?

<img width="538" height="341" alt="{7DEBDC1F-2365-4527-806C-BAE63E2A82D1}" src="https://github.com/user-attachments/assets/779cafa0-03d8-4ae0-ba18-3cf8d50bd33d" />

Die Dateneingabe erfolgt ausschließlich über den Code Editor. Der Nutzer muss die Werte direkt im Code anpassen. Bei fehlerhaften Eingaben erscheint ein Syntax Fehler im Editor. Das Diagramm kann in diesem Fall nicht eingefügt werden bis der Fehler behoben wurde.

### Gibt es eine Vorschau des fertigen Diagramms bevor es übernommen wird?

<img width="551" height="345" alt="{A6425BB8-A4F9-4F83-9209-9A88BD42FC27}" src="https://github.com/user-attachments/assets/920c627a-b029-4b8b-856a-9c25a6ddf563" />

Neben den Code Editor wird in Echt-Zeit eine Vorschau erstellet.

### Kann der Nutzer Farben, Beschriftungen oder Größe anpassen?

Ja, Anpassungen sind möglich aber ausschließlich über die Mermaid Syntax im Code Editor. Um ein Diagramms zu bearbeiten muss die Mermaid Styling Syntax direkt im Code eingebunden werden. Das bedeutet der Nutzer muss Styling Klassen kennen und korrekt anwenden um Farben, Schriftgrößen oder Beschriftungen anzupassen.

### Wie fügt der Nutzer das fertige Diagramm ein?

<img width="165" height="88" alt="{E583FC16-2EF2-46CA-85BB-FBDAEC28867C}" src="https://github.com/user-attachments/assets/fee851e8-6b32-4f89-a383-d680015d6620" />
<img width="253" height="468" alt="{18F9845F-AF1F-4AAC-9023-7EA0C3585FA5}" src="https://github.com/user-attachments/assets/9e5e04cf-5903-4523-ab80-92efb226beab" />

Der Nutzer hat zwei Möglichkeiten ein Diagramm einzufügen. Entweder öffnet er ein bereits bestehendes Mermaid Diagramm und fügt es in das Dokument ein oder er wählt ein Diagramm direkt in Mermaid aus und fügt es als Bild in Word Online ein.

### Gibt es ein Feedback nach dem Einfügen?

<img width="253" height="511" alt="{E9976BA4-6D35-42D2-8178-DF052F389A01}" src="https://github.com/user-attachments/assets/b76249c1-32f5-46b3-933d-9ed0536ef34b" />
<img width="252" height="487" alt="{1F11D18C-E59F-4CCF-A105-63D0B9FF0EFB}" src="https://github.com/user-attachments/assets/04679832-b3c8-4609-b7da-f0849e6e4bd6" />

Man bekommt im Add-in einen Ladeindikator während das Diagramm als Bild eingefügt wird.

### Was ist Positiv aufgefallen?

* Das Add-in ist direkt über das Word Online Einfügen Menü zugänglich
* Eine Echtzeit-Vorschau neben dem Code Editor gibt dem Nutzer sofortiges Feedback über das Ergebnis
* Nachträgliche Änderungen am Diagrammtyp sind möglich indem der Code angepasst wird
* Ein Ladeindikator beim Einfügen informiert den Nutzer dass der Prozess läuft

### Was ist Negative aufgefallen?

* Die gesamte Bedienung basiert auf Code. Ohne Kenntnisse der Mermaid Syntax kann der Nutzer weder ein Diagramm erstellen noch anpassen
* Es gibt keine grafische Benutzeroberfläche für die Dateneingabe oder Diagrammauswahl
* Anpassungen von Farben, Schriftgrößen und Beschriftungen erfordern zusätzliche Syntax Kenntnisse
* Fehlerhafte Eingaben führen zu Syntax Fehlern die für unerfahrene Nutzer schwer verständlich sein könnten
