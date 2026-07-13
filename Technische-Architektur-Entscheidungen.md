## Add-in Architektur

Für die Entwicklung des Add-ins standen zwei grundlegende Ansätze zur Auswahl. Entweder könnte das Add-in vollständig als Word‑Online‑Lösung werden oder es sollte über die [Microsoft Graph API](https://learn.microsoft.com/de-de/graph/use-the-api) erweitert werden. Durch die Einbindung der Graph API wäre ein Zugriff auf Excel Online möglich, um Daten aus eine Excel Tabelle zu lesen.

**Word Online Add-in (ohne Graph API):**

| Vorteile  | Nachteile | 
|----------|----------|
| Keine Nutzer Authentifizierung notwendig | Kein Zugriff auf Excel Online oder OneDrive |
| Komplett im Browser lauffähig ohne Backend | Daten müssen manuell vom Nutzer eingegeben werden |
| Kein Datenschutzproblem da keine persönlichen Nutzerdaten genutzt werden | Keine automatische Synchronisation |
| Nutzer müssen sich nicht extra anmelden |  |

**Word Online Add-in (mit Graph API):**

| Vorteile  | Nachteile | 
|----------|----------|
| Direkter Zugriff auf Excel Online Dateien und Daten | Azure App Registrierung zwingend notwendig |
| Automatische Synchronisation möglich wenn sich Daten ändern | Komplexe OAuth 2.0 Authentifizierungs |
|  | Datenschutz und DSGVO Anforderungen müssen eingehalten werden |
|  | Nutzer müssen Berechtigungen erlauben um Zugriff auf OneDrive zu erhalten |
|  | Erheblich mehr Entwicklungsaufwand  |

**Entscheidung:** Word Online Add-in ohne Graph API, da der Nutzer die Daten direkt im Add-in eingeben kann ist ein Zugriff auf externe Dienste nicht notwendig. Die Graph API würde zusätzliche Komplexität einführen und den Fokus von die Forschungsfragen ablenken.

***

## Chart Bibliothek

Für die Erstellung der Diagramme im Add-in standen mehrere Bibliotheken zur Auswahl.

**[OOXML](https://learn.microsoft.com/de-de/office/open-xml/open-xml-sdk):**

| Vorteile  | Nachteile |
|-----------|-----------|
| Erzeugt Word Charts die man direkt ins Word Dokument einbinden kann | Keine native Chart Funktion in der Office.js API vorhanden |
| Kein externes Rendering nötig von Bibliotheken | Manuelle XML Generierung ist sehr komplex |
|  | Hunderte Zeilen XML|
| | Nicht wartbar und schwer zu debuggen |

**[Chart.js](https://www.chartjs.org/):**

| Vorteile  | Nachteile |
|-----------|-----------|
| Canvas basiert und über eine Base64 ins Word Dokument eingefügt werden | Standarddesign ist eher schlicht |
| Unterstützt Balken, Linien und Kreisdiagramme | Keine eingebauten Animationen |
| Keine zusätzliche Abhängigkeit notewendig | |

**[ApexCharts.js](https://apexcharts.com/):**

| Vorteile  | Nachteile |
|-----------|-----------|
| Mehr erweiterte Features als Charts.js | SVG basiert, muss zuerst in ein Canvas konvertiert werden um es in Word Dokument einzufügen |
| Moderneres Design |  |
| Unterstützt Balken, Linien und Kreisdiagramme |  |
| eingebauten Animationen |  |


**Entscheidung:** Da sich Chart.js und ApexCharts.js in ihrem Features ähneln fiel die Entscheidung auf ApexCharts.js, weil es ein moderneres Design hat und der eingebauten Animationen, die dem Nutzer eine Vorschau ermöglichen.

## Welche Diagrammtypen wurden ausgewählt und Warum genau diese drei Diagrammtypen:

Die Auswahl der drei Diagrammtypen Balken, Linien und Kreisdiagramm orientiert sich an den in Microsoft Word Desktop verfügbaren Standarddiagrammtypen. Da es sich um einen einfachem Prototyp handelt der lediglich die technische Machbarkeit der Diagrammerstellung in Word Online prüfen soll, wurde bewusst eine kleine Auswahl getroffen. ApexCharts bietet eine Vielzahl weiterer Diagrammtypen die von sekundären Benutzern in einer späteren Weiterentwicklung eingebunden werden können.

## Welche spezifischen Einstellungsmöglichkeiten haben Balken, Linien und Kreisdiagramm und Warum:

Diese Einstellungsmöglichkeiten wurden gewählt um zu demonstrieren das man typspezifische Anpassungen ermöglichen kann. Beim Balkendiagramm kann zwischen horizontaler und vertikaler Ausrichtung gewählt werden. Beim Liniendiagramm stehen die Kurvenformen gerade, gestuft und gebogen zur Verfügung. Beim Kreisdiagramm kann zwischen einem klassischen Kreisdiagramm und einem Donut mit Gesamtwert gewählt werden. Auch hier gilt: sekundäre Benutzer können weitere Optionen in einer späteren Version ergänzen.
