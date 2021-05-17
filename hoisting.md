# Hoisting

## Wat is hoisting
Standaard worden variabelen en functies in JavaScript *ge-hoist*. Dit houdt in dat het niet uitmaakt waar in je code je een functie of variabele declareert, omdat ze als het ware omhoog gehesen worden naar de top van je code. Zo kun je deze functies en variabelen dus ergens bovenaan je code gebruiken, terwijl je ze pas ergens verder op aanmaakt. Dit kan handig zijn, maar niet altijd gewenst, omdat het hierdoor langer kan duren om je JavaScript in te laden als er veel hoisting plaats vindt.

## Hoe werkt hoisting
De werking van *hoisting* is het beste uit te leggen aan de hand van een aatal voorbeelden. In dit eerste voorbeeld laat ik zien wat er normaal gebeurt als je een variabele aanroept (in dit geval een variabele genaamd ````a````), terwijl deze nog niet is aangemaakt.

````js
console.log(a)

// Uncaught ReferenceError: a is not defined
````

Hij geeft dus een error met de melding dat a nog niet gedefinieerd is. Dit is logisch. In het volgende voorbeeld laat ik zien wat er gebeurt als je hem verder op in je code aanmaakt.

````js
console.log(a)

const a

// undefined
````

Je zou hier dus misschien verwachten dat je dezelfde error als hierboven krijgt, omdat de variabele pas verderop in de code wordt aangemaakt. Maar omdat variabelen binnen JavaScript *gehoist* worden, wordt hij dus bovenaan de code gezet en voert hij de ````console.log```` correct uit. In dit geval is de output dan ook ````undefined````. Hij ziet namelijk wel dat er een variabele is aangemaakt, hij heeft alleen nog geen waarde gekregen. In het voorbeeld hieronder geef ik hem een waarde mee.

````js
console.log(a)

const a = 10

// undefined
````

Zoals je in dit voorbeeld ziet krijg je nog steeds ````undefined```` uit de console. Dit komt, omdat alleen de declaratie van de variabele bovenaan de code wordt gezet, en niet de waarde die je hier aan meegeeft. Om deze waarde **wel** juist te kunnen weergeven, moet je 1 van de volgende 2 dingen doen:

Het aanmaken van de variabele en een waarde toekennen boven het aanroepen van de variabele doen...
````js
const a = 10

console.log(a)

// 10
````

Of de waarde toekennen boven het aanroepen ervan en de variabele verder op declareren (omdat dit gehoist wordt)

````js
a = 10

console.log(a)

const a

// 10
````

## Functies
In het geval van *'named'* functies werkt dit principe van hoisting precies hetzelfde. Dit zie je in dit voorbeeld:

````js
console.log(test())

function test() {
    const a = 10
    return a
}

// 10
````

## Hoisting voorkomen

Zoals eerder aangegeven is het niet altijd gewenst om alles te laten *hoisten*. Dit komt, omdat hoisting niet echt variabelen en fucties bovenaan je code zet, maar ze eigenlijk tijdelijk in het geheugen van de computer worden opgeslagen. Hierdoor kan het dat wannneer veel hoisting plaats vindt, je website langzamer laadt. Gelukkig kan je dit standaard gedrag van JavaScript ook voorkomen.

### Variabelen

Allereerst kan je er voor zorgen dat je zo min mogelijk globale variabelen aanmaakt. Deze worden namelijk altijd *gehoist*. Door variabelen alleen aan te maken binnen functies waarneer je ze nodig hebt voorkomt dit onnodige hoisting.

### Functies

Het *hoisten* van functies kun je voorkomen door gebruik te maken van anonieme functies, in plaat van de 'named' functies. Deze maak je aan zoals je een normale functie aanmaakt, alleen dan zonder een naam. Omdat je deze functie wel wilt aanroepen in je code, kun je deze in een variable plaatsen. Een anonieme functie ziet er als volgt uit:

````js
const test = function() {
    const a = 10
    return a
}

console.log(test())

// 10
````
En omdat deze functies niet gehoist worden krijg je in dit voorbeeld het volgende:

````js
console.log(test())

const test = function() {
    const a = 10
    return a
}

// Uncaught ReferenceError: test is not defined
````

## Bronnen

* Dani Krossing. (2018, 4 juni). 18: Hoisting in JavaScript Explained | What is Hoisting in JavaScript | JavaScript Tutorial [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=ppMlvGMT2qE
* MDN. (2021b, 28 april). Hoisting - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. Geraadpleegd op 17 mei 2021, van https://developer.mozilla.org/en-US/docs/Glossary/Hoisting