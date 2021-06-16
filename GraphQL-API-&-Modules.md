![](images/graphql.png)

GraphQL ist eine relativ neue Abfragesprache aus dem Hause Facebook. Mit ihr können Daten in API ausgelesen und manipuliert werden. Seit GraphQL 2015 OpenSource wurde, wird sie immer beliebter.

GraphQL ist besonders schlank und einfach ins Frontend einzubinden, weswegen wir uns dazu entschieden haben, damit zu arbeiten.

Es können mit dieser Query Sprache im Vergleich zu REST präzisere anfragen an eine API gestellt werden. Der Payload der Anfrage enthält dabei explizit nur die geforderten Daten. Das ist Ressourcen schonender, gerade auch im Hinblick auf mobile Datennutzung. In diesem Bereich ist es besonders wichtig die Übertragungsgröße der Daten möglichst gering zu halten.

Ein weiterer Vorteil der expliziten Datenanfrage ist die reduzierte Anzahl an Datenbank abfragen. Bei REST kann es sein, dass bei einer Anfrage mehrere Queries an eine Datenbank getätigt werden, obwohl nur ein Teil der Daten überhaupt benötigt wird. Durch die Reduktion dieser Anfragen wird die Auslastung der Datenbank verringert und eine bessere und schnellere Performance erzielt.


Mit GraphQL können auch Anfragen an mehrere Ressourcen gleichzeitig senden, wohingegen bei REST mehrere Anfragen an verschiedene Endpunkte nötig sind. Das funktioniert deshalb, da GraphQL nicht in Endpunkten sondern in Typen organisiert ist. Durch die Types wird sichergestellt, das Clients nur nach Daten fragen, die bereitgestellt werden. Falls diese nicht zur Verfügung stehen, werden hilfreiche Fehler zurückgegeben.

Die gesamten Typen werden in einem Schema definiert. Dort werden auch die möglichen Queries und Mutations hinterlegt. Das Schema in Verbindung mit Resolvern und Providern bilden Module. Alle Module werden beim anlegen des Servers zu einer Applikation zusammengebaut.

Resolver sind für die Population von Daten zuständig. Für jedes Feld im Schema gibt es einen Resolver, der definiert wie die Daten abgeholt und zurückgegeben werden. Kurze Rückgabereferenzen können direkt in den Resolvern übergeben werden. Dadurch greift der Resolver direkt auf das Datenbankdokument zu. Ansonsten werden die Daten mit Providern verarbeitet, welche per Dependency Injection injiziert werden können. 

Die Provider erhalten die Argumente der Queries und Mutations als Übergabeparameter und geben die Verarbeiteten Daten zurück.
Das kann ein Einfügen oder eine Abfrage aus der Datenbank sein. Es ist aber auch eine direkte Berechnung oder ähnliches möglich.
Auch können Anfragen an andere Schnittstellen (Middleware) weitergeleitet werden.



