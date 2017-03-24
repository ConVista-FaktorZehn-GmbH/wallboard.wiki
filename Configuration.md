# How to configure the wallboard
Das Wallboard wird durch ein JSON file, conf/config.json konfiguriert

* title: Der Titel der im Header angezeigt wird.
* autorefresh: Zeitdauer in s zum automatischen durchscrollen aller konfigurierten Projekte
* services: Konfiguration aller benoetigten Umsysteme und Services

Das Wallboard kann flexibel in Projekte, Reihen und Spalten aufgeteilt werden.

* projects: Array von Projekten: Ein Projekte besteht aus einem Namen (title) und einem Array von Reihen (rows)
* rows: Array von Reihen: Eine Reihe besteht aus einer oder mehrerer Spalten 
* columns: Array von Spalten: Eine Spalte besteht aus der Angabe seiner Breite (width) und aus einem Array von Widgets die in dieser Spalten liegen sollen. Die Angabe der Breite wird in eine Bootstrap Grid Klasse umgewandelt. Die Breite aller Spalten einer Reihe muss daher immer insgesamt 12 ergeben!
* widgets: Array von Widgets