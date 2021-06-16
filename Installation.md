### Vorraussetzungen
Es wird eine aktuelle Docker Installation sowie ```docker-compose``` > 1.28.0 benötigt.

### Ablauf
Um das gesamte Projekt zu starten, muss in das [Starter-Verzeichniss](https://github.com/pigtastic/UBQ-Smarthome/tree/main/starter) gewechselt und das passende Skript ausgeführt werden. Aktuell unterstützen die Skripte die Installation auf Linux sowie im speziellen für den Raspberry Pi.
<br><br> Das Skript Pi sieht wie folgt aus:
```bash
#!/bin/sh
echo 'Start...\n'
[...]
# Get Docker Images
echo 'Pull docker images\n'
docker pull pigtastic/gaia-ui
docker pull pigtastic/gaia-server
docker pull andresvidal/rpi3-mongodb3

echor "Create mongodb directory"
 mkdir -p ~/mongo/data

# Start Containers
echo '\nStart-up\n'
docker-compose -p gaia-home --profile pi up --detach

echo '\n FINISH'
```

Die Gaia-Images werden von Dockerhub geladen, zudem wird ein Image von MongoDB passend für den Raspberry Pi gepullt. <br> Als nächstes wird mit ```docker-compose -p gaia-home --profile pi up --detach``` der Verbund aus Container gebaut und im Hintergrund gestartet.
Über die Option ```--profile``` werden die korrekten Services für den Raspberry Pi genutzt. Als Optionen stehen "pi" oder "linux" zur Wahl.
Da wir das docker-compose.yaml mit einem Profil nutzen, können wir mit einer Datei alle Betriebssystem abdecken. Sofern in Zukunft weitere Betriebssysteme unterstützt werden, kann die Datei entsprechend erweitert werden.


Die docker-compose.yaml Datei sieht wie folgt aus:
```yml

version: '3'

services:
  userinterface:
    image: pigtastic/gaia-ui:latest
    container_name: gaia-ui
    restart: always
    ports:
      - "4200:80"
    networks:
      - gaia-network

  server:
    image: pigtastic/gaia-server:latest
    container_name: gaia-server
    restart: always
    ports:
      - "4000:4000"
      - "1883:1883"
    networks:
      - gaia-network

  mongodb:
    image: mongo:latest
    profiles: [ "linux" ]
    container_name: gaia-db
    restart: always
    ports:
      - "4001:27017"
    volumes:
      - ~/mongo/data:/data/db
    networks:
      - gaia-network

  mongodb-pi:
    image: andresvidal/rpi3-mongodb3:latest
    profiles: [ "pi" ]
    restart: always
    ports:
      - "4001:27017"
    volumes:
      - ~/mongo/data:/data/db
    networks:
      - gaia-network

networks:
  gaia-network:
    name: gaia-network
```

Das Compose File definiert wie die einzelnen Images miteinander "verschnürt" werden. Um gegenseitig auf die offenen Ports zugreifen zu können werden alle Services einem gemeinsamen Netzwerk zugewiesen. Die Tags ```ports``` verknüpfen die Ports der Container mit den Ports des lokalen Geräts, damit die Client Website aufgerufen werden kann. Der Server sowie die Datenbank müssen ihre Ports nicht veröffentlichen. Um besser am Produkt entwickeln zu können ist dies aber dennoch der Fall.<br> Die folgende Abbildung zeigt die Terminal-Ausgaben während der Installation.

![](images/terminal_script.jpg)

Anschließend läuft das gesamte Produkt im Hintergrund und kann z.B. über die Docker Desktop App überwacht und gesteuert werden.
Hier ist es auch möglich über das Terminal auf dem jeweiligen Container Befehle auszuführen oder einfach nur Log-Meldungen einzusehen.
Die folgende Abbildung zeigt das fertige Produkt.

![](images/docker_desktop.jpg)