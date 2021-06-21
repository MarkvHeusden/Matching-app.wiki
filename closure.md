# Closure

## Wat zijn closures

Een closure in JavaScript houdt in dat je functies die in elkaar zitten bundelt, waardoor een ge-nestte functie toegang heeft tot de scope van een parent functie.

```js
function outer() {
  let a = 0;
  function inner() {
    a++;
    console.log(a);
  }
  return inner;
}

const X = outer();

X(); //Console geeft: 1
X(); //Console geeft: 2
X(); //Console geeft: 3
```

Hier zie je dat er een functie wordt gedeclareerd met de naam `outer`. Deze functie maakt een variabele genaamd `a` en bevat een `inner` functie. Deze `inner` functie telt 1 bij variabele `a` op en console logt `a`. Vervolgens returnt de `outer` functie de `inner` functie.
Door een nieuwe variabele buiten de scope van deze functies aan te maken (in dit geval genaamd `X`) en deze gelijk te stellen aan de functie (`const X = outer()`), kan je de inner functie uitvoeren met `X()`. Zodra de `outer` functie uitgevoerd is zal hij niet meer bestaan. Dit zou betekenen dat zijn variabele `a` en de waarde hiervan verloren gaan.

Door middel van een closure van de `inner` functie gebeurt dit niet. Deze `inner` functie slaat namelijk de variabele van de `outer` functie op in zijn closure nadat de `outer` functie uitgevoerd is. In het voorbeeld kan de `inner` functie de variabele `a` van de `outer` functie nog steeds gebruiken.

Telkens als `X()` wordt aangeroepen stijgt de waarde van `a` met 1. Dat komt dus omdat de waarde van `a` is opgeslagen in de closure van variabele `X`. Het uitvoeren van de functie verhoogt dus alleen de waarde van `a` binnen de closure van variabele `X`. Als ik een gelijke functie genaamd `Y` aanmaak, dan zul je ook zien dat hij de waarde binnen `X` niet verhoogt als ik `Y` aanroep:

```js
function outer() {
  let a = 0;
  function inner() {
    a++;
    console.log(a);
  }
  return inner;
}

const X = outer();
const Y = outer();

Y(); //Console geeft: 1
Y(); //Console geeft: 2

X(); //Console geeft: 1
X(); //Console geeft: 2
X(); //Console geeft: 3
```

Binnenin de `inner` functie kan je ook variabelen aanmaken. Het gevolg hiervan is dat elke keer dat de functie wordt uitgevoerd, deze variabelen opnieuw worden aangemaakt, en dus ook hun begin waarde krijgen. Hieronder zie je dit in werking:

```js
function outer() {
  let a = 0;
  function inner() {
    let b = 0;
    a++;
    b++;
    console.log(`a: ${a}, b: ${b}`);
  }
  return inner;
}

const X = outer();

X(); //Console geeft: a: 1, b: 1
X(); //Console geeft: a: 2, b: 1
X(); //Console geeft: a: 3, b: 1
```

## Waarom closures?

Er zijn verschillende redenen om closures te gebruiken. Allereerst kunnen ze je code een stuk overzichtelijker en 'schoner' maken. Verder kan het problemen verhelpen met functies aanmaken in een `for` loop en kan je het concept van privé scopes simuleren.

## Bronnen

- Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Geraadpleegd op 21 juni 2021, van https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4
- Nigam, A. (2020, 27 mei). JavaScript Closure Tutorial – With JS Closure Example Code. Geraadpleegd op 17 mei 2021, van https://www.freecodecamp.org/news/javascript-closure-tutorial-with-js-closure-example-code/
- MDN. (2021a, 27 april). Closures - JavaScript | MDN. Geraadpleegd op 17 mei 2021, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures#lexical_scoping
