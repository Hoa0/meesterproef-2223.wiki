# Proces week 3

Maandag hebben we de debriefing aangepast, omdat het team is gesplitst. Hierdoor hebben wij in korte tijd een hele nieuwe planning gemaakt. En op die dag ook nog een prototype in HTML,CSS en JS gerealiseerd, zodat we alsnog onze prototype van week 2 kunnen laten zien voor de dinsdag.

**Feedback van Mark op ons prototype dinsdag van week 2 nog:**

- Meest voorkomende vragen bij oba:
- Belastingdagen voor belastingvragen
- Styling verbeteren
- Bij de entiteiten klikbaar maken
- Belastingaangifte en gemeente weglaten
- Richten op de catalogus van de oba
- Meer interactief
- Verschillende wegen op bij het resultaat te komen en daarna een vragenspel
- Soort van tutorial er van maken snap je het wel? Soort van timer als iets te lang duurt.
- interacteren met een persoon
- Zoveel mogelijk in het interactie omgeving te houden dus detailpagina op dezelfde pagina als de chat
- De flow moet er goed inzitten hoe zorg je ervoor dat eigenlijk ieder stuk informatie teruggeeft dat iemand iets gaat doen, of biedt je iets anders aan?
- Styling onderzoek waarom we andere styling gebruiken
- Duidelijk escape praten met een medewerker( animatie bv)
- Responsive mobile first
- Mensen moeten terug kunne, misschien opslaan of downloaden
- Mensen moeten iets met de resultaten kunnen
- De “buddy” interactie moet ook binnen het chatscherm plaatsvinden(moest mark over nadenken..)
- “Zal ik voor doen hoe het werkt?” Tutorial achtig iets
- Hiërarchie van knoppen in onze achterhoofd houden 
- De echte mens chat moet wel in dezelfde chat komen maar we moeten bedenken hoe we het verschil laten zien van hoe de chat eruit ziet als je met de bot aan het praten bent en wanneer je met een medewerker chat
- Titel & auteur kan je meteen laten zien bij de resultaat, taal kan met een image
“Wil je dat ik de resultaten opslaan, kopiëren, downloaden, mailen etc.?” of “is dit wat je zoekt?” Vraag die de bot kan stellen na zoekresultaten
- chatbot assistent kan kleiner worden als ze niks doet en als de assistent iets zegt dat de assistent dan groter wordt.

**Woensdag: code review van justus:**

Ik was bezig met een suggestion list dat wordt weergeven wanneer de gebruiker, bijvoorbeeld “ik zoek" in typ. Daar was ik pas mee begonnen en had ik hiervoor nog geen vragen. Wel had ik steeds een eslinter bug, de applicatie startte wel. Alleen zag ik telkens rode lijnen in de code. Volgens Justus kan het zijn wanneer je eslinter en prettier op je systeem hebt staan. Dat deze tools soms tegen elkaar kunnen werken, wat kan leiden tot ongewenst gedrag. Het is echter niet verplicht om ze allebei te gebruiken. Het gebruik van Prettier is voldoende, zolang de code goed leesbaar is.

**Donderdag: prototype 3 presenteren:**

design review van Sanne: https://mavo.io/demos/svgpath/ en https://www.sarasoueidan.com/blog/svg-coordinate-systems/ artikel over svg, hoe de het opgebouwd is en coördinaties.
feedback design review: onderscheid tussen gesprekken (conversation model en de gebruiker). Oba medewerker moet niet het hoofddoel zijn, want het kan dat bijvoorbeeld ouderen niet precies gelijk weten wat ze bij een conversation model moeten doen. Waardoor de geneigd zijn om gelijk naar de oba medewerker te gaan. In plaats van de omgeving te verkennen. Andere feedback,  ook een optie om bijvoorbeeld dat de oba svg meer op de achtergrond meekijkt. Letten op de lettertype groottes (veilige omgeving)

**Prototype week 3**

<img src="https://github.com/Hoa0/meesterproef-2223/blob/main/docs/img/wk3/prototype-wk3.png" width="600">
<img src="https://github.com/Hoa0/meesterproef-2223/blob/main/docs/img/wk3/prototype-wk3a.png" width="600">

**Met Fuse.js geëxperimenteerd**

<img src="https://github.com/Hoa0/meesterproef-2223/blob/main/docs/img/wk3/searchSuggestie.png" width="600">

```JavaScript
const chatMessages = document.getElementById("chatMessages");
const chatBody = document.querySelector(".chat-body");
const categoryContainers = document.querySelectorAll(".category-container");
const searchInput = document.getElementById("searchTerm");
const suggestionsList = document.getElementById("suggestionsList");
const searchContainer = document.getElementById("containerInput");
const searchBtn = document.getElementById("searchButton");
let categories = [
    { name: "boeken", facet: "&facet=type(book)&refine=true" },
    { name: "dvds", facet: "&facet=type(movie)&refine=true" },
    { name: "activiteiten", facet: "%20table:Activiteiten&refine=true" },
    , { name: "cursussen", facet: "%20table:jsonsrc&refine=true" },
];
function showResults(category, results) {
    const resultsContainer = document.getElementById(category + "Results");
    // resultsContainer.innerHTML = ""; //vorige resultaten worden hiermee verwijderd 

    console.log("show res")
    // const resultsContainer = chatMessages;

    results.forEach((result) => {
        const img = document.createElement("img");
        let imageUrl = '';

        if (result.coverimages && result.coverimages[1]) {
            imageUrl = result.coverimages[1];
        } else if (result.coverimages && result.coverimages[0]) {
            imageUrl = result.coverimages[0].replace('{0}', 'l');
        } else {
            imageUrl = 'fallback.png';
        }

        img.src = imageUrl;
        img.alt = result.titles[0];
        img.onerror = function () {
            this.onerror = null;
            this.src = "fallback.png";
        };

        let detailLink = result.detailLink;
        if (!detailLink) {
            detailLink = result.detaillink;
        }

        const link = document.createElement("a");
        link.href = detailLink.replace("http:", "https:");
        link.target = "_blank";
        link.appendChild(img);

        const item = document.createElement("div");
        // item.className = "result-item";
        item.classList.add("result-item");
        item.appendChild(link);

        resultsContainer.appendChild(item);
    });
}

async function search() {
    const searchTerm = document.getElementById("searchTerm").value.trim();

    if (searchTerm.length === 0) {
        return;
    }

    categoryContainers.forEach((container) => {
        container.style.display = "none";
    });

    chatMessages.innerHTML += '<div class="chat-message user"><span>' + searchTerm + '</span></div>';

    let category = "boeken"; // Standaardcategorie is "boeken"

    // Controleer de zoekterm op specifieke trefwoorden
    if (searchTerm.toLowerCase().includes("boek") || searchTerm.toLowerCase().includes("kinderboek")) {
        category = "boeken";
    } else if (searchTerm.toLowerCase().includes("dvd")) {
        category = "dvds";
    } else if (searchTerm.toLowerCase().includes("activiteit")) {
        category = "activiteiten";
    } else if (searchTerm.toLowerCase().includes("cursus")) {
        category = "cursussen";
    }

    const results = await getResults(searchTerm, categories.find((c) => c.name === category).facet);

    if (results.length > 0) {
        showResults(category, results);
        document.getElementById(category + "Container").style.display = "block";
    } else {
        document.getElementById(category + "Container").style.display = "none";
    }

    chatMessages.innerHTML += '<div class="chat-message bot"><span>Hier zijn de resultaten voor ' + searchTerm + ':</span></div>';

    // Scroll naar het einde van de chat
    chatBody.scrollTop = chatBody.scrollHeight;

    searchInput.value = "";
}

async function getResults(searchTerm, facet = "") {
    const response = await fetch("/suggestion/results/" + searchTerm + facet);
    const results = await response.json();
    return results;
}

//
function reissueSearch(searchTerm) {
    document.getElementById("searchTerm").value = searchTerm;
    search();
}

searchBtn.addEventListener("click", () => {
    search();
    document.getElementById("searchTerm").value = "";
});

searchInput.addEventListener("keydown", (event) => {
    if (event.key === "Enter") {
        search();
        document.getElementById("searchTerm").value = "";
    }
});

categoryContainers.forEach((container) => {
    container.style.display = "none";
});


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


// Functie om suggesties te genereren op basis van de huidige zoekterm
function generateSuggestions(searchTerm) {

    const results = fuse.search(searchTerm);
    suggestionsList.innerHTML = "";

    results.forEach((result) => {
        const suggestion = document.createElement("li");
        suggestion.textContent = result.item.long;
        suggestion.addEventListener("click", () => {
            searchInput.value = result.item.long;
            suggestionsList.innerHTML = "";
            search();
        });

        suggestion.addEventListener("mouseover", () => {
            currentFocus = Array.from(suggestionsList.children).indexOf(suggestion);
            highlightSelectedSuggestion();
        });
        suggestionsList.appendChild(suggestion);
    });

    currentFocus = -1;
    highlightSelectedSuggestion(); // Voeg deze regel toe om de selectie te verwijderen
}

searchContainer.addEventListener("keydown", (event) => {
    if (event.key === "ArrowUp") {
        event.preventDefault();
        navigateSuggestions(-1);
    } else if (event.key === "ArrowDown") {
        event.preventDefault();
        navigateSuggestions(1);
    } else if (event.key === "Enter") {
        event.preventDefault();
        const activeSuggestion = suggestionsList.querySelector(".active");
        if (activeSuggestion) {
            const index = Array.from(suggestionsList.children).indexOf(activeSuggestion);
            selectSuggestion(index);
        }
    }
});

function navigateSuggestions(direction) {
    const suggestionItems = suggestionsList.querySelectorAll("li");
    const numItems = suggestionItems.length;

    if (numItems === 0) {
        return;
    }

    currentFocus += direction;

    if (currentFocus >= numItems) {
        currentFocus = 0;
    } else if (currentFocus < 0) {
        currentFocus = numItems - 1;
    }

    highlightSelectedSuggestion();
}

function selectSuggestion(index) {
    const suggestionItems = suggestionsList.querySelectorAll("li");
    const numItems = suggestionItems.length;

    if (numItems === 0) {
        return;
    }

    if (index >= 0 && index < numItems) {
        const selectedSuggestion = suggestionItems[index];
        const suggestionText = selectedSuggestion.textContent;
        searchInput.value = suggestionText;
        suggestionsList.innerHTML = "";
        search();
        document.getElementById("searchTerm").value = ""; // Wis de zoekterm na selectie
    }

    searchInput.focus();
    currentFocus = -1;
}


function highlightSelectedSuggestion() {
    const suggestionItems = suggestionsList.querySelectorAll("li");
    suggestionItems.forEach((item, index) => {
        if (index === currentFocus) {
            item.classList.add("active");
        } else {
            item.classList.remove("active");
        }
    });
}

document.addEventListener("click", (e) => {
    if (!suggestionsList.contains(e.target)) {
        suggestionsList.innerHTML = "";
        searchInput.value = "";
    }
});
searchContainer.addEventListener("mouseleave", () => {
    currentFocus = -1;
    highlightSelectedSuggestion();
});

searchContainer.addEventListener("keydown", (event) => {
    if (event.key === "ArrowUp" || event.key === "ArrowDown") {
        event.preventDefault();
        searchInput.value = "";
    }
});
```
