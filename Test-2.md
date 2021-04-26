# Testverslag 2

## Voorbereiding
Voor de tweede test heb ik een nieuw prototype gemaakt, dat al iets meer gerecht is op een conceptvorm. Het prototype kun je [hier](https://samslotemaker.github.io/human-centered-design-2021/prototype-2/) vinden en de denkwijze ervan kun je [hier](https://github.com/SamSlotemaker/human-centered-design-2021/wiki/Uitwerken-concept) vinden.

![Schermopname (155)](https://user-images.githubusercontent.com/60625329/114717419-4fa56900-9d35-11eb-9f37-399c4de3f888.png)

omdat er niet zomaar geluid afgespeeld mag worden, moet er eerst op het scherm geklikt worden, daarna pas kan ik geluid afspelen.

```js 
window.onclick = function () {
    dryAudio.play()
}
```

Om de grotere cursus toe te voegen, maak ik simpelweg een html element dat constant de muis zal volgen.
```js
window.addEventListener('mousemove', (e) => {
    let y = e.pageY - (cursor.offsetHeight / 2)
    let x = e.pageX - (cursor.offsetWidth / 2)
    cursor.style.top = y + 'px'
    cursor.style.left = x + 'px'
})
```


De belangrijkste vragen die ik heb zijn:
* Wat wordt de eerste reactie van Roger wanneer hij de pagina bekijkt (screenreader of restvisus)
* Hoe navigeert Roger door de pagina? (toetsenbord of muis)
* Hoe komt het huidige design er uit te zien op zijn scherm, waarbij het huidige design volledig gericht is op mijn monitoren. 
* Heeft de vergrote cursor toegevoegde waarde?
* Werkt het principe van elementen links en rechts positioneren? 
* Voegt het geluid iets toe?

## De test zelf
Allereerst: Op de datum van testen was ik ziek, dus heeft Inju mijn prototype met Roger getest, enorm bedankt hiervoor. Inju vroeg goed door en pakte precies de punten aan die ik zelf ook in mijn hoofd had. 
Tijdens de test vielen bepaalde dingen direct op, roger begon met het scannen van de pagina met zijn ogen, waarbij hem ook direct opviel dat bepaalde dingen gek gepositioneerd stonden. Dit komt waarschijnlijk door zijn browserinstellingen, de browser is namelijk iets ingezoomd. 

Inju heeft Roger door de pagina geholpen, zonder precies te zeggen wat hij moest doen. Roger klikte vervolgens op een tijd waarop hij zou willen vertrekken en kwam op het volgende scherm. Hier kon waren elementen weer niet helemaal juist geplaatst door de inzoominstellingen, maar het gekleurde vlak en de bedoeling hiervan was Roger wel duidelijk. Misschien dat het een idee is om volgende keer een rood vlak (regen) te kiezen. 

De belangrijkste punten die ik uit de test kon halen waren: 
* Tekst valt buitenbeeld door inzoomen van browser (na vergelijken lijkt dit een zoom van 200% te zijn).
* Geluid is een leuke toevoeging (werking zal nog uitgelegd moeten worden), werkt nu alleen wanneer er op de pagina geklikt wordt. 
* Cursor is duidelijk door extra vergroting, wel is deze bij roger zwart geworden, waarschijnlijk door een darkmode instelling/plugin.
* Belangrijkste elementen moeten links geplaatst worden, Roger zijn linker oog is aanzienlijk beter dan zijn rechter oog (vrijwel niets).
* Roger geeft aan voor alsnog zo min mogelijk met zijn ogen te doen, omdat dit erg vermoeiend is.