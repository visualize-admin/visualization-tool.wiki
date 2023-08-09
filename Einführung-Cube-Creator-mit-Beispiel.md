# Einführung in Cube Creator

## Getting Started

### Neues Projekt erstellen

![new_proj](https://github.com/visualize-admin/visualization-tool/assets/111350367/894aec2d-159e-4468-a6a6-c98591cf6d54)

**Project name:** 

Hier kommt der Name des Projekts unter welchem es abgespeichert und in deiner "Cube projects" Liste angezeigt werden soll.

**Publishing profile:**

Abhängig vom Amt welches den Auftrag für die Datenintegration erteilt hat (für uns in der Regel BAFU / FOEN)

**Start project from:**

Definiere die Grundlage des Projekts (_CSV File_, eine _Kopie eines bestehenden Projekts_ erstellen oder von einem _bereits existierenden Cube_ ausgehend).
In diesem Beispiel wählen wir die Option _CSV File(s)_

**Cube identifier:**

Der _Cube identifier_ bestimmt den URI (Link) welcher eindeutig auf dein Projekt zeigt. Entsprechend muss der Identifier **eindeutig** sein! 

❗ Am besten verwendet man hier nur Kleinbuchstaben und den Namen des Projekts (z.B. mpx_test_karte_mustermax) ❗

### Input CSVs

Via das ➕ oder den "upload one"-Link können CSV vom Rechner via _browse files_ oder drag-and-drop in den Cube Creator geladen werden.

![upload_csv_1](https://github.com/visualize-admin/visualization-tool/assets/111350367/55c37f7c-d5d4-49d7-b041-ce6950cb5b9e)

Mit dem "Upload"-Button bestätigen und falls dieser erfolgreich war, schliesst sich das Fenster selbstständig.

## 1. CSV mapping

In diesem Schritt werden sämtliche Spalten ausgewählt, welche relevant sind und entsprechend in LINDAS gewerden sollen. Hier sind es alle Spalten, welche benötigt werden.
Mit dem Button _Create table from selected columns_ erstellen wir nun eine Tabelle mit unseren Spalten.

![mapping](https://github.com/visualize-admin/visualization-tool/assets/111350367/3ac5bc09-1bd4-48fd-8b2f-15d22945eceb)

**Source CSV file** ist für unser Beispiel nicht relevant, da wir nun ein CSV-File benutzen.

**Cube table?** muss in diesem Fall einen Haken kriegen. Die Cube Tabelle ist die Haupttablle (Faustregel: Die Tabelle, welche die Messdaten enthalt. Hier die Inzidenz_pro_100000).

**Table name** ist selbsterklärend der Name der zu erstellenden Tabelle.

⚠️ **Identifier template** Einer der wichtigsten Schritte. Hier wird bestimmt, welche Kombination von Spalten eindeutig auf einen Messwert verweisen. Hier ist es nur der Kanton, da Inzidenz und Anzahl beides Messwerte und von einander abhängig sind! ⚠️

**Display color** bestimmt lediglich die Farbe des Tabellenreiters im Cube Creator (keine Relevanz für die Integration in LINDAS)

### Edit column mapping

Für jede ausgewählte Spalte muss nun das mapping auf das ursprüngliche CSV gemacht werden. Hier passiert der erste Teil der Transformation vom CSV zu RDF. Den Daten werden hier nämlich erstmals Eigenschaften / Properties zugewiesen.

**Source Column:**

Zeigt an um welche Spalte es sich im CSV handelt

**Target Property:**

Gibt den Namen der Spalte an auf welche das Ursprungs-CSV zeigt. Da dieser Name ein Teil eines Links wird keine Umlaute, Sonderzeichen oder Leerschläge verwenden, falls der Namen vom Vorgechlagenen geändert werden soll.

**Data type:**

Bestimmen, welchem Datentyp der Inhalt der Spalte entspricht. Eine Erklärung der Datentypen findet man [hier](https://github.com/zazuko/cube-creator/wiki/1.-CSV-Mapping#data-types)

**Language:**

In welcher Sprache die Spalte ist falls diese vom Datentyp _"String"_ ist.

**Default value:**

Selten gebraucht, aber falls die Spalte leere Zeilen hat und diese statt keinem Wert (cube:undefined) stattdessen einen Standardwert haben soll.

## 2. Transformation

Nachdem sämtliche Spalten mit Metadaten versorgt worden sind auf den Reiter _2. Transformation_ wechseln und die Transformation starten.

## 3. Cube Designer

### Edit metadata (Cube Metadata)

Um die allgemeinen Metadaten des Cubes zu bearbeiten auf das Stiftsymbol neben dem Titel _"Missing cube title"_ klicken.

![edit_cube_metadata_1](https://github.com/visualize-admin/visualization-tool/assets/111350367/1adc7f6f-0d38-4926-afcf-46253a73f25d)
![edit_cube_metadata_2](https://github.com/visualize-admin/visualization-tool/assets/111350367/ad36e50b-5128-4edd-a699-60c56128a006)

In diesem Dokument wird nur auf die wichtigsten Angaben eingegangen, welche gängigerweise in den meisten Cubes verwendet werden.

**Title**

Der Titel / Name des Cubes welcher angezeigt werden soll in Visualize (oder via SPARQL als schema:name).
Wird in mindestens einer Sprache benötigt und soll für alle vorhandenen Sprachen im Datenset erfasst werden.

**Description**

Wie beim Titel (falls vorhanden) sollte die Beschreibung des Datensatzes in allen vorhandenen Sprachen erfasst werden.

**Status**

Gibt an ob es sich bei diesem Cube um einen Entwurf oder um eine fertige Version des Cubes handelt.
Beim Integrieren ohne das Bestätigen der Datenbesitzenden wird der Status auf _Draft_ bleiben.

**Publish to**

Bestimmt wo der Datensatz publiziert werden soll. Für experimentelle Integrationen reicht _"visualize.admin.ch_ ansonsten bei einer Publikation sollte auch opendata.swiss ausgewählt werden.

**Contact Point**

* _Name_: Die Anlaufstelle / Ansprechperson im Bundc

### 
* _Email_: Email-Adresse des Kontakts

**Category**

Unter welcher Kategorie der Datensatz fällt beziehungsweise um welches Thema sich die Daten drehen.

### Edit metadata (Opendata.swiss)

Nur relevant, falls der Datensatz auf opendata.swiss publiziert werden soll (was jedoch bei einer finalisierten Publikation meistens der falls sein wird)

![edit_cube_metadata_3](https://github.com/visualize-admin/visualization-tool/assets/111350367/a8e64916-1c02-4ae6-bd32-f35b610df124)
![edit_cube_metadata_4](https://github.com/visualize-admin/visualization-tool/assets/111350367/debfe0de-22a3-420a-a3d1-810a453a4c5f)

**License**

Generell wird hier immer _"opendata.swiss - OPEN"_ sein (im Blick auf das EMBAG und die Philosophie von Linked Data sowieso)

**Data refresh interval**

Selbsterklärend, bei Nicht-wissen _unknown_ anwählen. Sollte aber den Datenbesitzenden bekannt sein.

**Data period**

Die Zeitperiode welche das Datenset überspannt

**Publisher**

Welches Amt oder Sektion das Datensetz publiziert

**Organisation**

Wie bereits am Anfang ausgewählt noch einmal die Organisation angeben

**Landing Page**

In der Regel wird dort der genaue Link zum Datenset / Publikation angegeben, oder zumindest die Website der Publizierenden

### Edit dimension metadata

![edit_dimension_property_1](https://github.com/visualize-admin/visualization-tool/assets/111350367/302ab060-034e-4768-8568-53c96097b4b4)
![edit_dimension_property_2](https://github.com/visualize-admin/visualization-tool/assets/111350367/dfb965bd-b538-4a36-8a1f-46482cca787e)

**Name**

Name der Spalte in allen im Datensatz vorhandenen Sprachen

**Description**

Falls vorhanden in allen im Datensatz vorhandenen Sprachen die Dimension beschreiben (besonders bei "nicht-typischen" Dimensionen wie hier z.B. Inzidenz pro 100'000)

**Dimension type**

* _Key dimension_: Beschreibt den Datensatz und hat keine Messwerte z.B. Kanton
* _Measure dimension_: Spalte mit Messwerten
* Keine Angabe: Muss nicht in Visualize als Auswahl- oder Anzeigemöglichkeit bestehen, aber ist trotzdem in LINDAS gewünscht (z.B. Spalte _"Bemerkung"_)

**Scale of measure**

Falls die Spalte entweder eine Key - oder Measure Dimension ist die _Scale of measure_ angeben. Eine Dokumentation dazu findest du [hier](https://github.com/zazuko/cube-creator/wiki/3.-Cube-Designer#scale-of-measure)

**Unit**

Nur bei der Measure dimension

**Data Kind**

Nur bei Koordinaten, Flächen oder Zeitangaben notwendig. Bei Zeitangaben noch zusätzlich die Genauigkeit der Zeitmessung angeben

### Shared Dimensions

Um eine einer Spalte eine Shared Dimension hinzuzufügen auf das Kettensymbol klicken neben dem Spalten Namen und Bearbeitungssymbol

![shared_dimensions_1](https://github.com/visualize-admin/visualization-tool/assets/111350367/4ed1d046-950a-44a5-a711-ca4b0eb6d2e1)

![shared_dimensions_2](https://github.com/visualize-admin/visualization-tool/assets/111350367/6e36c409-d93d-49c4-9e16-c15d9cf288ee)

**Auto-fill from Shared Dimension**

Einfachste Methode eine Shared Dimension hinzuzufügen. Gewünschte Shared Dimension im Dropdownmenü suchen und auswählen.

**Shared dimensions**

Hier bestimmen welche Shared Dimension in dieser Spalte angewendet werden soll. ⚠️ Auch wenn schon ein Auto-fill gemacht wurde, muss hier die vorher ausgewählte Shared Dimension erneut selektiert werden ⚠️

 **Mappings**

Hier werden sämtliche Werte angezeigt welche gemappt werden können oder bereits gemappt wurden auf die ausgewählte Shared Dimension.
Manuell kann hier noch noch gewechselt werden. Via _All, Mapped und Unmapped_ kann man selektieren welche Werte man sehen möchte.