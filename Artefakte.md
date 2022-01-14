Hier werden alle unsere Artefakte abgelegt. 
An den relevanten Stellen wird auch diese Seite verlinkt.


# Saisonal Kochen leicht gemacht!
## Szenario
Sophie möchte ihren Beitrag zur Nachhaltigkeit leisten, jedoch ohne viel Geld ausgeben zu müssen. Deswegen beschließt sie nun auf saisonale, sowie regionale Ernährung um zu steigen. Leider gestaltet sich ihre Recherche als sehr langwierig, da sie zunächst den Saisonkalender studieren muss, um die jeweiligen, passenden Rezepte auszusuchen. Wichtig ist ihr dabei, dass sie die Portionsgröße einstellen kann und dass ihre Nussallergie berücksichtigt wird. Da sie studiert, möchte sie keinen großen Aufwand betreiben, um mehr Zeit fürs Lernen und Freizeit zu haben. 

## Projektidee
Ziel des Projekts ist es, eine Anwendung zu konzipieren, die die Rezeptsuche angepasst auf Saison, Region sowie individuellen Essgewohnheiten vereinfacht. Die Saison als auch die Region ermittelt die Anwendung eigenhändig. Der Benutzer bestimmt seine Essgewohnheiten anhand angebotener Filtermöglichkeiten und kann zudem die Portionenanzahl, als auch den Zubereitungsaufwand anpassen. Dem Benutzer werden daraufhin an die zuvor ermittelten Parameter abgeglichene Rezepte, ergänzt durch auf die Menge errechnete Mengenangaben und Nährwertangaben, bereitgestellt.


## Domänenmodell
![Domänenmodell](https://raw.githubusercontent.com/AnastasiaGitHub/paris_tretjakov_chouliaras_WS2122/main/Artefakte/DomaenenmodellV1.1.jpg)

Für die Erstellung der Domänenmodells wurde ein Miro-Board genutzt, das die gleichzeitige Bearbeitung an dem Modell ermöglicht hat. 
Gestartet wurde mit einem Brainstorming zu der Domäne "Rezepte", worauf folgend alle Punkte in einer Domäne angeordnet und das Diagramm ergänzt wurden. 
Das erste Modell besaß bislang zwei Sub-Domänen. Zum einen "Nahrungsmittel", sowie "Applikation". 
Nach Betreuer-Feedback ist die Domäne "Applikation" und alle darunter liegenden Punkte in der nächsten Version gestrichen worden. Diese Punkte sind nicht Teil der Domäne gewesen, sondern schon erste Lösungsgedanken, weswegen diese nicht im Modell einzuordnen waren.
Zusätzlich wurden zur besseren Übersicht in der Version 1.1 die Beziehungen in der Domäne alle benannt und alles neu arrangiert. Anderweitig wurden nur kleinere Änderungen angewandt.

## Schnittstellenmodellierung
![Schnittstellen](https://github.com/AnastasiaGitHub/paris_tretjakov_chouliaras_WS2122/blob/main/Artefakte/Rest%20-%20Schnittstellenmodell%20V2.1.png)

Das erste Schnittstellenmodell beschrieb die Schnittstelle zu der Spoonacular-API und welche Ressourcen davon genutzt werden sollten.
Nach dem Feedback durch den Betreuer stellte sich heraus, dass das Modell die Schnittstelle, die wir selbst erstellen, dokumentieren sollte und darauf als Referenz dafür dienen soll, wie andere unsere API nutzen können.
Demnach musste ein ganz neues Schnittstellenmodel aus einem anderen Blickwinkel erarbeitet werden.
Die zweite Version wurde gemeinsam im Team Anhand der Anwendungslogik und den Überlegungen der Projektidee erarbeitet.
Bei den Request- und Response Typen, wurde sich für JSON entschieden, zum einen weil dieses Format als Antwort von der Spoonacular API zurückkommt und zum anderen, da dieses Format sehr flexibel ist. Lediglich die Informationen die der User evtl. graphisch haben möchte, wie Rezepte oder die aktuellen saisonalen Lebensmittel, werden auch als PDF zurückgegeben. 

Zum Schluss, nach der Implementierung der Anwendungslogik auf einem anderen Server, wurden die Ressourcen noch ein mal angepasst. 

Die erste Version des Schnittstellenmodells kann dafür bei der Implementierung genutzt werden, da sie die Ressourcen sammelt die wir nutzen möchten.

## Anwendungslogik

Die Anwendung soll es dem Benutzer ermöglichen mit nur einer Suchanfrage saisonale und regionale Rezepte zu finden, die zu seinen Essgewohnheiten passen. Zunächst bestimmt die Anwendung mithilfe des aktuellen Datums, sowie des Standorts, die Lebensmittel, die in der Region Saison haben. 
Anschließend werden Rezepte über eine Schnittstelle herausgesucht, die sowohl der aktuellen Saison entsprechen, als auch den Essgewohnheiten die der Nutzer abgegeben hat. 
Bei Rezepten ohne Nährwertangaben werden diese anhand der Nährwerte der einzelnen Zutaten ermittelt und vervollständigt.
Die Mengenangaben der jeweiligen Zutaten werden anhand der angegebenen Personenanzahl des Users angepasst. Die gefundenen Rezepte werden mit den vorhandenen Details und berechneten Eigenschaften dem User ausgegeben.

## Klassenübersicht
![Klassenübersicht](https://github.com/AnastasiaGitHub/paris_tretjakov_chouliaras_WS2122/blob/main/Artefakte/Klassen%C3%BCbersicht_V1.1.jpg)

Nach der Anwendungslogik wurde auch eine Übersicht der verschiedenen Objekte die wir implementieren wollen erarbeitet.
Die "Klassen" User, Season, Recepie und Ingredients mit den dazugehörigen Attributen. 
Von der Spoonacluar Schnittstelle werden sehr viele Daten zu Rezepten geliefert, hier wurde die Klasse Recepie auf die für uns benötigten Attribute reduziert. 
Bei User und Season wurden die Attribute und Methoden mithilfe der Anwendungslogik und Projektidee bestimmt
Die Klasse Ingredients wurde in der ersten Version mit einer ID und den dazugehörigen Nährwerten versehen. Allerdings ist diese Klasse im späteren Verlauf wieder entfernt, da die Nährwertangaben bei den Rezepten angegeben werden.

## Begründung des ausgesuchten (externen) Services
Als externer Service wird die Spoonacular API genutzt. Zum einen aus dem Grund, da diese eine kostenlose Version beinhaltet, welche zwar nur eine begrenzte Anzahl an Anfragen zulässt, diese aber im Kontext unseres Projektes ausreicht. Zum anderen, da die Möglichkeit besteht, sowohl Rezepte als auch Nährungswerte abzurufen. Eine andere kostenlose Variante war die Recipe Puppy API, welche jedoch auf Grund von schlechter Dokumentation verworfen wurde. Die anderen Alternativen wie Edamam API und Recipal API beschränken sich nur auf die Rezeptsuche anhand von Zutaten und sind noch mit einer Paywall versehen, welche den Gebrauch dieser APIs als ungünstig erscheinen ließ.

## Proof of Concept (PoC)

Was wird getestet? - Es wird getestet, ob die Rückmeldung der ausgesuchten API-Schnittstelle genutzt und verarbeitet werden kann.
 
Wie wird getestet? - Über Parameter, wie Monat und Essgewohnheit wird eine Anfrage an die ausgesuchte API übermittelt. 
 
Mit einer NodeJS Datei wird die API Schnittstelle aufgerufen und mit den für uns relevanten Parametern Monat (month) und Essgewohnheit (diet) eine weitere Anfrage generiert. 
 
Exit Kriterien - Es werden Rezepte, die den angegebenen Essgewohnheiten entsprechen, angezeigt.
 
Fail Kriterien - Die Rezeptvorschläge kommen nicht in der Applikation an oder es gibt keine Treffer für die Anfrage.
 
Fallback - Es wird eine neue Anfrage gestartet, die Alternativen bereitstellt, sodass der User dennoch Vorschläge erhält.

Der Code für den PoC ist [hier](https://github.com/AnastasiaGitHub/paris_tretjakov_chouliaras_WS2122/tree/main/PoC_Code) im Code Ordner zu finden.

## Anwendungsfall: Rezeptsuche 
![Use-Case](https://github.com/AnastasiaGitHub/paris_tretjakov_chouliaras_WS2122/blob/main/Artefakte/Use%20Case%20Rezeptsuche.png)

Wenn ein User ein Rezept mit Hilfe der erstellten Api suchen möchte, hat er zwei Möglichkeiten, entweder er legt einen User an oder er macht dies ohne. 
Mit einem User werden die Essgewohnheiten aus dem Userprofil als Such-Parameter mitgegeben, zusätzlich können noch der aktuelle Monat, Zubereitungsdauer und die Portionenanzahl als Query mitgegeben werden.
Ohne User können die Essgewohnheiten einzeln als Parameter mitgegeben und ggf. mit den anderen zur Suche genutt werden.

## JSON Schema User

{
    "$schema": "http://json-schema.org/draft-07/schema",

    "$id": "http://example.com/example.json",
    "type": "object",
    "title": "User schema",
    "description": "The User schema defines the Users data.",
    "default": {},
    "examples": [            
        "vorname": "vorname",
        "nachname":"nachname",
        "diets": ["vegan", "ketogenic"],
        "country": "Germany"
    ],

    "required": [
        "vorname",
        "nachname",
        "diets"
    ],

    "properties": {
        "vorname": {
            "$id": "#/properties/vorname",
            "type": "string",
            "title": "First name User",
            "description": "String of First Name",
            "default": 0,
            "examples": [
                "Max"
            ]
        },
        "nachname": {
            "$id": "#/properties/vorname",
            "type": "string",
            "title": "last name User",
            "description": "String of Last Name",
            "default": 0,
            "examples": [
                "Mustermann"
            ]
        },
        "diets": {
            "$id": "#/properties/diets",
            "type": "array",
            "title": "The diets schema",
            "description": "A List containing all diets that the User requires",
            "default": [],
            "examples": [
                "vegan","gluten free"
            ]
        },
        "country": {
            "$id": "#/properties/diets",
            "type": "String",
            "title": "Country of User",
            "description": "String of Country Name",
            "default": "Germany",
            "examples": [ "Spain"
           		]
        } 
    }      
           
}

 


## Links
Board:
https://miro.com/app/board/o9J_lrKJvKg=/

Google Sheet Excel:
https://docs.google.com/spreadsheets/d/15kDKWJaISCf4Ylz5Hb-dIrzW8ivHuUVc77v_wGD-8QY/edit#gid=0

Google Sheet Word:
https://docs.google.com/document/d/1d31iH9jAxlwYKMyNAmj7n5rEl2wBPDrHetulbZnp-pA/edit?usp=sharing

Quellen:
https://www.regional-saisonal.de/saisonale-rezepte/oktober

API Doku:
https://spoonacular.com/food-api/docs , http://userinfo.io/

API Überblick
https://www.programmableweb.com/api/food-rest-api-v10
