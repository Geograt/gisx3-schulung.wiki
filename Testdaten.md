# GISX 2 Testdaten

## Ablageort

Im Repository sind Testdaten hinterlegt, mit denen ein System zur Schulung aufgebaut werden kann.

Eine Weitergabe dieser Daten ist ohne Probleme möglich.

Bei den Testdaten handelt es sich um eine aktuelle GISX 2.x Installation unter ORACLE. Hierzu wurden nicht die GISX 2 Demodaten verwendet, da diese nicht lagerichtig erfasst wurden. Vielmehr wurde ein neues Testsystem aufgebaut. 

Einen ORACLE 12 Dump mit dem entsprechenden Testsystem befindet sich unter [database/gisx2/oracle_gisx2_20220926.zip](https://github.com/Geograt/gisx3-schulung/blob/main/database/gisx2/oracle_gisx2_20220926.zip). In der ZIP Datei befinden sich zwei Dumps (+ die entsprechenden Logdateien):

* _gisx3schulung_20220926.dmp_ ist eine vollständige GISX 2 Installation
* _JGISDONGLE_SCHULUNG_20220926.dmp_ enthält den DONGLE Benutzer (für Berechtigungseinstellungen)

Zur Bereitstellung einer ALK wurden [ALKIS Testdaten der bayrischen Vermessungsverwaltung](https://www.ldbv.bayern.de/service/testdaten.html) importiert. Diese sind ebenfalls unter [testdaten/testdaten_alkis_nas_25832.zip](https://github.com/Geograt/gisx3-schulung/blob/main/testdaten/testdaten_alkis_nas_25832.zip) zu finden.

Der Datenbestand wurde auch mit Hilfe von GEX in eine PostgreSQL / PostGIS 15 Datenbank konvertiert und von dort mittels pg_dump exportiert. Das Ergebnis befindet sich unter [database/gisx2/postgres_gisx2_20230511.zip](https://github.com/Geograt/gisx3-schulung/blob/main/database/gisx2/postgres_gisx2_20230511.zip). Im Dump ist ein GISX2 Datastore (Benutzer und Schemaname `gisx2ds`) und GISX3 Datastore (Benutzer und Schemaname `gisx3ds`) enthalten.

## Besonderheiten

Im Testsystem wurden einige Kanal-Knoten und Haltungen manuell erfasst. Hierbei handelt es sich nicht um ein vollständiges Netz, sondern nur um einige Datensätze um die Verknüpfung in GISX 3 aufzuzeigen.

Ferner existieren folgende angepasste Spalten:

* Kanal-Knoten (E0101) - C216 - Kostenstelle
* Kanal-Haltungen (E0102) - C205 - Kostenstelle

Den Kanal-Knoten und Haltungen wurden Dokumente zugeordnet. Einige mit einem relativen Pfad, andere mit einem absoluten Suchpfad. Dies dient dazu, bei der späteren Einbindung des Dokumentenarchives sämtliche Möglichkeiten aufzuzeigen. Die entsprechenden Dokumente befinden sich unter [testdaten/dokumente](https://github.com/Geograt/gisx3-schulung/tree/main/testdaten/dokumente)

# OMM Testdefinition

Zum Anlegen der Testdefinition für die technische Betriebsführung (OMM) steht für PostgreSQL Datenbanken ein entsprechendes SQL Skript unter [database/omm-definition-dichtheitspruefung.sql](https://github.com/Geograt/gisx3-schulung/blob/main/database/omm-definition-dichtheitspruefung.sql) bereit.

Beachte bitte, dass du nach dem Einspielen des SQL Skriptes entweder die erzeugte OMM Definition einmal in der Oberfläche änderst oder den Tomcat Dienst neu startest.