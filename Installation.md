Um das gesamte Projekt zu starten muss in das [Starter-Verzeichniss](https://github.com/pigtastic/UBQ-Smarthome/tree/main/starter) gewechselt, der Ordner für das passende Betriebssystem ausgewählt, das passende Skript ausgeführt werden. Aktuell unterstützen die Skripte die Installation auf Linux sowie im speziellen für den Raspberry Pi.
<br><br> Das Skript für den Raspberry Pi sieht wie folgt aus:
```bash

#!/bin/sh
[...]
echo 'Start...\n'

# Get Docker Images
echo 'Pull docker images\n'
docker pull pigtastic/gaia-ui
docker pull pigtastic/gaia-server
docker pull andresvidal/rpi3-mongodb3

# Start Containers
echo '\nStart-up\n'
docker compose up --detach

echo '\n FINISH'
```

Die Gaia-Images werden von Dockerhub geladen, zudem wird ein Image von MongoDB passend für den Raspberry Pi gepullt. <br> Als nächstes wird mit ```docker compose up --detach``` der Verbund aus Container gebaut und im Hintergrund gestartet.


Die docker-compose.yaml Datei sieht wie folgt aus:
```yml

version: '3'

services:
  userinterface:
    image: pigtastic/gaia-ui:latest
    restart: always
    ports:
      - "80:80"
    networks:
      - gaia-network

  server:
    image: pigtastic/gaia-server:latest
    restart: always
    ports:
      - "4000:4000"
    networks:
      - gaia-network

  mongodb:
    image: andresvidal/rpi3-mongodb3:latest
    restart: always
    ports:
      - "4001:27017"
    networks:
      - gaia-network

networks:
  gaia-network:
```

Das Compose File definiert wie die einzelnen Images miteinander "verschnürt" werden. Um gegenseitig auf die offenen Ports zugreifen zu können werden alle Services einem gemeinsamen Netzwerk zugewiesen. Die Tags ```ports``` verknüpfen die Ports der Container mit den Ports des lokalen Geräts, damit die Client Website aufgerufen werden kann. Der Server sowie die Datenbank müssen ihre Ports nicht veröffentlichen. Um besser am Produkt entwickeln zu können ist dies aber dennoch der Fall.<br> Die folgende Abbildung zeigt die Terminal-Ausgaben während der Installation.

[[images/terminal_script.jpg]]


Anschließend läuft das gesamte Produkt im Hintergrund und kann z.B. über die Docker Desktop App überwacht und gesteuert werden.
Hier ist es auch möglich über das Terminal auf dem jeweiligen Container Befehle auszuführen oder einfach nur Log-Meldungen einzusehen.
Die folgende Abbildung zeigt das fertige Produkt.

[[images/docker_desktop.jpg]]