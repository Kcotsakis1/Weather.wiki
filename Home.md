<table align="center" border="0" cellpadding="1" cellspacing="1" height="50" style="background-color: rgb(255, 255, 255);" width="600">
	<tbody>
		<tr valign="top">
			<td colspan="4">
			<div align="center">
			<h1><font color="#000000">Current Weather Observations</font></h1>
			</div>
			</td>
		</tr>
	</tbody>
</table>
<meta charset="utf-8" />
<title></title>
<meta contaent="initial-scale=1,maximum-scale=1,user-scalable=no" name="viewport" />
<link href="https://cdn.jsdelivr.net/leaflet/1.0.0-rc.1/leaflet.css" rel="stylesheet" /><script src="https://cdn.jsdelivr.net/leaflet/1.0.0-rc.1/leaflet-src.js"></script><script src="https://cdn.jsdelivr.net/leaflet.esri/2.0.0/esri-leaflet.js"></script>
<style type="text/css">html, body,  #map {
        width : 100%;
        height : 100%;
      }
</style>
<style type="text/css">#basemaps-wrapper {
    position: absolute;
    top: 380px;
    right: 400px;
    z-index: 400;
    background: white;
    padding: 10px;
  }
  #basemaps {
    margin-bottom: 5px;
  }
</style>
<div id="map" style="width: 750px; height: 600px">&nbsp;</div>

<div class="leaflet-bar" id="basemaps-wrapper"><select id="basemaps" name="basemaps" onchange="changeBasemap(basemaps)"><option value="Topographic">Topographic</option><option value="Streets">Streets</option><option value="NationalGeographic">National Geographic</option><option value="Oceans">Oceans</option><option value="Gray">Gray</option><option value="DarkGray">Dark Gray</option><option value="Imagery">Imagery</option><option value="ShadedRelief">Shaded Relief</option></select></div>
<script>


  var map = L.map('map').setView([42.5, -104.8], 7);
  var layer = L.esri.basemapLayer('Topographic').addTo(map);
  var layerLabels;

  function setBasemap(basemap) {
    if (layer) {
      map.removeLayer(layer);
    }

    layer = L.esri.basemapLayer(basemap);

    map.addLayer(layer);

    if (layerLabels) {
      map.removeLayer(layerLabels);
    }

    if (basemap === 'ShadedRelief'
     || basemap === 'Oceans'
     || basemap === 'Gray'
     || basemap === 'DarkGray'
     || basemap === 'Imagery'
     || basemap === 'Terrain'
   ) {
      layerLabels = L.esri.basemapLayer(basemap + 'Labels');
      map.addLayer(layerLabels);
    }
  }

  function changeBasemap(basemaps){
  var basemap = basemaps.value;
  setBasemap(basemap);
  }
var greenIcon = new L.Icon({
  iconUrl: 'https://cdn.rawgit.com/pointhi/leaflet-color-markers/master/img/marker-icon-2x-green.png',
  shadowUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/0.7.7/images/marker-shadow.png',
  iconSize: [25, 41],
  iconAnchor: [12, 41],
  popupAnchor: [1, -34],
  shadowSize: [41, 41]
});
var orangeIcon = new L.Icon({
  iconUrl: 'https://cdn.rawgit.com/pointhi/leaflet-color-markers/master/img/marker-icon-2x-orange.png',
  shadowUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/0.7.7/images/marker-shadow.png',
  iconSize: [25, 41],
  iconAnchor: [12, 41],
  popupAnchor: [1, -34],
  shadowSize: [41, 41]
});


var marker = L.marker([42.8375, -103.09528]).bindPopup('Site: Chadron ASOS <br> <a href="http://w1.weather.gov/data/obhistory/KCDR.html">Current Observations</a>').addTo(map);
var marker = L.marker([42.05722, -102.8]).bindPopup('Site: Alliance ASOS <br> <a href="http://w1.weather.gov/data/obhistory/KAIA.html">Current Observations</a>').addTo(map);
var marker = L.marker([41.86694, -103.58583]).bindPopup('Site: Scottsbluff ASOS <br> <a href="http://w1.weather.gov/data/obhistory/KBFF.html">Current Observations</a>').addTo(map);
var marker = L.marker([41.18333, -103.6667]).bindPopup('Site: Kimball ASOS <br> <a href="http://w1.weather.gov/data/obhistory/KIBM.html">Current Observations</a>').addTo(map);
var marker = L.marker([41.09944, -102.98556]).bindPopup('Site: Sidney ASOS <br> <a href="http://w1.weather.gov/data/obhistory/KSNY.html">Current Observations</a>').addTo(map);
var marker = L.marker([42.7538, -104.4046]).bindPopup('Site: Lusk AWOS <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=KLSK&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([42.2597, -104.7583]).bindPopup('Site: Camp Guernsey AWOS <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=KGUR&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([42.06450, -104.15270]).bindPopup('Site: Torrington ASOS <br> <a href="http://w1.weather.gov/data/obhistory/KTOR.html">Current Observations</a>').addTo(map);
var marker = L.marker([41.80556, -107.19972]).bindPopup('Site: Rawlins ASOS <br> <a href="http://w1.weather.gov/data/obhistory/KRWL.html">Current Observations</a>').addTo(map);
var marker = L.marker([41.7253, -106.4594]).bindPopup('Site: Elk Mountain AWOS <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=KEHY&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.03704, -107.49976]).bindPopup('Site: Dixon AWOS <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=KDWX&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.44483, -106.82350]).bindPopup('Site: Saratoga AWOS <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=KSAA&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.31650, -105.67287]).bindPopup('Site: Laramie ASOS <br> <a href="http://w1.weather.gov/data/obhistory/KLAR.html">Current Observations</a>').addTo(map);
var marker = L.marker([41.15789, -104.80812]).bindPopup('Site: Cheyenne ASOS <br> <a href="http://w1.weather.gov/data/obhistory/KCYS.html">Current Observations</a>').addTo(map);
var marker = L.marker([41.13332, -104.86719]).bindPopup('Site: Warren AFB ASOS<br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=KFEW&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.1533, -104.1302]).bindPopup('Site: Pine Bluffs AWOS <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=K82V&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([42.723611, -102.971667], {icon: greenIcon}).bindPopup('Site: Kings Canyon RAWS <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=HRSN1&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.829444, -103.708056], {icon: greenIcon}).bindPopup('Site: Scottsbluff RAWS <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=SBFN1&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([42.4250, -103.735833], {icon: greenIcon}).bindPopup('Site: Agate RAWS <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=AGTN1&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.967222, -105.519167], {icon: greenIcon}).bindPopup('Site: Dodge Creek RAWS <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=DODW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([42.415833, -105.361111], {icon: greenIcon}).bindPopup('Site: Esterbrook RAWS <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=ESTW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([42.385781, -104.805278], {icon: greenIcon}).bindPopup('Site: Guernsey RAWS <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=GNRW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.309056, -107.573806], {icon: greenIcon}).bindPopup('Site: Cow Creek RAWS <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=COWW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.197389, -107.219583], {icon: greenIcon}).bindPopup('Site: Sandstone RAWS <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=SDSW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.074167, -106.131111], {icon: greenIcon}).bindPopup('Site: Sawmill Park RAWS <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=SAWW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.227222, -105.133056], {icon: greenIcon}).bindPopup('Site: Pole Mountain RAWS <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=PMTW4&time=GMT">Current Observations</a>').addTo(map);


var marker = L.marker([42.43583, -105.86083], {icon: orangeIcon}).bindPopup('Site: Laprele Creek SNOTEL <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=LPPW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([42.28020, -105.57816], {icon: orangeIcon}).bindPopup('Site: Windy Peak SNOTEL <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=WNDW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.40100, -107.25717], {icon: orangeIcon}).bindPopup('Site: Sage Creek Basin SNOTEL <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=SGBW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.05413, -107.26609], {icon: orangeIcon}).bindPopup('Site: Battle Mountain SNOTEL <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=BTLW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.05616, -106.71384], {icon: orangeIcon}).bindPopup('Site: Blackhall Mountain SNOTEL <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=LPPW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.30398, -107.15241], {icon: orangeIcon}).bindPopup('Site: Divide Peak SNOTEL <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=DVDW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.07053, -106.94283], {icon: orangeIcon}).bindPopup('Site: Little Snake River SNOTEL <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=LITW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.15397, -106.96937], {icon: orangeIcon}).bindPopup('Site: Old Battle SNOTEL <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=OLDW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.11172, -107.17060], {icon: orangeIcon}).bindPopup('Site: Sandstone RS Creek SNOTEL <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=SRSW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.15946, -106.92714], {icon: orangeIcon}).bindPopup('Site: Webber Springs SNOTEL <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=WBSW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.35885, -106.23209], {icon: orangeIcon}).bindPopup('Site: Brooklyn Lake SNOTEL <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=BKLW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.23837, -106.23095], {icon: orangeIcon}).bindPopup('Site: Cinnabar Park SNOTEL <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=CINW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.37833, -106.34681], {icon: orangeIcon}).bindPopup('Site: Medicine Bow SNOTEL <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=MBSW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.33080, -106.37555], {icon: orangeIcon}).bindPopup('Site: North French Creek SNOTEL <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=NFCW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.46257, -106.28107], {icon: orangeIcon}).bindPopup('Site: Sand Lake SNOTEL <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=SNLW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.32943, -106.50248], {icon: orangeIcon}).bindPopup('Site: South Brush Creek SNOTEL <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=SBCW4&time=GMT">Current Observations</a>').addTo(map);
var marker = L.marker([41.22870, -105.38278], {icon: orangeIcon}).bindPopup('Site: Crow Creek SNOTEL <br> <a href="http://mesowest.utah.edu/cgi-bin/droman/meso_base_dyn.cgi?stn=CRWW4&time=GMT">Current Observations</a>').addTo(map);

</script>

<table align="center" border="1">
	<tbody>
		<tr valign="top">
			<td colspan="3" width="600">
			<div><em>The markers on the map indicate locations with current weather sensors. Click on the marker and follow the link to see the weather conditions at that location</em></div>

			<div align="center" id="togglediv">
			<div align="center">
			<form action="" id="form2" method="post" name="form2">&nbsp;
			<div align="right">
			<div align="left"><font size="5"><b>Legend:</b></font></div>

			<ul>
				<li>
				<div align="left"><img alt="Airports" height="19" src="https://cdnjs.cloudflare.com/ajax/libs/leaflet/0.7.7/images/marker-icon-2x.png" title="METAR/Airports" width="16" />Airports/METARs</div>
				</li>
				<li>
				<div align="left"><img alt="DOT" height="19" src="http://dracos.co.uk/js/leaflet/images/marker-red.png" title="RAW" width="16" />Fire RAWS</div>
				</li>
				<li>
				<div align="left"><img alt="Fire" height="19" src="http://geopole.free.fr/exemples/geoportail/jQGeoportail-0/img/marker-icon_green.png" title="SNOTEL" width="16" />Winter SNOTEL</div>
				</li>
			</ul>
			</div>
			</form>
			</div>
			</div>
			</td>
		</tr>
	</tbody>
</table>

<div style="text-align: right; width: 100px; display: inline;"><input onclick="location.href='http://weather.gov/cys'" style="font-size: 10px;" type="button" value="Click here to go to our home page" /></div>
