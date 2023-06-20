# Registratie proces
Mijn Feature van het team gedeelte is het registratie process van het aanmaken van je profiel. Van de Home pagina tot aan de profiel pagina. Hier vult de gebruiker allerlei data in de formulieren die verspreid zijn over meerdere pagina's. Deze opgeslagen data wordt vervolgens geladen op de profiel pagina. 

Omdat We ervoor hebben gekozen om verder te gegaan op mijn individuele feature heb ik meer tijd heb gehad om de feedback te verwerken en toe te passen op het team gedeelte.

![Team feature- jw](https://github.com/Matthew-Tangk/project-tech-A2/assets/118215949/b3c6f687-4b5a-42cc-9688-b8446f684ac9)

![Team feature part 2- jw](https://github.com/Matthew-Tangk/project-tech-A2/assets/118215949/ee96f49c-e882-4348-98b7-56b31bd0f1fc)

<br>

## Werking van mijn feature
Waar mijn feature voor zorgt is dat de data die wordt ingevuld tijdens het registratie process getoond wordt op de profiel pagina en in de database wordt opgeslagen. Veel van de code die ik heb gebruikt in mijn individuele gedeelte heb ik over kunnen nemen. Qua back-een heb ik de meeste aanpassingen gemaakt. Daarnaast heb ik nieuwe pagina's toe gevoegd en een aantal herontwerpen. Hieronder leg ik uit wat ik heb gedaan maar voornamelijk wat er nieuw of verandert is:

### Ingevulde data uploaden naar de database
Net zoals bij mijn individuele feature doorloop je meerdere stappen om de data optie kunnen slaan in de data base. Alleen heb ik hier een home pagina an toe gevoegd en de select artists pagina verandert naar een select genres pagina. Daarnaast wordt er meer data opgeslagen op de database dan bij mijn individuele deel.

<img width="75%" alt="Schermafbeelding 2023-06-20 om 20 32 57" src="https://github.com/Matthew-Tangk/project-tech-A2/assets/118215949/20c1c2f1-9329-4382-90bf-1e73b4471d4e">


<br><br>

## Image uploader
Als je een profiel foto upload wordt die nu opgeslagen door middel van Multer. Dit zorgt ervoor dat de afbeelding via een andere naam wordt opgeslagen in de data base en een toegewezen mapje. Bij mijn individuele deel ha dik dit iet toegepast maar nu heb ik de tijd gehad om het werkend te maken.

```js
const multer = require("multer");
const upload = multer({ dest: "assets/static/img/profilepic" });
```

```js
// Add a bio page
app.post("/add-bio", upload.single("file"), (req, res) => {
  const { username, age, tel, email, about } = req.body;
  const picture = req.file.filename;
  console.log(picture);
  res.render("make-about.ejs", {
    username,
    age,
    tel,
    email,
    picture,
    about,
    title: "Add bio",
  });
});
```

Nog steeds maak ik gebruik van de File API - FileReader om aan te geven dat het is gelukt om een foto te uploaden. En een melding dat de JavaScript uit staat en aan moet om de image preview te kunnen zien.

Wat mij niet is gelukt om een image compressor voor multer te gebruiken. Het werd voor mij te ingewikkeld. Meer uitleg waarom het me niet gelukt is staat op de [Performance](https://github.com/Matthew-Tangk/project-tech-A2/wiki/performance) pagina.

<br>

## Laden van Genre data
Inplaats van de Select Artist pagina heb ik nu een Select Genres pagina gemaakt.
De grootste verandering hier is dat ik nu niet meer Javascript hoef te gebruiken om de Genres te kunnen selecteren. Ik heb ervoor gekozen om checkboxes te gebruiken ook al zijn deze niet zichtbaar. Dit zorgt ervoor dat als je geen JavaScript hebt dat het selecteren van een genre nog steeds zichtbaar is. Dat was namelijk niet het geval bij de Select Artist pagina die ik had.

**Oude manier met JS**
```js
const checkboxes = document.querySelectorAll("#selectGenres ul li input[type='checkbox']");
 checkboxes.forEach(checkbox => {
   checkbox.addEventListener('change', () => {
     const li = checkbox.parentElement;
     if (li.classList.contains('selectedGenre')) { 
       li.classList.remove('selectedGenre'); 
     } else { 
       li.classList.add('selectedGenre'); 
     }
   });
 });
```

**Nieuwe manier met de PE verbetering**
```css
#selectGenres input[type=checkbox]{
  display: none;
}

input[type="checkbox"]:checked + label {
  border: 2px solid var(--accent1);
  box-sizing: border-box;
}
```

### Back-end gedeelte
Voor het Back-end gedeelte had ik bij mijn individuele feature de Artist data in de server.js staan. Nu het is mij gelukt om de genres in de database te zetten en uit de data base te halen. Dankzij **Julia** wordt de geselecteerde genre nu ook mee genomen naar de profiel pagina. Haar Feature heeft daar mee te maken en zij heeft dit voor mij opgepakt en werkend gemaakt!

**Index.js**
```js
  try {
    await client.connect();

    const genreCollection = client.db('concertBuddies').collection('genres')
    const allGenreData = await genreCollection.find({}).toArray();

    res.render("genres.ejs", {
      username,
      age,
      tel,
      email,
      file,
      about,
      genres: allGenreData,
      title: "Add genres"
    })
});
```

**EJS**
```html
<ul>
   <% genres.forEach(genres => { %>
      <li>
         <input type="checkbox" id="<%= genres.name %>" name="favoritegenres" value="<%= genres.name %>" >
         <label for="<%= genres.name %>">
            <img src="../static/img/genres/<%= genres.img %>" alt="<%= genres.name %>">
            <%= genres.name %> </label>
      </li>
   <% }); %>
</ul>
```

**Genre lijst in MongoDB** <br>

<img width="75%" alt="Schermafbeelding 2023-06-20 om 20 14 47" src="https://github.com/Matthew-Tangk/project-tech-A2/assets/118215949/6396d172-3bdf-4ca9-ba26-9f6427b201a4">


<br><br>

## Laden van user data
De Styling van de profiel pagina is helemaal aangepast. Er is een header toegevoegd, de geselecteerde genres komen naar voren en je kan nu ook je favoriete artiesten selecteren. 

### Favorite artist - Samen met Julia
Om de geselecteerde artist te laten zien op de profiel pagina heb ik samen met Julia gezeten. Hier hebben wij het voor elkaar gekregen om de geselecteerde artiesten te laten zien op het profiel gedeelte. Julia heeft voornamelijk het back-end gedeelte hiervan gemaakt en ik ben bezig geweest ben de front-end hiervan. 

```html
<section>
      <p> My artists</p>
      <% if(favoriteArtists == null) { %>
        <section id="emptyState">
          <p>Complete your profile</p>
          <a href="/profile/add-artists">Add artists</a>
        </section>

      <% } else { %>
        <section id="favArtists">
          <ul>
            <% additionFavoriteArtistsData.forEach(artist => { %>
              <li>
                <img src="<%= artist.path %>" alt="<%= artist.name %>">
                <%= artist.name %>
              </li>
            <% }) %>
          </ul>

          <a href="/profile/add-artists">Edit artists</a>
        </section>
      <% } %>
```

### Back-end 
Wat ik hier aan toe heb gevoegd is dat je nu de recentste gebruiker te zien krijgt inplaats van de eerste die in de database staat. Julia heeft ook voor elkaar gekregen dat de geboorte datum omzet wordt naar de leeftijd. Voor de rest is de werking het zelfde als bij mijn Individuele gedeelte. 

```js
 const profileDataCollection = client.db(dbName).collection(collectionName);
 const userData = await profileDataCollection.findOne({}, { sort: { _id: -1 } });
```

<br>

## Header
Als laatst heb ik nog een algemene header toegevoegd. Dit heb ik gedaan door met EJS de titel te erin te zetten zodat niet op elke pagina handmatig de titel verandert hoeft te worden. In het index.js bestand staat aangeven wat de titel van de pagina is.

**Titel voorbeeld in index.js**
```js
app.get("/upcoming-events", (req, res) => {
  res.render("upcoming-events.ejs", { title: "Upcoming events" });
});
````

**EJS**
```html
<header>
  <ul>
    <li>
      <a href="/profile">
        <img src="/static/profile.svg" alt="profile icon" />
      </a>
    </li>
    <li><h1><%= title %></h1></li>
  </ul>
</header>
````