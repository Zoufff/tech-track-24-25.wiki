# Week 4

## Maandag

Vandaag ben ik verder gaan werken aan mijn project. Ik ben begonnen met het maken van een soort blueprint van mijn datavisualisatie. Ik heb deze tutorial gebruikt: https://observablehq.com/@d3/lets-make-a-bar-chart/3
(link heb gehaald uit de slides van week 3)

Er werd goed uitlgelegd met voorbeeldcode hoe je bars maakt van data. Ik heb de code proberen

Verder had ik een probleem mijn api. Het werkte niet meer. Ik moest dus opzoek naar een nieuwe api. Ik heb er een gevonden, maar deze api bevat ook info van jaren terug. Ik moest dus iets zien te vinden zodat de api dynamisch is en ook zo dynamisch gebruikt kan worden. 

oplossing:

Deze api haalt het nieuwste jaar op waarover data is te vinden in de api:
https://ghoapi.azureedge.net/api/WHOSIS_000001?$orderby=TimeDim%20desc&$top=1&$select=TimeDim

Deze api haalt alle data van alle landen in het meest recente jaar waarover data te vinden is:
https://ghoapi.azureedge.net/api/WHOSIS_000001?$filter=TimeDim eq ${latestYear}

Met datafetching moet ik dus de data verkijgen van alle landen in het meest recente jaar.

## Dinsdag

Vandaag was ik helaas ziek. Docent de les voor mijn opgenomen. dat was heel fijn. wat heb ik geleerd: 


## Woensdag en donderdag

Ik ben bezig geweest met mijn code. Deze 2 dagen heb ik een goede start gemaakt in svelte. Ik kwam verschillende problemen tegen:

Ik had voor mij zelf in codepen een blueprint gemaakt van code voor mijn barchart. Nadat ik dit had ingevoegd in svelte kreeg ik veel errors. Dit kwam blijkbaar doordat ik D3 niet had geinstalleerd in mijn project. Dankzij chatGPT heb ik dit kunnen installeren en de errors verdwenen en mijn gemaakte datavisualisatie verscheen eindelijk in beeld. Het zag er echter wel allemaal verkeerd uit. Nadat ik met de code had gespeeld, zag mijn bar chart er goed uit.

Nu zit ik met nog een probleem, iets wat ik moeilijk vind. Ik heb nu wel een bar chart, maar deze bar chat heb ik niet gemaakt met det data api die ik had gevonden. ik heb gewoon een enkele regels data ingevoegd in mijn bar chart. Ik moet nog data fetchen, maar dit begrijp k gewoon niet. ik heb echt geen idee hoe ik mijn api moet linken met svelte en daaruit data uit kunnen halen.... Omdat ik dit lastig vind en ik nog veel onderzoek moet gaan doen, ga ik voor dit onderwerp een technische onderzoek doen dat ik ga documenteren. Als dit is gelukt, dan is mijn project al bijna af!

## Vrijdag

les gekregen over verschillende onderwerpen. We hebben het kort gehad over data fetchen, maar dit was te kort en het ging te snel om het te begrijpen. Ik zal een technische onderzoek naar dit onderwerp doen. 


