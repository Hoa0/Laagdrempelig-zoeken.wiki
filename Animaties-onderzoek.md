# Onderzoek nieuwe tools

## GSAP
GreenSock Animation Platform, is een krachtige JavaScript-bibliotheek voor animaties op het web. Met GSAP kun je diverse animaties maken en beheren, zoals het bewegen van elementen, het veranderen van eigenschappen en het toepassen van complexe animatie-effecten.

**Voordelen van GSAP:**
- Krachtig en uitgebreid: GSAP biedt een breed scala aan animatiemogelijkheden en heeft een solide reputatie als een van de meest uitgebreide animatiebibliotheken op de markt.
- Cross-browser compatibiliteit: GSAP zorgt voor consistentie in animaties over verschillende webbrowsers, waardoor je animaties probleemloos op verschillende platformen kunt weergeven.
- Hoge prestaties: GSAP is geoptimaliseerd voor snelheid en efficiëntie, waardoor soepele animaties worden bereikt, zelfs bij complexe scènes met veel elementen.
- Uitgebreide documentatie en gemeenschap: GSAP heeft een uitgebreide en gedetailleerde documentatie, evenals een actieve gemeenschap van ontwikkelaars die ondersteuning biedt en ervaringen deelt.

**Nadelen van GSAP:**

- Leercurve: Vanwege de uitgebreide functionaliteit van GSAP kan het enige tijd en inspanning vergen om de bibliotheek volledig onder de knie te krijgen.
- Grootte: GSAP heeft een bepaalde bestandsgrootte, wat kan leiden tot iets langere laadtijden van webpagina's. Het is belangrijk om de benodigde modules selectief te importeren om de bestandsgrootte te minimaliseren.
- Het kan geld kosten: Hoewel GSAP een gratis versie heeft met basisfunctionaliteit, biedt de betaalde GreenSock Club-lidmaatschapstoegang tot geavanceerde functies en premiumondersteuning.

**Keuze voor GSAP**

Als je echter een breder scala aan animatiemogelijkheden wilt, zoals 3D-animaties of animaties op verschillende platforms, kan GSAP een betere optie zijn.

``` javascript
// Hiding elements by default with CSS
  gsap.set(typing, { opacity: 0 });
  gsap.set(categorieBtn, { opacity: 0 });
  gsap.set(speechInfoType, { opacity: 0 });
  gsap.set(speechInfoChatOba, { opacity: 0 });

  // Animatie for "typing" element, komt later op het scherm en verdwijnt weer
  gsap.to(typing, {
    duration: 0.5,
    delay: 2,
    opacity: 1,
    onComplete: function () {
      // Na 4 seconden de onComplete-functie uitvoeren (blijven staan)
      gsap.to(typing, {
        duration: 0.5,
        delay: 2,
        opacity: 0,
        display: "none",
      });
    },
  });

  // Animatie voor het "categorieBtn" element
  gsap.to(categorieBtn, {
    duration: 0.5,
    delay: 6,
    opacity: 1,
  });

  function animation() {
    gsap.from(nav, { duration: 1, y: 30, opacity: 0 });
    gsap.from(titleChat, { duration: 1, y: 30, opacity: 0 });
    gsap.from(contentChat, { duration: 1, y: 30, opacity: 0 });
    gsap.from(showResults, { duration: 1, y: 30, opacity: 0 });
  }
```

## Rive animation

Rive Animation is een tool waarmee je interactieve animaties kan maken voor web- en mobiele applicaties. Het biedt flexibiliteit, gebruiksvriendelijkheid en ondersteuning voor diverse animatie types, waardoor het de visuele aantrekkingskracht en gebruikerservaring van applicaties kan verbeteren.

Met Rive Animation kun je diverse typen animaties maken, zoals bewegende personages, overgangen tussen schermen, geanimeerde illustraties en nog veel meer. Het biedt een gebruiksvriendelijke interface en ondersteunt een breed scala aan functionaliteiten, zoals het manipuleren van vectoren, het definiëren van bewegingspaden, het toepassen van verschillende overgangseffecten en het afspelen van animaties op basis van gebruikersinteracties.

Het voordeel van Rive Animation is dat het platform onafhankelijk is en werkt op zowel web- als mobiele platforms. Het ondersteunt meerdere programmeertalen, zoals JavaScript en Flutter, waardoor je flexibiliteit hebt bij het integreren van animaties in verschillende technologieën en frameworks.

**Keuze voor Rive**

Als je alleen 2D-animatie wilt maken en integreren, kan Rive Animation Library een goede keuze zijn.

``` JavaScript
new rive.Rive({
    src: "../asset/obabuddy.riv",
    canvas: document.getElementById("canvas"),
    autoplay: true
});
```

**Rive omgeving waar je animatie kan maken**

<img src="https://github.com/Hoa0/meesterproef-2223/blob/main/docs/img/wk2/riveTest.png" width="600">


