# Database

Voordat ik een database in MongoDB ging aanmaken heb ik eerst de structuur van mijn database bepaalt. Omdat mijn feature al werkte met data die hard gecodeert in mijn ````server.js```` bestand, was dit niet heel ingewikkeld. De structuur van de database met daarin de *personen* collectie vind je hieronder:

| NAAM | TYPE | VOORBEELD WAARDE |
| --- | --- | --- |
| _id | ObjecId | 60ad14a591877499ac340db1 |
| naam | String | "Jade" |
| favPizza | String | "Mozzarella" |
| bio | String | "Hoi ik ben Jade, en mijn ..." |
| laatsteBericht | String | "Pizza'tje doen?" |
| img | String | "1.png" |
| imgFull | String | "1.jpeg" |
| rated | Boolean | false |
| liked | Boolean | false |
| likedMe | Boolean | true |
| matched | Boolean | false |