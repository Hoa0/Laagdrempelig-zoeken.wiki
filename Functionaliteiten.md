# MoSCoW
<img src="https://github.com/Hoa0/meesterproef-2223/blob/main/docs/img/wk2/moscow.jpg" width="600">

## Conversation Model

Voor dit project hebben we een conversatiemodel opgezet, dat aanvankelijk nog geen styling of UI/UX. We hebben echter voorbeelden kunnen bekijken van de HBO-studenten en waren onder de indruk van de strakke uitstraling die ze hadden gecreëerd, waarbij ze gebruikmaken van de Oba-kleuren, voornamelijk rood, zwart en lichtgrijs. Vanuit de opdrachtgever hebben we een style guide ontvangen waarin alle kleuren staan die zij gebruiken, en daaruit mochten we onze keuzes maken. We hadden ook de vrijheid om daarvan af te wijken als we goede redenen hadden. Het belangrijkste doel was om een veilige omgeving uit te stralen voor de doelgroep.

We hebben ervoor gekozen om niet te veel kleuren te gebruiken, om te voorkomen dat het te druk overkomt. Voornamelijk lichte kleuren zijn gebruikt, samen met een donkergroene kleur. Hiermee streven we naar een rustige omgeving voor de gebruiker. Daarnaast is het prototype responsive en wanneer er feedback wordt gegeven aan de gebruiker is het van belang om makkelijke zinnen te gebruiken.

## Resultaten weergeven vanuit catalogus
Om resultaten zoals, DVDs, activiteiten, boeken, etc., uit de OBA catalogus te weergeven voegen we  een click eventlistener toe aan elk element met de class `catalogusButton` en voert een zoekopdracht uit op basis van de geselecteerde categorie wanneer op de knop wordt geklikt. Als er zoekresultaten worden gevonden, worden deze weergegeven en worden extra HTML-elementen aan de pagina toegevoegd.
```js
document.addEventListener("DOMContentLoaded", () => {
  const searchButtons = document.querySelectorAll(".catalogusButton");

  searchButtons.forEach((button) => {
    button.addEventListener("click", async () => {
      const category = button.dataset.category;
      const facet = getCategoryFacet(category);
      const searchTerm = "*"; // Enter desired search term here

      const results = await getResults(searchTerm, facet);
      console.log(await results);

      if (results.length > 0) {
        searchResults.innerHTML +=
          '<ul class="message" tabindex="0"><p>' + category + "</p></ul>";

        searchResults.innerHTML +=
          '<li class="speechOba" tabindex="0"><p>Wat leuk dat je informatie wilt vinden uit ons overzicht! Hier zijn de resultaten die ik voor je heb gevonden: ' +
          category +
          ". Kan ik nog iets voor je zoeken?</p></li>";
        // Resultaten weergeven met titel bovenaan
        showResults(category, results);
      } else {
        console.log("No results found");
      }
    });
  });
});
```

## User Interface (UI) feedback
Om de status van de applicatie te beheren hebben we een functie genaamd `uiState` die verschillende states van de gebruikersinterface (UI) afhandelt. Afhankelijk van het opgegeven `typeState` worden specifieke acties uitgevoerd. 

```js
export function uiState(typeState, param = "") {
  const ul = document.createElement("ul");
  const li = document.createElement("li");

  switch (typeState) {
    case "noData":
      ul.style.display = "block";
      li.classList.add("speechOba");
      li.textContent =
        "Oeps! Er is iets misgegaan. Ik kan de resultaten niet ophalen. Probeer iets anders.";
      ul.appendChild(li);
      resultsContainer.appendChild(ul);
      hideLoading();
      break;

    case "loading":
      showLoading();
      break;

    case "hide":
      ul.style.display = param ? "block" : "none";
      li.classList.add("speechOba");
      li.textContent = param
        ? `
      Ik heb resultaten gevonden voor ${param}. Scroll naar boven voor de resultaten.`
        : "";
      ul.appendChild(li);
      resultsContainer.appendChild(ul);
      hideLoading();
      break;

    case "noLink":
      ul.style.display = "block";
      li.classList.add("speechOba");
      li.textContent = `Sorry, het is niet mogelijk om de link te kopiëren.`;
      ul.appendChild(li);
      resultsContainer.appendChild(ul);
      break;

    case "copied":
      ul.style.display = "block";
      li.classList.add("speechOba");
      li.textContent = `De link is gekopieerd! Je kan het nu delen.`;
      ul.appendChild(li);
      resultsContainer.appendChild(ul);
      break;

    case "useChat":
      ul.style.display = "block";
      li.classList.add("speechOba");
      li.textContent = `Je kan ook meteen beginnen met typen in chat.`;
      ul.appendChild(li);
      resultsContainer.appendChild(ul);
      break;

    case "contactOba":
      ul.style.display = "block";
      li.classList.add("speechOba");
      li.innerHTML = `Liever chatten met een OBA medewerker?<a href="https://www.oba.nl/service/contact/chatmetdeoba.html" target="_blank"> Klik hier</a>`;
      ul.appendChild(li);
      resultsContainer.appendChild(ul);
      break;

    case "tryAgain":
      ul.style.display = "block";
      li.classList.add("speechOba");
      li.textContent = `Niet gevonden wat je zocht? Probeer het nog een keer.`;
      ul.appendChild(li);
      resultsContainer.appendChild(ul);
      break;
  }
}
```
## Zoeken door de OBA API
In de search.js file heb ik een eventlistener voor de form submit event. Wanneer het formulier wordt ingediend, activeert het een asynchrone functie. 

```js
searchForm.addEventListener("submit", handleSearchFormSubmit);
```

Binnen de function `handleSearchFormSubmit` wordt er gebruik gemaakt van een fetch function om een POST-request te maken naar /api/search endpoint op de server te sturen. 

```js
try {
    uiState("loading");
    // Send search query to the server
    const response = await fetch("/api/search", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({ query: userInput }),
    });
```

De server-side code in de `homeController.js` verwerkt dit endpoint. Het ontvangt de request en haalt de query uit de request body en stelt de API URL samen met de benodigde parameters.

```js
export const fetchData = async (req, res) => {
  const publicKey = "enter_key";
  const query = req.body.query;

  const apiUrl = "https://zoeken.oba.nl/api/v1/search/?q=" + query;

  const apiUrlWithParams = apiUrl + publicKeyParam + outputParam;
  const corsApiUrl = apiUrlWithParams;
  console.log(corsApiUrl);

  try {
    // Make the API request using fetch
    const response = await fetch(corsApiUrl, {
      headers: {
        "X-Requested-With": "XMLHttpRequest",
      },
    });

    if (!response.ok) {
      // Throw an error if the response is not successful
      throw new Error(`HTTP error! Status: ${response.status}`);
    }
    // Parse the response body as text
    const responseBody = await response.text();
    // console.log(responseBody); // Log the fetched data to the console

    // Render the response in the index.ejs template
    // res.render("pages/index.ejs", { responseBody });
    res.json({ data: responseBody });
  } catch (error) {
    console.error("Error:", error.message);
    res.status(500).json({ error: "An error occurred" });
  }
};
```

Vervolgens dien je een verzoek aan de API van de OBA. Als het verzoek naar de API succesvol is `response.ok` parse the response body als text.

In de client-side code wordt de response data ontvangen `responseData` en wordt deze verder verwerkt. 

```js
if (response.ok) {
      const responseData = await response.json();
      const dirtySet = JSON.parse(JSON.stringify(responseData.data));
      searchResults.innerHTML = "";

      if (responseData.data) {
        // Clean up and store the response data for later use
        function removeSpaceFromString(dataThatHasBeenStringified) {
          return dataThatHasBeenStringified.substring(1);
        }
        responseDataSet = JSON.parse(removeSpaceFromString(dirtySet));

        localStorage.setItem(
          "responseDataSet",
          JSON.stringify(responseDataSet)
        );

        // Load and display the items
        loadItems();
        uiState("loading", input.value);
      } else {
        console.log("No results found.");
        uiState("noData");
      }
    }
```
Over het algemeen laat de code zien hoe de client-side en server-side op elkaar inwerken. De client-side initieert een verzoek aan de server-side, die de bewerkingen uitvoert en het antwoord terugstuurt naar de client-side voor verdere verwerking.

## Interactie met zoekresultaten
Op elke zoekresultaat kan je meer details over het resultaat lezen. Deze code voegt een event listener toe aan een element met de variabele `resultItem`. Wanneer er op dat element wordt geklikt, wordt de bijbehorende functie uitgevoerd.
```js
resultItem.addEventListener("click", () => {
    const itemDetails = [
      { img: img },
      { text: `${title}` },
      { text: `${author}` },
      { text: `Samenvatting: ${summariesText}` },
      { text: `Talen: ${language}` },
      { text: `Uitgever: ${publisher}` },
      { text: "Delen", link: detailLinks },
    ];
```
In de functie wordt een array genaamd itemDetails gedefinieerd. Deze array bevat meerdere objecten met verschillende eigenschappen. 


## Zoekresultaten delen
In de functie wordt de tekst van `item.link` gekopieerd naar het klembord met behulp van `navigator.clipboard.writeText(item.link)`. Als het kopiëren succesvol is, wordt er een bericht naar de console gelogd met de gekopieerde link en wordt de functie `uiState("copied")` aangeroepen om de gebruiker feedback te geven.

Als het kopiëren mislukt, wordt er een foutmelding naar de console gelogd met de bijbehorende fout en wordt de functie `uiState("noLink")` aangeroepen om de gebruiker feedback te geven.
```js
button.addEventListener("click", () => {
          navigator.clipboard
            .writeText(item.link)
            .then(() => {
              console.log("Link copied to clipboard:", item.link);
              // Provide user feedback or perform other actions after successful copy
              uiState("copied");
            })
            .catch((error) => {
              console.error("Failed to copy link:", error);
              // Handle the error or provide user feedback
              uiState("noLink");
            });
```
