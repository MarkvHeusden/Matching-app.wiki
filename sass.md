# Sass

Als preprocessor heb ik gewerkt met Sass. Ik had al vaker video's gezien over Sass en ik wilde het ook graag gebruiken. Dit project was daar de perfecte gelegenheid voor. De belangrijkste feature waar ik Sass voor wilde gebruiken is het nesten van selectoren. In dit code voorbeeld hieronder zie je wat ik hiermee bedoel.

````scss
// Standaard CSS
nav {
    background-color: white;
}

nav ul {
    display: flex;
}

nav ul li {
    list-style-type: none;
}

nav ul li a {
    text-decoration: none;
}

// Sass
nav {
    background-color: white;

    ul {
        display: flex;

        li {
            list-style-type: none;

            a {
                text-decoration: none;
            }
        }
    }
}
````

Ook vind ik het gebruik van variabelen in Sass veel makkelijker dan in normale CSS. Hier werk je simpelweg met een dollar teken. In normale CSS vereist dit meer code.

````scss
// Variabelen in standaard CSS
:root {
    --kleur1: rgb(251, 251, 251);
}

body {
    background-color: var(--kleur1);
}

// Variabelen in Sass
$kleur1: rgb(251, 251, 251);

body {
    background-color: $kleur1;
}
````