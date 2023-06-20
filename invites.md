# Invites ontvangen en accepteren
Gebruikers kunnen elkaar uitnodigen om naar een event te gaan. De invites pagina toont deze uitnodigingen die nieuw binnen zijn, die je zelf hebt gestuurd, welke je nog moet accepteren.

![image](https://github.com/Matthew-Tangk/project-tech-A2/assets/118166691/a1abbe4c-ee0c-45e3-b4b3-8cf1940c7200)

## Back-end
In het kort
* Dynamisch inladen van invites
* Updaten van status van de invite bij accepteren en negeren

### Het updaten van de status code
Er wordt verbinding gemaakt met de database en uit de collectie met invites worden er verschillende invites opgehaald. De invites worden opgehaald en gesorteerd in een array met statussen van new, waiting for aaceptation en pending. Vervolgens worden deze doorgestuurd naar de front-end view
```js
exports.invites = async(req, res) => {
    try {
        await client.connect();

        const invitesCollection = client.db('concertBuddies').collection('invites');

        const newInvitesData = await invitesCollection.find({status:"New"}).toArray();
        const waitingForAcceptationInvitesData = await invitesCollection.find({status:"Waiting for acceptation"}).toArray();
        const pendingInvitesData = await invitesCollection.find({status:"Pending"}).toArray();

        const acceptedInvitesData = await invitesCollection.find({status: "Accepted"}).toArray();

        res.render('invites.ejs', {
            title:"Invites",
            newInvites: newInvitesData,
            waitingForAcceptationInvite: waitingForAcceptationInvitesData,
            pendingInvite: pendingInvitesData,
            acceptedInvites: acceptedInvitesData
        });
    } catch(err) {
        console.error("Something went wrong with sending data to the server", err)
    }

}

```

``` ejs
<section>
                <h2>New</h2>
<!-- Als er geen nieuwe invites zijn gekomen, zet dan de volgende tekst neer -->
                <% if(newInvites.length ==0) { %>
                    <p>No new invites yet</p>
<!-- Als er wél nieuwe zijn gevonden, maak dan voor elke invite een blokje aan -->
                <% } else { %>
                    <ul>
                        <% newInvites.forEach(invite => { %>
                            <li>Hi! I am <%= invite.from %> </li>
                            <li>Do you want to go to <%= invite.event %> with me?</li>
                            <li><img src="../static/img/profilepic/serenoiia.jpg" alt="profielfoto"></li>
                            <li>
                                <ul>
                                    <li><a href="">Event info</a></li>
                                    <li><a href="">Ignore</a></li>
                                    <li ><a href="" class="acceptationbutton">Accept</a></li>
                                </ul>
                            </li>
                        <% }) %>
                    </ul>
                <% } %>
            </section>

```

In de volgende code wordt de status geupdate. Deze post request is getriggerd door een click in de front-end van de applicatie
```js
exports.updateInviteStatus = async (req, res) => {
    try {
        await client.connect();

        const invitesCollection = client.db('concertBuddies').collection('invites');
        await invitesCollection.updateOne({status: 'New'}, {$set: {status: 'Accepted'}});

        res.sendStatus(200);

    } catch (error) {
        console.error('An error occured while updating the invite info', error);
        res.sendStatus(500);
    }
} 

exports.updatePendingStatus = async (req, res) => {
    try {
        await client.connect();

        const invitesCollection = client.db('concertBuddies').collection('invites');
        await invitesCollection.updateOne({status: 'Pending'}, {$set: {status: 'Accepted'}});

        res.sendStatus(200);

    } catch (error) {
        console.error('An error occured while updating the invite info', error);
        res.sendStatus(500);
    }
} 

exports.updateIgnoreStatus = async (req, res) => {
    try {
        await client.connect();

        const invitesCollection = client.db('concertBuddies').collection('invites');
        await invitesCollection.updateOne({status: 'Pending'}, {$set: {status: 'Ignored'}});

        res.sendStatus(200);

    } catch (error) {
        console.error('An error occured while updating the invite info', error);
        res.sendStatus(500);
    }
}
```

## Front-end
* Post-request versturen als er op de front-end link geklikt wordt
* Progressive enhancement: gebruiker laten weten dat ze niet op invites kunnen reageren als js niet actief is

### Progressive enhancement
![image](https://github.com/Matthew-Tangk/project-tech-A2/assets/118166691/9fba6fe7-0ff4-4218-95ca-5443bde7b540)

### Post request
```js
// Selecteer de button waar de gebruiker in de front-end op moet klikken
const acceptButton = document.querySelector('.acceptationbutton');

// Check of de button er uberhaupt is, als er geen nieuwe invite is, is deze er namelijk niet
if(acceptButton != null) {
    acceptButton.addEventListener('click', async() => {
//Als de button er wel is, wacht dan tot erop geklikt wordt en trigger dan een post request op de volgende URL
        await fetch('/invites/updateInviteStatus',  { method: 'POST'});
    });
}
```

