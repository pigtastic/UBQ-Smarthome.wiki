### Projektidee
Da es mittlerweile viele verschiedene Protokolle und dazugehörige Produkte auf dem Smarthome-Markt gibt soll eine Anwendung programmiert werden, die sich leicht um neue Übertragungsprotokolle erweitern lässt und diese zu einer einheitliche Schnittstelle zusammenfasst. Zudem soll ein Userinterface geschaffen werden, über das die vorhanden Geräte anzeigt und gesteuert werden können. Es soll dem Anwender möglich sein mit minimalsten technischen Kenntnissen das Produkt einzurichten und smarte Geräte hinzufügen zu können.

### Ziel des Projekts
- MQTT als Bekanntes Protokoll für unsere Plattform
- Angular Client
- GraphQl im Backend, da minimale Daten und maximal Flexibilität

### Grober Projektentwurf

Die grundlegendsten Pfeiler unserer Systemarchitektur stellten hierbei Client, Datenmodell, Embedded Server und Backend Server dar.  

Unsere Funktionalitäten wurden während des Projekts mithilfe von Shellys getestet

**TODO Leia** blablabl online machen wir dies und das mit dem dingens und dann schicken wir Daten oder so und ja. 

**TODO Leia** ESP8266 mit Custom Firmware (selbst geschrieben) und verbundenem Tempsensor

// Außerdem Raspberry Pi mit einem angebauten Temperatursensor (?)  

Die Daten speichern und verwalten wir mit einer MongoDB. 

Unsere Plattform läuft über einen Apollo Server. Dieser ist für die Verarbeitung der Daten und der Anbindung zur Datenbank, sowie die Handhabung der Protokollhändler zuständig.

Dank eines Docker Images kann das die gesamte Implementierung einfach auf lokalen Geräten installiert werden.
Somit brauchen die Nutzer keine tiefgreifende Kenntnisse in der Verwaltung von Servern, um Gaia zu nutzen.
### Zeitplan
**TODO Leia** Milestones erwähnen (Sprints?) 
