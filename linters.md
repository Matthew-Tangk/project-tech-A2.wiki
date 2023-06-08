# Linter regels

### HTML
* regel 1

### CSS
* regel 1

Goed

Fout

### JavaScript
* regel 1

Goed

Fout


<hr>


# Formatters
Een Formatter zorgt ervoor dat code op een overzichtelijke manier wordt weergegeven. Hierdoor ziet het er netjes en leesbaar uitziet. Dit helpt jezelf en anderen bij het begrijpen van de code.

<br><br>
<img width="1440" alt="prettier" src="https://github.com/Serenoiia/projectTech/assets/118215949/f102a63b-5f29-4987-8da1-95bf35d11e5a">

## Prettier
[Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode&ssr=false#overview) zorgt ervoor dat je via een consistente manier je code schrijft. Dat doet Prettier door middel van regels, die je eventueel zelf kunt aanpassen. Je kunt ervoor kiezen om een keyboard short cut te gebruiken of in te stellen dat de code automatisch wordt geformatteerd bij het opslaan. Prettier wordt niet alleen bij HTML gebruikt maar ook bij JavaScript, JSON, CSS, SCSS en Markdown. Er zijn nog andere code languages die Prettier ondersteunt, maar die gebruik ik in dit project niet of ken ik niet.

### Voordelen
* Het is gratis
* je kan de Formatter regels aanpassen.
* Werkt bij 15 code langgages
* Je kan via plug-ins regels toevoegen.

### Nadelen
* Verlies van controlle van de code

<br><br>
<img width="1440" alt="beautify" src="https://github.com/Serenoiia/projectTech/assets/118215949/251e29c5-cc1b-4066-b48f-febc7e51f038">

## Beautify
Net zoals Prettier zorgt [Beautify](https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify) ervoor dat je code er netjes uitziet. Het verschil is dat je geen eigen regels kunt toevoegen. Daarnaast kan Beautify alleen worden toegepast op JavaScript, JSON, CSS, Sass en HTML-bestanden. Om de Formatter te gebruiken tijdens het coderen moet je de keyboard short cut `cmd+b` gebruiken.

### Voordelen
* Het is gratis
* Werkt bij 5 code langgages

### Nadelen
* Je geen regels aanpassen
* Werkt maar bij 5 code langgages.
* Verlies van controlle van de code

<br>

## Gekozen Formatter
Tijdens mijn Assessment ga ik werken met Prettier. Waarom ik hiervoor heb gekozen is heel simpel. Het wordt automatisch aangepast elke keer als je op save klikt. Dus je hoeft niet steeds een short cut in te typen. Daarnaast ondersteund het meer code talen en kan je eigen regels maken wat voornamelijk handig is binnen een team project. Ook werkt het in de les aangeraden.

<br><br>

# Clean Code JavaScript concepts
Na de read me gelezen te hebben van [ryanmcdermott](https://github.com/ryanmcdermott/clean-code-javascript#comments) ga ik proberen om een aantal clean code concepts te verwerken binnen mijn code.

## Use meaningful and pronounceable variable names
Ik vind dit een belangrijk onderdeel van het code schrijven aangezien jij en anderen wel moeten snappen wat er staan. Als je voor een code maakt om de huidige datum aan te gaven noem je niet je variable "Banana" maar eerder "currentdate". Je wil laten weten waar het om gaat. Hierdoor voorkom je verwarring en weet je wat er staat en wat het doet.

Fout
 ```js
const banana = moment().format("YYYY/MM/DD");
 ``` 
Goed
 ```js
const currentDate = moment().format("YYYY/MM/DD");
 ``` 


## Don't add unneeded context 
Als je een object maakt is het niet nodig om de eigenschappen te laten beginnen met de naam van het object Dat zorgt alleen maar voor onduidelijkheid en maakt het minder leesbaar.

Fout
```js
const Hairdye = {
  hairdyebrand: "Manic panic",
  hairdyeColor: "Red",
};
```

Goed
```js
const Hairdye = {
  brand: "Manic panic",
  Color: "Red",
};
```

## Use consistent capitalization
Als je code schrijft is het belangrijk dat je een consistente benam geding behoudt. Hierdoor raak je niet verward aangezien alles via een manier is geschreven. En het maakt de code een stuk netter.

Fout
```js
const songs = ["Take me back to eden", "Dublin in ecstasy", "Arabella"];
const ARTISTS = ["Sleep Token", "Inhaler", "Arctic Monkeys"];
```

Goed
```js
const songs = ["Take me back to eden", "Dublin in ecstasy", "Arabella"];
const artists = ["Sleep Token", "Inhaler", "Arctic Monkeys"];
```

## Use default parameters instead of short circuiting or conditional
Dit zorgt ervoor dat je code er een stuk netter uitziet. Inplaats van een extra const toevoegen met de default info doe je het gelijk achter de functie.

Fout
```js
function createMicrobrewery(name) {
  const breweryName = name || "Hipster Brew Co.";
  // ...
}
```

Goed
```js
function createMicrobrewery(name = "Hipster Brew Co.") {
  // ...
}
```

## Only comment things that have business logic complexity.
Ik weet vanmezelf dat ik bij Front-end 1 heel veel heb comments heb geplaatst op plekken waar het niet nodig is. Daarom ga ik dit project mezelf aanleren om het alleen te doen bij ingewikkeldere stuken code. Zelf vind ik het fijn om in de css comments te zetten bij nieuwe code die ik gebruik voor een bepaalde pagina zodat ik het makkelijk terug kan vinden.

Fout
```css

/* Main headings for every page  */
h1{
    font-size: 1.4em;
    font-weight: bold;
    margin-bottom: 8px;
}

```

Goed
```css
/* Start code for profile picture page */
#profilePicture form label{
    background-color: var(--light);
    height: 80vw;
    width: 80vw;
    margin: auto;
    margin-top: 30px;
    border-radius: 5px;;
    object-fit: cover;
}
```
