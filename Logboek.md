# Maandag 3 feb
- Api gekozen (darksky)
- Cors error gefixed
- Time stamp (later omzetten naar echte tijd)
- Code op de html, wel via innerHTML


Ik heb gekozen voor de dark sky api. Het lijkt me heel leuk om van verschillende locaties het weer te laten zien. https://darksky.net/dev/docs

Ik kreeg bij het inladen een cors error en dankzij Maikel Sleebos is het opgelost. Hij had een link in slack gestuurd waardoor ik nu mijn api kan gebruiken https://cors-anywhere.herokuapp.com/

Ik heb nu een soort tijdscode gekregen uit de api. Die time stamp moet ik later nog omzetten naar "echte" tijd. Ramon kwam er achter dat deze timestamp een code is voor een bepaalde datum en tijd. Online kan je die code converten en zien welke datum erachter staat.  

Het is gelukt om de code in mijn html te krijgen. Dit is wel via innerhtml gelukt maar ik wilde even testen. Morgen ga ik kijken hoe dit anders kan. 

# Dinsdag 4 feb
- Geleerd over template literals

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