# MongoDB
Om data op te slaan en in te laden gebruiken wij MongoDB. De database bestaat uit 2 databases met daarin verschillende collections. Deze onderscheiding is er gemaakt, zodat de gebruikersdata gescheiden is van de data die voor de content van de applicatie gebruikt wordt.

![image](https://github.com/Matthew-Tangk/project-tech-A2/assets/118166691/249cc070-af0d-47c8-a165-aa1f4d3557ba)

**We gebruiken verschillende collecties en dat zijn de volgende:**

![image](https://github.com/Matthew-Tangk/project-tech-A2/assets/118166691/2bed653c-1ebd-4723-943b-61b1298029de)


## Collection artists
De artiesten die gebruikers kunnen aanvinken als favorieten, staan in deze collectie
![image](https://github.com/Matthew-Tangk/project-tech-A2/assets/118166691/5fd9cdfe-d689-453b-b122-693c8bc15a8f)

De collection artists wordt gebruik om...
* de naam van de artiest...
* de image naam van de artiest...
* en het path naar de image van de artiest...
...op te slaan

## Collection favoriteArtists
De artiesten die de gebruikers hebben aangevinkt als favoriet, staan in deze collectie. Elk object is een post van de favorieten naar de database
![image](https://github.com/Matthew-Tangk/project-tech-A2/assets/118166691/66ce4f34-f98f-494c-ab39-3a3a5c37ffc1)

De collection favoriteArtists wordt gebruik om...
* de naam (value) van de artiesten die de gebruiker aanklikt, op te slaan
* de waarde kan zowel een array (als de gebruiker meerdere artiesten kiest) als 1 enkele value hebben (als de gebruiker 1 artiest kiest)


## Collection events
De aankomende evenementen die de gebruikers in de app kunnen bekijken, staan in deze collection.

![image](https://github.com/Matthew-Tangk/project-tech-A2/assets/118166691/53776a30-138d-40ae-89b5-d442492c4a36)

De collection events wordt gebruik om...
* ...de titel van het event
* ...de stad waarin het event plaatsvindt
* ...de datum
* ...de locatie
* ...het aantal bezoekers
* ...de path naar de afbeelding
* ...de link naar de detailpagina
... op te slaan


## Collection genres
De genres die gebruikers kunnen kiezen als favorieten, staan in deze collection. _Registration feature_ 

![image](https://github.com/Matthew-Tangk/project-tech-A2/assets/118166691/404cbde4-aeb4-4099-82c0-dabad5a880a8)

De collection genres wordt gebruik om
* De naam van het genre op te slaan
* De naam van de img/icon van de genre op te slaan
* De genres in te laden op de select genres pagina
* De iconen van de genres in te laden


## Collection invites
De invites die verstuurd worden, staan in deze collection (momenteel nog handmatig ingevoerd)
![image](https://github.com/Matthew-Tangk/project-tech-A2/assets/118166691/07a9fa49-e98b-4c6a-b7b3-1596a510a36b)

De collection invites wordt gebruik om...
* ...de gebruikersnaam van de verstuurder
* ...de gebruikersnaam van de ontvanger
* ...het betreffende event
* ...en de status waarin de invite zich begeeft...
...op te slaan. De status kan door de gebruiker worden geupdate


## Collection user
De informatie die gebruikers invullen tijdens het registratieproces komen in deze collection te staan.
_Registration feature_ 
![image](https://github.com/Matthew-Tangk/project-tech-A2/assets/118166691/a2cc86b4-5250-4eef-87fd-0e485443f78b)

De collection user wordt gebruik om
* De data op te slaan die ingevuld wordt tijdens de registratie
* Username, age, number, email, profile picture, bio, genres
* De data die naar de database is gestuurd te laden op de profiel pagina