

# Layout
## Document Flow
Der Document Flow ist die Anordnung der Seitenelemente, wie sie durch die Positionierungsanweisungen und die Reihenfolge der HTML-Anweisungen definiert ist, d. h. wie die verschiedenen Elemente den Platz einnehmen und sich umeinander anordnen. Ohne CSS Anweisungen orientiert sich der Document Flow an der Textausrichtung (Westeuropäisch von links nach rechts und oben nach unten). 

Beispiel Document Flow und Textausrichtung
```css
body{
    /*writing-mode: vertical-lr; Testweise Kommentare entfernen*/
}
p{
    border:1px solid salmon;
}

```
```html
<p>
        Absatz 1
</p>
<p>
        Absatz 2
</p>
<p>
        Absatz 3
</p>

```
## Document Flow Westeuropäisch, `writing-mode: horizontal-tb;`
Ob die Elemente unter- oder nebeneinander stehen, hängt von zwei Aspekten ab.
* display Property
* verfügbarer Platz

Probier mal im Beispiel oben, die `width` von `p` auf 40% zu setzen. Theoretisch sollten zwei Elemente nebeneinander Platz haben, aber was beobachtest du? 
Dann ergänze mal das HTML mit `span` Tags, z.Bsp.: `<span>Ich bin hervorgehoben</span>`, gib den `span` Tags auch einen border per CSS, damit du sie siehst. Was beobachtest du nun?

## Unterschied Block Level Elemente und Inline Elemente
Standardmässig hat jedes HTML Element einen Default Wert für die `display` Property, `block` oder `inline`. <br/>
Das Element `p` ist ein Block-Level Element, d.h. sein default Wert ist `block`.<br/> Das Element `span` ist ein Inline-Level Element, d.h. sein default Wert ist `inline`.<br/>
Ein Block-Level-Element beginnt immer in einer neuen Zeile, und die Browser fügen vor und nach dem Element automatisch etwas Platz (einen Rand) hinzu.<br/>
Ein Block-Level-Element nimmt immer die gesamte verfügbare Breite ein (es erstreckt sich nach links und rechts so weit wie möglich).<br/><br/>

Ein Inline-Element beginnt nicht in einer neuen Zeile.
Ein Inline-Element nimmt nur so viel Breite wie nötig in Anspruch.<br/>

@Todo: Studiert <a href="https://www.w3schools.com/html/html_blocks.asp" target="_blank">diese Seite auf w3c</a> und verschafft euch einen Überblick über einige Block-Level und Inline-Level Elemente.



## Box Modell
Gilt für alle Block-Elemente mit der Property `display:block`. 
```css 
div {
  background-color: lightgrey;
  width: 300px;
  border: 15px solid green;
  padding: 50px;
  margin: 20px;
}

```
* padding, border und margin werden zur Breite des Contents (width) hinzu addiert
* padding wird in der Farbe des Backgrounds angezeigt
* margin gibt Abstand zu anderen Elementen

https://www.w3schools.com/css/tryit.asp?filename=trycss_boxmodel <br/>
<img src="images/boxmodel.png" alt="Box Model">

@Todo: Versuche einmal, einem Inline-Level Element eine `width`, `margin`, `padding` zu geben. Was beobachtest du?

*** 
## Möglichkeiten den Document Flow zu ändern 

Wir schauen heute an:
* display property verändern

* position property verändern

### display property verändern 
Beispiel: Erstelle zur Übung eine Navigation auf einer separaten Seite und kreiere drei Links zu Seiten (Sprint1). Das `li` Element ist per default Block-Level. Überschreibe das default Verhalten durch die CSS Anweisung `display:inline`. 

```html
<ul>
    <li><a href="agenda.html">Card Layout Agenda</a></li>
    <li><a href="beitrag.html">Beitrag Coding Pictures</a></li>
    <li><a href="resources.html">Ressourcen</a></li>
</ul>
```
Neben `block` und `inline` gibt es auch `inline-block` und `table`. 
Seit mehr als 10 Jahren gibt es zwei neue Layout Konzepte, Flexbox und Grid. Wir schauen sie später detailliert an. Hier eine erste einfache Anwendung. <br/>

`display:flex` wird dem Parent zugewiesen! Im Unterschied zu `display:inline` und `display:block` betrifft die Anweisung nicht das Verhalten des Elements selber, sondern das Verhalten der direkten Kinder! Probiere im obigen Beispiel die Anweisung `display:flex` dem Parent Element `<ul>` zuzuweisen. Die CSS `display` Anweisungen für das `<li>` Element kannst du löschen oder auskommentieren. 
Was passiert nun? Wie unterscheidet sich das Layoutverhalten von der Version vorher?



*** 


## Hands-On
* Card Layout aus Magazin mit Flex bauen 
* Seite mit Navigation bauen 
* Look and Feel passend zum Magazin