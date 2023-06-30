# Proces week 4

Deze week heb ik in het begin nog even gezeten op de suggestielijst. Waarop ik feedback heb gekregen van Joost om te kijken of je iets met Fuse research kan doen. Ik heb onderzoek gedaan naar de mogelijkheden van Fuse Research en heb ook wat experimenten uitgevoerd om te verkennen wat ermee mogelijk is.

**Onderzoek Fuse.js**

Wat is fuse.js?
Fuse.js is een krachtige JavaScript-bibliotheek die de mogelijkheid biedt om fuzzy search-functionaliteit aan je applicaties toe te voegen. Het wordt vaak ingezet wanneer je op zoek bent naar bijna-overeenkomsten en resultaten wilt verkrijgen op basis van relevantie.

Met behulp van het fuzzy search-algoritme kan de bibliotheek overeenkomsten vinden, zelfs als er spelfouten, typ fouten of variaties in de zoektermen zijn. Elk zoekresultaat krijgt een relevantiescore toegewezen, waardoor je de resultaten kunt ordenen en filteren op basis van hun relevantie niveau.

Hoe gebruik je fuse.js?
Om fuse.js te gebruiken, voeg je doorgaans de bibliotheek toe aan je JavaScript-project door deze handmatig te downloaden of te installeren via de Node Package Manager (npm). Nadat je het hebt toegevoegd, kun je een Fuse-instantie maken, deze configureren volgens je vereisten en vervolgens zoekopdrachten uitvoeren op een gegeven dataset.

Woensdag ben ik naar de code review gegaan en heb ik mijn werk laten zien wat ik met de suggestie lijst kan. Voor zo ver kon ik “ik zoek een boek” resultaten tonen en ook voor dvd’s, alleen lukte dit niet bij activiteiten. Als feedback van Justus, is dat ik de flow moet schetsen en waarschijnlijk miste er een event.e default. Omdat we niet veel tijd hadden, heb ik deze functionaliteit even gelaten voor wat het is.  

De volgende functionaliteit die we wilden toevoegen, is de catalogusknop. We hebben knoppen voor activiteiten, boeken, dvd's en cursussen. Het doel hiervan is om gebruikers in staat te stellen snel te zoeken en alvast een idee te krijgen van de beschikbare informatie.


```JavaScript
//fuse.js
const searchSuggestion = [
    { shortName: "Boek", long: "Ik zoek een boek" },
    { shortName: "DvD", long: "Ik zoek een dvd" },
    { shortName: "Activiteit", long: "Ik zoek een activiteit" },
    { shortName: "Cursus", long: "Ik zoek een cursus" }
    // Voeg andere suggesties toe indien nodig
];

const options = {
    shouldSort: true,
    threshold: 0.4,
    maxPatternLength: 32,
    keys: ["long"],
};

const fuse = new Fuse(searchSuggestion, options);

let currentFocus = -1;

searchInput.addEventListener("input", (e) => {
    const inputValue = e.target.value;

    generateSuggestions(inputValue);
    if (inputValue === "Ik zoek een") {
        searchInput.value = inputValue;
        search();
    }
});
```