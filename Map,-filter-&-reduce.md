## Map
Een map loopt over een array heen en geeft een nieuwe array terug met "nieuwe" waardes. Dit is anders dan forEach. Bij forEach krijg je de oude array terug maar dan aangepast. Hierdoor kan je heel moeilijk weer terug naar de data voordat het door de forEach heen ging. Dankzij de map heb je dit probleem niet meer. Nu kan je altijd nog terug naar de oude data.

### Hoe gebruik ik map?
Mijn belangrijkste map is als ik data aan het opschonen ben. Ik wilde namelijk ten alle tijden terug kunnen naar mijn oorspronkelijke data en dat kan dankzij map. 

Hier geef ik andere namen aan de data en filter ik gelijk de data eruit die ik hier niet aanspreek. In mijn console kan ik nu nog steeds de oude en de nieuwe data zien. Ik vind dat heel handig voor als je later weer terug komt in het project en je wilt wat aanpassingen doen in de data. 

```js
function dataCleaningNames(results){
    return results.map(results => {
        return {
            time: convertTimestamp(results.time),
            summary: results.summary,
            weatherType: results.precipType,
            temperature: results.temperature,
            temperatureFeeling: results.apparentTemperature,
            wind: results.windSpeed,
            windGust: results.windGust,
            airpressure: results.pressure,
            visibility: results.visibility, 
            icon: results.icon,
        };
    });
};
```

Meer informatie over map: https://developer.mozilla.org/nl/docs/Web/JavaScript/Reference/Global_Objects/Array/map

## Filter 
De naam zegt het eigenlijk al. Met filter kan je dingen eruit filteren of je array zo filteren dat je data overhoud waar je mee wilt werken. 

Hoe ze het uitlegde op MDN vond ik wel heel duidelijk.
> De filter() method maakt een nieuwe array aan met enkel die elementen die de test doorstaan van een functie naar keuze.

### Hoe gebruik ik filter? 
Ik wilde alleen de eerste 3 uur gebruiken uit de array van data. Dit had ik eerst opgelost met splice, wat ook werkte alleen kan het ook met filter. En dus heb ik dat gebruikt.

Ik stop de lijst met data (results) in filter. De tweede waarde van filter is altijd index en zo kon ik dus de index aanspreken. Dan return ik alles die een index waarde hebben kleiner dan 3. Zo filter ik de array een stukje kleiner. 

```js
function filterArray(results){
    const newValue =  results.filter((results, index)  => {       
        return index < 3;
    });
    return newValue;
};
```

## Reduce
Reduce vond ik een stuk lastiger te begrijpen. Als ik het goed begrijp kan reduce van een array 1 value terug geven en zo heb ik dat ook gebruikt in mijn code. 

Reduce heb ik gebruikt om het gemiddelde temperatuur te berekenen van de komende drie uur.

De accumulator verzameld de return waardes van de callback. Het is dan ook de laatste waarde die word terug geroepen. kris had het me uitgelegd en als het goed is gebeurd het volgende: 

stel je hebt een array met de values 1, 3 en 4. Als je die gaat reduces doet de reduce eigenlijk dit: 
De reduce begint op 0 (accumulator) dan doet het 0 + 1 = 1. Dan begint de reduce weer opnieuw maar nu bij 1 want die neemt ie mee in de accumulator. Nu doet het 1 + 3 = 4. Nu begint het weer opnieuw maar dan bij 4. Dan doet het 4 + 4 = 8. 8 is nu het eind getal en dat word weer, net zoals de andere getallen op geslagen in accumulator en dat kan je returnen. Dit geld wel voor mijn stukje code want normaal gesproken gebeurd deze "loop" maar 1 keer. Alleen omdat ik zeg return accumulator + currentValue gebeurd dat met de hele array. 

Ik heb het even getekend om het voor mezelf duidelijker te maken. 

![photo_2020-02-27_15-00-48](https://user-images.githubusercontent.com/45541885/75452137-026c0980-5972-11ea-8e22-068c45f5ead3.jpg)


Als je die twee waardes bij elkaar optelt krijg je de totaal value uit de array die je erin hebt gestopt.

```js
const totalTemperature = temperatureData.reduce(function (accumulator, currentValue){
        return accumulator + currentValue;
    });
```

Vervolgens wilde ik het gemiddelde berekenen van deze value omdat ik natuurlijk het gemiddelde wilde weten van de komende drie uur. Om dat nog te doen heb ik dit stukje code toegevoegd:

```js
const averageTemperature = totalTemperature / temperatureData.length;
```

Hier kan je goed zien wat er gebeurd 
1. De ruwe data waarmee ik ga werken
2. De drie temperaturen bij elkaar op geteld na reduce
3. Het gemiddelde temperatuur door de totaal waarde door 3 te delen

![Schermafbeelding 2020-02-27 om 14 05 04](https://user-images.githubusercontent.com/45541885/75447705-30e5e680-596a-11ea-88b3-b024d90d850c.png)

Je kan nog veel meer doen met reduce. Zoals het optellen hoe vaak een value in de array staat. Je kan ook items groeperen op basis van een property value en nog veel meer. Hier heb ik veel informatie gevonden over reduce en daarin staan ook stukjes code wat je ermee kan doen: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce