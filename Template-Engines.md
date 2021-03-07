Template engines zijn bedoeld om content dynamisch te maken. De dynamische content bevindt zich in een folder met views. Hierin staan de templates met extensies als hbs en ejs. Deze worden gerenderd door de server en naar de front-end gestuurd.
Om er achter te komen welke template engine ik wilde gebruiken heb ik hier eerst wat onderzoek naar gedaan. Ons was verteld over de volgende drie: 

## Pug
Wat mij opviel bij Pug is dat de HTML anders wordt geschreven. In plaats van tags te gebruiken, zet je voor de content alleen de tag-naam. Ik vond dit vreemd werken en bovendien moet je het HTML document dan opnieuw schrijven. Daarom besloot ik maar niet voor Pug te gaan. 

**Voorbeeld van Pug**
```
html
  head
    title= title
  body
    h1= message
```

## EJS
Met EJS is het wel mogelijk om de gewone HTML layout/ ..? aan te houden, wat ik al eens stuk fijner vond. Ook zag het er makkelijk uit om de variabelen binnen de html te zetten. Het enige nadeel van EJS is de website. Ik had het fijner gevonden als hier meer voorbeelden waren gegeven bij bepaalde tags om ze beter te kunnen begrijpen. 

**Voorbeeld van EJS**
```
<% if (user) { %>
  <h2><%= user.name %></h2>
<% } %>
```


## Mustache 
Mustaches werkt met {} waar variabelen in komen te staan. Het wordt een logic-less template engine genoemd omdat er geen if-statements, for loops en else clauses zijn. Nou had ik ergens het vermoeden dat ik dit wel nodig zou hebben dus besloot ik Mustache te laten voor wat het was. Wel heb ik even naar de manual gekeken en zag deze er duidelijker uit dan die van EJS.  

**Voorbeeld voor Mustache**
```
Hello {{name}}
You have just won {{value}} dollars!
```

## Resources
- [About template engines](https://expressjs.com/en/guide/using-template-engines.html)
- [Pug](https://www.npmjs.com/package/pug)
- [EJS](https://ejs.co)
- [Mustache](https://www.npmjs.com/package/mustache)