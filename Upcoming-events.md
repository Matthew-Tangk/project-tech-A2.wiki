
# Komende concerten ontdekken 
Om de komende concerten te ontdekken in onze concerten app, kunnen gebruikers naar de Upcoming events pagina navigeren. Bovenaan deze pagina wordt een slider weergegeven met de populairste concerten van de maand. Direct onder de slider bevindt zich een kalender waarmee gebruikers een specifieke datum kunnen selecteren. Op basis van de ingevoerde datum worden de concerten weergegeven die op die dag plaatsvinden. Als er geen concerten beschikbaar zijn voor de geselecteerde dag, wordt dit ook duidelijk aangegeven.

<img width="365" alt="image" src="https://github.com/Matthew-Tangk/project-tech-A2/assets/74224093/fefe71b2-62e7-4c0a-a5e5-e0d02f8cd44c">
<img width="367" alt="image" src="https://github.com/Matthew-Tangk/project-tech-A2/assets/74224093/6cb7ca61-1315-4a30-97ed-f4c8df4b1440">

## Front-end
Voor front-end heb ik 2 belangrijke tools gebruikt:

**Flatpickr.js** <br>
Helaas kon ik mijn oorspronkelijke Calendar picker die ik voor A1 had gemaakt niet gebruiken voor dit project. Dit kwam doordat ik nu specifiek EJS moest gebruiken en React niet goed samenwerkt met EJS. Om de redenen heb ik gebruik gemaakt van Flatpickr.js. Een datepicker library, die gemakkelijk te integreren is en geen ondersteuning nodig heeft van een andere framework. 

**Scroll-snap-type** <br>
Met de CSS-eigenschap scroll-snap-type kun je een vloeiende scrollervaring voor de gebruiker creëren. Ik heb gebruik gemaakt van scroll-snap-type om een carousel te maken, waarmee gebruikers eenvoudig horizontaal door de Hero sectie kunnen navigeren. Dit resulteert niet alleen in een gebruiksvriendelijke ervaring voor de gebruiker, maar het vereist ook geen JavaScript van de gebruiker.

### Progressive enhancement

Progressive enhancement is belangrijk omdat het ervoor zorgt dat Website inhoud toegankelijk en bruikbaar is voor alle gebruikers, ongeacht de mogelijkheden van hun apparaten of browsers. Het houdt in dat de basisfunctionaliteit van een website of webapplicatie eerst wordt ontwikkeld, zodat het voor alle gebruikers toegankelijk is. Vervolgens worden er stapsgewijs verbeteringen en extra functionaliteiten toegevoegd voor gebruikers met geavanceerdere browsers of apparaten.

**1. No script tag** <br>
Om gebruikers bewust te maken dat dynamische gegevens van de back-end niet worden geladen vanwege het ontbreken van JavaScript, heb ik een "noscript" tag gebruikt:

    <noscript>
        <!-- Fallback content for users without JavaScript -->
        <p>Please enable JavaScript to view the content.</p>
    </noscript>



Op deze manier ontvangen gebruikers de volgende melding:

<img width="342" alt="image" src="https://github.com/Matthew-Tangk/project-tech-A2/assets/74224093/ad623314-a2c3-44c8-ba37-e5d9437abd71">


**2. Defer** <br>
Met defer stelt je de utvoeringen van Javascript-code uit totdat de HTML pagina is ingeladen. Door het uitstellen van de uitvoering van JavaScript-code met "defer", maak je de website krachtiger tegen fouten en problemen in de JavaScript-code. Als er problemen optreden bij het laden of uitvoeren van de geavanceerdere JavaScript-functionaliteiten, blijft de basisfunctionaliteit nog steeds beschikbaar voor gebruikers.

     <script src="https://cdn.jsdelivr.net/npm/flatpickr" defer></script>
      <script src="js/upcoming-events.js" defer></script>

**3. Scroll-snap-type** <br>
In plaats van het gebruik van JavaScript, kun je met de Scroll-snap-type eigenschap een hero slider maken waarbij je horizontaal kunt scrollen. Dit elimineert de noodzaak van JavaScript voor de functionaliteit van de slider.

HTML/EJS code:

    <section id="slider-container" class="scroll-container">
          <% const currentMonth=new Date().getMonth(); %>
            <% events.filter(event=> event.date.getMonth() === currentMonth).forEach(event => {%>
              <section class="hero scroll-item">
                <section>
                  <h1>Populair in</h1>
                  <h1>
                    <%= new Date().toLocaleString("default", { month: "long" }) %>
                  </h1>
                </section>
                <section>
                  <h2>
                    <%= event.title %>
                  </h2>
                  <h3>
                    <%= event.city %>
                  </h3>
                  <h3>
                    <%= event.formattedDate %>
                  </h3>
                  <h3>
                    <%= event.location %>
                  </h3>
                </section>
                <section>
                  <h3>
                    <%= event.attendees %>
                  </h3>
                  <h3>Deelnemers</h3>
                  <button><a class="hero-cta" href="<%= event.link %>">Meer informatie ></a></button>
                </section>
              </section>
              <% }) %>
            </section>
CSS code: 

    /* Styling for the scroll container */
    .scroll-container {
      display: flex;
      scroll-snap-type: x mandatory;
      -webkit-overflow-scrolling: touch;
      overflow-x: auto;
      white-space: nowrap;
      width: 100%;
      height: auto;
    }
    
    /* Styling for scroll items within the slider container */
    .scroll-item section:nth-of-type(2) {
      position: relative;
      top: 55%;
    }
    
    .scroll-item section:nth-of-type(3) {
      position: relative;
      top: 43.5%;
      left: 50%;
    }

Voorbeeld van een slider item: 
<img width="370" alt="image" src="https://github.com/Matthew-Tangk/project-tech-A2/assets/74224093/2c5dcd56-4761-405d-a181-77a74f528e47">


## Back-end
Als back-end maken wij gebruik van Node.js met express en Mongodb als database. 

Met de volgende code in Express haal ik de ingevoerde data van de collectie "events" op en geef ik deze de juiste datum formaat. Dit doe ik om deze te renderen in my hero slider.

    app.get("/upcoming-events", async (req, res) => {
    
    try {
    
    const  db  =  client.db(dbNameEvents);
    
    const  collection  =  db.collection(collectionEvents);
    
    const  eventData  =  await  collection.find({}).toArray();
    
      
    
    const  formattedEvents  =  eventData.map((event) => {
    
    const  options  = {
    
    weekday:  "short",
    
    day:  "numeric",
    
    month:  "long",
    
    year:  "numeric",
    
    };
    
    const  formattedDate  =  event.date.toLocaleDateString("nl-NL", options);
    
      
    
    return { ...event, formattedDate };
    
    });
    
    console.log("Pulled data from MongoDB:", formattedEvents);
    
    res.render("upcoming-events.ejs", {
    
    events:  formattedEvents,
    
    title:  "Upcoming events",
    
    });
    
    } catch (error) {
    
    console.error("An error occurred while fetching the data:", error);
    
    res.render("error.ejs");
    
    }
    
    });

In de volgende code zoekt de server naar een datum in de Database die is geselecteerd in Front-end. 

    app.get("/upcoming-events/:date", async (req, res) => {
    
    try {
    
    const  selectedDate  =  new  Date(req.params.date);
    
    const  db  =  client.db(dbNameEvents);
    
    const  collection  =  db.collection(collectionEvents);
    
    const  eventData  =  await  collection.find({ date:  selectedDate }).toArray();
    
    res.json(eventData);
    
    } catch (error) {
    
    console.error("An error occurred while fetching the data:", error);
    
    res.status(500).json({ error:  "Internal Server Error" });
    
    }
    
    });



### Caching

Caching is belangrijk om de prestaties, schaalbaarheid en gebruikerservaring van een applicatie te verbeteren. Hier zijn enkele redenen waarom caching belangrijk is:

**Verbeterde prestaties:**Caching zorgt ervoor dat veelgebruikte gegevens of berekeningen direct beschikbaar zijn, zonder dat daarvoor een verzoek naar de oorspronkelijke bron hoeft te worden gestuurd. Hierdoor kunnen de responstijden van de applicatie aanzienlijk worden verkort, waardoor gebruikers sneller resultaten ontvangen.

**Minder belasting van de server:** Door veelgevraagde gegevens in de cache op te slaan, kan de server de verwerking van die gegevens verminderen. Dit resulteert in lagere belasting van de server en verbetert de algehele schaalbaarheid van de applicatie, omdat de server meer verzoeken kan verwerken.

**Besparing van middelen:** Caching kan helpen om de bronnen, zoals de database, externe API's of berekeningen, efficiënter te gebruiken. Door resultaten tijdelijk op te slaan in de cache, kunnen herhaalde verzoeken naar dezelfde gegevens worden vermeden, waardoor de belasting van de bronnen wordt verminderd en de prestaties worden verbeterd.

**Betere gebruikerservaring:** Snellere responstijden en verbeterde prestaties resulteren in een betere gebruikerservaring. Gebruikers kunnen sneller door de applicatie navigeren, krijgen sneller resultaten te zien en ervaren minder vertragingen, wat bijdraagt aan een positieve interactie met de applicatie.

Ik heb caching toegepast door de volgende code te gebruiken:

```app.use(express.static("assets", { maxAge: 86400000 })); // 1 day in milliseconds```





