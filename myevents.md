# My events en de event detail pagina

Voor de team opdracht hebben we besloten verder te gaan met de app die Jeannet had bedacht voor haar a1 opdracht. Een app waar je andere gelijkgestemde muziekliefhebbers kan ontmoeten en mee af kan spreken om samen naar concerten te gaan die jij leuk vind! Mijn feature in dit project bestond uit het creëren van een overzicht van evenementen waar de user geïnteresseerd in is, en bij te houden of je wel of niet naar een evenement gaat. Ook heb een detailpagina ontworpen voor één van de evenementen en de footer die door de hele app door gebruikt wordt. 

<img width="773" alt="Screenshot 2023-06-22 at 00 40 37" src="https://github.com/Matthew-Tangk/project-tech-A2/assets/118222001/65e7e805-1545-4eb3-a15b-e2ee3b4168ae">

## Wat doet het?

Wat mijn feature doet klinkt vrij simpel. Een user krijgt een overzicht te zien van hun "tickets" met daarop de naam van de host, wanneer het concert plaatsvindt, waar het concert plaatsvindt, hoeveel personen en wie er komen die je al bevriend hebt op concertbuddies. Waar mijn feature echt begint is de status van de ticket. Die is aanpasbaar doormiddel van een button en als je een wijziging maakt, verstuurt die button een statusupdate naar de database en wordt de status aangepast op de ticket. 

### De code 

Hieronder staat het client-side script die ik voor het eerst heb geschreven in stappen uitgelegt.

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
  // Initial status check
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


