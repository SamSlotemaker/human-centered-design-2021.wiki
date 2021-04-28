Javascript heeft een api genaamd _SpeechSynthesis_, ik wil hiermee zelf de feedback geven aan Roger, zonder dat hij hier steeds om dient te vragen met zijn screenreader of met zijn ogen.

Het instellen van de spraakSynthesis
```js
var msg = new SpeechSynthesisUtterance();
msg.lang = 'nl'
```

Het afsluiten van een zin die momenteel wordt uitgesproken, dit is nodig in mijn app omdat de minuten erg snel kunnen wisselen.
```js
 window.speechSynthesis.cancel()
```

Het uitspreken van een bericht
```js
msg.text = 'test bericht'
 window.speechSynthesis.speak(msg);
```