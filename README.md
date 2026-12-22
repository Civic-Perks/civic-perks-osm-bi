# Burundi — OpenStreetMap places and cities

The named places and the cities of **Burundi** (BI), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 7,859 places in 1 part(s) of this repository
- 1,718 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 23 transport stops and 1 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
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
| Busoni | town | -2.5259 | 30.2177 |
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
| Gitaramuka | town | -2.9811 | 30.1727 |
| Giteranyi | town | -2.5173 | 30.4586 |
| Gitobe | town | -2.6484 | 30.2012 |
| Isale | town | -3.3441 | 29.4839 |
| Itaba | town | -3.6164 | 30.0274 |
| Kabarore | town | -2.8504 | 29.5407 |
| Kabezi | town | -3.5350 | 29.3452 |
| Kanyosha | town | -3.4311 | 29.3529 |
| Kanyosha | town | -3.4146 | 29.4087 |
| Kayokwe | town | -3.5276 | 29.7375 |
| Kibago | town | -4.2879 | 29.8399 |
| Kigamba | town | -3.0674 | 30.5410 |
| Kiganda | town | -3.3449 | 29.6873 |
| Kinyinya | town | -3.6575 | 30.3430 |
| Kiremba | town | -2.8199 | 29.9817 |
| Mabanda | town | -4.2744 | 29.7755 |
| Mabayi | town | -2.7155 | 29.2444 |
| Magara | town | -3.7227 | 29.3155 |
| Makebuko | town | -3.6024 | 29.9992 |
| Marangara | town | -2.7423 | 29.9941 |
| Matana | town | -3.7670 | 29.6894 |
| Matongo | town | -3.0684 | 29.6106 |
| Mbuye | town | -3.2301 | 29.7211 |
| Minago | town | -3.8125 | 29.3499 |
| Mishiha | town | -3.0638 | 30.6701 |
| Mpanda | town | -3.1693 | 29.4047 |
| Mpinga-Kayove | town | -3.7967 | 30.1555 |
| Mubimbi | town | -3.2832 | 29.4964 |
| Mugamba | town | -3.6650 | 29.5866 |
| Mugina | town | -2.7909 | 29.1295 |
| Mugongomanga | town | -3.4684 | 29.5451 |
| Muha | town | -3.4258 | 29.3541 |
| Muhanga | town | -3.0282 | 29.8327 |
| Muhuta | town | -3.6158 | 29.4043 |
| Mukike | town | -3.5733 | 29.5162 |
| Mukike | town | -3.5219 | 29.5135 |
| Mukungu | town | -4.2199 | 29.5486 |
| Muruta | town | -2.9298 | 29.5908 |
| Murwi | town | -2.8859 | 29.2028 |
| Musigati | town | -3.0673 | 29.4595 |
| Musongati | town | -3.7274 | 30.0930 |
| Mutaho | town | -3.1437 | 29.8664 |
| Mutambu | town | -3.5305 | 29.4283 |
| Mutimbuzi | town | -3.2877 | 29.3241 |
| Mutumba | town | -3.1977 | 30.2265 |
| Muzye | town | -3.9854 | 30.1314 |
| Mwakiro | town | -3.1306 | 30.2909 |
| Mwumba | town | -2.8605 | 29.7917 |
| Ndava | town | -3.3784 | 29.7800 |
| Ntahangwa | town | -3.3590 | 29.3657 |
| Ntega | town | -2.6080 | 29.9938 |
| Nyabihanga | town | -3.4694 | 29.8081 |
| Nyabikere | town | -3.2654 | 30.1120 |
| Nyabiraba | town | -3.4547 | 29.4606 |
| Nyabitsinda | town | -3.5387 | 30.2742 |
| Nyamurenza | town | -2.8246 | 29.8651 |
| Nyanza Lac | town | -4.3385 | 29.6047 |
| Nyarusange | town | -3.5781 | 29.8092 |
| Rugazi | town | -3.2429 | 29.4092 |
| Rugombo | town | -2.8130 | 29.0822 |
| Ruhehe | town | -2.4371 | 30.0338 |
| Ruhororo | town | -3.0519 | 29.8857 |
| Rusaka | town | -3.4401 | 29.6319 |
| Rutegama | town | -3.3039 | 29.7491 |
| Rutovu | town | -3.8811 | 29.8473 |
| Ryansoro | town | -3.7124 | 29.7916 |
| Shombo | town | -3.2546 | 30.0495 |
| Songa | town | -3.8597 | 29.7200 |
| Tangara | town | -2.9222 | 29.9745 |
| Vugizo | town | -4.1717 | 29.7063 |
| Vumbi-Bukuba | town | -2.6866 | 30.1025 |
| Vyanda | town | -4.1036 | 29.6059 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
