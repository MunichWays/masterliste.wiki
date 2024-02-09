# Reihenfolge und Namen der Felder
## RadlVorrang-Netz neuer Standard
* 1 osm_id
* 2 class_bicycle as 'class_bicycle' (Happy Bike Level) - als case Übersetzung siehe unten, Beispiel "2 = gemütlich = grün"
* 3 osm_name
* 4 osm_smoothness as 'osm_smoothness (Ebenheit)'	
* 5 osm_surface as 'osm_surface (Oberfläche)'
* 6 osm_bicycle	
* 7 osm_highway as 'osm_highway (Straßentyp)'	
* 8 osm_lit as 'osm_lit (beleuchtet)'	
* 9 osm_width	as 'osm_width (Breite)'
* 10 osm_access as 'osm_access (Zugang)'

--> osm 10 Felder

* 1  MunichWays_Id	
* 2  MunichWays_Name	
* 3  Strecken_Link
* 4  Ist_Radlvorrang_Netz
* 5  Ist_Situation	
* 6  Mapillary_Link
* 7  Beschreibung  	
* 8  Soll_Massnahmen	
* 9  Massnahmen_Kategorie_Link
* 10 Netztyp_Plan 	
* 11 Netztyp_Ziel	
* 12 Status_Umsetzung	
* 13 Bezirk_Link	
* 14 Neuralgischer_Punkt	
* 15 Links

--> MW 15 Felder

--> 25 Felder

## Code app masterliste

```Java
properties: {
          osm_tags: feature.get("tags"),
          osm_id: feature.get("way"),
          munichways_id: munichwaysId,
          munichways_name: munichwaysName,
          munichways_happy_bike_level: munichwaysHappyBikeLevel,
          munichways_color: munichwaysFarbe,
          munichways_mapillary_link: munichwaysMapillaryLink,
          munichways_route_link: munichwaysStreckenLink,
          munichways_net_type_plan: munichwaysNetztypPlan,
          munichways_net_type_target: munichwaysNetztypZiel,
          munichways_current: munichwaysIst,
          munichways_target: munichwaysSoll,
          munichways_measure_category_link: munichwaysMassnahmenKategorieLink,
          munichways_description: munichwaysBeschreibung,
          munichways_status_implementation: munichwaysStatusUmsetzung,
          munichways_district_link: munichwaysBezirkLink,
          munichways_neuralgic_point: munichwaysNeuralgischerPunkt,
          munichways_links: munichwaysLinks,
          munichways_mw_rv_route: munichwaysMwRvStrecke
```

## Carto	
	  
```SQL
select irm.geom
, irm.osm_id
, case when irm.osm_class_bicycle=3 then '3 = hervorragend = grün'
       when irm.osm_class_bicycle=2 then '2 = gemütlich = grün'
       when irm.osm_class_bicycle=1 then '1 = durchschnittlich = gelb'
       when irm.osm_class_bicycle=0 then '0 = keine Aussage'
       when irm.osm_class_bicycle=-1 then '-1 = stressig = rot'
       when irm.osm_class_bicycle=-2 then '-2 = sehr stressig = schwarz'
       when irm.osm_class_bicycle=-3 then '-3 = Unter allen Umständen vermeiden = schwarz'
       when irm.osm_class_bicycle is null then ''
  else 'ungültiger Wert'
  End class_bicycle
, irm.osm_name
, irm.osm_smoothness	
, irm.osm_surface
, irm.osm_bicycle
, osm_highway
, irm.osm_lit
, osm_width
, irm.access 
, irm.munichways_id
, irm.munichways_name
, irm.munichways_route_link
, irm.munichways_mw_rv_route
, irm.munichways_current
, irm.munichways_mapillary_link
, irm.munichways_description
, irm.munichways_target
, irm.munichways_measure_category_link
, irm.munichways_net_type_plan
, irm.munichways_net_type_target
, irm.munichways_status_implementation
, irm.munichways_district_link
, irm.munichways_neuralgic_point
, irm.munichways_links
from `carto-dw-ac-yq8go6t4.shared.IST_RadlVorrangNetz_MunichWays_V20` irm
```

### Carto Info Panel

```HTML
<div class="CDB-SidePanelContent">
  <div>{{munichways_name}}</div>
  <dl>
    <div>
    <dt>Straßenansicht klick mich</dt>
      <a target="_blank" href="{{munichways_mapillary_link}}"> <img width="175" src="https://www.munichways.de/img/Mapillary_Split_Odeonsplatz.png"></a>
    </div>
    <div>
      <dt>osm_id</dt>
      <dd>{{osm_id}}</dd>
      <dt>class_bicycle (Happy Bike Level)</dt>
      <dd>{{class_bicycle}}</dd>
      <dt>osm_name</dt>
      <dd>{{osm_name}}</dd>
      <dt>osm_smoothness (Ebenheit)</dt>
      <dd>{{osm_smoothness}}</dd>
      <dt>osm_surface (Oberfläche)</dt>
      <dd>{{osm_surface}}</dd>
      <dt>osm_bicycle</dt>
      <dd>{{osm_bicycle}}</dd>
      <dt>osm_highway (Straßentyp)</dt>
      <dd>{{osm_highway}}</dd>
      <dt>osm_lit (beleuchtet)</dt>
      <dd>{{osm_lit}}</dd>
      <dt>osm_width (Breite)</dt>
      <dd>{{osm_width}}</dd>
	    <dt>osm_access (Zugang)</dt>
      <dd>{{osm_access}}</dd>
    </div>
    <div>
      <dt>MunichWays_Id</dt>
      <dd>{{munichways_id}}</dd>
      <dt>MunichWays_Name</dt>
      <dd>{{munichways_name}}</dd>
      <dt>Strecken_Link</dt>
      <dd>{{munichways_route_link}}</dd>
      <dt>Ist_Radlvorrang_Netz</dt>
      <dd>{{munichways_mw_rv_route}}</dd>
      <dt>Ist_Situation</dt>
      <dd>{{Ist_Situation}}</dd>
      <dt>Mapillary_Link</dt>
      <dd><a target="_blank" href="{{munichways_mapillary_link}}">Mapillary Straßenansicht</a></dd>
      <dt>Beschreibung</dt>
      <dd>{{Beschreibung}}</dd>
      <dt>Soll_Massahmen</dt>
      <dd>{{Soll_Massahmen}}</dd>
      <dt>Massnahmen_Kategorie_Link</dt>
      <dd>{{munichways_measure_category_link}}</dd>
      <dt>Netztyp_Plan</dt>
      <dd>{{munichways_net_type_plan}}</dd>
      <dt>Netztyp_Ziel</dt>
      <dd>{{munichways_net_type_target}}</dd>
      <dt>Status_Umsetzung</dt>
      <dd>{{munichways_status_implementation}}</dd>
      <dt>Bezirk_Link</dt>
      <dd>{{munichways_district_link}}</dd>
      <dt>Neuralgischer_Punkt</dt>
      <dd>{{munichways_neuralgic_point}}</dd>
      <dt>Links</dt>
      <dd>{{munichways_links}}</dd>
    </div>
  </dl>
</div>
```

## App MunichWays
* 1 Name
* 2 Mapillary Vorschaubild
* 3 streckenLink label: "Strecke"
* 4 Ist-Situation
* 4 Happy Bike Level
* 5 Soll-Maßnahmen
* 6 Maßnahmen-Kategorie
* 7 Beschreibung
* 8 Munichways-Id
* 9 Status-Umsetzung
* 10 Bezirk
* 11 Link

MW_RV_Strecke as IST_RadlVorrangNetz (ungleich '-' = Filter IST RadlVorrang-Netz)
