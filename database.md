# Datamodel
Tijdens de Back-end les heeft Ivo mij heel erg opweg geholpen met hoe mijn database eruit zou kunnen zien en de werking ervan. Persoonlijk vind ik het nog heel erg lastig maar ik hoop na dit weekend mijn database aan de praat te krijgen.

![client : server flow](https://github.com/Serenoiia/projectTech/assets/118215949/446329af-bc7e-4cb5-8bcc-1c90632de24d)

<br>

# Database Structure - MondoDB
Na minimaal 4,5 uur lang uit vogelen hoe ik via meerdere formulieren data naar de database kan sturen heb ik dankzij ChatGBPT een antwoord. Hier onder zie je de JS die ik heb gebruikt om de data over te nemen naar de verschillende routes die forms hebben. Uiteindelijk wordt het bij de laatste form gestuurd naar MondoGB. Wat ik heir eigenlijk doe is zeggen dat het de ingevulde onderdelen na de res.render mee moet namen naar de volgende pagina. Het wordt dus nog niet naar de database gestuurd. Dat gebeurt pas bij het `// Select the band/artist page` stukje
 
```js
// Make new profile page
app.get('/new-profile',(req, res) => {
  res.render('make-profile.ejs', { username: '', age: '', tel: '' });
})

// Upload profile picture page
app.post('/upload-picture',(req, res) => {
  const { username, age, tel, file } = req.body;
  res.render('upload-picture.ejs', { username, age, tel, file });
})

// Fill in about info
app.post('/new-about', (req, res) => {
  const { username, age, tel, file, about } = req.body;
  res.render('make-about.ejs', { username, age, tel, file, about });
});

// Select the band/artist page
app.post('/select-artists', async (req, res) => {
  const { username, age, tel, file, about } = req.body;

  const userData = {
    username: username,
    age: age,
    tel: tel,
    file: file,
    about: about,
  };

  try {
    await client.connect();

    const db = client.db(dbName);
    const collection = db.collection(collectionName);

    await collection.insertOne(userData);

    console.log('Gebruikersgegevens succesvol opgeslagen in MongoDB');

    res.render('select-artists.ejs', { items: artists, username, age, tel, file, about });
  } catch (error) {
    console.error('Er is een fout opgetreden bij het opslaan van de gegevens:', error);
    res.render('error-page.ejs');
  } finally {
    await client.close();
  }
})
```

## De HTML
Om dit in de HTML goed te krijgen heb ik boven aan de form een action en een method gegeven. De action zorgt ervoor dat als je op de submit button gaat je naar de route gaat die er staat aangegeven. De Method geeft aan dat het formulier gepost wordt. Dus in de route staat er ook `app.post` inplaats van `app.get`.

```HTML
<form action="/upload-picture" method="post">
```

Zodra je op de submit button heb gelikt stuur ik de data door naar de volgende pagina door middel van de volgende code:
Je zet hier ook de input op hidden zodat die velden niet zichtbaar zijn op de client side maar de data wel wordt mee genomen.
```HTML
<form action="/new-about?username=<%= username %>&age=<%= age %>&tel=<%= tel %>&file=<%= file %>" method="post">

 <input type="hidden" name="username" value="<%= username %>" />
 <input type="hidden" name="age" value="<%= age %>" />
 <input type="hidden" name="tel" value="<%= tel %>" />
```

## Data inladen
Mijn originele plan was om de data die wordt ingevuld gelijk op de profiel pagina te zetten. Maar omdat de laatste pagina van mijn feature voor de profiel pagina geen form is heb ik het iets anders gedaan dan als ik had gewild, maar het werkt. Wat ik nu doe is de date van een profiel van MondoDB op deze pagina laden. Het werkt dus wel maar niet zoals ik had gewild. 
```js
// User profile
app.get('/profile', async (req, res) => {
  try {
    await client.connect();

    const db = client.db(dbName);
    const collection = db.collection(collectionName);

    const userData = await collection.findOne({}); // Haal de gegevens op, je moet mogelijk een query specificeren

    if (userData) {
      const profileData = {
        username: userData.username,
        age: userData.age,
        file: userData.file,
        about: userData.about
      };

      res.render('profile', { profileData: profileData });
    } else {
      // Geen gegevens gevonden, handel dit op de gewenste manier af
      res.render('profile', { profileData: null });
    }
  } catch (error) {
    console.error('Er is een fout opgetreden bij het ophalen van de gegevens:', error);
    res.render('error-page.ejs');
  } finally {
    await client.close();
  }
});
```

**Via EJS laad ik de data in**
```HTML
    <section>
      <h1> <%= profileData.username %> </h1>
      <p> Welcome </p>
    </section>

    <section>
      <img width="100px" src="/static/<%= profileData.file %>"  alt="Profile Picture"/>
      <P> <%= profileData.age %> years </P>
      <P> <%= profileData.about %></P>
    </section>
```

<br>

## Users
Als de gebruikers mijn feature invullen wordt de volgende data verzameld:

<img width="1418" alt="Schermafbeelding 2023-05-29 om 20 17 39" src="https://github.com/Serenoiia/projectTech/assets/118215949/984632d0-3b27-4bf5-b338-1e2c4a82f10c">

<br>
<br>

# CRUD
Voor mijn database maak ik alleen gebruik van Create & Read.

* **Create**<br>
Doordat de gebruiker de forms invult in mijn feature wordt de data opgeslagen op de Database en een nieuw profiel aangemaakt.
* **Read**<br>
Om de data van het profiel in te laden wordt de data van de Database gelezen en ik het profiel geladen.

<br>

# Database Structure - Zonder database
Toen ik mijn Database nog niet had verwerkt heb ik mijn feature met dummy data gevuld. Dat heb ik gedaan met de volgende code:

### Dummy data voor je profiel
Wat ik hier heb gedaan is data opgeslagen om te laten zien op je profiel pagina.
Hiervoor heb ik een object gemaakt met de data.
```js
app.post('/profile',(req, res) => {
  res.render('profile.ejs');

  const profileData = {
    age: "22",
    username: "Serenoiia",
    bio: "Hii, I’m looking for people who want to go to sleep token with me",
  };

  res.render('profile', { profileData: profileData });
})
```

En hier laad ik de data met EJS in.
```html
    <section>
      <h1> <%= profileData.username %> </h1>
      <p> Welcome </p>
    </section>

    <section>
      <img src="<%= profileData.image %>"/>
      <P> <%= profileData.age %> years </P>
      <P> <%= profileData.bio %></P>
    </section>
```

### Lijst met de data van de artists & bands
Aangezien het mij niet is gelukt om de API van Spotify of Genius te installeren heb ik een array gemaakt met data van artiesten en bands. Ik heb ze een id, naam en image gegeven die je te zien krijg in de HTML.
```js
const artists = [
  {id:1, name: 'Sleep token', image: '/static/sleeptoken.jpg'},
  {id:2, name: 'PVRIS', image: '/static/pvris.jpg'},
  {id:3, name: 'Arctic monkeys', image: '/static/arcticmonkeys.jpg'},
  {id:4, name: 'Kovacs', image: '/static/kovacs.jpg'},
  {id:5, name: 'Melanie Martinez', image: '/static/melaniemartinez.jpg'},
  {id:6, name: 'Bring me the horizon', image: '/static/bmth.jpg'},
  {id:7, name: 'Doja Cat', image: '/static/dojacat.jpg'},
  {id:8, name: 'Grandson', image: '/static/grandson.jpg'},
  {id:9, name: 'Ashnikko', image: '/static/ashnikko.jpg'},
  {id:10, name: 'Inhaler', image: '/static/inhaler.jpg'},
  {id:11, name: 'NF', image: '/static/nf.jpg'},
  {id:12, name: 'Nothing but thieves', image: '/static/nbt.jpg'},
  {id:13, name: 'Cassyette', image: '/static/cassyette.jpg'},
  {id:14, name: 'Chase Atlantic', image: '/static/chaseatlantic.jpg'},
  {id:15, name: 'Palaye Royale', image: '/static/palayeroyale.jpg'},
  {id:16, name: 'Polyphia', image: '/static/polyphia.jpg'},
  {id:17, name: 'Maneskin', image: '/static/maneskin.jpg'},
  {id:18, name: 'Bad omens', image: '/static/badomens.jpg'},
];
```
Hoe ik het inlaad in de HTML
```html
        <ul>
          <% items.forEach(item => { %>
            <li>
              <img src="<%= item.image %>" alt="<%= item.name %>">
              <p><%= item.name %></p>
            </li>
          <% }); %>
        </ul>
```

# Conclusie
Na ongeveer 7 uur snap ik snap voor een deel hoe de database werkt. Het is me gelukt om via meerdere formulieren data op te slaan en om data van e database te laden en te tonen. Als ik meer tijd had was ik ook nog verder gaan kijken hoe idd e lijst van artiesten in kon laden. Ik heb het wel geprobeerd maar omdat het op de plek is waar ik ook de data van de formulieren opsla werd het voor mij heel on overzichtelijk en complex en het lukte me ook niet na een aantal uur. Maar ik heb me beste gedaan! 