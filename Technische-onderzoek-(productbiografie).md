# Technisch Onderzoek: Oplossen van CORS probleem bij het gebruik van de Fetch API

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

### Gebruik van Browser Plugins voor Lokale Ontwikkeling:

Eerst dacht ik dat het probleem lag aan het feit dat ik de API gebruikte op mijn localhost http en dat dit als onveilig werd gezien door de API. Ik heb op Google gezocht naar een oplossing en ik kwam al snel uit om een CORS-plugin gebruiken. Deze plugin omzeilt de CORS-beperkingen  door headers aan de response toe te voegen. Dit werkt prima direct en ik was blij, maar helaas kwam ik er al snel achter dat dit geen oplossing is, want ook op Vercel kwam dit probleem voort.

Dus het gebruik van een plugin zoals CORS Block is geen geschikte oplossing voor de CORS-probleem, omdat dit enkel werkt op met een pluging en niet de werkelijke CORS-beperkingen op de server opheft.




