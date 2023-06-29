# MoSCoW

## Conversation Model

Voor dit project hebben we een conversatiemodel opgezet, dat aanvankelijk nog geen styling of UI/UX. We hebben echter voorbeelden kunnen bekijken van de HBO-studenten en waren onder de indruk van de strakke uitstraling die ze hadden gecreëerd, waarbij ze gebruikmaken van de Oba-kleuren, voornamelijk rood, zwart en lichtgrijs. Vanuit de opdrachtgever hebben we een style guide ontvangen waarin alle kleuren staan die zij gebruiken, en daaruit mochten we onze keuzes maken. We hadden ook de vrijheid om daarvan af te wijken als we goede redenen hadden. Het belangrijkste doel was om een veilige omgeving uit te stralen voor de doelgroep.

We hebben ervoor gekozen om niet te veel kleuren te gebruiken, om te voorkomen dat het te druk overkomt. Voornamelijk lichte kleuren zijn gebruikt, samen met een donkergroene kleur. Hiermee streven we naar een rustige omgeving voor de gebruiker. Daarnaast is het prototype responsive en wanneer er feedback wordt gegeven aan de gebruiker is het van belang om makkelijke zinnen te gebruiken.

## Resultaten weergeven vanuit catalogus

## Gebruikersinterface feedback

## Zoeken door de OBA API
In de search.js file heb ik een eventlistener voor de form submit event. Wanneer het formulier wordt ingediend, activeert het een asynchrone functie. 

```js
searchForm.addEventListener("submit", handleSearchFormSubmit);
```

Binnen de function `handleSearchFormSubmit` gebruik ik de fetch function om een POST-request te maken naar /api/search endpoint op de server te sturen. 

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

De server-side code in de homeController.js  verwerkt dit endpoint. Het ontvangt de request en haalt de query uit de request body en stelt de API URL samen met de benodigde parameters.

```js
export const fetchData = async (req, res) => {
  const publicKey = "0076bc3bc11d080e07a303360178002a";
  const query = req.body.query;

  const apiUrl = "https://zoeken.oba.nl/api/v1/search/?q=" + query;
  const publicKeyParam = `&authorization=${publicKey}`;
  const outputParam = "&output=json";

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

## Zoekresultaten delen
