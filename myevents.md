# My events en de event detail pagina

Voor de team opdracht hebben we besloten verder te gaan met de app die Jeannet had bedacht voor haar a1 opdracht. Een app waar je andere gelijkgestemde muziekliefhebbers kan ontmoeten en mee af kan spreken om samen naar concerten te gaan die jij leuk vind! Mijn feature in dit project bestond uit het creëren van een overzicht van evenementen waar de user geïnteresseerd in is, en bij te houden of je wel of niet naar een evenement gaat. Ook heb een detailpagina ontworpen voor één van de evenementen en de footer die door de hele app door gebruikt wordt. 

<img width="773" alt="Screenshot 2023-06-22 at 00 40 37" src="https://github.com/Matthew-Tangk/project-tech-A2/assets/118222001/65e7e805-1545-4eb3-a15b-e2ee3b4168ae">

## Wat doet het?

Wat mijn feature doet klinkt vrij simpel. Een user krijgt een overzicht te zien van hun "tickets" met daarop de naam van de host, wanneer het concert plaatsvindt, waar het concert plaatsvindt, hoeveel personen en wie er komen die je al bevriend hebt op concertbuddies. Waar mijn feature echt begint is de status van de ticket. Die is aanpasbaar doormiddel van een button en als je een wijziging maakt, verstuurt die button een statusupdate naar de database en wordt de status aangepast op de ticket. 

### De front-end code 

Hieronder staat het client-side script die ik heb geschreven na veel trial & error, in stappen uitgelegd.

``` js
document.addEventListener("DOMContentLoaded", function () {
  var toggles = document.querySelectorAll(".ticket .toggle");

  toggles.forEach(function (toggle) {
    toggle.addEventListener("change", function () {
      var statusElement = toggle
        .closest(".eventDetails")
        .querySelector(".status");
      if (toggle.checked) {
        statusElement.textContent = "Status: attending";
        updateStatus(toggle.closest(".ticket").id, "attending");
        console.log("attending");
      } else {
        statusElement.textContent = "Status: rejected";
        updateStatus(toggle.closest(".ticket").id, "rejected");
        console.log("rejected");
      }
    });
```
Met deze code selecteer ik alle tickets en buttons in mijn DOM en geef ze de functie om de status van de ticket te veranderen gebaseerd op of de checkbox button checked of unchecked is. Het verstuurt deze status ook naar de database doormiddel van de "updateStatus" functie die later wordt beschreven, en stuurt een bericht naar de console. Ik voegde de console.log toe om te checken op errors in de functie. Door het gebruik van unieke id's houd het script bij welke ticket er wordt aangepast.

``` js
  
    var statusElement = toggle
      .closest(".eventDetails")
      .querySelector(".status");
    if (!toggle.checked) {
      statusElement.textContent = "Status: rejected";
    }
  });
```
Deze code checkt wat de status is van de ticket als de pagina wordt ingeladen. Als de checkbox niet een input heeft van checked staat de status meteen op rejected.

``` js
  function updateStatus(ticketId, status) {
    var route;
    if (ticketId === "ticketKENDRICK") {
      route = "/updateKendrickStatus";
    } else if (ticketId === "ticketSZA") {
      route = "/updateSzaStatus";
    } else if (ticketId === "ticketDOJA") {
      route = "/updateDojaStatus";
    } else if (ticketId === "ticketDRAKE") {
      route = "/updateDrakeStatus";
    }
```

Met deze functie bepaal ik de route die de data moet nemen naar de database gebaseerd op het id van de ticket.

``` js
fetch(route, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({ status: status }), // Send the status in the request body
    })
      .then(function (response) {
        if (response.ok) {
          console.log("Status updated successfully");
        } else {
          console.log("Failed to update status.");
        }
      })
      .catch(function (error) {
        console.log("An error occurred:", error);
      });
  }
});
```

Doormiddel van de Fetch API stuur ik een HTTP POST request naar de database via de route die was opgeslagen in var route. De status variabele wordt omgezet in een JSON string en de header zorgt ervoor dat de database het ook leest als een JSON bestand. In de console hou ik bij of het versturen van de data is gelukt of niet. Als er een error voorkomt tijdens het sturen van de request wordt dat weergegeven in de console.

Een kleine feature met veel stappen dus en ik vond het zeker een uitdaging om dit werkende te krijgen. 

## De back-end code 
De back-end code had ik de meeste problemen mee tijdens het coderen van mijn feature, soms werkte niks hiervan en op andere werkte het maar voor een kwart. Ik heb er uiteindelijk voor gekozen om de versie van mijn code die volledige werkte en de feature uitvoerde te gebruiken ook al was deze niet optimaal geschreven. 

``` js
app.post("/updateKendrickStatus", async (req, res) => {
  const status = req.body.status;
  console.log(status, "status");
  try {
    await client.connect();
    const collection = client.db("toggle_button").collection("status kendrick");
    await collection.updateOne({}, { $set: { status: status } });
    console.log(status, "status");
    res.sendStatus(200);
  } catch (error) {
    console.log("Error:", error);
    res.sendStatus(500);
  } finally {
    await client.close();
  }
});
```

Ik heb ervoor gekozen om vier handlers te schrijven voor vier verschillende routes. Ze zijn allemaal hetzelfde geschreven op uitzondering van de route die wordt gebruikt, en naar welke collection de data wordt gestuurd. Het kostte me veel tijd om één handler op te zetten dus besloot ik die code te hergebruiken i.p.v een manier te vinden om het korter te schrijven. Om ruimte te besparen heb ik de andere handlers uit deze wiki gelaten, maar ze zijn te vinden in de index.js.

 De database met de vier collections waar je de status van de ticket kan bekijken.
<img width="968" alt="Screenshot 2023-06-22 at 02 15 37" src="https://github.com/Matthew-Tangk/project-tech-A2/assets/118222001/c60c2c05-6349-4df6-88c5-7b8b43d020d9">

### My events pagina

```ejs
<%-include('partials/head.ejs')%>
  <body>
    <%-include('partials/header.ejs')%>
    <main>
      <h2>June</h2>
      <div class="ticket" id="ticketKENDRICK">
        <div class="date">
          <p>12</p>
        </div>
        <a href="./event-details">
          <div class="eventDetails">
            <h3>Kendrick Lamar</h3>
            <p>Paradiso</p>
            <p>300+ going</p>
            <p>8 contacts going</p>
            <p class="status">Status: attending</p>
            <label class="toggle-button">
              <input class="toggle" type="checkbox" checked />
              <span class="slider"></span>
            </label>
          </div>
        </a>
      </div>

       /// insert other tickets ////
      -Content weggelaten om wiki ruimte te besparen-
     
      <h2>August</h2>
      
     
    <%-include('partials/footer.ejs')%>
  <script src="../js/my-events.js"></script>
  <noscript>
    <!-- Fallback content for users without JavaScript -->
    <p>Please enable JavaScript to view the content.</p>
    </noscript>
  </body>
</html>
```

Als fallback heb ik een no script toegevoegd dat een melding geeft om JavaScript te activeren om de content weer te geven.

### Event details pagina

``` ejs
<%-include('partials/head.ejs')%>
  <body class="page2">
    <%-include('partials/header.ejs')%>
    <main>
      <div id="spread"></div>
      <h2>Kendrick lamar: Mr Morale and the Big Steppers tour</h2>
      <p>
       -Content weggelaten om wiki ruimte te besparen-
      </p>
      <p>
       -Content weggelaten om wiki ruimte te besparen-
      </p>
      <p>
        -Content weggelaten om wiki ruimte te besparen-
      </p>
      <h2>Attending</h2>
      <div id="closingstatement">
        <div class="attending">
          <p>Total: 300+</p>
        </div>
        <div class="attending">
          <p>Contacts: 8</p>
        </div>
      </div>
    </main>
     <noscript>
      <!-- Fallback content for users without JavaScript -->
      <p>Please enable JavaScript to view the content.</p>
      </noscript>
    <%-include('partials/footer.ejs')%>
  </body>
</html>
```

### De footer

``` ejs
<footer>
  <ul>
    <li>
      <a href="../upcoming-events"
        ><img src="../static/img/events/calendar_icon.png" alt="calendar_icon"
      /></a>
    </li>
    <li>
      <a href="../my-events"
        ><img src="../static/img/events/myevents_icon.png" alt="my_events"
      /></a>
    </li>
    <li>
      <a href="../invites"
        ><img src="../static/img/events/inbox_icon.png" alt="inbox"
      /></a>
    </li>
  </ul>
</footer>

```







