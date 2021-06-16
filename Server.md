Das Herzstück unserer Anwendung ist der Server. Das Ziel war es die Architektur so zu gestalten, das zukünftige Weiterentwicklungen einfach integriert werden können ohne die Basis verändern zu müssen.

Hierbei setzen wir auf die Graph-QL Module Bibliothek. Aktuell gibt es die zwei Module ```Device```und ```Group```.
In einem Modul wird das Schema, die Revolver sowie ein Provider für die Datenbankanbindung definiert.
Der Provider wird an den benötigten Stelle via ```Dependancy Injection``` injiziert.
**DI erklären**


![](images/server-uml.png)