Das Herzstück unserer Anwendung ist der Server. Das Ziel war es die Architektur so zu gestalten, das zukünftige Weiterentwicklungen einfach integriert werden können ohne die Basis verändern zu müssen.

Hierbei setzen wir auf die Graph-QL Module Bibliothek. Aktuell gibt es die zwei Module ```Device```und ```Group```.
In einem Modul wird das Schema, die Revolver sowie ein Provider für die Datenbankanbindung definiert.
Der Provider wird an den benötigten Stelle via ```Dependancy Injection``` injiziert.
**DI erklären**

### Automatisiertes Anlegen von Geräten
Tasmota veröffentlich bei der Anmeldung am Server einmalig eine Konfiguration. 
Diese enthält alle notwendigen Informationen, um das Gerät in Gaia anlegen zu können.
Im Folgende schauen wir uns eine Konfiguration genauer an. Diese ist auf die notwendigen Eigenschaften gekürzt, die wir verarbeiten.
```json
{
   "dn":"Ecklicht",
   "t":"tasmota_644419",
   "rl":[
      1,
      0,
      0,
      0,
      0,
      0,
      0,
      0
   ]
}
```

* "dn" steht für DeviceName und enthält den Namen, den das Gerät bei der Konfiguration erhalten hat.
* "t" steht für Topic. Dieses Topic ist notwendig, um genau dieses Gerät anzusprechen.
* "rl" steh für Relais. Tasmota unterstützt Geräte mit bis zu 8 integrierten Relais, die sich unabhängig voneinander schalten lassen.<br> Die Beispielhafte Konfiguration gibt an, dass nur Relais 1 aktiv ist.



### Handler Pattern
Um die 




![](images/server-uml.png)