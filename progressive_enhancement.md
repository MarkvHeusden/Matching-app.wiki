# Over Progressive Enhancement
De ontwikkeling van nieuwe technologiën gaat erg snel. En als front-ender wil je graag de nieuwste features gebruiken op je website om zo de beste, mooiste en interactiefste ervaring te bieden. Maar het is ook belangrijk om oudere browsers en oudere devices te ondersteunen. Om deze reden is het handig om gebruik te maken van Progressive Enhancement. Je begint met een simpele, maar bruikbare versie. Hierin verbeter je stap voor stap de gebruikerservaring als je weet dat de browser of het device dit ondersteund. Deze gebruikerservaring kan je verbeteren door CSS en JavaScript stapsgewijs toe te voegen.

## Hoe kan je Progressive Enhancement gebruiken?
Allereerst moet je semantisch correcte HTML schrijven om een werkende pagina te krijgen. Vervolgens kun je door middel van 'feature detection' checken of het device/de browser van de gebruiker bepaalde dingen ondersteund. Dit kun je doen door middel van de volgende code:

```javascript
if ('querySelector' in document) {
    // Verbeter dan de website
}
```

Door deze code toe te voegen wordt eerst gecheckt of querySelector ondersteund wordt. Wanneer dit het geval is kan er extra JavaScript worden ingeladen of extra classes worden toegevoegd om zo enhanced CSS toe te voegen.


## Voorbeeld van Progressive Enhancement
![chat](./images/escalator.jpeg)

Een voorbeeld vanuit het echte leven om Progressive Enhancement mee te vergelijken zijn roltrappen. Wanneer een roltrap kapot gaat en niet meer werkt, is hij alsnog als normale trap te gebruiken. De werking is minder goed, maar hij werkt nog wel. Bij websites zou dit hetzelfde moeten werken. De website moet bruikbaar zijn, ook als de technologie niet werkt.

> An escalator can never break: it can only become stairs. ~ *Mitch Hedberg*

## Progressive Progressive Enhancement in mijn applicatie

Naast het snappen hoe Progressive Enhancement in elkaar zit is het natuurlijk ook van belang dit toe te passen op mijn matching applicatie. Dit heb ik om deze reden ook gedaan, en je ziet hier hoe het er bij mij uit ziet:

## HTML
![](./images/progressive_html.png)

Hier zie je hoe mijn applicatie er uit ziet zonder CSS of JavaScript. Hij is volledig functioneel, alleen niet mooi. Omdat ik veel SVG'tjes gebruik heb ik deze in de code van de SVG een max-width & -height mee moeten geven, zodat ze niet het hele scherm in beslag nemen. Ook heb ik de afbeeldingen van de personen de juist resolutie gegeven, zodat dit ook niet onnodig veel ruimte inneemt. Omdat de knoppen ook SVG'tjes bevatten het ik tekst in de button toegevoegd om dit ook correct te weergeven.

## HTML + CSS
![](./images/progressive_css.png)

Met CSS ziet alles er al een stuk beter uit. De navigatie staat nu goed en niet elke knop is meer oranje. De elementen zijn allemaal goed gepositioneerd en de tekst in de buttons heb ik verborgen. Ook zijn er animaties toegevoegd

## HTML + CSS + JS
![](./images/progressive_js.png)

Met client-side JavaScript heb ik nog niet super veel gedaan. Wel heb ik de navigatie zo gemaakt dat er met JavaScript naar de URL wordt gekeken en dat zo de juiste knop actief wordt voor de juiste pagina. Dit zie je ook terug in het screenshot.


## Bronnen
* Tse, T. (2017, 15 februari). What is Progressive Enhancement and Why Should You Care? Geraadpleegd op 21 april 2021, van https://www.shopify.com/partners/blog/what-is-progressive-enhancement-and-why-should-you-careVeroude 
* S. (2015, 18 mei). Ontwikkelen met progressive enhancement. Geraadpleegd op 21 april 2021, van https://fronteers.nl/blog/2015/05/ontwikkelen-met-progressive-enhancement
