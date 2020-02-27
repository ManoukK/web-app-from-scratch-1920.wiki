## Async await
> Ik vertel dit vanuit mijn code

Async await zorgt ervoor dat de fetch, die niet synchroon loopt, nu wel "sync" gaat. Het wacht totdat de fetch helemaal klaar is met laden voordat het word door gespeeld naar de andere functions. Dit zorgt ervoor dat er geen errors meer ontstaan omdat functions moeten werken met een promise in plaats van echte data. 

bron: https://blog.orange-juice.nl/asynchronous-javascript/

## Fetch
Met fetch kan je data ophalen vanuit een api. Het werkt asynchroon en het returnt een promise die de fetch later vult met data. (als de fetch dus klaar is). De fetch werkt met JSON data die je om kan zetten naar een array zodra de data binnen is. Ook werkt de fetch met .then dit zorgt ervoor dat je een chain kan creëren met .then's die de data zo opschonen dat je daarna schone data hebt. Then returnt ook weer een promise. Je moet altijd wat returnen anders krijg je undefined terug. 