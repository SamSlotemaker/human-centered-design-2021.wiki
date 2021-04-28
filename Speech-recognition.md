Javascript heeft een ingebouwde spraak herkenner, die jou bepaalde woorden laat uitspreken, waarna hij deze omzet naar tekst. Ik wil dit gebruiken zodat Roger zelf niet hoeft te typen. Bepaalde opties geven om steden te selecteren zou praktisch onmogelijk zijn, omdat er gewoonweg erg veel steden zijn. 

het instellen van de spraakherkenning
```js 
var myRecognition = new webkitSpeechRecognition();
myRecognition.lang = 'nl';
```
de functie die aangeroepen wordt wanneer er op het scherm geklikt wordt, deze start de spraakherkenning

```js 
placeButton.addEventListener('click', handlePlaceButton)

function handlePlaceButton() {
    myRecognition.start();
}
```

Wanneer de spraakherkenning een resultaat heeft wordt de callback functie aangeroepen. Hierna spreek ik het resultaat uit als feedback naar Roger.
```js 
myRecognition.onresult = function (e) {
    place.textContent = e.results[0][0].transcript

    speak(weatherQuestion.textContent)
}
```
