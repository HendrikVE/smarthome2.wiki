## Vorbereitung
* Es muss Grafana mit einer Persistenz, z.B. Influx eingerichtet sein

## Sensoren persistieren
Die Nodes müssen in der `/etc/openhab2/persistence/influxdb.persist` eingetragen werden.

## Grafana Alerting einrichten
Nach dem Einloggen in Grafana kann man unter "Alert -> Notification Channel" einen Benachrichtigungskanal einrichten. Grafana bietet zahlreiche Varianten an und man kann den Kanal nach belieben aussuchen oder mehrere erstellen.

## Grafana Dashboard erstellen
Ein Dashboard in Grafana muss eingerichtet werden, indem die Nodes angezeigt werden. Nach der Einrichtung eines Dashboards, kann man in Grafana einen "Alert" hinzufügen. Hier muss man das Zeitintervall einstellen, indem keine Daten hinkommen. Dies sollte in dem selben Zeitintervall sein, wie der Health Check von den Nodes

