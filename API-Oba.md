# Onderzoek OBA API

De OBA API (Openbare Bibliotheek Amsterdam API) is een openbare API die wordt aangeboden door de Openbare Bibliotheek Amsterdam. Deze API biedt toegang tot een schat aan informatie over boeken, auteurs, tijdschriften en andere media die beschikbaar zijn in de bibliotheekcollectie.

Met de OBA API kun je zoeken naar specifieke boeken, informatie krijgen over exemplaren in de bibliotheek, details van auteurs opvragen en nog veel meer. De API ondersteunt verschillende soorten zoekopdrachten en biedt gedetailleerde informatie over elk item in de collectie.

Om de OBA API te gebruiken, moet je een API-sleutel aanvragen op de OBA API-website. Met deze sleutel kun je vervolgens toegang krijgen tot de API-eindpunten en gegevens ophalen.

Hier is een voorbeeld van hoe je de OBA API kunt fetchen met behulp van JavaScript en de `fetch`-functie:

```jsx
const apiKey = 'jouw_api_sleutel';
const apiUrl = 'https://zoeken.oba.nl/api/v1/';

// Functie om de OBA API te fetchen
async function fetchOBAData(query) {
  const url = `${apiUrl}search/?q=${encodeURIComponent(query)}&authorization=${apiKey}&output=json`;

  try {
    const response = await fetch(url);
    const data = await response.json();
    return data;
  } catch (error) {
    console.log('Er is een fout opgetreden bij het ophalen van gegevens van de OBA API:', error);
    return null;
  }
}

// Voorbeeldgebruik
const searchQuery = 'Harry Potter'; // Je zoekopdracht
fetchOBAData(searchQuery)
  .then(data => {
    // Verwerk de ontvangen gegevens
    console.log(data);
  })
  .catch(error => {
    console.log('Er is een fout opgetreden:', error);
  });
```

In dit voorbeeld wordt de `fetchOBAData`-functie gebruikt om gegevens op te halen van de OBA API. Zelf zou ik de  `apiKey` moeten vervangen door een API-key die we van Mark hebben verkregen. Vervolgens kun je de `searchQuery` variabele aanpassen aan m’n eigen zoekopdracht.

De functie bouwt de juiste URL op met de zoekopdracht, de API-sleutel en andere parameters. Vervolgens wordt `fetch` gebruikt om de gegevens op te halen. De ontvangen gegevens worden geconverteerd naar JSON en geretourneerd.

Vervolgens wordt de `searchQuery` variable gebruikt in dit voorbeeld, uiteindelijk werk ik er naar toe dat een gebruiker zelf een `searchQuery` invoert om resultaten te zoeken.
Invouwen
message.txt
3 KB
In dit voorbeeld wordt de fetchOBAData-functie gebruikt om gegevens op te halen van de OBA API. Zelf zou ik de  apiKey moeten vervangen door een API-key die we van Mark hebben verkregen. Vervolgens kun je de searchQuery variabele aanpassen aan m’n eigen zoekopdracht.

De functie bouwt de juiste URL op met de zoekopdracht, de API-sleutel en andere parameters. Vervolgens wordt fetch gebruikt om de gegevens op te halen. De ontvangen gegevens worden geconverteerd naar JSON en geretourneerd.

Vervolgens wordt de searchQuery variable gebruikt in dit voorbeeld, uiteindelijk werk ik er naar toe dat een gebruiker zelf een searchQuery invoert om resultaten te zoeken.

## Bron
[oba api](https://zoeken.oba.nl/api/v1/)