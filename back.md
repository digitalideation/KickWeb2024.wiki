# Erste Steps Positionierung/Layout 
(wir kommen später viel detaillierter darauf zurück!!)<br/>

Ein Element im Viewport zentrieren:
```css
body{
  display:flex;
  min-height:100vh;
  justify-content: center; 
  align-items:center;
}
```

Rechts unten:
```css
body{
  display:flex;
  min-height:100vh;
  justify-content: end;
  align-items:end;
}
```

***

# Bilder über `img` tag einbinden 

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

# Bilder über `background` tag einbinden 

```html
<style>
body {
  background-image: url('img_girl.jpg');
}
</style>
```

* Mehrere Backgrounds übereinander legen https://css-tricks.com/chaining-multiple-blend-modes/

# Bilder für Web aufbereiten
Gebräuchliche 'alte' Bildformate: <br/>
|Dateiendung|Beschreibung | 
--- | --- | 
.gif| für flächige Graphiken und Animationen - kein Transparenzkanal | 
.jpeg, .jpg| verlustbehaftete Komprimierung von Bildern (derzeit das beliebteste Format), keine Animationen, keine Transparenz. | 
.png| PNG ist JPEG vorzuziehen, wenn es um eine genauere Reproduktion von Quellbildern geht oder wenn Transparenz erforderlich ist. | 

Neue Bildformate: <br/>
|Dateiendung|Beschreibung | 
--- | --- | 
.apng | Gute Wahl für verlustfreie Animationen (GIF ist weniger performant). Online aus .png Sequenzen herstellen: https://ezgif.com/apng-maker | 
.avif | Eine gute Wahl sowohl für Bilder als auch für animierte Bilder aufgrund der hohen Leistung und des lizenzfreien Bildformats. Es bietet eine viel bessere Komprimierung als PNG oder JPEG und unterstützt höhere Farbtiefen, animierte Rahmen, Transparenz usw. Beachten Sie, dass Sie bei der Verwendung von AVIF Fallbacks zu Formaten mit besserer Browserunterstützung einbauen sollten: Online, https://avif.io/ |
.svg | Vektorbildformat; ideal für Elemente der Benutzeroberfläche, Icons, Diagramme usw., die in verschiedenen Größen genau gezeichnet werden müssen. | 
.webp | Hervorragende Wahl sowohl für Bilder als auch für animierte Bilder. WebP bietet eine viel bessere Komprimierung als PNG oder JPEG mit Unterstützung für höhere Farbtiefen, animierte Rahmen, Transparenz usw. AVIF bietet eine etwas bessere Komprimierung, wird aber in Browsern nicht ganz so gut unterstützt und bietet keine Unterstützung für progressives Rendering.| 

Die Bildaufbereitung ist oft ein Trade-Off zwischen Kompression und Qualität. Die Dateien sollen so klein wie möglich sein, da oft mehrere Bilder in einem Request geladen werden. 
Developer Tools -> Network zeigt die aktuelle Zeit an, die benötigt wird, eine Ressource zu laden.

