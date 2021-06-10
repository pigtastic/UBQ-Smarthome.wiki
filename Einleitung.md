# Aufgabenstellung

Im Rahmen des Moduls Ubiquitous/Pervasive Computing welches von Professor Knauth im WS20/21 gehalten wurde, sollten die Studierenden die Vorlesungsinhalte anhand eines persönlichen praktischen Projekts vertiefen und anwenden.  

Für die Durchführung des Projekts fanden wir uns in Kleingruppen zusammen. Unsere Gruppe setzte sich zusammen aus Marvin Klein und Marcel Henning (Informatik) und Leia Lederer (Wirtschaftsinformatik). Jede Gruppe konnte daraufhin ein für sie passendes und interessantes Thema aussuchen.  

Das von uns gewählte Thema konzentrierte sich darauf, dass wir eine Smarthome-Plattform schaffen wollten, die selbst unerfahrenen Usern den Umgang mit verschiedensten smarten Endgeräten und deren Verwaltung unkompliziert und intuitiv bereitstellt. 

Wir entschieden uns dazu, unser Projekt "Gaia" zu nennen, da Gaia die erste griechische Göttin war, die aus dem Chaos hervorgegangen ist. Durch dieses Bild einer allumfassenden Instanz wurde unser Ziel, diverse Smart Home Geräte auf einer einzigen Plattform gebündelt verwalten zu können, zum Ausdruck gebracht. 

Die grundlegendsten Pfeiler unserer Systemarchitektur stellten hierbei Client, Datenmodell, Embedded Server und Backend Server dar.  

Unsere Funktionalitäten wurden während des Projekts mithilfe von Shellys getestet

**TODO** blablabl online machen wir dies und das mit dem dingens und dann schicken wir Daten oder so und ja. 

**TODO** ESP8266 mit Custom Firmware (selbst geschrieben) und verbundenem Tempsensor

// Außerdem Raspberry Pi mit einem angebauten Temperatursensor (?)  

Die Daten speichern und verwalten wir mit einer MongoDB. 

Unsere Plattform läuft über einen Apollo Server. Dieser ist für die Verarbeitung der Daten und der Anbindung zur Datenbank, sowie die Handhabung der Protokollhändler zuständig.

Dank eines Docker Images kann das die gesamte Implementierung einfach auf lokalen Geräten installiert werden.
Somit brauchen die Nutzer keine tiefgreifende Kenntnisse in der Verwaltung von Servern, um Gaia zu nutzen.
