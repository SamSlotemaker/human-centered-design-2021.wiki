Testvoorbereiding week 1
https://samslotemaker.github.io/human-centered-design-2021/table-prototype1/

##  Test voorbereiding
Voor de eerste test hebben wij als team (10 personen) vragen opgesteld die wij aan de gebruiker, Roger Ravelli, willen stellen. Deze vragen kun je [hier](https://docs.google.com/document/d/12IpG-bQIV7RzfOGncaBDMG_e5xHsH48bFmUqsnuzE2U/edit) vinden.

De belangrijkste vragen samengevat zijn:
* Is Roger volledig blind of kan hij nog onderscheid maken in kleur/contrast?
* Hoe bestuurt Roger een computer?
* Hoe kijkt Roger naar een tabel/grafiek
* Kan Roger huidige grafieken en tabellen online bekijken?

De tabellen die ik Roger wil gaan laten testen zijn beide net iets anders opgebouwd, de eerste tabel is een voorbeeld van W3Schools, niet specifiek gericht op semantiek. Het tweede voorbeeld is van A11y-101, een platform strict gericht op toeganklijkheid. 

#### Tabel 1 
```html
 <table>
            <caption>Etenswaren</caption>
            <thead>
                <tr>
                    <th scope="col">Product</th>
                    <th scope="col">Prijs</th>
                    <th scope="col">Vegan</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <th scope="row">Perzik</th>
                    <td>1,99 €</td>
                    <td>ja</td>
                </tr>
                <tr>
                    <th scope="row">Komkommer</th>
                    <td>0,99 €</td>
                    <td>ja</td>
                </tr>
                <tr>
                    <th scope="row">Cheeseburger</th>
                    <td>7,99 €</td>
                    <td>nee</td>
                </tr>
                <tr>
                    <th scope="row">Aubergine</th>
                    <td>1,35 €</td>
                    <td>ja</td>
                </tr>
            </tbody>
        </table>
```

#### Tabel 2 
```html 
 <table>
            <tr>
                <th>Voornaam</th>
                <th>Achternaam</th>
                <th>Leeftijd</th>
            </tr>
            <tr>
                <td>Jill</td>
                <td>Smith</td>
                <td>50</td>
            </tr>
            <tr>
                <td>Eve</td>
                <td>Jackson</td>
                <td>94</td>
            </tr>
        </table>
```

### Exclusive design
Het is hier belangrijk om te zien dat de vragen zeer specifiek naar Roger gericht zijn, ik ga mij namelijk richten op een _exclusive design_, een design dat gericht is op een zeer specifieke doelgroep, Roger in mijn geval.

## Test verslag

### Over Roger
Roger heeft een progressieve oogziekte, zijn gezicht is door de jaren heen verslechterd.
Wit licht is heel vermoeiend, dat verblindt extra. We kunnen zelf kijken hoe de slechtziendheid werkt in die app: zien. Maartuladeflaratie is zijn ziekte. Het midden van het zicht verdwijnt, waardoor details heel moeilijk zichtbaar zijn, bijvoorbeeld: De vorm van de kerk is zichtbaar, maar de klok niet meer. 
In Roger zijn werk moet hij tekeningen lezen, plattegronden, viewers. Roger heeft nog zeker 6 jaar zijn oude werk kunnen doen doormiddel van zoomfuncties en screenreaders, is sinds 2 weken officieel arbeidsongeschikt verklaard. Roger zweer bij dark mode, maakt ook gebruik van het omkeren van kleuren, zodat hij lichte kleuren kan omkeren. 
Roger probeert het meeste te halen uit zij restvisus. 

### Opvallend tijdens de tests
* Donkere kleuren worden gewaardeerd
* Hoog contrast werkt goed
* Tab functie werkt blijkbaar niet altijd (wellicht door screenreader)
* Rogert gebruikt de SuperNova screenreader op chrome (windows)
* Het liefst gebruikt hij een iPhone (iOS) met de ingebouwde screenreader.
* Zelf typen doet roger wel op de laptop maar op telefoon laat hij de telefoon typen doormiddel van spraak.


### Eerste idee
Het plan dat ik nu heb is dat ik een manier wil zoeken voor Roger om grafieken/plattegronden te begrijpen. 
Een idee zou bijvoorbeeld zijn om met geluid te werken, een trend in een lijngrafiek kun je visueel bekijken, maar misschien dat het een idee kan zijn om dit te tonen door een verandering in geluid/toonhoogte. Een hoger wordende toon is een uptrend en vise versa. Ook is het belangrijk om mee te nemen dat Roger nog wel voor een deel zicht heeft en hier ook nog vaak gebruik van probeert te maken doordat hij terugvalt in oude gewoontes, hierdoor wil ik gebruik maken van een hoog contrast en (overdreve) grote knoppen en tekst, zodat Roger naast een screenreader nog zoveel mogelijk nut haalt uit het visuele. Ik wil volgende week gaan testen of hij hiermee tabellen en grafieken nog kan begrijpen zonder dat deze worden voorgelezen. 


## Notules tijdens testen - gemaakt door Jochem
_Even wat uitkomsten. Puur wat aantekeningen. Kan later wel wat beter uitgewerkt worden._

_Het testen was erg moeilijk. Knoppen moeten dus groot zijn._

_Schermdelen zelf was al een drama, omdat alles super klein is._

_Het moet echt een dark mode zijn. Hij kan dus wel zijn muis gebruiken, maar met moeite. Het hoeft niet heel toegankelijk te zijn voor toetsenborden, want hij kan dus gewoon zijn muis gebruiken. Wel moeten de knoppen groot zijn en donker._

_Een uitklapbaar menu (met spatie etc.) hoeft dus niet. Want hij kan gewoon hoveren. Met tab is hij ook wel bekend, dus zo kun je ook iets meer toegankelijk maken. Maar het is niet zo dat hij alleen maar tab gebruikt. Virtuele cursor._
_Liever met screen reader alleen en zonder muis (gaf Roger aan)_

_Dark mode werkt heel goed. Probeer de teksten groot te doen. Wellicht een idee om niet te veel getallen bij elkaar neer te zetten._

_Beetje afkijken bij vorig jaar. Even in de repo kijken wie er bij Roger zaten en dan even in hun repo kijken. Werkt ook wel lekker._

_Inhoud van tabel wordt niet gelezen. Hij springt van de ene naar de andere. Met z’n muis kan hij er wel naartoe. Wellicht een idee om rekening te houden met die virtuele cursor. Hij werkt schijnbaar heel erg met een combinatie van verschillende dingen (screenreader, virtuele cursor & zicht)._

_Snelle aanname (volgende keer testen): Grote tabel met veel contrast en borders. Volgende keer hier erg rekening mee houden. Door het testen hebben we nu wel een beeld van wat hij kan en wat niet._

_Bij table 2 wordt de hele table overgeslagen. Moet wel muis gebruiken, maar wil eigenlijk niet._

_Er gaat iets niet goed met de tab functie bij het eerste menu. Er klapt niets open en hij gaat de items ook niet langs. Zou ook kunnen liggen aan het feit dat Roger nu alleen Chrome deelt en niet zijn hele scherm._

_Het andere menu werkt ook, wij zien alleen niet waar de focus bij Roger op staat, waardoor het lastig te zien en dus te testen is. Enter opent het menu item wel, maar esc sluit het niet af. Het kan komen door het programma (Supernova) en de virtuele muis die daarbij hoort._

_Maken/bewerken/interactie => computer_
_Passief/bekijken/lezen => telefoon_

_Supernova_

_ravellir@xs4all.nl_


