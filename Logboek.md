# Maandag 3 feb
- Api gekozen (darksky)
- Cors error gefixed
- Timestamp (later omzetten naar echte tijd)
- Code op de html, wel via innerHTML

### Api gekozen (darksky)
Ik heb gekozen voor de dark sky api. Het lijkt me heel leuk om van verschillende locaties het weer te laten zien. https://darksky.net/dev/docs

### Cors error gefixed
Ik kreeg bij het inladen een cors error en dankzij Maikel Sleebos is het opgelost. Hij had een link in slack gestuurd waardoor ik nu mijn api kan gebruiken https://cors-anywhere.herokuapp.com/

### Timestamp
Ik heb nu een soort tijdscode gekregen uit de api. Die time stamp moet ik later nog omzetten naar "echte" tijd. Ramon kwam er achter dat deze timestamp een code is voor een bepaalde datum en tijd. Online kan je die code converten en zien welke datum erachter staat.  

### Code op de html, wel via innerHTML
Het is gelukt om de code in mijn html te krijgen. Dit is wel via innerhtml gelukt maar ik wilde even testen. Morgen ga ik kijken hoe dit anders kan. 

# Dinsdag 4 feb
- Geleerd over template literals
- Probleem met cors
- Data ingeladen via clone

### Geleerd over template literals
Ik heb geleerd over template literals. Joost kwam met het idee en gaf mij dit linkje waar ik veel aan heb: https://developer.mozilla.org/nl/docs/Web/JavaScript/Reference/Template_literals Het gaat om dit tekentje, wat eigenlijk een placeholder is voor een variable.  
```js
 ${name}
```
Ik had eerst deze code geschreven en dit werkte dus niet omdat ik het verkeerd aanpakte. 
```js 
fetch ('https://cors-anywhere.herokuapp.com/https://api.darksky.net/forecast/' + key + '/' + lat + ',' + long + units)
```
En die code heb ik omgezet naar deze code die wel werkt!
```js
fetch (`${cors}${url}${key}/${lat},${long}${units}`)
```

### Probleem met cors
Ik kreeg steeds het probleem dat ik over mijn limit heen ging qua data opvragen. Ik heb nu de live server uitgezet en de html pagina geopend via mijn finder. Nu werkt alles tot nu wel goed. Ook heb ik een npm geïnstalleerd. Daar had Robin Stut mij mee geholpen. https://www.npmjs.com/package/http-server hier heb je de documentatie. Ik weet niet zeker of niet nu goed heeft geholpen of niet. 

### Data ingeladen via clone
Ik heb van stack overflow data ingeladen met clone. https://stackoverflow.com/questions/5886144/create-divs-from-array-elements Ik gebruik nu clone en appendChild. En morgen moet ik nog even de documentatie lezen over hoe dat werkt. Maar het werkt!

# Vrijdag 7 feb
- Timestamp converten (dankzij Ramon!)
- Andere manier van data renderen (dankzij Ramon!) 
- Styling toegepast

### Timestamp converten (dankzij Ramon!)
Ramon had al een timestamp converter en die had ik ook nog nodig. Ik was er nog niet echt mee bezig geweest maar heb wel zijn stukje code geprobeerd en die werkte. Dus ik heb nu dit stukje code gebruikt. Je krijgt een hele lange string terug en met .toGMTString() geef je een andere vorm aan die string. Op deze website zie je welke vormen er allemaal zijn. 
https://developer.mozilla.org/nl/docs/Web/JavaScript/Reference/Global_Objects/Date
```js
const timeString = new Date(timeStamp * 1000);
const readableTime = timeString.toGMTString();
```
#### zonder .toGMTString()
![Schermafbeelding 2020-02-11 om 11 33 38](https://user-images.githubusercontent.com/45541885/74229355-7f388b80-4cc2-11ea-86a6-62557c2028c9.png)

#### met .toGMTString()
![Schermafbeelding 2020-02-11 om 11 33 23](https://user-images.githubusercontent.com/45541885/74229362-82337c00-4cc2-11ea-9ece-6a210937e428.png)

### Andere manier van data renderen (dankzij Ramon!)
Eerst laadde ik data in met clone en dat zag er zo uit:
```js
    const sectionList = document.getElementById('weatherCards');
    const section = document.createElement('section');

    results.forEach(function (result, index) {
        const sectionList = document.getElementById('weatherCards');
        const section = document.createElement('section');
        const clone = section.cloneNode(true);
        // clone.textContent = result.summary + ' ' + result.weatherType + ' ' + result.temperature;
        sectionList.appendChild(clone);
    });
```
Ik wist nog niet zo goed hoe dat werkte en toen zag ik bij Ramon dat hij een andere manier had. Hij legde uit hoe dat werkte en ging dat ook proberen met mijn code. Nu ziet mijn code er zo uit. Het is misschien iets langer maar ik snap nu wel wat er gebeurd en nu kan ik ook (denk ik) makkelijker elementen in een section stoppen. 

```js
function setSummaryNode(results){
    const mainElement = document.getElementById('oneWeatherCard');
    results.forEach(result => {
        createSummaryNode(result.summary, "p", mainElement);
    });
};

function createSummaryNode(content, elementTagName, parentElement){
    const element = document.createElement(elementTagName);
    element.setAttribute("id", "summary")
    element.textContent = "The weather is " + content;
    parentElement.append(element);
};
```

### Styling toegepast
Ik heb nu ook styling toegepast en ik wil ook de teletext look gaan. Dit zijn de kleuren die ik wil/ga gebruiken:
```css
/* https://www.color-hex.com/color-palette/45290 */
:root {
  --white: #ffffff;
  --black: #000000;
  --red: #ff0000;
  --yellow: #ffff00;
  --lightBlue: #00ffff;
  --darkBlue: #0000ff;
  --purple: #ff00ff;
}
```
ik weet nog niet helemaal hoe ik het precies ga stijlen maar dat komt vanzelf wel. Het is in ieder geval geen hoofddoel dus daar ga ik dan ook niet veel tijd aan spenderen. Ik heb ook flexbox toegepast zodat het dynamisch is. 

# Maandag 10 feb
- P elementen in sections
- Routie geïnstalleerd 
- Actor en interaction diagrammen gemaakt

# Dinsdag 11 feb
- Timestamp string aangepast
- Overflow hidden hack (dankzij Daniël)
- Detail pagina 