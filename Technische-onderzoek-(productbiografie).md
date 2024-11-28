# Technisch Onderzoek: Oplossen van CORS probleem bij het gebruik van de Fetch API

Het probleem dat ik tegenkwam was een CORS (Cross-Origin Resource Sharing) fout bij het gebruiken van de Fetch API om data op te halen van de externe API https://ghoapi.azureedge.net. De foutmelding die ik in de console zag, was:

```localhost/:1 Access to fetch at 'https://ghoapi.azureedge.net/api/WHOSIS_000001?$filter=TimeDim%20eq%202021' from origin 'http://localhost:5173/' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource. If an opaque response serves your needs, set the request's mode to 'no-cors' to fetch the resource with CORS disabled
khbkhb
```