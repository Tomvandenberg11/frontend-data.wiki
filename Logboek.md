### Maandag 8 november

Vandaag begonnen we met een introductie over de komende twee weken. Vincent begon met een uitleg over SVG's. Na de uitleg begonnen we met 3 kleine opdrachtjes:
1. Schrijf een eigen svg.
2. Een SVG stijlen met behulp van [dit](https://github.com/Razpudding/svg-experiment) voorbeeld:
   Ik heb de kleuren verandert met behulp van CSS animations.

<img alt="SVG" height="300" src="https://raw.githubusercontent.com/wiki/Tomvandenberg11/frontend-data/images/svg1.png" >   


<img alt="Code" height="300" src="https://raw.githubusercontent.com/wiki/Tomvandenberg11/frontend-data/images/code1.png" >   


3. Voorbeelden bekijken van D3 en bedenken wat ik wil maken met mijn dataset:
- Een kaart met de verschillende competities met standen per land. Ik weet niet of dit helemaal haalbaar is omdat de API vrij uitgebreid is. Ik denk dat ik beter een simpelere dataset kan gebruiken.


### Dinsdag 9 november
Vandaag begonnen we met een uitleg van Robert over D3. Hij liet een aantal voorbeelden zien en een aantal mogelijkheden met wat we kunnen maken met D3. 
Daarna gingen we aan de slag met [deze](https://www.sgratzl.com/d3tutorial/) tutorial.
Het was de bedoeling om een barchart te bouwen met behulp van D3. Nadat de tutorial gevolgd was, was het de bedoeling om een eigen dataset te gebruiken.
Ik heb voor de barchart deze CSV-file gevonden: 

```javascript
country,population,continent
China,1415046,Asia
India,1354052,Asia
United States,326767,North America
Indonesia,266795,Asia
Brazil,210868,South America
Pakistan,200814,Asia
Nigeria,195875,Afrika
Bangladesh,166368,Asia
Russia,143965,Europe
Mexico,130759,North America
```
![Barchart](./Images/barchart.png)


Hierbij kan er gefilterd worden op landen onder de 1 miljard inwoners, zodat China en India niet meer te zien zijn in de barchart.

### Woensdag 10 november
Vandaag begon Vincent met een uitleg over scales in D3. Daarna heb ik [deze](https://www.youtube.com/watch?v=Qw6uAg3EO64&t=194s) tutorial gevolgd over hoe ik een kaart kan maken met D3 en daarbij data kan laten zien. 
Dit heb ik toegepast in mijn project. Dit is gemaakt met de TopoJson package.

Met het volgende stukje code is het mogelijk om in te zoomen in de map om daarin de landen gedetailleerder te kunnen zien.

```javascript
svg.call(zoom().on('zoom', () => {
  g.attr('transform', event.transform);
}))
```

![Map](./Images/map.png)

### Donderdag 11 november
Vandaag ben ik verder gegaan met de map. Ik heb het idee om een kaart van Europa te laten zien waarin punten staan. Hierin wil ik de stand per competitie in Europa laten zien, zoals ik bij Functional Programming gemaakt heb. Ik heb geprobeerd om punten toe te voegen in de map om daar informatie in te laten zien, maar daar kwam ik niet verder mee. 

Ik heb vrij lang gezocht naar een package voor Europa, in plaats van de wereld, maar ik kan niet de geschikte package vinden om te gebruiken in mijn proejct. 

### Vrijdag 12 november
Vandaag ben ik verder gegaan met de documentatie. Ik heb de Readme aangevuld en ik heb de Wiki opgezet en de pagina's gemaakt die ik tot nu toe kan maken.

### Maandag 15 november
Vandaag ben ik weer verder gegaan om te proberen de punten op de map te krijgen. Dit is mij tot nu toe nog niet gelukt. Ik heb een aantal verschillende tutorials gevolgd over D3, maar ik heb niet de juiste tutorial gevonden waar naar ik op zoek was. 

### Dinsdag 16 november
Vandaag ben ik verder gegaan met de wiki en heb ik peer feedback gegeven op Bas. Ik heb een aantal goede tips van Bas terug gekregen, welke ik zeker ga verwerken in mijn project.

### Woensdag 17 november
Vandaag hebben we een uitleg gehad van Vincent over eigen SVG's. Hij gaf een voorbeeld waarbij maar 1 SVG gebruikte, maar hij herbruikte de SVG via JavaScript in zijn voorbeeld. Daarna ben ik terug gegaan naar de barchart. Ik kon niet mijn gewenste packages en tutorials vinden voor de map dus daar ben ik vanaf gestapt. Ik wil graag een dropdown select maken waarbij de gebruiker kan filteren op werelddeel. 

```javascript
<div>
     <strong>Filter:</strong>
     <select name="cars" id="filter-continent">
         <option value="reset">All continents</option>
         <option value="Asia">Asia</option>
         <option value="North America">North America</option>
         <option value="South America">South America</option>
         <option value="Europe">Europe</option>
         <option value="Afrika">Afrika</option>
     </select>
</div>
```

```javascript
//Filter continents
d3.select('#filter-continent').on('change', function () {
  // This will be triggered when the user selects something of the select
  const checked = d3.select(this).property('value')
  if (checked !== 'reset') {
    // Keep only data element whose continent is in the select value
    filtered_data = data.filter((d) => d.continent === checked)
    update(filtered_data)  // Update the chart with the filtered data
  } else {
    // Select continent was set
    update(data);  // Update the chart with all the data
  }
})
```

### Donderdag 18 november

Vandaag ben ik eerst verder gegaan met documentatie. Daarna hebben we van Suwi een uitleg gekregen over hoe meerdere charts op 1 pagina laten zien kunnen worden. Ook had hij een voorbeeld met grafieken op basis van muziek. Dit was ook heel interessant om te zien. 
Daarna ging ik verder aan mijn eigen project. Ik heb eerst de documentatie afgerond. Daarna deed ik nog een paar aanpassingen aan de barchart, waarvan ik dacht dat ze van toegevoegde waarde zijn.


