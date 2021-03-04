**Execution context** is het management van wat er op dat moment runt. Er moet een volgorde zijn van wanneer wat gerund wordt, en daar zorgt Execution context voor. De regels voor wat er eerst runt, wordt bepaald door de order van de lexical scope. 

Het keyword `this` refereert naar het object dat op dat moment een runnende functie roept. Je weet waar `this` naar refereert wanneer je weet in welke scope je zit. 

```jsx
function show() {
console.log(this);
show();

//hierbij krijg je window informatie

let dog = {
	sound: 'woof'
	talk: function() {
	console.log(this.sound)
	}
}
dog.talk()
```

Wanneer je een functie roept met dot notation, refereert `this` naar wat er links van de dot staat. 

### Explicit binding

Er zijn methodes die het gedrag van `this` kunnen aanpassen. 

- Call
Stel je wilt een functie aanroepen en een specifiek object meegeven aan `this`.

    ```jsx
    var sayName = () ={
    	console.log('My name is ' + this.name);
    });

    var stacey = {
    name: 'Stacey',
    age: 34
    };
    ```

    Als we het object stacey de sayName function willen laten aanroepen, kun je stacey als het argument geven om de method aan te roepen: 

    ```jsx
    sayName.call(stacey)
    // returns 'My name is Stacey'
    ```

- Apply

    Hiermee kun je een collectie of array van arguments doorgeven. Apply gebruiken zorgt ervoor dat de function de array als een argument pakt en geeft dan 'I know Javascript, Ruby and Python' teruggeeft. 

    ```jsx
    var sayName = function (lang1, lang2, lang3) {
    	console.log('I know ' + lang1 + ','+ lang2 + ' and '+ lang3'.');
    };

    var languages = ['Javascript', 'Ruby', 'Python']

    sayName.apply(languages)
    ```

- Bind

    Bind returns een nieuwe functie die je later weer kan aanroepen. Door het object naar myFunc te binden, zal `this` gelijk zijn aan het argument wat het gegeven wordt. 

    ```jsx
    function myFunc(){
    	this;
    {
    var object = {name:'My Obj'};
    var bound = myFunc.bind(object);
    bound();
    ```

    Bind wordt ook regelmatig gebruikt voor event listeners.

### Resources
[Context explenation](https://medium.com/swlh/understanding-context-in-js-eceb5ef1fa75)

[Understanding meaning of invoking](https://stackoverflow.com/questions/18505422/whats-the-difference-between-call-and-invoke)