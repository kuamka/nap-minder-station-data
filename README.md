# NapMinder station data

The railway station data used by NapMinder, a train alarm app by Kuamka Ltd, published under
the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). The full
text is in [`LICENSE`](LICENSE).

These are the same files the app ships. Each has a `version`, which goes up when its data changes.

| File | Version |
| --- | --- |
| [`uk-national-rail.json`](uk-national-rail.json) | 2 |
| [`eu-trainline.json`](eu-trainline.json) | 26 |

## `uk-national-rail.json`

Stations in Great Britain, derived from
[davwheat/uk-railway-stations](https://github.com/davwheat/uk-railway-stations). We keep each
station's name, CRS code and coordinates, and add an ID.

| Field in `stations` | Meaning |
| --- | --- |
| `id` | `GB-NR-` followed by the CRS code |
| `name` | Station name |
| `code` | CRS code |
| `country` | ISO 3166-1 alpha-2 code |
| `lat`, `lon` | Coordinates in decimal degrees |

## `eu-trainline.json`

Corrections to European station names and main-station flags, derived from
[trainline-eu/stations](https://github.com/trainline-eu/stations). It has no stations of its own:
`overrides` is keyed by station ID, made of a country code, `WD` and the station's
[Wikidata](https://www.wikidata.org/) item. For example, `FR-WD-Q957709` is
[Q957709](https://www.wikidata.org/wiki/Q957709).

| Field in `overrides` | Meaning |
| --- | --- |
| `name` | Name to show instead of the one from Wikidata |
| `main` | `true` for a city's main station |
| `served` | `true` if passenger trains call there, even where Wikidata suggests otherwise |

## Credits

- [davwheat/uk-railway-stations](https://github.com/davwheat/uk-railway-stations), ODbL 1.0,
  itself derived from Trainline's data
- [trainline-eu/stations](https://github.com/trainline-eu/stations), © Trainline, ODbL 1.0

Trainline [lists its own sources](https://github.com/trainline-eu/stations#licence) as:

- [OpenStreetMap](https://www.openstreetmap.org/copyright), © OpenStreetMap contributors
- [SNCF Open Data](https://ressources.data.sncf.com/explore/dataset/referentiel-gares-voyageurs/)
- [GeoNames](https://www.geonames.org/)
- [Digitraffic](https://rata.digitraffic.fi/api/v1/metadata/stations)
- [OpenTransportData.swiss](https://opentransportdata.swiss/)
- [Swiss Federal Office of Transport](https://www.bav.admin.ch/)

## Reusing this data

You can copy, change and share it, including commercially. If you share it or a database made
from it, the ODbL asks you to credit the sources above, keep these notices and use the same
licence. [`LICENSE`](LICENSE) has the exact terms.

## Corrections

Please report station errors to the upstream projects, so everyone benefits. For anything else,
email support@kuamka.com.
