# ------------ Dokument ist noch in Bearbeitung! -------------

### Dieses Dokument dient dazu eine Checkliste mit allgmeingültigen Fragen zu haben, welche die Integration eines neuen Datensatzes mittels _Cube Creator_ mit Ziel einer Publikation auf visualize.admin.ch vereinfachen sollen


[Cube Creator Handbuch](https://github.com/zazuko/cube-creator/wiki): hier findet man eine Hilfestellung für _Cube Creator_

# Checkliste

## 1.1 Hat die datenbesitzende Partei definiert welche Datensätze auf Visualize verfügbar gemacht werden?
* Ja
* Nein

## 2.1 Wie oft werden die Daten aktualisiert?

### _Falls die mehr als einmal pro Jahr aktualisiert werden_: Dann ist eine automatische Schnittstelle wahrscheinlich notwendig und Cube Creator ist nicht für die Integration geeignet

## 2.2 Werden die Daten extern erhoben und auch verwaltet?
* Ja
* Nein
### _Falls Ja_: Wo? Gibt es eine direkte Kontaktperson?

## 3.1 Sind die Daten als Flat Table im CSV-Format vorhanden? 
* Ja
* Nein

### _Falls Nein_: Um eine Integration mit Cube Creator zu ermöglichen, müssen die Daten zuerst als Flachtabelle und im CSV-Format verfügbar sein

## 3.2 Entspricht das Format der Daten den Voraussetzungen von Cube Creator? ([CSV Preparation Guide by Zazuko](https://github.com/zazuko/cube-creator/wiki/CSV-Preparation))
* Ja 
* Nein

## 3.3 Welche Spalten im Datenset sind für eine mögliche Visualisierung relevant? 
* Unique Idenifier definieren
* Auswählen welche Spalten in Visualize dargestellt werden sollen
* Welches sind Key-Dimensions (datensatzbeschreibende Spalten) oder Measure-Dimensions (messdatentragende Spalten)

## 3.4 Ist der Datensatz in DE, FR, IT, und EN vorhanden?
* Ja
* Nein

### _Falls Nein_: Werden die Daten in Visualize nur in den vorhandenen Sprachen angezeigt werden

## 3.5 Gibt es Codes/Abkürzungen im Datenset?
* Ja
* Nein
* 
### _Falls Ja_: Wie sind diese verwaltet? Gibt es eine generelle, vielleicht mehrsprachige (z.B. internationale) Nomenklatur?

## 3.6 Hat es Georeferenzen im Datenset?
* Ja
* Nein

### _Falls Ja_: In welchem Format sind die diese vorhanden? Falls es Geokoordinaten sind ist eventuell eine Transformation nötig [Formate Cube Creator](https://github.com/zazuko/cube-creator/wiki/CSV-Preparation#formats). Geographical Shapes (z.B. Gemeinde und Kantone) werden werden Swisstopo zur Verfügung gestellt

## 3.7 Gibt es Metadaten für den Datensatz?
* Ja
* Nein

### _Falls Nein_: Metadaten sind nicht optional für die Integration im Cube Creator und werden für den ganzen Datensatz und pro Dimension benötigt

## 3.8 Gibt es Spalten / Werte welche maskiert werden müssen?
* Ja
* Nein

### _Falls Ja_: Müssen diese vor der Integration maskiert werden