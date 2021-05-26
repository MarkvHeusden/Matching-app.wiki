# Linters

Aan mijn project heb ik ESLint toegevoegd. Dit is een van de meest gebruikte linters voor JavaScript. Dit heb ik gedaan zodat mijn JavaScript code gecheckt kan worden en ik hem kan verbeteren waar nodig. Ik heb ESLint al vaker gebruikt, dus ik weet hoe hij werkt. Daarom heb ik ook voor deze gekozen binnen dit project. Ik heb hiervoor de extensie binnen VSCode geïnstalleerd en vervolgens had ik [deze tutorial](https://www.youtube.com/watch?v=qFElTDuQR6A) gevolgd over het configureren. 

Wel had ik een andere styleguide gebruikt dan in deze video. Hier wordt die van Airbnb gebruikt, maar ik had na het vergelijken middels [dit artikel](https://betterprogramming.pub/comparing-the-top-three-style-guides-and-setting-them-up-with-eslint-98ea0d2fc5b7) gekozen om de standaard style guide te gebruiken.

# Formatters

Als formatter gebruikte ik eerst Beautify voor alles. Deze is te downloaden als extensie binnen VSCode, en ik koos voor deze omdat ik ook hiermee al vaker had gewerkt. Wel ben ik later overgestapt op Prettier voor mijn JavaScript code, waar ik zo wat meer over vertaal

# Wes Bos ESLint config

Omdat ik niet helemaal tevreden was over Beautify en de opties hierin ging ik verder kijken naar andere mogelijkheden. Toen kwam ik de [ESLint & Prettier configuratie van Wes Bos](https://github.com/wesbos/eslint-config-wesbos) tegen. Deze werken erg makkelijk samen en zorgen ervoor dat je code zo wordt zoals jij (en je linter) het wil.

## Mijn configuratie

Omdat deze configuratie niet helemaal overeen kwam met wat ik wil heb ik nog wat dingen aangepast binnen ````.eslintrc````. Hieronder zie je de rules die ik heb toegevoegd:
````js
'rules': {
    'import/newline-after-import': 0,
    'no-shadow': [
    0,
    ],
    'prettier/prettier': [
    'error',
    {
        semi: false,
        trailingComma: 'none',
        singleQuote: true,
        printWidth: 80,
        tabWidth: 4,
    },
    ],
}
````

Ik vind het namelijk fijner om dingen zoals geen punt-komma's te hebben en 4 spaties indent in mijn code.

## Voorbeeld

Hier zie je hoe mijn linter werkt. Ik heb in dit voorbeeld `var` gebruikt terwijl ik in de rest van mijn bestand `let` of `const` gebruik. Hier geeft hij dus een melding van. Ook heb ik ingesteld in de settings van VSCode dat elke keer als ik save, dat hij ESLint en Prettier uitvoert. En in mijn `package.json` heb ik 2 runscripts, voor ESLint. Hier zie je een voorbeeld daarvan 
````json
"lint": "eslint ."
"lint:fix": "eslint . --fix"
````