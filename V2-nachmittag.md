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

Auf W3C
* https://www.w3schools.com/html/html_filepaths.asp

*** 


## Bilder über `img` tag einbinden 

```html
<img src="bildname.jpg" alt="eine alternative Beschreibung des Bildes">
```
Der `img` tag hat zwei Attribute, die angegeben werden müssen: `src` und `alt`. <br/>
`src` gibt den Pfad zum Bild an (zu Pfaden mehr im nächsten Abschnitt), `alt` eine alternative Beschreibung für Suchmaschinen, WebCrawler und die Accessiblity für sehbehinderte Menschen. <br/>
Zwei Beispiele: <br/>

Das Bild liegt nicht auf demselben Server wie die html Page:
```html
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/55/%28Orgueil%29_-_L%27%C3%89glise_Saint-Ferr%C3%A9ol_-_Voute_du_choeur.jpg/500px-%28Orgueil%29_-_L%27%C3%89glise_Saint-Ferr%C3%A9ol_-_Voute_du_choeur.jpg" alt="Orgueil - Saint Ferréol Church - Vault in trompe-l'oeil of the choir. ">
```
Das Bild liegt auf demselben Server und im selben Ordner wie die html Page:
```html
<img src="Voute_du_choeur.jpg" alt="eine alternative Beschreibung des Bildes">
```

## Bilder über `background` tag einbinden 

```html
<style>
body {
  background-image: url('img_girl.jpg');
}
</style>
```

* Mehrere Backgrounds übereinander legen https://css-tricks.com/chaining-multiple-blend-modes/

# Übersicht über Bildformate
Gebräuchliche 'alte' Bildformate: <br/>
|Dateiendung|Beschreibung | 
--- | --- | 
.gif| für flächige Graphiken und Animationen - kein Transparenzkanal. Photoshop -> Datei -> Exportieren -> für Web speichern  | 
.jpeg, .jpg| verlustbehaftete Komprimierung von Bildern (derzeit das beliebteste Format), keine Animationen, keine Transparenz. Photoshop -> Datei -> Exportieren -> für Web speichern | 
.png| PNG ist JPEG vorzuziehen, wenn es um eine genauere Reproduktion von Quellbildern geht oder wenn Transparenz erforderlich ist. Photoshop -> Datei -> Exportieren -> für Web speichern  | 

Neue Bildformate: <br/>
|Dateiendung|Beschreibung | 
--- | --- | 
.apng | Gute Wahl für verlustfreie Animationen (GIF ist weniger performant). Online aus .png Sequenzen herstellen: https://ezgif.com/apng-maker | 
.avif | Eine gute Wahl sowohl für Bilder als auch für animierte Bilder aufgrund der hohen Leistung und des lizenzfreien Bildformats. Es bietet eine viel bessere Komprimierung als PNG oder JPEG und unterstützt höhere Farbtiefen, animierte Rahmen, Transparenz usw. Beachten Sie, dass Sie bei der Verwendung von AVIF Fallbacks zu Formaten mit besserer Browserunterstützung einbauen sollten: Online, https://avif.io/ |
.svg | Vektorbildformat; ideal für Elemente der Benutzeroberfläche, Icons, Diagramme usw., die in verschiedenen Größen genau gezeichnet werden müssen. | 
.webp | Hervorragende Wahl sowohl für Bilder als auch für animierte Bilder. WebP bietet eine viel bessere Komprimierung als PNG oder JPEG mit Unterstützung für höhere Farbtiefen, animierte Rahmen, Transparenz usw. AVIF bietet eine etwas bessere Komprimierung, wird aber in Browsern nicht ganz so gut unterstützt und bietet keine Unterstützung für progressives Rendering. (Photoshop Save As) https://developers.google.com/speed/webp?hl=de| 

Die Bildaufbereitung ist oft ein Trade-Off zwischen Kompression und Qualität. Die Dateien sollen so klein wie möglich sein, da oft mehrere Bilder in einem Request geladen werden. 
Developer Tools -> Network zeigt die aktuelle Zeit an, die benötigt wird, eine Ressource zu laden.

## Special: SVG
* https://css-tricks.com/using-svg/  (Basic)
* https://www.youtube.com/watch?v=ZJSCl6XEdP8 (Videotutorial)
* https://www.smashingmagazine.com/2015/05/why-the-svg-filter-is-awesome/   (SVG Filter)
* https://yoksel.github.io/svg-filters/#/ (SVG Filter Playground)