# Closure

## Closure in het kort
Closure is een combinatie van het bundelen van genestte functies, met referenties naar status van omliggende functies. Op de pagina over [scope](https://github.com/MarkvHeusden/Matching-app/wiki/scope) heb ik het volgende geschreven: 

> Wanneer je een functie aanmaak binnen een andere functie, dan heeft de binnenste functie toegang tot de variabelen van de buitenste functie. Dit gedrag wordt *lexical scoping* genoemd. De buitenste functie heeft echter geen toegang tot de variabelen van de binnenste functie ...

Een closure kan er voor zorgen dat je in een buitenste functie **wel** toegang hebt tot de scope van de binnenste functie.

## Voorbeelden van closure
Een voorbeeld van een closure ziet er zo uit`:

````js
// telOpFunctie geeft een functie terug die x en y bij elkaar optelt
function telOpFunctie(x) {
  return function(y) {
    return x + y
  }
}

// Hier zet ik 'x' op 10 door de parent functie telOpFunctie() aan te roepen
const plus10 = telOpFunctie(10)

// Nu kan je de binnenste functie uitvoeren door hier een tweede waarde aan parameter 'y' te geven
console.log(plus10(20)) // 30
````

## Bronnen
* Nigam, A. (2020, 27 mei). JavaScript Closure Tutorial – With JS Closure Example Code. Geraadpleegd op 17 mei 2021, van https://www.freecodecamp.org/news/javascript-closure-tutorial-with-js-closure-example-code/
* MDN. (2021a, 27 april). Closures - JavaScript | MDN. Geraadpleegd op 17 mei 2021, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures#lexical_scoping