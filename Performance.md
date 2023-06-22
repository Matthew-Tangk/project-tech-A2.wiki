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
Door veelgebruikte gegevens of berekeningen in de cache op te slaan, kunnen ze direct worden opgehaald zonder dat er een verzoek naar de oorspronkelijke bron hoeft te worden gestuurd. Dit vermindert de verwerkingstijd en de belasting van de server, waardoor de responstijden worden verkort en de algehele prestaties van de applicatie worden verbeterd. Caching zorgt er ook voor dat gebruikers sneller resultaten ontvangen, waardoor de gebruikerservaring positief wordt beïnvloed.

Caching is geconfigureerd op de server door de volgende regel code toe te voegen:

```
app.use(express.static("assets", { maxAge: 86400000 })); // 1 day in milliseconds
```

<br>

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

<br>

## Uglifycss (Jeannet)
Om ervoor te zorgen dat onze css bestanden verkleind worden en sneller ingeladen maken wij gebruik van de [UglifyCSS](https://www.npmjs.com/package/uglifycss?activeTab=readme) API. Het is bedoelt om onze CSS bestanden te verkleinen tijdens ons ontwikkel proces. Hierdoor worden de bestanden efficiënter geladen door de browsers. Wat het eigenlijk doet is een verkleinde versie van de CSS bestanden te genereren. Het onderdeel van de [API](https://github.com/fmarcia/uglifycss) die wij gebruiken is de "``processFiles( [ filename1, ... ], options )`` to process the concatenation of given files_"

### Installatie
Om het te installeren gebruik je:
```
npm install uglifycss
```

Verder zet je deze code in de index.js na alle `app.` onderdelen. Ook zet je de route neer van alle gebruikte CSS bestanden zodat die het kan verkleinen. Bij de maxLineLen geef je de maximale lengte aan van een regel van de CSS. Alle CSS komt dus achterelkaar te staan.

```js
// Uglifycss
const inputFiles = ["assets/css/style.css", "assets/css/addartists.styles.css", "assets/css/invites.styles.css", "assets/css/my-events.css", "assets/css/registration.css", "assets/css/upcoming-events.css" ];
const options = {
  maxLineLen: 500,
  expandVars: true
};

const output = uglifycss.processFiles(inputFiles, options);
```

### Hoe zie je dat het werkt
Om te zien of het werkt kan je een console log maken en in je terminal zien dat de CSS files verkleind worden.
```
console.log(output);
```

Zoals je ziet staat hier de css allemaal naast elkaar en verwijdert het de onnodige witruimtse, comments en overbodige karakters.

<img width="75%" alt="Schermafbeelding 2023-06-20 om 22 10 59" src="https://github.com/Matthew-Tangk/project-tech-A2/assets/118215949/0c96af87-c0aa-4b9d-afbb-35dc40ea8bdd">

<br><br>

Als je bij je netwerk kijkt zie je ook dat de css sneller wordt ingeladen: <br>
**Met UglyfyCSS - 3ms**

<img width="75%" alt="Schermafbeelding 2023-06-20 om 22 15 43" src="https://github.com/Matthew-Tangk/project-tech-A2/assets/118215949/80f15a13-5918-4a6e-a3ae-3249e4063094">

<br><br>

**Zonder UglyfyCSS - 21 & 12ms**

<img width="75%" alt="Schermafbeelding 2023-06-20 om 22 16 11" src="https://github.com/Matthew-Tangk/project-tech-A2/assets/118215949/07c06bdd-0ae6-4a24-84e5-7b21bf813d0e">

<br><br>

## Multer sharp image resizer (Jeannet)
Ik heb gekeken of er iets is om de afbeeldingen te kunnen verkleinen met het gebruik van Multer.
En dat is door middel van [Sharp](https://sharp.pixelplumbing.com) te gebruiken.

Je installeert het door de command:

```js
npm install sharp
```

Verder zou je het via zo'n soort manier in je server.js/index.js kunnen toevoegen:
```js
try {
    // Verklein de afbeelding met Sharp
    await sharp(req.file.path)
      .resize(800) // Pas het formaat aan naar 800 pixels breed (pas naar wens aan)
      .toFile(`uploads/${req.file.filename}-resized.jpg`);
```

Ik had [dit artikel van codemzy](https://www.codemzy.com/blog/sharp-with-multer-reduce-image-sizes) gelezen over multer en sharp en proberen uit te vogelen hoe alles werkt. Alleen back-end is niet mijn sterkte kant en ik vind het best lastig dus ik kreeg het niet voor elkaar om het werkend te krijgen. Dat komt omdat ik mijn formulier in verschillende delen heb opgesplitst waardoor het lastig wordt om Sharp te kunnen implementeren. De data wordt pas bij het laatste formulier verstuurd naar de database en om in een korte tijd erachter te komen hoe ik dat wel voor elkaar krijg met Sharp gaat mij helaas niet lukken. Als ik meer tijd en verstand ervan had wou ik het zeker implementeren maar helaas is dat momenteel niet het geval. In de les had ik Ivo nog om raad gevraagd maar die zij dat het best snel al ingewikkeld kan worden en dat hij niet uit zijn hoofd een andere goede compressor kan aanraden.


