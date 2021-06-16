## Designfindung

Uns war von Anfang an klar, dass wir unser Design schlicht und übersichtlich halten wollen.
Nachdem wir eine Weile über das Design diskutiert hatten, konnten wir unsere Vorstellungen in einem ersten Mockup festhalten:

![](images/mockup-lightpage.png)

Da wir unsere Plattform zunächst an der Steuerung von Lichtern getestet hatten, war unser Mockup sehr auf das Thema "Licht" ausgerichtet.

## Elemente

Bei einem Blick auf das Mockup werden die verschiedenen Elemente, auf die wir Wert gelegt haben, deutlich:

### Obere Leiste
 Die obere Leiste sollte alltägliche Informationen wie die Uhrzeit oder auch das Datum auf einen Blick liefern.
### Gruppen-Menü
Mit dem Gruppen-Menü (linkes Seitenmenü) wollten wir die Möglichkeit anbieten, selbst erstellte Gruppen von Geräten auf einen Blick zu sehen. Uns war es wichtig, dass die User die Möglichkeit haben, Gaia nach ihren persönlichen Bedürfnissen zu gestalten und zu ordnen.

### Content
Auf unserer großen Content-Page sollten die User genügend Platz haben, um die gewünschten Inhalte anzeigen zu lassen. In unseren Überlegungen sollten dort die Widgets wie z.B. ein Widget um Lichter zu steuern, ihren Platz finden.
#### Widgets: 
Wir wollten verschiedene Widgets anbieten. Diese sollten individuell auf der Content-Page zusammengestellt werden können. In unseren ersten Überlegungen setzten wir vor allem auf Lichtwidgets den Fokus.
### Untere Navigationsleiste
Die untere Navigationsleiste sollte aus zwei wesentlichen Elementen bestehen:
1. **Hinzufügen-Button:**
Bei unserer Designfindung wollten wir einen großen Button in der Mitte der Steuerelemente einbauen. Seine Funktion sollte darin bestehen, dass man Geräte einfach und schnell einfügen kann.
2. **Steuerelemente:**
Über unsere Steuerelemente sollte man einfach zwischen den verschiedenen Gruppierungen der Endgeräte wechseln können. So kann sich der User beispielsweise alle Geräte in seiner Gruppe "Licht" anzeigen lassen.

## Settingspage

![](images/mockup-settingspage.png)

Bei der Settingspage war es uns wichtig, dass der Nutzer die wichtigsten Einstellungen auf einen Blick hat. Bei der Eingabe der Server-Adresse war es uns zudem wichtig, dass der User keine versehentlichen Änderungen vornehmen kann. Daher haben wir einen zusätzlichen Editier-Button eingeplant. Änderungen an dem Textfeld können also nur vorgenommen werden, wenn der Editier-Button geklickt wurde.

Des Weiteren fanden wir die Idee, verschiedene Themes anzubieten, schön. Somit sollte die Möglichkeit gegeben sein, die Gaia-App individuell einzurichten.

Außerdem planten wir ebenfalls die Möglichkeit, die gewünschte Sprache einzustellen.


## Umsetzung

### Angular Material

Um unsere Webapplikation unseren Wünschen gemäß zu gestalten, haben wir uns von Angular Material Gebrauch gemacht.
Wir haben viele Module verwendet, welche durch Angular Material bereitgestellt wurden:

- **MatButton**: bietet die Möglichkeit, vielfältig anpassbare Buttons in die UI einzubringen.
- **MatDividerModule**: stellt Teiler zur Verfügung, um die UI übersichtlicher zu gestalten.
- **MatIconModule**: haben wir genutzt, um unsere Applikation mit simplen Symbolen zu verschönern.
- **MatSliderModule**: stellt Drag-and-Drop-Slider zur Verfügung. Diese haben wir vor allem bei unserem Lichtwidget benutzt, um eine Möglichkeit, das Licht zu dimmen, anzubieten.
- **MatSlideToggleModule**: stellt einen simplen Schalter bereit, welchen wir für das an-/ausschalten der Lichter eingebaut haben.
- **MatSidenavModule**: wurde von uns genutzt, um unsere seitliche Navigationsleiste abzugrenzen und zu implementieren.
- **MatCardModule**: bietet die Möglichkeit, kleine "Kärtchen" darzustellen. Diese können mit dem gewünschten Inhalt gefüllt und nach Belieben angezeigt werden. Sie sollten für die Realisierung der Widgets verwendet werden. 
- **MatInputModule**: liefert Eingabe-Textfelder. Wurden von uns unter anderem für die Eingabemöglichkeit der Serveradresse genutzt.
- **MatSelectModule**: bringt die Möglichkeit mit sich, ein Auswahlmenü einzubauen. War für uns für die Realisierung der Sprachauswahl in unserem Settingsmenu von Nutzen.

Angular Material bot uns durch die Vielzahl an Modulen eine große Auswahl, um die Vorstellungen unseres Designs umzusetzen. Daher fanden wir es für unser Projekt sehr hilfreich und sehr angenehm damit zu arbeiten. Dies wurde auch durch die [Seite von Angular Material](https://material.angular.io/) unterstützt, da man mit den verschiedenen Designs rumprobieren kann und den Code anschließend bequem zur Verfügung gestellt bekommt.

### Flex-Layout

Das Angular FlexLayoutModule haben wir zur Anordnung unserer Elemente genutzt. Somit konnten wir nicht nur den Abstand zu den Rändern oder auch die Ausrichtung der Elemente festlegen, sondern auch entscheiden wie breit und hoch unser Element sein sollte und ob es sich an eine Veränderung der Fenstergröße anpasst.

