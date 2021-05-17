# Context

## Scope VS Context
Veel mensen hebben moeite met het verschil te begrijpen tussen scope en context. In het kort: scope heeft betrekking op de zichtbaarheid/bruikbaarheid van variabelen in verschillende delen van je code, terwijl context refereert naar het object waar je in zit.

## Context begrijpen

Het keyword ````this```` gaat hand in hand met welke context je in zit. Als je in de console van een browser ````this```` invult krijg je het ````window````-object terug. Dit komt omdat je in een browser zit. Maar in het geval van server-side JavaScript zoals Node, krijg je geen window-object terug.

````js
(function() {
  console.log(this);
})();
````
Door deze code in Node te gebruiken krijg je het ````global````-object terug. Dit heeft dus te maken met in welke context je zit.

## ````This```` in verschillende context

Niet elke keer dat je ````this```` gebruikt krijg je het ````window````- of ````global````-object. De waarde die this terug geeft is namelijk afhankelijk van de context. Dat kun je goed zien in dit voorbeeld:

````js
const koffie = {
  sterk: true,
  info: function() {
    console.log(`De koffie is ${this.sterk ? '' : 'niet '}sterk`)
  },
}

coffee.info() // De koffie is sterk
````

In het bovenstaand voorbeeld zie je een object genaamd ````koffie````. Hierin zit een functie die kijkt of de propperty 'sterk' ````true```` is. Als dit niet het geval is zet hij 'niet ' in de zin erbij. Door in deze functie ````this.sterk```` te gebruiken refereer je naar het object waar je in zit, in dit geval het ````koffie```` object. ````this.sterk```` is in deze context dus eigenlijk ````koffie.sterk````.

## Bronnen
* freeCodeCamp.org. (2020, 1 juni). How to understand the keyword this and context in JavaScript. Geraadpleegd op 17 mei 2021, van https://www.freecodecamp.org/news/how-to-understand-the-keyword-this-and-context-in-javascript-cd624c6b74b8/
* MDN. (2021, 5 mei). This - JavaScript | MDN. Geraadpleegd op 17 mei 2021, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this
