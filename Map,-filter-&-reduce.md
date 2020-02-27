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

Hoe ze het uitlegde op MDN vond ik wel heel duidelijk
> De filter() method maakt een nieuwe array aan met enkel die elementen die de test doorstaan van een functie naar keuze.