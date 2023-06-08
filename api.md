# Web API's - Jeannet
Een API oftewel _Application Programming Interface_ wordt gebruikt voor het uitwisselen van gegevens. Het biedt open-source interfacesdie gebruikt kunnen worden op browsers, smartphones, tablets en laptops. Stel dat je bijvoorbeeld het actuele weer wilt tonen. Dan kan je alles helemaal zelf uitvinden en er bloed zweet en tranen in stoppen om het werken te krijgen, of je kunt een bestaande API gebruiken waarin het weer al is geïmplementeerd, waardoor je het alleen maar hoeft te integreren.
Een APU werkt als volgt:
* Je stuurt dus een verzoek naar de webserver om de API te gebruiken. 
* De webserver verwerkt het verzoek en stuurt een reactie terug
* Het verzoek wordt getoond


1. File API - FileReader <br>
Hiermee zorg je ervoor dat een file beter wordt verwerkt. Je kan hiermee de status van het lezen van een bestand controleren, resultaat van het lezen ophalen en fouten afhandelen. Oftewel je kan meldingen geven dat je bestand wordt verwerkt of dat er een fout plaats vind. 
2. Intersection Observer API <br>
Deze API zorgt ervoor dat het weet wat er in beeld staat. Als je bijvoorbeeld ergens door scrolt weet het wanneer iets in beeld is. Hierdoor kan het element wat in beeld is een specifieke actie geven. Je maakt hiermee je Web app interactiever. 


## File reader API
Om ervoor te zorgen dat de gebruiker weet als het Uploaden fout gaat heb ik er [FileReader.error](https://developer.mozilla.org/en-US/docs/Web/API/FileReader/error) aan mijn file uploader toegevoegd. Dit laat de gebruiker weten dat er een error is plaats gevonden tijdens het lezen van de file. Dit kan komen omdat de file kapot is. Hierdoor weet de gebruiker dat er iets aan de hand is inplaats van dat die constant de foto blijft proberen te selecteren.
```js
  /* Image upload preview */
  const fileInput = document.querySelector("#upload-image");
  const errorMessage = document.querySelector("#error-message");

  fileInput.addEventListener("change", () => {
    const file = fileInput.files[0];
    if (file) {
      const reader = new FileReader();

      reader.addEventListener("error", (event) => {
        const error = reader.error;
        errorMessage.textContent = `Error reading the file ${error.message}`;
      });

      reader.readAsDataURL(file);
      document.querySelector("img").src = URL.createObjectURL(file);
      
    }
  });
```

Ook heb ik de [FileReader.readyState Done](https://developer.mozilla.org/en-US/docs/Web/API/FileReader/readyState) toegevoegd aan mijn code. Nu krijgt de gebruiker zowel een preview van de foto te zien als een bericht in het groen dat het is gelukt. Als het uploaden is mislukt dan krijgt de gebruiker een rood bericht en geen preview te zien. 
```js
  /* Image upload server-side check */
  document.querySelector("#upload-image").addEventListener("change", (event) => {
    const messageElement = document.querySelector("#message");
    const file = event.target.files[0];
    
    if (file) {
      const fr = new FileReader();
      fr.onload = () => {
        if (fr.readyState === FileReader.DONE) {
          messageElement.textContent = "File uploaded successfully!";
          messageElement.style.color = "green";
        }
      };
      fr.onerror = () => {
        messageElement.textContent = "There was an error with uploading the file.";
        messageElement.style.color = "red";
      };
      fr.readAsDataURL(file);
    }
  });
```


### Gekozen API
Als eerst ga ik proberen om met de File API een ERROR statement te geven aan mijn feature. De foto wordt namelijk snel geladen dus daarvoor is het niet noodzakelijk om een LOADING statement toe te voegen. Als ik nog tijd overheb ga ik dat wel proberen toe te voegen. Als ik meer tijd zou hebben had ik de Intersection Observer API ook verwerkt bij de Spotify Iframe API.
