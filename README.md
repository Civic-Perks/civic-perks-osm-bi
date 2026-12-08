# Burundi — OpenStreetMap places and cities

The named places and the cities of **Burundi** (BI), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 3,072 places in 1 part(s) of this repository
- 1,718 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **17 cities**, **115 towns** and 1,586 smaller settlements, 1,718 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Bubanza | city | -3.0846 | 29.3948 |
| Bujumbura | city | -3.3638 | 29.3675 |
| Bururi | city | -3.9453 | 29.6193 |
| Cankuzo | city | -3.2205 | 30.5496 |
| Cibitoke | city | -2.8919 | 29.1244 |
| Gitega | city | -3.4285 | 29.9250 |
| Karuzi | city | -3.1012 | 30.1648 |
| Kayanza | city | -2.9297 | 29.6321 |
| Kirundo | city | -2.5854 | 30.0933 |
| Makamba | city | -4.1348 | 29.8046 |
| Muramvya | city | -3.2663 | 29.6167 |
| Muyinga | city | -2.8453 | 30.3394 |
| Mwaro | city | -3.5117 | 29.7050 |
| Ngozi | city | -2.9091 | 29.8230 |
| Rumonge | city | -3.9745 | 29.4393 |
| Rutana | city | -3.9264 | 29.9906 |
| Ruyigi | city | -3.4733 | 30.2501 |
| Bisoro | town | -3.6362 | 29.7077 |
| Bugabira | town | -2.5311 | 30.0718 |
| Buganda | town | -2.9667 | 29.1944 |
| Bugarama | town | -3.6922 | 29.3577 |
| Bugarama | town | -3.2909 | 29.5463 |
| Bugendana | town | -3.2330 | 29.9140 |
| Bugenyuzi | town | -3.0940 | 30.0640 |
| Buhiga | town | -3.0249 | 30.1684 |
| Buhinyuza | town | -3.0260 | 30.3624 |
| Bukemba | town | -4.0067 | 30.0624 |
| Bukeye | town | -3.1936 | 29.6368 |
| Bukinanyana | town | -2.8825 | 29.3367 |
| Bukirasazi | town | -3.7020 | 29.9634 |
| Burambi | town | -3.7986 | 29.4405 |
| Buraza | town | -3.7479 | 29.9039 |
| Busiga | town | -2.8794 | 29.7384 |
| Busoni | town | -2.5262 | 30.2171 |
| Busoni | town | -2.5256 | 30.2177 |
| Butaganzwa | town | -3.5684 | 30.1380 |
| Butaganzwa | town | -3.0839 | 29.7286 |
| Butezi | town | -3.3937 | 30.1549 |
| Butihinda | town | -2.7164 | 30.3191 |
| Buyengero | town | -3.8145 | 29.5426 |
| Bwambarangwe | town | -2.5831 | 30.3345 |
| Bweru | town | -3.3228 | 30.4707 |
| Cendajuru | town | -3.2867 | 30.6020 |
| Gahombo | town | -3.0214 | 29.7646 |
| Gahombo | town | -2.9705 | 29.7335 |
| Gasenyi | town | -3.1179 | 29.7586 |
| Gashikanwa | town | -2.9081 | 29.8987 |
| Gashoho | town | -2.8216 | 30.1407 |
| Gasorwe | town | -2.8541 | 30.2203 |
| Gatara | town | -2.9839 | 29.6491 |
| Gatumba | town | -3.3349 | 29.2530 |
| Gihanga | town | -3.1953 | 29.3049 |
| Giharo | town | -3.7807 | 30.2351 |
| Giheta | town | -3.3642 | 29.8588 |
| Gihogazi | town | -3.1223 | 30.0034 |
| Gisagara | town | -3.2025 | 30.6932 |
| Gishubi | town | -3.6146 | 29.8647 |
| Gisozi | town | -3.5660 | 29.6825 |
| Gisuru | town | -3.4580 | 30.4983 |
| Gitanga | town | -3.9822 | 29.9176 |

The other 72 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
