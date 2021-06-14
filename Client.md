---
Bereits im Frontend ist es wichtig, die Struktur des Projekts möglichst klar und einfach zu halten. Da das gesamte Projekt auf eine gute Skalierbarkeit abzielt, ist es wichtig, das auch der Client auf diese Änderungen schnell und einfach angepasst werden kann. Die Komponenten bezogene Architektur von Angular bietet daher wesentliche Vorteile für das Projekt.

Für einen Client mit dem Angular Framework, sind die Komponenten die wichtigsten Bausteine. Bei Gaia sind diese für das Anzeigen und interagieren mit der UI zuständig. Hier werden User Events verarbeitet und es erfolgt ein unidirektionaler von den Parent zu den Child Komponenten.

Die Komponenten sind über das Child-Parent Prinzip verbunden, das bedeutet im Parent werden über @Output Daten and das Child weitergeben, welches über @Input die Daten annimmt. Möchte das Child Daten verteilen, werden Events gestartet, auf die jede Komponente, also auch der Parent, reagieren kann.