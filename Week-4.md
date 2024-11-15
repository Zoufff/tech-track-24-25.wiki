# Week 4

## Maandag

Vandaag ben ik verder gaan werken aan mijn project. Ik ben begonnen met het maken van een soort blueprint van mijn datavisualisatie. Verder had ik een probleem mijn api. Het werkte niet meer. Ik moest dus opzoek naar een nieuwe api. Ik heb er een gevonden, maar deze api bevat ook info van jaren terug. Ik moest dus iets zien te vinden zodat de api dynamisch is en ook zo dynamisch gebruikt kan worden. 

oplossing:

Deze api haalt het nieuwste jaar op waarover data is te vinden in de api:
https://ghoapi.azureedge.net/api/WHOSIS_000001?$orderby=TimeDim%20desc&$top=1&$select=TimeDim

Deze api haalt alle data van alle landen in het meest recente jaar waarover data te vinden is:
https://ghoapi.azureedge.net/api/WHOSIS_000001?$filter=TimeDim eq ${latestYear}

Met datafetching moet ik dus de data verkijgen van alle landen in het meest recente jaar.

## Dinsdag

Vandaag was ik helaas ziek. Docent de les voor mijn opgenomen. dat was heel fijn

## Woensdag en donderdag

Ik ben bezig geweest met mijn code te verbeteren.

## Vrijdag


