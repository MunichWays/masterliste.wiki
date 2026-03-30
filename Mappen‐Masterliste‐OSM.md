# Mappen / verknüpfen
Die Anwendung zeigt eine Carto Strecke aus der  [MunichWays Masterliste](https://docs.google.com/spreadsheets/d/1PZ_4oEh7ycMILtyvlzan2lax4qjPPQeQLvmxTJbDpds/edit?usp=sharing) im Sheet "Webapp".
* blau: Masterliste nicht gemappt
* rot: mögliche OSM Wege
* grün: gemappt

Installation und starten: siehe [masterliste/wiki Home](https://github.com/MunichWays/masterliste/wiki)

Quellen der Anwendung:
* [MunichWays Masterliste](https://docs.google.com/spreadsheets/d/1PZ_4oEh7ycMILtyvlzan2lax4qjPPQeQLvmxTJbDpds/edit?usp=sharing) im Sheet "Webapp", siehe auch [Wiki Feldbeschreibung#masterlisten-app](https://github.com/MunichWays/masterliste/wiki/Feldbeschreibung#masterlisten-app)
* OSM

## Tools zum anschauen
* [Karte OSM-Carto-Abgleich](https://pinea.app.carto.com/map/18d68cf1-e4cf-454d-8fcc-c24b37e2f438)
* https://geojson.tools/ - geoJSON Datei dort hochladen

## Bedienung

* gehe zur [Karte OSM-Carto-Abgleich](https://pinea.app.carto.com/map/18d68cf1-e4cf-454d-8fcc-c24b37e2f438) und suche die Strecke, die Du überprüfen möchtest.
* klicke auf die Strecke und kopiere die **MunichWays Id**
* gebe die MunichWays Id in der Anwendung unten rechts ein - neben **"... oder gehe direkt zu"** 
* die Daten werden geladen: 
  * blau: alte Carto Strecke
  * rot: mögliche OSM-Wege
  * grün: bereits gemappt
* klicke nun die passenden OSM Wege zum mappen an und zum Schluss auf **"speichern"**

### zusätzliche OSM Wege zum mappen anbieten
Es kann vorkommen, dass nicht alle OSM Wege vorgeschlagen werden, zum Beispiel bei sehr breiten Straßen.
* klicke auf **"Linie zeichnen"**
* zeichne eine blaue Linie per linken Mausklicks, dort wo du weitere OSM-Linien zum mappen vermisst
* der Button "Linie zeichnen" wechselt auf **"OSM laden"**, klicke darauf und weitere OSM-Wege werden in rot als mögliche Mapping Linien angezeigt.

### neue Masterlisten-Einträge mappen
Wenn du eine MunichWays Id eingibst, die keine alte Carto Linie hat, kannst du die blaue Linie selbst zeichnen und so mögliche OSM-Wege zum mappen laden. Siehe Kapitel oben zusätzliche OSM Wege zum mappen anbieten
 