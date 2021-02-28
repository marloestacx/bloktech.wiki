# Scope
Een scope in JavaScript bepaald welke variabelen je kunt gebruiken. Er zijn 2 soorten scope, een local een een global scope. 

## Global scope
Een global scope staat buiten een functie en kan je in alle functies gebruiken.

```javascript
const globalVariable = 'some value'
```

## Local scope
Wanneer je een variabel aanmaakt kan je deze alleen gebruiken in de functie waarin deze staat.

```javascript
function sayHello () {
  const hello = 'hello'
  console.log(hello)
}
```

### Bronnen
Liew, Z. (2019, January 17). JavaScript Scope and Closures. CSS-Tricks. https://css-tricks.com/javascript-scope-closures/