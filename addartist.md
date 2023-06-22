# Artiesten toevoegen aan je profiel
Om het aanmeldproces niet ellelang te laten duren, wordt het onderdeel van artiesten toevoegen als een mogelijkheid gepresenteerd als de gebruiker zijn account al heeft gemaakt. Bovendien is het niet per se nodig om artiesten in te voeren om naar een evenement te kunnen gaan. Daarom wordt, na het account aanmaken, de gebruiker in een empty state gevraagd of hij zijn favoriete artiesten wilt toevoegen.

![image](https://github.com/Matthew-Tangk/project-tech-A2/assets/118166691/125de5cb-2166-48cf-a37b-0432a6a6f1e6)

## Add artist
![image](https://github.com/Matthew-Tangk/project-tech-A2/assets/118166691/d46accbd-3c7c-4edf-ac04-9841a26ca46f)

De artiesten pagina toont alle artiesten, die worden opgehaald vanuit de database. De gebruiker kan rechtsboven cancellen, om terug te gaan naar de homepage.

### Front-end
In het kort:
* tinify API
* Progressive enhancement met messages als js disabled is, fallback waar kan
* Geselecteerde artiesten tellen en bij specifieke aantallen custom message tonen

Voor de performance heb ik de API tinify toegepast. Bekijk voor die documentatie [performance](https://github.com/Matthew-Tangk/project-tech-A2/wiki/performance)

#### Progressive enhancement
**Counter en custom tekst** 
Als zowel de javascript als de css werkt, kan de gebruiker artiesten selecteren, en worden deze opgeteld. Zo hoeft de gebruiker niet zelf bij te houden hoeveel hij er geselecteerd heeft. Daarnaast verandert de message boven het aantal geselecteerde als een aantal artiesten is bereikt.

<img src="https://github.com/Matthew-Tangk/project-tech-A2/assets/118166691/c2fe9bd5-888c-4324-a3fc-c70b07348df1" alt="with js" width="25%">

Als de javascript niet werkt, krijgt de gebruiker een message te zien: "Sorry, we can't count, your javascript is disabled".

<img src="https://github.com/Matthew-Tangk/project-tech-A2/assets/118166691/cd5976ef-dd15-482e-a5ae-103c02c83799" alt="without js" width="25%">

Als de css wegvalt, kan er door de gestructureerde html nogsteeds duidelijk gezien worden welke artiest er bij welke checkbox hoort. Het formulier is omlijnd doordat er een fieldset is gebruikt, waardoor gebruikers ook gelijk zien (door de browser defaults) dat het allemaal bij elkaar hoort.

<img src="https://github.com/Matthew-Tangk/project-tech-A2/assets/118166691/9084e1d0-4954-4d0d-affd-8eae2057265f" alt="without css" width="25%">



### Back-end
In het kort:
* Routes en controllers gebruikt
* Dynamische data inladen
* Ingevoerde gebruikersdata opslaan en inladen

Om merge conflicten te voorkomen heb ik gebruikt gemaakt van Controllers en routes om de back-end van mijn code te schrijven

Alle artiesten staan in een collectie en worden uit de database opgehaald, vervolgens worden deze in het html formulier geladen door "forEach" een input en een label aan te maken.

``` js
//Controller

exports.addArtists = async (req, res) => {
  try {
    await client.connect();

    const artistCollection = client.db("concertBuddies").collection("artists");

    const allArtistsData = await artistCollection
      .find({}, { name: 1, img: 0, path: 1, _id: 0 })
      .toArray();
      
    res.render("addartists.ejs", {
      title: "Add artists",
      artists: allArtistsData,
    });
  } catch (err) {
    console.error("Something went wrong with sending data to the server", err);
  }
};```
<br> 
```ejs
<!-- HTML met EJS template -->
<form action="/profile/add-artists" method="post">
              <fieldset>
                  <legend>Add your favorite artists</legend>
              
                  <% artists.forEach(artist => { %>
                  <div>
                    <input type="checkbox" id="<%= artist.name %>" name="favoriteartists" value="<%= artist.name %>">
                    <label for="<%= artist.name %>">
                      <img src="<%= artist.path %>" alt="<%= artist.name %>">
                      <%= artist.name %>
                    </label>
                  </div>
                  <% }); %>
              
              </fieldset>
              <button type="submit">Save my favorites</button>
</form>
```

Alle geselecteerde artiesten worden vervolgens naar de database gestuurd in een post request
```js
selectedFavoriteArtists = req.body.favoriteartists;
const favoriteArtists = {selectedFavoriteArtists}

...

const sendFavoriteArtistData = async (data) => {
  try {
    const favoriteArtists = client
      .db("concertBuddies")
      .collection("favoriteArtists");

    const uploadFavoriteArtistsData = await favoriteArtists.insertOne(data);
    console.log(
      "The artists are succesfully added to the database",
      uploadFavoriteArtistsData.insertedId
    );
  } catch (err) {
    console.error(
      "Something went wrong with adding the artists to the database :(",
      err
    );
  }
};

```