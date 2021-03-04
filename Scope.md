## Scope

In Javascript zijn er twee soorten scopes:

- Local scope
- Global scope

De function scope creërt een nieuwe scope. Scope bepaalt de toegankelijkheid van de variabelen. Variabelen binnen een functie zijn niet toegankelijk voor buiten de functie. 

### Local Javascript variables

Variabelen die gedefinieerd zijn binnen een JS functie, worden **local** tot deze functie. Local variabelen hebben een **function scope:** ze kunnen alleen gebruikt worden binnen de functie. 

```jsx
// code here can Not use carName

function myFunction() {
	var carName = "Volvo";
	
	// code here CAN use carName
}
```

Omdat locale variabelen alleen maar herkent worden binnen hun functions, kunnen variabelen met dezelfde naam in verschillende functies gebruikt worden. 

### Global Javascript variables

Een variabele die gedefinieerd wordt buiten een functie, wordt **global.** Deze heeft een **global scope:** Alle script en functies op een webpagina hebben toegang tot de variabele. 

```jsx
var carName = "Volvo";

// code here can use carName

function myFunction() {

	// code here can also use carName
}
```

### Javascript Variables

Objecten en functies zijn ook variabelen. Scope bepaalt de toegankelijkheid van variables, objects en functions van verschillende delen van de code. 

### Automatically Global

Wanneer je een value geeft aan een variable die niet gedefinieerd is, zal het automatisch een global variable worden. 

```jsx
myFunction();

// code here can use carName

function myFunction () {
	carName = "Volvo";
}
```

### Resources
[JS Scope](https://www.w3schools.com/js/js_scope.asp)