Um das gesamte Projekt zu starten muss nur das [Starter-Projekt](https://github.com/pigtastic/gaia-starter) geklont werden und das entsprechende Skript ausgeführt werden. Das Skript für den Raspberry Pi sieht wie folgt aus:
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

Die Images werden von Dockerhub gezogen, zudem wird ein Image von MongoDB passend für den Raspberry Pi gepullt. <br> Als nächstes wird mit ```docker compose up --detach``` der Verbund aus Anwendungen als Container gebaut und gestartet.


Die docker-compose.yaml Datei sieht wie folgt aus:
```yml

version: '3'

services:
  userinterface:
    image: pigtastic/gaia-ui:latest
    restart: always
    ports:
      - "4200:80"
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

Das Compose File definiert wie die einzelnen Images miteinander "verschnürt" werden. Um gegenseitig auf die offenen Ports zugreifen zu können werden alle Services einem gemeinsamen Netzwerk zugewiesen. Die Tags ```ports``` verknüpfen die Ports der Container mit den Ports des lokalen Geräts.
