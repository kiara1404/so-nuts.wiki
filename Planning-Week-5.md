De laatste week van de meesterproef alweer... Ik moet nog veel te veel doen, geen idee of alles gaat lukken.
Ik ben deze week als een gek JavaScript gaan schrijven. 
* Ik heb allemaal functies moeten schrijven om de progressbars werkend te krijgen
* Nieuwe pagina's moeten toevoegen waarin je data per categorie kan toevoegen.

### Klooien met node FileSystem. 
Er kan maar één object aan een json file worden toegevoegd en elke keer als je nieuwe gegevens toevoegd, worden de oude overschreven. 
Ik had eerst één form waarin je cardio en kracht tegelijk kon toevoegen. Alleen dit zorgde ervor dat cardio en kracht samen in één object zaten en er maar één waarde elke keer toegevoegd werd tenzij je twee activiteiten tegelijk zou invoeren. Ik vond dit niet bevordelijk voor de user experience en heb toen ook nog gekeken of ik met localStorage kon werken maar dit zou mij teveel tijd kosten om uit te vogelen aangezien ik daar nog nooit mee had gewerkt. Ook is het niet handig want ik wilde dat mijn formulieren nog verstuurd konden worden zonder clientside JS.
Uiteindelijk heb ik dus besloten om het apart te doen. Een apart json file voor cardio en aparte file voor beweging(etc. voor voeding)
Hoe ziet die code er dan uit? Ik had meerdere files namelijk nog nooit gedaan.

<details>
<summary> Post request per categorie</summary>

```js
// index.js
app.post('/added_cardio', (req, res) => {
    let cardioStringData;
    const cardioData = {
        "trainingType": req.body.cardio_type,
        "minTraining": req.body.cardio_duration
    }
    cardioStringData = JSON.stringify(cardioData);


    fs.writeFile('public/json/cardio.json', cardioStringData, (err, data) => {
        if (data) {
            cardioStringData = JSON.parse(data)
        }
        if (err) {
            console.log(err)
        }
    });

    res.redirect('training')

})
```
</details>

Hoe stuur je dan meerdere json files mee in de .get? Ik wist dit ook niet. Na lang zoeken op het internet kwam ik op deze functie uit en na wat aanpassingen werkte het ook! Je moet hiervoor wel een het npm package async installeren. Ik kwam daarna ook nog op het probleem dat de data die ik wilde laten zien, als string ingeladen werd. Dit was een probleem omdat ik graag waardes bij elkaar wilde gaan optellen. Dus daarom de `.parseInt() `functie.
<details>

<summary> .get functie van dashboard </summary>


```js

//dashboard
app.get('/dashboard', (req, res) => {
    const files = ['public/json/cardio.json', 'public/json/kracht.json', 'public/json/kcal.json', 'public/json/eiwitten.json', 'public/json/groente.json'];
    // got this function from stackOverflow: https://stackoverflow.com/questions/58424336/reading-multiple-files-asynchronously-in-node-js
    async.map(files, fs.readFile, function (err, data) {
        let stringDataCardio = JSON.parse(data[0])
        let stringDataKracht = JSON.parse(data[1])
        let stringDataKcal = JSON.parse(data[2]);
        let stringDataEiwitten = JSON.parse(data[3]);
        let stringDataGroente = JSON.parse(data[4]);

        let kcalData = parseInt(stringDataKcal.kcal);
        let eiwitData = parseInt(stringDataEiwitten.eiwitten);
        let groenteData = parseInt(stringDataGroente.groente);
        let krachtData = parseInt(stringDataKracht.minTraining)
        let cardioData = parseInt(stringDataCardio.minTraining)
        console.log(cardioData)
        console.log(krachtData)

        res.render('pages/dashboard', {
            cardioData: cardioData,
            krachtData: krachtData,
            cardioType: stringDataCardio,
            kcalData: kcalData,
            eiwitData: eiwitData,
            groenteData: groenteData
        });
    })
});```
</details>