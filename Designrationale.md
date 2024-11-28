# Designrationale: Oplossen van CORS Probleem bij het Gebruiken van de Fetch API

## 1. Onderzoeksvraag

Ik ondervond een CORS-fout bij het gebruik van de Fetch API om data op te halen van de externe API `https://ghoapi.azureedge.net`. De foutmelding gaf aan dat de browser de request blokkeerde omdat de API geen `Access-Control-Allow-Origin` header stuurde. Mijn vraag was: **Hoe kan ik dit CORS-probleem oplossen zonder browser-plugins en zorgen dat de oplossing ook werkt in productieomgevingen zoals Vercel?**

## 2. Methode

In eerste instantie gebruikte ik een browser-plugin om de CORS-beperkingen te omzeilen. Deze oplossing werkte tijdelijk, maar het probleem bleef bestaan op de live omgeving. Daarom besloot ik een proxy server te gebruiken als oplossing voor het CORS-probleem.

### Oplossingen onderzocht:
1. **Browser-plugin**:
   - De plugin voegde de CORS-headers toe en maakte verzoeken mogelijk, maar werkte alleen lokaal en niet op de live website.
   
2. **Proxy server**:
   - Door een **proxy server** tussen mijn frontend en de externe API te plaatsen, omzeilde ik de CORS-beperkingen. De server maakt het mogelijk om data op te halen zonder dat de browser de request blokkeert.

### Opzet van de proxy server:
- Ik zette een **Node.js** server op met **Express** en gebruikte **axios** om de externe API aan te roepen. De server stuurt de data door naar de frontend, waardoor de CORS-beperkingen niet van toepassing zijn.

## 3. Verwijzing naar de Product Bio voor de resultaten

Het opzetten van de proxy server zorgde ervoor dat de data op zowel localhost als de live versie op Vercel correct geladen werd. Dit biedt een praktische oplossing voor CORS-problemen die vaak voorkomen bij het werken met externe APIs.

## 4. Conclusie

De proxy server oplossing was succesvol. Het stelde me in staat om CORS-beperkingen te omzeilen en data van de externe API op te halen zonder blokkades, zowel lokaal als in de productieomgeving. Deze aanpak biedt een robuuste manier om CORS-problemen in toekomstige projecten aan te pakken.
