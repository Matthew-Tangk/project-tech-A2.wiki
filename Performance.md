Het optimaliseren van de applicatie

Wat kunnen wij doen?
* De applicatie bevat veel afbeeldingen, bijvoorbeeld bij het uitkiezen van de favoriete artiesten en de profielfoto van de gebruiker zelf. Deze kunnen verkleind worden om de laadsnelheid van de pagina's te behouden. Afbeeldingen kunnen verkleind worden met behulp van API tiny 

* De afbeeldingen van de artiesten en genres zullen voor langere tijd hetzelfde blijven en kunnen dus in de cache opgeslagen worden van de browser.

* Uglify'en van de code door alle spaties en tabs weg te halen en daardoor js te comprimeren

* Lazy loading als alle evenement op 1 pagina geladen worden, niet alle evenementen hoeven geladen te worden als de gebruiker alleen de bovenste helft van de pagina bekijkt.

* PageSpeed Insights --> website waar je de prestaties van je website kan checken en tips kan krijgen om de performance te verbeteren. Aan het einde van het project de website online zetten en die hier doorheen halen

## Build tools
Dit is een niet verplicht onderdeel om toe te passen maar kan de applicatie wel verrijken.

### Bundler
css of js bundler -- alle css bestanden worden in 1 bestand gebundeld en dan hoeft er maar 1 aanvraag naar de server te gaan om 1 bestand binnen te halen in plaats van alle losse bestanden. 

```
npm install --save-dev parcel
```

### Task runner (gulp, grunt)
Definieert de taken en zelf de volgorde of momenten bepalen wanneer de taken uitgevoerd worden. 


### Caching
Caching instellen op pagina en alle afbeelding sneller te laden bij eerstvolgende bezoek website. 


## TinyPNG toepassing (Julia)
De vele afbeeldingen binnen de webapplicatie zorgen dat de performance verminderd wordt. Dit kan verbeterd worden door de afbeeldingen te verkleinen. Dit kunnen we allemaal handmatig doen, maar een API die dit voor ons doet, zou ideaal zijn. Daarom is er voor gekozen op de TinyPNG API toe te passen.

### Installatie
Eerst wordt de tinyPNG package toegevoegd aan onze applicatie

```
npm install --save tinify
```

Vervolgens wordt er een API key aangevraagd op de website van TinyPNG zelf via de volgende link:[https://tinypng.com/developers](https://tinypng.com/developers)

Vervolgens wordt de volgende code toegevoegd aan het controllerbestand van de bijhorende pagina om tinyfy te activeren

```javascript
const tinify = require("tinify");
tinify.key = "MY_API_KEY";
```
Vergeet niet de API key in de .env file te zetten, zodat die niet naar github geupload wordt

Vervolgens wordt er een test uitgevoerd door 1 bestand te verkleinen

```Javascript
tinify.fromFile("assets/static/img/artists/arcticmonkeys.jpg").toFile("assets/static/img/artists/optimized/arcticoptimized.png");
```

Door de server na deze wijzigingen opnieuw te starten (of als dit al automatisch gebeurt met npx nodemon index.js), wordt de afbeelding van Arctic Monkeys geoptimalisseerd en in een ander mapje geplaatst.

<img src="https://github.com/Matthew-Tangk/project-tech-A2/assets/118166691/d3b9731e-7145-46d8-b41e-1ec994288e19" width="25%">

Om te controleren of het bestand écht verkleind is, wordt de bestandsgrootte lokaal gecheckt. Open het project mapje op je computer en vindt de twee afbeeldingen en lees de eigenschappen uit

<img src="https://github.com/Matthew-Tangk/project-tech-A2/assets/118166691/798ca49d-63f5-4ad5-9bff-f1cf6b9806b5" width="25%">
<img src="https://github.com/Matthew-Tangk/project-tech-A2/assets/118166691/c124be65-dd3d-4069-b2b4-d9014d07172a" width="25%">

Zoals te zien is in de screenshots is het bestand voor de tinyfy 35.8kb en na de tinyfy 32.8kb. Het is gelukt!

### Gebruik tinyfy voor meerdere files in 1 keer
Om alle afbeeldingen in 1 keer te verkleinen, moeten deze eerst allemaal opgeslagen worden in een array, zodat er vervolgens "for each" de verkleining uitgevoerd kan worden.

```js
// TINIFY alle afbeeldingen in 1 keer

// Require fs(filesystem) module, dit maakt het mogelijk om toegang te krijgen tot het file systeem en deze te manipuleren
const fs = require('fs');

// Definieer het pad waar de afbeeldingen staan
const artistImgPath = "assets/static/img/artists";

// Use a filter to filter only the images out (only necessary if the directory contains other type of files too)
let filesArray = fs.readdir(artistImgPath, (err, files) => {
  if(err) {
    console.log('Error reading folder', err);
    return;
  }

  const artistImagesFiles = files.filter(file => {
    const extension = file.split('.').pop().toLowerCase();
    return ['jpg', 'png'].includes(extension);
  })

   // Use tinify for each image path and save them to the optimized directory
  artistImagesFiles.forEach(file => { 
    tinify.fromFile("assets/static/img/artists/" + file).toFile("assets/static/img/artists/optimized/" + file);
  });
  })
```







