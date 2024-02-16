# Folderstruktur
Beachte: ein Web Server liefert immer die index.html (oder index.php) Seite, die im Folder liegt aus, wenn die URL auf den Folder zeigt.
Wenn eure Files auf dieser Domain liegen: <br/>
https://meineerstewebsite.com <br/>
Dann wird der Server die `index.html` Seite zurückliefern, die zuoberst liegt.<br/><br/>

Euer Projekt wird zum Beispiel so aussehen:

```

www_project Stand Sprint 2
│   index.html (diese Seite wird bei einem Request auf die Domain ausgeliefert)
└───pages
│   │   page1.html
│   │   page2.html
└───css
│   │   main.css
│   │   font.woff2
│
└─── images
│   │   img1.jpg
│   │   img2.jpg
│   ...
│   
└───sprint1 (sprint 1 in einem subfolder)
│   │   index.html
│   └───pages
│   │   │   page1.html
│   │   │   page2.html
│   └───css
│   │   │   main.css
│   │   │   font.woff2
│   │
│   └─── images
│   │   │   img1.jpg
│   │   │   img2.jpg
│   │   ...
└───PDF
│   │   page1.pdf
│   │   ...
```

Das bedeutet, die `index.html` zuoberst im directory sollte auf alles verlinken. Auf die pages und auch auf die Sprints. Sprint 1 und 2 können ihre eigenen `index.html` Seiten beinhalten, die wieder auf die pages der alten Abgabe verlinken. 

```
www_project Stand Sprint 3
│   index.html (diese Seite wird angezeigt, von hier wird alles verlinkt)
└───pages
│   │   page1.html
│   │   page2.html
└───css
│   │   main.css
│   │   font.woff2
│
└─── images
│   │   img1.jpg
│   │   img2.jpg
│   ...
│   
└───sprint1 (sprint 1 in einem subfolder)
│   │   index.html
│   └───pages
│   │   │   page1.html
│   │   │   page2.html
│   └───css
│   │   │   main.css
│   │   │   font.woff2
│   │
│   └─── images
│   │   │   img1.jpg
│   │   │   img2.jpg
│   │   ...
└───sprint2 (sprint 2 in einem subfolder)
│   │   index.html
│   └───pages
│   │   │   page1.html
│   │   │   page2.html
│   └───css
│   │   │   main.css
│   │   │   font.woff2
│   │
│   └─── images
│   │   │   img1.jpg
│   │   │   img2.jpg
│   │   ...
└───PDF
│   │   page1.pdf
│   │   ...

=============================

resources
│   
└───praesentationen
│   │   ...
└───entwurf
│   │   ...
└───bilderhighres
│   │   ...
```

Beachtet, dass Design Ressourcen, schwere Layout Files, hochaufgelöste Bilder oder Fonts, die ihr nicht braucht, nicht auf den Webserver geladen werden. 
Ihr könnt dafür einen separaten Order `resources` anlegen und die Ressourcen dorthin verschieben. 

## Auftrag 

Projekt aufräumen und alles sauber verlinken. Links testen.