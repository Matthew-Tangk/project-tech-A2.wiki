# Code Standards

## Branches
* Branches worden gebruikt om te voorkomen dat iedereen in de main zit te werken. Daarom pushen wij hier onze code eerst naar toe voordat het naar de main gaat.
* We hebben branches gemaakt per feature. 
* De naam van de branch is in het engels en komt overeen met de feature of actie die er op deze branch wordt uitgevoerd.
* De naam van de branch start met een hoofdletter als dit een branch is die gekoppeld is aan een individuele pagina van de applicatie
* De naam van de branch start niet met een hoofdletter als dit een branch is die niet gebruikt wordt voor één specifieke pagina, maar voor bijvoorbeeld development van de algehele applicatie, ex. "dev" en "main"
* Als een branchtitel uit meerdere woorden bestaat, worden deze gescheiden met een streepje, "-", ex. "Edit-profile". Let daarop dat alleen het eerste woord met hoofdletter gespeld wordt.
* Per feature staan de initialen van het teamlid die daar verantwoordelijk voor is in hoofdletters achter de naam van de branch, ex. "Edit-profile-JW"

### Het merchen van branches
* De pull request moet eerst door 2 van de 4 teamleden goedgekeurd worden voordat het samengevoegd wordt en naar de main gaat. De reden dat er gekozen is voor de standaard twee goedkeuringen, is zodat als er een teamlid niet aanwezig is, de merch wel door kan gaan onder goedkeuring van andere teamleden, maar een individu niet per ongeluk zijn branch kan merchen terwijl dit nog niet de bedoeling was.

Omdat iedereen binnen ons team weinig ervaring heeft met het gebruik van branches, hebben we in de eerste week geoefend met een merch door de code van Jeannet's feature in de developer branch te plaatsen en deze vervolgens te merchen in de main, zodat iedereen deze als basiscode kan overnemen in zijn branch. Daarna hebben we afgesproken om onze individuele delen van het project uit te werken in een branch en deze vervolgens op een moment wanneer we samen zijn, te merchen naar de main, zodat eventuele conflicten en dergelijke gezamenlijk opgelost kunnen worden.


## ES6
In het project worden ES6 regels gehanteerd. Dit houdt de volgende schrijfregels in:
* Gebruik enkele quotes (i.p.v. dubbele)
* Gebruik arrow functions (i.p.v. letterlijk "function")
* Gebruik let en const (i.p.v. var)

## Code
Er is gekozen om de regels die Jeannet in haar code heeft gehanteerd, verder te gebruiken en eventueel aan te vullen. De volgende regels zijn van toepassing om een consistente coderingsstijl te behouden in het gehele project:
* Gebruik ";" om js regels af te sluiten
* Gebruik van camelCase om const, let en andere te definiëren
* Definities zijn in het engels en komen overeen met de waarde of functie van het object of beschrijven deze
* Alles wat de applicatie "required" staat netjes bovenaan in de "index.js"
* Alle "dead-code" wordt verwijderd
* get en post request staan gesorteerd en staan in volgorde van de hiërarchische structuur van de webapplicatie.
* Als formatter wordt "Prettier" gebruikt
* Als Templating engine wordt "ejs" gebruikt
* Er is 1 algemene stylesheet met de defintie van kleuren, vormen, lettergroottes etc. Voor verdere styling specifiek voor 1 pagina wordt er een aparte stylesheet gemaakt
* Iedereen maakt per feature een CSS
* Er wordt gewerkt met EM en als het nodig is met % of vw - vh

## Commit messages
* In het Nederlands
* Neerzetten wat je hebt aangepast / gedaan
