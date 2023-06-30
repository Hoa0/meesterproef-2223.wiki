# Proces week 2

Begin van deze week was goed gegaan. Op maandag hadden we een meeting gehad met Mark, waar hij feedback gaf op ons prototype-ontwerp. Hij gaf waardevolle feedback waar we op moesten letten, zoals het creëren van een interface die meer lijkt op een conversation model. Met andere woorden, hij stelde voor om meteen een soort chatweergave te tonen in plaats van dat gebruikers eerst een optie moeten kiezen voordat ze een chat interface te zien krijgen. Na de vergadering hebben we met ons team de planning doorgenomen en de taken verdeeld.

Samen met Whitney hebben we ons gericht op het ontwerp en onderzoek naar GSAP en Rive-animatie. De samenwerking verliep naar mijn mening goed. Ik heb vooral veel onderzoek gedaan en geëxperimenteerd met Rive-animatie. Hiervoor heb ik tutorials gevolgd en geprobeerd een animatie te maken en deze op het web te laten zien. Helaas kwam ik tijdens het tonen van de animatie een bug tegen en was de kwaliteit van de animatie erg slecht zichtbaar.

Halverwege de tweede week heeft Roshnie het besluit genomen om uit het team te stappen. Dinsdag daarop hebben we een coachingsgesprek gehad met Joost waarin we het over het team hebben gehad. Het team is opgesplitst en ik ga nu verder met Allyssa. Samen zijn we een nieuwe repository gestart.

**Prototype week 2**

<img src="https://github.com/Hoa0/meesterproef-2223/blob/main/docs/img/wk2/prototype-wk2.png" width="600">
<img src="https://github.com/Hoa0/meesterproef-2223/blob/main/docs/img/wk2/prototype-wk2a.png" width="600">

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

## GSAP toegepast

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

**Rive animation omgeving**

<img src="https://github.com/Hoa0/meesterproef-2223/blob/main/docs/img/wk2/riveTest.png" width="600">


