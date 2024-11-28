# Technisch Onderzoek: Oplossen van CORS probleem bij het gebruik van de fetch API

Het probleem dat ik tegenkwam was een CORS (Cross-Origin Resource Sharing) fout bij het gebruiken van de Fetch API om data op te halen van de externe API https://ghoapi.azureedge.net. De foutmelding die ik in de console zag, was:

```
localhost/:1 Access to fetch at 'https://ghoapi.azureedge.net/api/WHOSIS_000001?$filter=TimeDim%20eq%202021' 
from origin 'http://localhost:5173/' has been blocked by CORS policy: 
No 'Access-Control-Allow-Origin' header is present on the requested resource. 
If an opaque response serves your needs, set the request's mode to 'no-cors' to fetch the resource with CORS disabled

```
Deze foutmelding duidt erop dat de browser een CORS-beperkingen afdwingt, en de server van de API geen Access-Control-Allow-Origin header toevoegt aan de response. Zonder deze header weet de browser niet of de response van de API veilig toegankelijk is voor de origin (domein) van de client, en blokkeert het verzoek dus.


## Onderzoeksvraag
Hoe kan het CORS-probleem dat optreedt bij het gebruik van de Fetch API in combinatie met een externe API, zoals https://ghoapi.azureedge.net, worden opgelost zodat de data correct geladen wordt zonder de noodzaak van een browser-plugin, en hoe kunnen we ervoor zorgen dat dit probleem niet terugkeert bij de implementatie van de site op Vercel?

## Oplossingen vinden: 

Er zijn verschillende manieren om CORS-problemen op te lossen, afhankelijk van of je controle hebt over de API en of je een lokale of hosting gebruikt.


## Testresultaten van de gevonden oplossingen:

### Gebruik van browser plugins:

De plugin die ik heb gebruikt: https://chromewebstore.google.com/detail/cors-unblock/lfhmikememgdcahcdlaciloancbhjino

Eerst dacht ik dat het probleem lag aan het feit dat ik de API gebruikte op mijn localhost http en dat dit als onveilig werd gezien door de API. Ik heb op Google gezocht naar een oplossing en ik kwam al snel uit om een CORS-plugin gebruiken. Deze plugin omzeilt de CORS-beperkingen  door headers aan de response toe te voegen. Dit werkt prima direct en ik was blij, maar helaas kwam ik er al snel achter dat dit geen oplossing is, want ook op Vercel kwam dit probleem voort.

Dus het gebruik van een plugin zoals CORS Block is geen geschikte oplossing voor de CORS-probleem, omdat dit enkel werkt op met een pluging en niet de werkelijke CORS-beperkingen op de server opheft.

### Gebruik van een proxy server

Na wat meer onderzoek op het internet over CORS-problemen, ontdekte ik dat de oplossing van het gebruik van een proxy server is. Dit leek een veelbelovende manier om de beperkingen van CORS te omzeilen, die mijn verzoeken naar externe API’s blokkeerde. Ik begreep dat een proxy server fungeert als tussenpersoon tussen mijn frontend en de externe API, waardoor ik geen directe verbinding hoefde te maken met een andere oorsprong, wat vaak de oorzaak is van CORS-beperkingen.

Wat ik leerde, is dat de browser geen CORS-beperkingen heeft wanneer het verzoek via mijn eigen server gaat, omdat de server hetzelfde domein gebruikt als mijn website. Hierdoor hoeft de API geen CORS-headers naar de frontend te sturen. De proxy haalt de data op van de API en stuurt deze door naar mijn website, zonder dat de browser het verzoek blokkeert.

Om te testen of dit werkte, besloot ik mijn eigen proxy server op te zetten met Node.js en Express. 

Stappen die ik nam om een Proxyserver toe te voegen:

1. Installeren van de benodigde Node.js pakketten

Eerst moet je een Express server instellen en een CORS-proxy gebruiken. Dit doe je door de benodigde pakketten te installeren:

```
npm install express axios cors
```
2. Proxy server maken

Ik begon met het aanmaken van een bestand genaamd proxy.js, waarin ik de server configureerde. De server luistert op localhost:3000 en heeft één route, "/proxy", die de externe API aanroept via  GET-verzoek. Als het verzoek succesvol is, stuurt de server de verkregen data terug naar de front-end.

De code voor mijn proxy server:

```
import express from 'express';
import axios from 'axios';
import cors from 'cors';

const app = express();
const port = 3000;

app.use(cors());  // Sta CORS toe

app.get('/proxy', async (req, res) => {
  try {
    const apiUrl = 'https://ghoapi.azureedge.net/api/WHOSIS_000001';
    const response = await axios.get(apiUrl);
    res.json(response.data);
  } catch (error) {
    console.error('Error fetching data:', error);
    res.status(500).send('Er is een fout opgetreden bij het ophalen van de data.');
  }
});

app.listen(port, () => {
  console.log(`Proxy server draait op http://localhost:${port}`);
});
```

In de  Fetch.js had ik een functie (fetchData) die gebruik maakt van fetch om de gegevens van de proxy server op te halen. Dit stelde me in staat om de gegevens van de WHO API via mijn eigen server te verkrijgen. Eindelijk!

De code van mijn Fetching: 

```
export async function fetchData() {

// landcodes naar volledige namen
const countryNames = {
  AFG: 'Afghanistan',
  ALB: 'Albania',
  DZA: 'Algeria',
  AND: 'Andorra',
  AGO: 'Angola',
  ATG: 'Antigua and Barbuda',
  ARG: 'Argentina',
...
};

  const proxyUrl = 'http://localhost:3000/proxy'; // Proxy server URL die wordt gebruikt om data op te halen

  try {
    console.log(`Fetching data from proxy: ${proxyUrl}`);
    
    // Verzending van de GET-aanroep naar de proxy-URL om de gegevens op te halen
    const response = await fetch(proxyUrl, {
      method: 'GET',
      headers: {
        'Content-Type': 'application/json',
      }
    });

    // Controleert of het antwoord succesvol is
    if (!response.ok) {
      throw new Error(`Error: ${response.status}`); // Gooi een fout als de status niet OK is
    }

    // Verkrijgt de JSON-gegevens van de API-respons
    const allData = await response.json();
    console.log('Alle gegevens ontvangen:', allData);

    if (!allData.value || allData.value.length === 0) {
      throw new Error('Geen data gevonden.'); // Als er geen data is, gooi een fout
    }

    console.log('Alle gevonden data:', allData.value);

    // Zoekt naar het nieuwste jaar in de data
    const latestYear = Math.max(...allData.value.map(item => item.TimeDim));
    console.log(`Nieuwste jaar: ${latestYear}`);

    // Filtert de data op basis van het nieuwste jaar en een specifieke Dim1 waarde ("SEX_BTSX")
    const filteredData = allData.value.filter(
      item => item.TimeDim === latestYear && item.Dim1 === 'SEX_BTSX'
    );

    // Controleert of er gefilterde data is
    if (filteredData.length === 0) {
      throw new Error(`Geen data gevonden voor jaar ${latestYear} en "SEX_BTSX".`); // Foutmelding als geen data gevonden wordt
    }

    console.log('Gefilterde data:', filteredData);

    // Verwerkt de gefilterde data retourneert de gewenste informatie
    return filteredData.map((item) => ({
      name: countryNames[item.SpatialDim] || item.SpatialDim, // Vervangtt de landcode door de naam
      value: item.NumericValue || 0, // waarde
      location: item.ParentLocation || 'Onbekend', // Locatie, standaard 'Onbekend' als deze ontbreekt
    }));

  } catch (error) {
    // 
    console.error('Fout bij het ophalen van data:', error.message);
    throw error; // Hergooi de fout om deze verderop in de keten op te vangen
  }
}
```
3. Starten van mijn server en mijn website

Na het schrijven van de code moest ik de server starten door het volgende commando uit te voeren in de terminal:

```
node proxy.js
```
Ik heb vervolgens gechecket of de server werkt en de uitkomst wat posistief!:

<img width="1680" alt="Scherm­afbeelding 2024-11-28 om 19 18 09" src="https://github.com/user-attachments/assets/9e212663-7da9-4921-8ad2-2640d4b96df8">

Mijn server was actief, maar ik moest ook met behulp van npm run dev mijn website starten.... en jaaaa eindelijk werkte het!!!!

<img width="1680" alt="Scherm­afbeelding 2024-11-28 om 19 16 43" src="https://github.com/user-attachments/assets/9c922126-7e8b-4f76-a660-582fa9521403">

Ook op mijn deployed website was het CORS probleem verholpen!

<img width="1680" alt="Scherm­afbeelding 2024-11-28 om 19 20 51" src="https://github.com/user-attachments/assets/b10cdd99-f542-4ff3-81e1-9a959401be72">


## Conclusie

De oplossing die ik heb geïmplementeerd, maakt gebruik van een proxy server om CORS-problemen te omzeilen. Het resultaat van deze benadering was dat de website op zowel de lokale omgeving als de live omgeving correct werkte zonder CORS-gerelateerde fouten. 

Door een server te gebruiken, kon ik gegevens ophalen van een externe API zonder dat ik direct toegang nodig had tot het domein, wat nuttig is voor mijn project. Dit proces bracht me dichter bij het begrijpen van de communicatie tussen een front-end en back-end, en hoe je een proxy server kunt gebruiken om deze communicatie soepel te laten verlopen.

Ik ben nu beter uitgerust om soortgelijke projecten in de toekomst aan te pakken en weet welke uitdagingen ik kan tegenkomen bij het opzetten van een proxy server.


bronnen:
https://medium.com/@dtkatz/3-ways-to-fix-the-cors-error-and-how-access-control-allow-origin-works-d97d55946d9
https://stackoverflow.com/questions/20351637/how-to-create-a-simple-http-proxy-in-node-js
https://stackoverflow.com/questions/69417788/vite-https-on-localhost

