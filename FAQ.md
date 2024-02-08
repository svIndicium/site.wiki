_TS doet moeilijk?_<br>
Probeer het op te lossen en vraag het anders als je er niet uitkomt.
vreemde oplossingen om TS tevreden te stellen zijn waarschijnlijk niet nodig.
Als je een JSON hebt maar je hebt niet de bijbehorende interface kan je [je deze site gebruiken om van je JSON een TS interface te maken](https://transform.tools/json-to-typescript).

_Is Vue moeilijk?_<br>
Dat is het niet. Mocht je denken dat het nog even teveel is, pak er dan een tutorial bij of probeer wat te veranderen in de code en dan te kijken wat er geurt. Let wel op dat je de recente documentatie pakt. Vue 2 en vuex zijn verouderd dus pak Vue 3 composition api met pinia.

_Wanner class="" en wanneer :class=""?_<br>
:als het een variabele is van je code. dus niet letterlijk de string

_Const x = ref()_<br>
Is dus eigenlijk geen constante. En vergeet er niet .value achter te zetten.
De pinia store is altijd reactief dus dan zet je er geen .value achter

_Hoe zit het met de : in de template?_<br>
Als je iets hebt zoals <p :class="x" class='x'></p> is het met : de waarde zoals je hebt gedefinieerd in je <script setup>
```
var x = "hello"
class="x" -> class=X.
:Class="x" -> class=Hello
```

_Soms zie ik `function hello(){}` en soms een arrow function `const hello = () => {}` welke moet ik kiezen?_<br>
Gebruik een gewone functie. Arrow functies zijn anoniem (je debugger werkt dan niet meer) en je controle op functies is ook minder. 
Het kan soms korter zijn voor oneliners of binnen een timeout functie, maar zijn dus niet zo handig als je net begint met JS of voor de nieuwe mensen die aan deze website willen werken.   

_Css kleuren niet goed?_<br>
Andere studievereniging uitzoeken.

_Mag ik dit?_<br>
Ja alles mag en alles kan (als het maar leesbaar blijft voor mensen die net beginnen met JS).

_Kan het stuk?_<br>
Gewoon commits maken en pushen.
Werkt het op dev? dan kan het naar de master.

_Wat moet er komen als inhoud?_<br>
Verzin iets of rip de oude teksten als ze nog relevant zijn.