# Hoisting

Met hoisting worden alle variabelen en functies in je code naar de bovenkant verplaatst wanneer de code wordt uitgevoerd. Hierdoor komen er geen errors als het variabel wordt aangeroepen voordat deze gedeclareerd is.

Je code kan er zo uit zien:

```javascript
console.log(counter);
var counter = 1;
```

Maar doordat JavaScript de variabelen naar het begin van je code verplaatst ziet het er eigenlijk zo uit als de code wordt uitgevoerd.

```javascript
var counter;

console.log(counter);
counter = 1;
```

Alleen gedeclareerde variabelen worden gehoist, als het er zo uit ziet krijg je een fout melding:

```javascript
console.log(num); // Returns undefined, as only declaration was hoisted, no initialization has happened at this stage
var num; // Declaration
num = 6; // Initialization
```

## Bronnen
JavaScript Hoisting Explained By Examples. (2020, 30 april). JavaScript Tutorial. https://www.javascripttutorial.net/javascript-hoisting/

Hoisting - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. (2021, 19 februari). developer.mozilla.org. https://developer.mozilla.org/en-US/docs/Glossary/Hoisting