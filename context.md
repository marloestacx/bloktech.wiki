# Context
Wat je als resultaat krijgt op je beeldscherm kan veranderen aan de hand van de context waarin je evenement wordt aangeroepen. 

```javascript
const text = document.querySelector('#tekst');

text.addEventListener('click', function(){
    console.log(this);
})
```
Wanneer je op de tekst klikt zie je in de console.log het hele html element die als id tekst heeft. 

```html
<p id="tekst"> hallo </p>
```

Maar als je de JavaScript code veranderd in 
```javascript
const text = document.querySelector('#tekst');

text.addEventListener('click', function(){
  this.textContent = "helloooooo";
})
```
Veranderd de tekst op het scherm van hallo naar helloooooo als je hier op klikt 

### Bronnen
this - JavaScript | MDN. (2021, 19 februari). https://developer.mozilla.org. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this