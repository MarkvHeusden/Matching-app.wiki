# Scope

## Scope in het kort

Binnen JavaScript heb je te maken met een scope. De scope bepaalt tot welke variabelen, functies en objecten je toegang hebt binnen bepaalde delen van je code. Binnen JavaScript heb je 2 soorten scopes:

* Global scope
* Local scope

Deze scopes kun je ook weer verdelen in verschillende soorten.

## Global scope

De gemakkelijkste scope om te begrijpen is de global scope. Als je een variabele aanmaakt buiten functies of gekrulde haakjes ````{}````, dan maak je deze aan in de zogeheten *global scope*. 

````js
const variabele = 'Ik zit in de global scope'
````

Eenmaal aangemaakt in de global scope, kun je deze variabelen overal in je code gebruiken, ook in functies. Dit zie je terug in het onderstaande voorbeeld.

````js
function welkeScope() {
  console.log(variabele)
}

console.log(variabele) // 'Ik zit in de global scope'
welkeScope() // 'Ik zit in de global scope'
````

## Local scope

Variabelen die je alleen in specifieke delen van je code kunt gebruiken zijn variabelen in de *local scope*. Binnen JavaScript heb je twee soorten local scopes. De *function scope* en de *block scope*.

### Function scope

Wanneer je een variabele aanmaakt binnen een functie, kan je deze alleen maar gebruiken in deze functie. Je kan de variabele niet gebruiken buiten deze functie. Hij zit dus in de zogeheten *function scope*.

````js
function welkeScope() {
  const variabele = 'Ik zit in de function scope'
  console.log(variabele)
}

console.log(variabele) // undefined
welkeScope() // 'Ik zit in de function scope'
````

Je ziet hier dus dat wanneer je de variabele buiten de functie waarin hij is aangemaakt aanroept, dat hij niet gezien wordt.

### Block scope

Wanneer je een variabele aanmaakt door middel van ````const```` of ````let```` te gebruiken binnen gekrulde haakjes ````{}````, dan kan je deze variabele alleen gebruiken binnenin deze gekrulde haakjes. Binnen gekrulde haakjes ````{}```` kan bijvoorbeeld zijn een ````if```` statement of een ````for```` loopje.

````js
if (true) {
    const variabeleConst = 'Ik zit in de block scope'
    var variabeleVar = 'Ik zit in de function scope'

    console.log(variabeleConst) // 'Ik zit in de block scope'
    console.log(variabeleVar) // 'Ik zit in de block scope'
}

console.log(variabeleConst) // undefined
console.log(variabeleVar) // 'Ik zit in de block scope'
````

Zoals je ziet in dit voorbeeld zijn variabelen die aangemaakt zijn met ````var```` wel aanspreekbaar buiten de *block scope*. Dit is sinds ES6 opgelost met de introductie van ````let```` en ````const````.

## Nested scopes

Wanneer je een functie aanmaak binnen een andere functie, dan heeft de binnenste functie toegang tot de variabelen van de buitenste functie. Dit gedrag wordt *lexical scoping* genoemd. De buitenste functie heeft echter geen toegang tot de variabelen van de binnenste functie, net zoals je een variabele binnen de *function scope* niet buiten deze functie kan aanroepen.

````js
function buitensteFunctie () {
  const buiten = 'Ik ben de buitenste functie'

  function binnensteFunctie() {
    const binnen = 'Ik ben de binnenste functie'
    console.log(buiten) // 'Ik ben de buitenste functie'
  }

  console.log(binnen) // undefined
}
````

## Bronnen
* Ahmed, H. (2019, 8 juli). Understanding Scope in JavaScript. Geraadpleegd op 17 mei 2021, van https://scotch.io/tutorials/understanding-scope-in-javascript
* Liew, Z. (2019, 17 januari). JavaScript Scope and Closures. Geraadpleegd op 17 mei 2021, van https://css-tricks.com/javascript-scope-closures/