**TODO Leia**

*Folgende nice to haves gemacht:* App, Geräte in Gruppen einordnen

*Folgende hatten wir uns noch gewünscht:* Webservice (?), Alexa Integration, Benutzerübersicht


***

Im Rahmen der Findungsphase hatten wir uns viele Gedanken gemacht, was unsere Plattform können soll. Bei einem Blick auf unsere Projektplanung lässt sich sagen, dass wir unsere Idee wie gewünscht umsetzen konnten. Wir wollten Gaia entwickeln, da nicht alle smarten Endgeräte mit jeder Plattform kompatibel sind und uns das in der Vergangenheit bereits mehrmals vor Probleme gestellt hat. Darüber hinaus haben sich auch während der Entwicklung neue Ideen für Features ergeben, welche wir ebenfalls implementiert haben. Es gab jedoch leider auch Features die wir uns zwar im Vorneherein gewünscht haben, allerdings hat die Zeit nicht mehr gereicht oder es war doch mit aufwändigeren Workarounds verbunden, diese Features umzusetzen.

# Unsere Funktionalitäten

## Basis

### Webapplikation + App
### Geräte hinzufügen
### Licht ein/aus

### Automatisches Einpflegen von MQTT Geräten (?)
### Datenbank/Server Zeug auch erwähnen?
-> Systemarchitektur? oder Referenz?


## Dashboard

[[images/dashboard.png]]

### Individuell anpassbares Dashboard

Unser Dashboard ist durch den Nutzer individuell anpassbar. Hier können je nach Belieben Widgets platziert werden. Wie viele Widgets von welcher Art angelegt werden sollen spielt keine Rolle. Der Kreativität sind keine Grenzen gesetzt. In unserem Beispiel (siehe Screenshot) haben wir von jedem unserer implementierten Widgets eins platziert. Von den Lichtwidgets haben wir sogar direkt drei Stück auf dem Dashboard platziert, um alle verfügbaren, steuerbaren Lichter bedienen zu können.

### Widgets

Eine unserer Funktionalitäten stellen die Widgets dar. Sie sind kleine Elemente, welche individuell auf dem Dashboard platziert werden können. Mit ihnen kann man die Endgeräte ansteuern und somit beispielsweise häufig genutzte Lichter ganz bequem und schnell sichtbar auf dem Dashboard anzeigen lassen. Der Anordnung der Widgets und der Häufigkeit und Art sind keine Grenzen gesetzt. Momentan bietet Gaia folgende drei Widgets an:

#### Temperatur

Unser Temperaturwidget zeigt die aktuelle, lokale Temperatur an. Dabei werden sowohl der festgelegte Name, als auch die aktuelle Temperatur und in welcher Einheit gemessen wurde, dargestellt. In unserem Beispiel befindet sich der Temperatursensor in einem Wohnzimmer, er kann jedoch auch beispielsweise zur Messung der Außentemperatur genutzt werden. 

#### Wetter

Bei unserem Wetterwidget kann man sich das Wetter einer spezifischen Stadt anzeigen lassen. Es gibt sowohl die gewählte Stadt, als auch die Temperatur, die gefühlte Temperatur, die maximale und minimale Temperatur und die Luftfeuchtigkeit an. Die aktuellen Wetterdaten beziehen wir mithilfe einer API von [openweathermap.org](openweathermap.org). 

#### Licht

Mithilfe unseres Lichtwidgets kann man das angebundene Licht ein- und ausschalten. Es zeigt den Namen des hinterlegten Lichts und den Status, ob das Licht im Moment ein- oder ausgeschalten ist, an.

## Kategorien

[[images/categories.png]]

## Gruppen

[[images/groups.png]]

## Settingspage

[[images/settings.png]]



