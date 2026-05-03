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

**Entscheidung:** Word Online Add-in ohne Graph API

***

