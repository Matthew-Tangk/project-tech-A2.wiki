Het optimaliseren van de applicatie

Wat kunnen wij doen?
* De applicatie bevat veel afbeeldingen, bijvoorbeeld bij het uitkiezen van de favoriete artiesten en de profielfoto van de gebruiker zelf. Deze kunnen verkleind worden om de laadsnelheid van de pagina's te behouden. Afbeeldingen kunnen verkleind worden met behulp van API tiny 

```
npm install --save tinify
```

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


