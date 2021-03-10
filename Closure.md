Closure is een functie in Javascript waarbij een innerlijke functie toegang heeft tot de variabele van andere functies -> scope chain. 
Closure heeft drie scope chains:
- Toegang tot de eigen scope 
- Toegang tot andere functies hun variabelen 
- Toegang tot de global variabelen

### Simple closure 
```Javascript
function outer() {
   var b = 10;
   function inner(){
      var a = 20;
      console.log(a+b);
   }
   return inner;
}
```
Er zijn hier twee functies. We hebben een outer function `outer` die de variabele `b` bezit en de inner function teruggeeft. Ook is er de inner function `inner` met een variabele `a` die toegang heeft tot de outer function variable `b`. Wanneer je de functie aanroept met `var X = outer()` gebeurt het volgende: 
- `var b` wordt gecreëerd en z'n value is 10. 
- Bij de tweede lijn wordt een functie gedeclareerd en niks uitgevoerd. 
- Op de laatste lijn zoekt `return inner` naar een variabele die `inner` heet. Hij vind de functie en geeft vervolgens de body van `function inner()` terug. 
- De content die terugkomt uit de return statement wordt opgeslagen in `var X`.
  - `function inner() {`
  - `var a=20;`
  - `console.log(a+b);`
  - `}`
- Function `outer` rond de executie af en alle variabelen binnen de scope van `outer` bestaan nu niet meer 

Wanneer een functie klaar is met runnen zullen alle variabelen die binnen de scope zaten verdwijnen. Wanneer je de function dan vervolgens opnieuw aanroept, zal er weer een nieuwe variabele aangemaakt worden. De variabelen bestaan dus alleen wanneer de functie wordt uitgevoerd. 

Omdat de outer function een andere functie aanroept, is de `var X` ook een functie. Deze kunnen dus ook uitgevoerd worden door er `()` achter te zetten: `X();`. Dan gebeurt het volgende: 
- var `a` wordt aangemaakt en de value hiervan is 20.
- JS probeert nu `a+b` uit te voeren. Het weet dat `a` bestaat, maar `b` bestaat niet langer. Die wordt alleen uitgevoerd als de `outer` function gerund wordt. 
Door Closures kan de `inner` function bij de variabelen van de enclosing function. Deze bewaart de scope chain van de functie die eerder uitgevoerd is. Door nu in de scope chain te kijken vind hij de variabele `b` waardoor hij alsnog `a+b` kan berekenen. 

### Resources
[Understanding closures](https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4)