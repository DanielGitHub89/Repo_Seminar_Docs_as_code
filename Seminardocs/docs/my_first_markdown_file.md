<!-- Start of YAML Section  -->
---
id: 001
status: accepted
type: SYS-Req
---
<!-- End of YAML Section  -->
# API-Anfrage erstellen und testen
## Kurzbeschreibung
In diesem Task lernen Sie, wie Sie eine einfache API-Anfrage erstellen, testen und die Ergebnisse interpretieren.  

## Kontext
APIs (Application Programming Interfaces) ermöglichen die Kommunikation zwischen verschiedenen Systemen. In diesem Beispiel verwenden Sie ein einfaches REST-API-Endpoint und testen die Anfrage mit einem Tool wie curl.  

Bild: Eine schematische Darstellung einer API-Anfrage mit Client, Server und Response.  

## Voraussetzungen  
1. Erstes Listenelement
1. Zweites Listenelement
1.


1.
2.
\*\**fett****
  
- Grundkenntnisse in HTTP
- Installiertes Tool: curl oder Postman
- Zugriff auf eine Test-API
## Schritte
## 1. Terminal öffnen
Öffnen Sie ein Terminal oder Ihre API-Testumgebung.
## 2. GET-Anfrage erstellen
Erstellen Sie eine GET-Anfrage an das folgende Endpoint:  
```  
{curl -X GET "https://api.example.com/v1/users"   
-H "Authorization: Bearer YOUR_TOKEN"  
-H "Content-Type: application/json"}  
```
## 3. API-Antwort analysieren
Analysieren Sie die Antwort der API.
```
{
    "status": "success",  
      "data": [  
        {
            "id": 1,  
            "name": "Max Mustermann",  
            "email": "max@example.com"
        } 
      ]
}
```
## 4. Antwort vergleichen
Vergleichen Sie die Antwort mit den erwarteten Feldern.  
| Feld |Typ|Beschreibung 
|----:|:--------:|----|
|status|String|Status der Anfrage (z.B.success)
|data |> [!Warning] Array |Liste der zurückgegebenen Benutzer|
|id |Integer |Eindeutige Benutzer-ID|

## Ergebnis
Sie haben erfolgreich eine API-Anfrage durchgeführt und die Antwort interpretiert. Siehe nachfolgender Screenshot: 

![alt text](image.png)
[Verweis auf Markdown 001](Mardown_001.md)

<!-- Kommentar (Workaround über html ist immer möglich. Nicht enthalten in der Markdown Syntax
Problematisch da die Interpretation durch die static side Generatoren unterschiedlich sein kann. z.B. Brave, Firefox...  

Link  [alt text](html)
Bild ![alt text](image.png)
-->

## Nachbereitung
Optional können Sie weitere HTTP-Methoden wie POST oder DELETE testen.

## Beispiel
``` javascript  #syntax highlighting für die jeweilige Programmiersprache
curl -X POST "https://api.example.com/v1/users" \  
 -H "Authorization: Bearer YOUR_TOKEN" \  
 -H "Content-Type: application/json" \  
 -d '{  

     "name": "Erika Mustermann",  
      "email": "erika@example.com"
 }  
 ```  


## Hinweise
**Tipp:** Verwenden Sie Umgebungsvariablen für Tokens, um sensible Daten nicht im Klartext zu speichern.  

**Warnung:** Stellen Sie sicher, dass Sie keine produktiven Systeme unbeabsichtigt verändern.

Hinweis-Box:
!!! tip "Hinweis für die Erstellung des Tips"
    **Tipp:** Hier steht der hilfreiche Hinweis.  
    Du kannst auch mehrere Zeilen verwenden.

!!! warning
    Dies ist ein wichtiges Warnfeld mit einem gelben Icon.

!!! note
    Fließtext 
    Static Codegeneratoren können damit umgehen. Interpretation als Infoelement
    1. !!! note  
    2. ??? eingeklapptes Infoelement  
   
??? note 
    ddddffd

???+ note 
    ddddffd   
    ein ausgeklappte Note -> per default ausgeklappt.