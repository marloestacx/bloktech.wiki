# Closures

Een closure is een feature in JavaScript waardoor een functie die in een andere functie staat alsnog toegang heeft tot de variabelen van de functie waarin deze staat.

```javascript
function outer() {
   var b = 10;
   function inner() {
         var a = 20; 
         console.log(a+b);
    }
   return inner;
}
```

In dit voorbeeld heeft de functie inner alsnog toegang tot de variabelen die in de functie outer staan, in dit voorbeeld is dat
```javascript
var b = 10;
```

## Bronnen
A simple guide to help you understand closures in JavaScript. (2019, 29 augustus). Medium. https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4

Closures - JavaScript | MDN. (2021, 19 februari). developer.mozilla.org. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures