# Exposé – Entwicklung eines Add-ins für die Erstellung von Diagrammen in Word Online durch Untersuchung des Nutzungskontextes und der technischen Möglichkeiten der Office.js API

## Ausgangssituation

Microsoft Word Online ist eine Webanwendung die weltweit von Millionen von Nutzern für die Erstellung von Dokumenten genutzt wird (Bill 
Doll: [Why you should use Office for the web](https://techcommunity.microsoft.com/blog/microsoft_365blog/why-you-should-use-office-for-the-web/567060), 20.Mai.2019). Im Gegensatz zur Desktop-Version von Word fehlt in Word Online die Möglichkeit, 
Diagramme direkt zu erstellen und einzufügen ([Microsoft Support: How can I add "charts" to "insert" options in online Office 365 word?](https://learn.microsoft.com/en-us/answers/questions/5378832/how-can-i-add-charts-to-insert-options-in-online-o), 
21.August.2024). 

Nutzer die in Word Online arbeiten und Diagramme in ihre Dokumente einbinden möchten, sind auf einen umständlichen Prozess mit Excel 
Online angewiesen. Excel Online ist eine weitere Webanwendung zur Verarbeitung und Visualisierung von Daten. Sie ist wie Word Online ein 
Teil von Microsoft 365 und erfordert keine Installation. Aktuell müssen Nutzer Excel Online öffnen, dort ein Diagramm erstellen, es als 
einfaches Bild kopieren und in Word Online Dokument einfügen. 

Dieser Prozess bringt mehrere Probleme mit sich. Beim Kopieren aus Excel Online und Einfügen in Word Online gehen Formatierungen, 
Beschreibungen, Alt-Texte und Untertitel verloren. Bei jeder Aktualisierung der Daten beginnt der gesamte Prozess von vorne. Darüber hinaus 
benötigen Nutzer Excel Kenntnisse obwohl sie eigentlich nur ein Dokument in Word Online erstellen möchten.

***

## Zielsetzung

Ziel dieses Projekts ist die Entwicklung eines einfachen Prototyps eines Add-ins für Word Online, mit dem Nutzer direkt in Word Online 
Diagramme aus ihren Daten erstellen und einfügen können, ohne dafür den Umweg über Excel Online gehen zu müssen. Unter einem 
einfachen Prototyp wird in dieser Arbeit, eine minimale Version des Add-ins gebaut, die ausschließlich die zentralen Funktionen bereitstellt, 
die für die Untersuchung der Forschungsfragen notwendig sind. Dazu gehört ein verständlicher Workflow, sodass Nutzer Diagramme erstellen 
und bearbeiten können. Der Prototyp soll ohne großen Aufwand lauffähig sein, da der Fokus auf die Beantwortung der Forschungsfragen liegt 
und nicht auf der Entwicklung eines vollständigen Endproduktes. Aus diesem Grund wird der Prototyp auch nicht im Microsoft Marketplace 
veröffentlicht, orientiert sich jedoch an den offiziellen Microsoft Richtlinien für Office Add-ins. Eine Veröffentlichung würde den Rahmen des 
Projekts sprengen und würden keinen Mehrwert für die Beantwortung der Forschungsfragen liefern.

Der Schwerpunkt dieser Arbeit umfasst zwei Bereiche. Zum einen soll untersucht werden, was Nutzer von einer solchen Lösung erwarten und 
wie der gesamte Workflow gestaltet sein muss damit sie effizient und einfach bedienbar ist. Dabei wird nicht nur die Benutzeroberfläche 
betrachtet, sondern der vollständige Ablauf, um ein Diagramm in Word Online zu erzeugen. Zum anderen soll geprüft werden was technisch 
mit der Office.js API möglich ist und wo ihre Grenzen liegen und wie diese technischen Rahmenbedingungen die Nutzbarkeit des Prototyps 
beeinflussen. In diesem Zusammenhang soll dokumentiert werden, wie die API-Beschränkungen den Prototypen betreffen und wie diese die 
Benutzererfahrung einschränken. 

***

## Forschungsfragen

* Wie kann der gesamte Workflow eines Word‑Online‑Add‑ins zur Erstellung von Diagrammen aus tabellarischen Daten gestaltet werden, damit der Prototyp für Nutzer einfach bedienbar ist?

* Welche technischen Möglichkeiten und Grenzen bietet die Office.js API für die Entwicklung eines Diagramm-Add-ins in Word Online, und wie beeinflussen diese die Nutzbarkeit der Anwendung?

***

## Motivation

Die Entwicklung mit der Office API ist spannend, da es sich nicht um eine gewöhnliche Webanwendung handelt, sondern um ein Produkt das 
direkt mit einer bestehenden Word Online Anwendung interagiert und kommuniziert. Diese Art der Entwicklung ist etwas Einzigartiges.
 
Die Entwicklung eines Office Add-in ist die erste Erfahrung. Das Projekt soll als Herausforderung dienen, um Entwicklungserfahrung zu 
erweitern und neue Technologien kennenzulernen. Die Erfahrung als Medieninformatiker soll dabei helfen, technische und digitale Lösungen 
zu entwickeln und diese mit dem Nutzerkontext zu verbinden.

***

## Relevanz und Praxisbezug

Die fehlende Diagrammfunktion betrifft Millionen von Nutzern die täglich mit Word Online arbeiten. Da kein Add-in im Microsoft Marketplace aktuell  existiert, besteht eine Marktlücke die bisher nicht adressiert wurde. Diese Arbeit löst damit ein Problem das viele Nutzer von Word Online täglich betrifft.

Der Praxisbezug dieser Arbeit ist ein funktionierendes Add-in das direkt in Word Online eingesetzt werden kann. Die Arbeit richtet sich an alle Nutzer die Word Online als Arbeitsumgebung nutzen und dabei auf Diagramme angewiesen sind. Dazu gehören Büromitarbeiter die Berichte erstellen oder Studierende die wissenschaftliche Arbeiten verfassen oder Projektmanager die regelmäßig Daten in Dokumenten visualisieren.

***

## Methodisches Vorgehen

Das Projekt wird nutzerzentriert durchgeführt und gliedert sich in folgende Phasen:

* **Planung und Grundlagen erarbeiten:** Zu Beginn werden die organisatorischen Grundlagen erarbeitet. Dazu gehören die Auseinandersetzung mit dem Thema, die Recherche relevanter Quellen sowie die Erstellung eines strukturierten Zeitplans.

* **Nutzungskontext analysieren und UX Konzept mit Workflows entwickeln:** In dieser Phase wird untersucht wer das Add-in nutzt und welche Anforderungen sich daraus ergeben. Auf Basis des Nutzungskontextes wird ein Konzept mit Workflows für die Benutzeroberfläche entwickelt. 

* **Prototypische Umsetzung der Benutzeroberfläche erproben:** Das entwickelte UX Konzept wird prototypisch umgesetzt und im Hinblick auf die erste Forschungsfrage erprobt.

* **Technische Möglichkeiten und Grenzen der Office.js API untersuchen:** Die Office.js API wird auf ihre Möglichkeiten und Grenzen untersucht und die Ergebnisse werden dokumentiert.

* **Technische Machbarkeit erproben:** Auf Basis der technischen Analyse wird die Machbarkeit des Add-ins erprobt und im Hinblick auf die zweite Forschungsfrage untersucht.

* **Vollständige Implementierung des Add-ins:** Abschließend wird das Add-in vollständig entwickelt und umgesetzt.

***

## Erwartete Ergebnisse

* Dokumentierter Nutzungskontext als Grundlage für die Gestaltungsentscheidungen und Workflows

* Dokumentierte Gestaltungsentscheidungen und Interaktionskonzepte

* Dokumentierte Analyse der technischen Möglichkeiten und Grenzen der Office.js API

* Konzeption und prototypische Umsetzung der Benutzeroberfläche des Add-ins

* Funktionierendes Word Online Add-in das Nutzern ermöglicht aus Tabellen Daten Diagramme zu erstellen und direkt in Word Online einzufügen

***

## Arbeitsschritte und Zeitplanung

### Meilenstein 1: Planung und Zeitplan festlegen

**Deadline:** 03.05.2026

In dieser Phase werden die theoretischen und organisatorischen Grundlagen des Projekts erarbeitet:

* [Concept-Map erstellen](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Concept%E2%80%90Map)
* [Technische Architektur Entscheidungen](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Technische-Architektur-Entscheidungen)
* [Meilenstein und Zeitplan festlegen](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Meilenstein-und-Zeitplan-Planung)
* [Quellensuche](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Quellensuche)
* [10 - Mögliche Titel](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Projekt%E2%80%90Titel)
* [Exposé Homepage](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki)
* [Add‐In Grundgerüst aufbauen](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Add%E2%80%90In-Grundger%C3%BCst)
* [Rahmenwerk für ein Office Add‐in](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Rahmenwerk-f%C3%BCr-ein-Office-Add%E2%80%90in)

### Meilenstein 2: UX Grundlagen aufstellen

**Deadline:** 17.05.2026

In dieser Phase werden Grundlagen untersucht, um einen Nutzungskontext analysieren zu können. Außerdem werden Ist‑Szenarien geschrieben und es wird eine Markanalyse gemacht. Dieser Meilenstein soll am Ende als Basis für den kommenden Meilenstein dienen.

* [10 Usability Heuristics](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/10-Usability-Heuristics)
* [Usability und User Experience](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Basiswissen-Usability-und-User-Experience)
* [Marktanalyse](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Marktanalyse)
* [Ist-Szenarien](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Ist%E2%80%90Szenarien)

### Meilenstein 3: UX Konzept mit Workflows definieren

**Deadline:** 31.05.2026

In dieser Phase wird der Nutzungskontext im Hinblick auf die erste Forschungsfrage analysiert und daraus werden Workflows entwickelt.

* [Stakeholderanalyse](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Stakeholderanalyse)
* [Persona](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Persona)
* [Erfodernisse und Anforderungen](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Erfordernisse-und-Anforderungen)
* [Workflows/UseCase entwicklen](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Workflows-Nutzungszenarien)
* [FlowCharts erstellen](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Nutzungszenarien-Flowchart)

### Meilenstein 4: Technische Analyse Office.js mit POCs

**Deadline:** 14.06.2026

In dieser Phase werden die technischen Möglichkeiten und Grenzen der Office.js‑API systematisch untersucht und dokumentiert. Auf Basis dieser Recherche sollen Proofs of Concept für die Workflows entstehen.

* [Technischen Möglichkeiten und Grenzen der Office.js‑API](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Technische-M%C3%B6glichkeiten-und-Grenzen-der-Office.js%E2%80%91API)
* [Nutzbarkeit an den Workflows untersuchen](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Proof-of-Concept)
* [POCs aufstellen für die Workflows](https://github.com/emirguerk/Praxisprojekt_SO_2026/releases/tag/Proof-of-Concept)

### Meilenstein 5: UI-Design

**Deadline:** 21.06.2026

In dieser Phase wird die UI in Figma gebaut.

* [Style Guide - Design](https://github.com/emirguerk/Praxisprojekt_SO_2026/wiki/Style-Guide-%E2%80%90-Design)

### Meilenstein 6: Implementierung Part 1

**Deadline:** 05.07.2026

In dieser Phase wird das Add-in vollständig entwickelt und umgesetzt.

* Add-in Task Pane
* Add-in Dialog für Diagramm bearbeiten, ~~Diagramm vorschau und Diagramme einfügen~~
* ~~Hilfe Seiten~~
* ~~Github Guide und Deployment~~

### Meilenstein 6: Implementierung Part 2

**Deadline:** 19.07.2026

In dieser Phase wird das Add-in vollständig entwickelt und umgesetzt.

* Diagramm vorschau und Diagramme einfügen
* Hilfe Seiten
* Github Guide und Deployment

### Meilenstein 7: Abschlussvortrag

**Deadline:** 29.07.2026

In dieser Phase werden die Ergebnisse des Projekts zusammengefasst und präsentiert.

### Meilenstein 8: Wissenschaftliche Arbeit

**Deadline:** 09.08.2026

In dieser Phase werden die gewonnenen Erkenntnisse und Ergebnisse des Projekts schriftlich dokumentiert und ausgearbeitet.

***

## Verweis auf Fachliteratur 

* Microsoft Support: [How can I add "charts" to "insert" options in online Office 365 word?](https://learn.microsoft.com/en-us/answers/questions/5378832/how-can-i-add-charts-to-insert-options-in-online-o)

* Microsoft Support: [Insert a chart from an Excel spreadsheet into Word](https://support.microsoft.com/en-us/office/insert-a-chart-from-an-excel-spreadsheet-into-word-0b4d40a5-3544-4dcd-b28f-ba82a9b9f1e1)

* Microsoft 365 Blog: [Why you should use Office for the web](https://techcommunity.microsoft.com/blog/microsoft_365blog/why-you-should-use-office-for-the-web/567060)

* Microsoft Word Javascript API Referenz: [Microsoft Build 2026](https://learn.microsoft.com/de-de/javascript/api/word?view=word-js-preview)

* Microsoft Word Javascript API Referenz: [Word JavaScript preview APIs](https://learn.microsoft.com/en-us/javascript/api/requirement-sets/word/word-preview-apis?view=word-js-preview)

* Microsoft Word Javascript API Referenz: [Word JavaScript API requirement sets](https://learn.microsoft.com/en-us/javascript/api/requirement-sets/word/word-api-requirement-sets?view=word-js-preview)

* Usability Heuristics: [10 Usability Heuristics for User Interface Design](https://www.nngroup.com/articles/ten-usability-heuristics/)

* Basiswissen Usability und User Experience: [Usability und User Experience](https://content-select.com/de/portal/media/view/63fefb01-55dc-4381-873e-004bac1b0009)

* Webdesign: [Interfacedesign - Screendesign - Mobiles Webdesign](https://doi.org/10.1007/978-3-662-53918-7)

* Martkanalyse: 
  
  * [Google Docs Charts](https://support.google.com/docs/topic/1361474?hl=de&sjid=17704137852259076592-EU)

  * [Datawrapper](https://www.datawrapper.de/)

  * [Mermaid](https://marketplace.microsoft.com/en-us/product/office/WA200006214?tab=Overview)