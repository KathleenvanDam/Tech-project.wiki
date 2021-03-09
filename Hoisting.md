## Wat is Hoisting
Hoisting is het default gedrag van Javascript om alle declaraties naar boven te halen. Een variabele kan declared worden nadat het gebruikt is. 

Het volgende voorbeeld levert hetzelfde resultaat op maar de volgorde is anders:

**example 1**
```Javascript
x = 5; 

elem= document.getElementById("demo");
elem.innerHTML = x;

var x;
```

**example 2**
```Javascript
var x;
x = 5;

elem= document.getElementById("demo");
elem.innerHTML = x;
```

## Undeclared Variables
Wanneer je ongedeclareerde variabelen een value meegeeft, wordt er een global variabele gecreëerd wanneer de opdracht wordt uitgevoerd. Alle ongedeclareerde variabelen zijn dus global variabelen. 

```Javascript
function hoist() {
a = 20; //undeclared
var b = 100; //declared
}

hoist();

console.log(a); // global variable outside hoist function. Output:20
console.log(b); // declared within hoist() function scope. Output: ReferenceError: b is not defined
```
Het wordt wel aangeraden om altijd variabelen te declareren. 

## Let & Const Rules
Variabelen die gedefinieerd zijn met `let` en `const` worden gehoist naar de bovenkant van het blok, maar dit stukje kan niet gebruikt worden tot het gedeclareerd is. Iets zoals het volgende voorbeeld werkt dus niet: 
```Javascript
carName = "Volvo";
let carName;

carName="Volvo";
const carName;
```

Hoisting werkt alleen met declaraties en niet met initialisaties. 
`var x` is declaratie. `= 10` is een initialisatie. 

Wanneer je een initialisatie na de code zet, zal de var meekomen maar de initialisatie zal undefined zijn. 
```javascript
console.log(hoist); //Output: undefined
var hoist = 'the variable has been hoisted.' // Alleen var hoist wordt nu gepakt, niet de value. 
```

Om te voorkomen dat je errors en bugs krijgt is het belangrijk om de variabelen aan het begin van de scope de declareren. Ook is het handig om meteen de variabelen te initialiseren om een `undefined` te voorkomen. (sidenote: snap nu pas waarom dit ons zo is aangeleerd). 

## Function declarations
Het is mogelijk om een functie aan te roepen voordat je deze gedeclareerd hebt. Dit werkt alleen niet met function expressions:
```Javascript
expression();

var expression = function() {
console.log('Will this work?');
};
```
Dit komt omdat de var wel gehoist wordt maar de function niet. De expression wordt gezien als een variabele en niet als een functie. 

## Resources
- [Javascript Hoisting // w3schools.com](https://www.w3schools.com/js/js_hoisting.asp)
- [Understanding Hoisting // DigitalOcean](https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript)

