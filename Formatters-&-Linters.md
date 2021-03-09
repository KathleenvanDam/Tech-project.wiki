Linters en formatters helpen bij het opschonen van code zodat de code er consistent uitziet en er geen grote verschillen in zitten. Bovendien helpt het developers om betere code te schrijven door fouten te detecteren.

Linters worden gebruikt om errors te vinden, formatters om de styling te fixen. 

## Formatters
### Prettier
Haalt de code uit elkaar en her-print deze weer volgens bepaalde vooropgezette regels. Voor prettier gaat het er alleen om hoe de code er uit ziet en of deze mooi gestyled is. Met Prettier is het mogelijk om zelf regels op te stellen. Door regels op te stellen weet Prettier wat je voorkeuren zijn en waar het op moet letten. Om de regels op te stellen moet je wel eerst een config file aanmaken. 


## Over Linters
Een linter helpt met het verbeteren van je code door hier naar te kijken en problemen er tussenuit te halen. Linters zorgen ervoor dat je code minder errors bevat terwijl je codeert en de code er consistent uitziet. Dit is belangrijk, zeker wanneer je je code overdraagt aan iemand anders. 
Er zijn een aantal verschillende soorten linters: 
- Syntax errors 
- Code Standards Adherence -> Detecteert of je de code regels naleeft. 
- Potential Problems -> Detecteert of er mogelijk iets mis kan zijn in de code. 
- Security Checks 

## Linters
### ESLint 
Helpt met het snel vinden van errors en is gedesigned om zelf regels te kunnen maken. Om ESLint te kunnen gebruiken moet er een config file aangemaakt worden waarin de regels komen te staan. Ook is het mogelijk om plugins toe te voegen. ESLint kun je dus helemaal gebruiken naar je eigen smaak. Dit kan natuurlijk ook wat overweldigend zijn voor sommige om mee te beginnen. 

### StandardJS 
Kun je direct runnen met een CLI. Hierdoor hoef je geen config file aan te maken, kun je automatisch code formatteren met --fix en alles wat inconsistent is zal aangepast worden. En hij ziet errors vroeger waardoor je niet alles hoeft te reviewen. StandardJS is een style guide die gebouwd is bovenop ESLint. 

### JSLint
JSLint checkt op syntax. De linter scant hierbij de source code op zoek naar problemen en wanneer hij deze vindt geeft hij een message terug en op welke lijn deze error zich ongeveer bevindt. Verder zoekt hij ook naar styling issues en structuur problemen binnen de code. Met JSLint is het alleen niet mogelijk om zelf aanpassingen te maken en regels toe te voegen. 

### JSHint 
JSHint kun je gebruiken via de command-line en helpt met het schrijven van consistentere JavaScript. Ook ondersteunt het verschillende libraries zoals jQuery, NodeJS, Mocha etc. Het is mogelijk om zelf dingen in te stellen door linting options te specificeren. 

## Conclusie
Ik heb zelf als eerste ESLint geïnstalleerd, deze wordt op het internet het meest aangeraden. Wel merk ik dat de opties zo groot zijn dat het lichtelijk overweldigend is. Ik weet niet zo goed wat voor regels en hoe ik regels moest toevoegen via de config file en ook weet ik nog niet goed wat ik met plugins kan. Wel was het makkelijk opgezet en werkt het naar behoren dus ben ik er tevreden over. Als ik zin heb kan ik mij er in ieder geval nog verder in verdiepen. 

Als ik moest kiezen voor een linter die prima was geweest voor een beginner, zou ik voor JSLint gaan. Deze checkt de code op verschillende vlakken en je hoeft je hierbij niet bezig te houden met regels die je eventueel moet toevoegen. 


### Resources
- T. Begeyev. (2020, 25 april). What is the difference between Code Linters and Formatters. Geraadpleegd van https://taiyr.me/what-is-the-difference-between-code-linters-and-formatters)
- Testim. (2020, 23 september). What is a Linter? Here's a Definition and Quick-Start Guide. Geraadpleegd van https://www.testim.io/blog/what-is-a-linter-heres-a-definition-and-quick-start-guide/
- T. Pal (2018, 19 maart) The Top Five JavaScript Linting Tools. Geraadpleegd van https://www.codeguru.com/tools/the-top-five-javascript-linting-tools.html
- Go Make Things. (2018, 28 september) Javascript Linters. Geraadpleegd van https://gomakethings.com/javascript-linters/


