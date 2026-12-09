# Trinidad and Tobago — OpenStreetMap places and cities

The named places and the cities of **Trinidad and Tobago** (TT), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 17,121 places in 2 part(s) of this repository
- 360 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **5 cities**, **25 towns** and 330 smaller settlements, 360 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Chaguanas | city | 10.5147 | -61.4077 |
| Chaguanas | city | 10.5370 | -61.4000 |
| Port of Spain | city | 10.6573 | -61.5180 |
| San Fernando | city | 10.2807 | -61.4646 |
| Scarborough | city | 11.1853 | -60.7350 |
| Arima | town | 10.6372 | -61.2830 |
| Blanchisseuse | town | 10.7985 | -61.3134 |
| Buccoo | town | 11.1829 | -60.8030 |
| Charlotteville | town | 11.3223 | -60.5473 |
| Couva | town | 10.4188 | -61.4512 |
| Couva | town | 10.4223 | -61.4587 |
| Crown Point | town | 11.1589 | -60.8346 |
| Debe | town | 10.2107 | -61.4515 |
| Diego Martin | town | 10.7358 | -61.5585 |
| Fyzabad | town | 10.1803 | -61.5468 |
| La Brea | town | 10.2371 | -61.6159 |
| Mayaro | town | 10.3028 | -61.0081 |
| Moruga | town | 10.0886 | -61.2800 |
| Penal | town | 10.1685 | -61.4526 |
| Piarco | town | 10.6047 | -61.3340 |
| Point Fortin | town | 10.1759 | -61.6827 |
| Princes Town | town | 10.2705 | -61.3740 |
| Rio Claro | town | 10.3058 | -61.1739 |
| Roxborough | town | 11.2495 | -60.5762 |
| San Juan | town | 10.6486 | -61.4509 |
| Sangre Grande | town | 10.5869 | -61.1284 |
| Siparia | town | 10.1441 | -61.5074 |
| Toco | town | 10.8368 | -60.9377 |
| Tunapuna | town | 10.6436 | -61.3907 |
| Valencia | town | 10.6536 | -61.1942 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
