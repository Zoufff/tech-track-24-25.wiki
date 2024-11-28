# Week 6

## Maandag

Ik was vorige week bezig geweest met data fetchen. Ik heb de code gemaakt en gehaald van https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch
Maar helaas werkte het niet... ten minste dat dacht ik. Elke keer dat ik mijn site wil gaan kijken op mijn localhost, verscheen er geen data. in de console zag ik ook een foutmelding staan waarbij de acces to fetch has been blocked by CORS policy (bekijk technische onderzoek voor de volledige onderzoek naar dit probleem en de oplossing). Ik heb opgezocht hoe ik dit probleem kan oplossen en ik kwam uit op een plugin genaamd 
COR-block die er voor zorgde dat ik eindelijk mijn data kon zien. Wel werkt de site weer niet als je de plugin niet hebt of niet  hebt geinsalleerd.

<img width="925" alt="Scherm­afbeelding 2024-11-27 om 15 58 22" src="https://github.com/user-attachments/assets/ea4750a9-0278-4bc9-bf38-20be90402e1e">

verder heb ik geprobeerd om mijn site te deployen op Vercel, maar helaas werkt het niet. ik moest iets aan mijn code aanpassen, maar het werkt nog niet. Ik zal opzoek moeten gaan naar een oplossing

## Dinsdag

Vandaag ben ik bezig geweest met...

nogsteeds het probleem cor acces denied. schijnt dat op vercel het ook niet werkt.
deployen op vercel werkt.

zo ziet mijn site er nu uit. Ik wil de Landcodes vervangen met volledige namen van de landen.
<img width="1680" alt="Scherm­afbeelding 2024-11-27 om 18 55 58" src="https://github.com/user-attachments/assets/c30c03a0-57f4-46b0-a57e-5649c6260558">


 Met hulp chat gpt heb ik een variable "countryNames" aangemaakt met daarin de volledige namen van de afkortingen. In de return heb ik aangeven dat de landcode vervangen moet worden met een volledige naam:

<img width="463" alt="Scherm­afbeelding 2024-11-28 om 15 09 03" src="https://github.com/user-attachments/assets/a9a39051-726b-4fad-a63c-b5386d519729">


Verder is het eindelijk gelukt om mijn site te deployen op Vercel. Ik moest deze code toevoegen aan mijn priject: 
```import adapter from'@sveltejs/adapter-vercel';
 
/** @type {import('@sveltejs/kit').Config} */
const config = {
    kit: {
        adapter: adapter({
            runtime: 'nodejs20.x',
        })
    }
};
 
export default config;

```
jhbkjbnkjnk
