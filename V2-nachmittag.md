## position property verändern
Selbststudium Lesen: <br/> 
https://developer.mozilla.org/en-US/docs/Web/CSS/position <br/> 
Baut euch ein Beispiel mit allen Werten:
* Welche Werte gibt es?
* Was ist der Default Wert?
* Was bewirkt der Wert `relative`?
* Was bewirkt der Wert `absolute`?
* Was bewirkt der Wert `fixed`?
* Was ist der Unterschied zwischen `fixed` und `relative`?

Use Case 1: Text Legende auf das Bild legen: https://www.w3schools.com/css/css_positioning.asp (zuunterst) <br/>

Use Case 2: Navigation fixieren: https://www.w3schools.com/howto/howto_css_fixed_menu.asp 
(Ihr findet im Beispiel die CSS Anweisung `float:left` für `.navbar a` -- ändert das auf `display:flex` für `.navbar`)

*** 
## Hands-On
Use Case 1: Ein Beispiel bauen, gibt es in deinem ausgewählten Magazin ein Beispiel (Text über Bild), das du nachbauen kannst? <br/>
Use Case 2: Baue eine Navigation in deine Seite ein und fixiere sie.

Allenfalls in diesem Zusammenhang zur Ergänzung interessant:
### CSS Filter, Blend Modes
CSS Filter:<br/>
https://developer.mozilla.org/en-US/docs/Web/CSS/Filter_Effects <br/><br/>


CSS Blend Modes: <br/>
https://developer.mozilla.org/en-US/docs/Web/CSS/mix-blend-mode<br/>
Der Blend Mode bestimmt, wie sich das Element in Bezug zum Hintergrund verändert. <br/>

https://cssduotone.com/

# HTML File Pfade (Adressierung)
## Zweck
Websiten sind modular aufgebaut. Im Unterschied zu einem Word File, bei dem alle Ressourcen wie Bilder in ein Dokument eingebunden werden, kann eine Seite Elemente enthalten, die in anderen Ordnern oder gar anderen Server liegen. Dafür brauchen wir die Adressierung, damit der Browser weiss, was wo liegt und zusammengefügt werden soll. <br/>

Ein Dateipfad beschreibt den Speicherort einer Datei in der Ordnerstruktur einer Website. Dateipfade werden verwendet, wenn auf externe Dateien verlinkt wird, wie z.B.:
* Web-Seiten
* Bilder
* Stilvorlagen
* JavaScripts
* Fonts

* https://ida2021-staging.netlify.app/sira_trinkler/def/04-assetseinbinden

Drei Beispiel von Anwendungen, bei denen ihr mit Pfaden zu tun hattet:
```html
<link rel="stylesheet" href="style.css"> <!-- Pfad im href (Hypertext Reference) Attribut -->

<img src="bildname.jpg" alt="eine alternative Beschreibung des Bildes"> <!-- Pfad im src (Source) Attribut -->

<style>
@font-face {
    font-family: "Open Sans";
    src: url("/fonts/OpenSans-Regular-webfont.woff2") format("woff2"); /*Pfad im url (Unified Resource Locator Attribut) */
}
</style>
```
## Absolute und Relative Pfade
Ein absoluter Dateipfad ist die vollständige URL zu einer Datei, diese Art von Pfad wird benutzt, wenn die andere Datei auf einem anderen Server oder einer anderen Domain liegt.

```html
<a href="https://www.w3schools.com/">Visit W3Schools.com!</a>
```
Bei relativen File Paths bildet sich der Pfad aus dem hierarchischen Bezug der Datei, in der der Link liegt, zur Datei, die eingebunden wird. Ihr denkt immer von der Datei aus, in der der Link liegt. 



```html
<img src="picture.jpg"> <!--The "picture.jpg" file is located in the same folder as the current page -->
<img src="images/picture.jpg"> <!-- The "picture.jpg" file is located in the images folder in the current folder -->
<img src="../picture.jpg"> <!--The "picture.jpg" file is located in the folder one level up from the current folder -->
```

Eine architektonische Vorstellung kann helfen: Stell dir die relative Adressierung wie Angaben in einem Gebäude vor.
Alle Gegenstände, die im selben Zimmer liegen, kannst du direkt adressieren. Um aus einem Zimmer rauszugehen, musst du erst zur Tür raus. Dies ist die Analogie, um aus einem Ordner rauszukommen:

```html
<img src="../picture.jpg">
```

Willst du in ein anderes Zimmer rein und dort etwas holen, gibt du den Namen des Zimmers an. Dies ist die Analogie, um in einen Ordner einzusteigen. Du musst aber bereits auf dem Gang (auf derselben Ebene, wie das Zimmer) sein:

```html
<img src="images/picture.jpg">
```