# public/data

Datos **abiertos** versionados que el visor sirve tal cual. Algunos se regeneran con `npm run data`
o con la GitHub Action *Actualizar datos OSM* (cada lunes). No edites estos ficheros a mano.

| Fichero | Contenido | Origen | Licencia |
|---|---|---|---|
| `municipios.geojson`, `comarca.geojson` | Los 30 municipios y el contorno de la comarca | `scripts/comarca.py` (OSM vía Overture Maps; población INE) | ODbL |
| `nombres-baix.geojson` | Comercios y empresas con nombre | `scripts/comarca.py` | ODbL |
| `turismo-baix.jsonld` | POIs en ontología SEGITTUR (lo crea `npm run data:osm`) | OSM (Overpass) | ODbL |
| `poligonos-industriales.geojson` | Contornos de los polígonos industriales | OSM (Overpass) | ODbL |
| `usos-suelo.geojson`, `usos-suelo.json` | % y polígonos de usos del suelo por municipio (bosque, parques, empresas, ciudad, emblemáticos, agrícola, río, otros) | `scripts/usos-suelo.py` (OSM + ESA WorldCover 2021) | ODbL · CC BY 4.0 |
| `empresas-baix.json` | Empresas de la comarca: solo nombre, municipio, actividad, web y posición | `scripts/importar-sabi.py` | **Licencia SABI · no redistribuir** |

El catálogo completo de fuentes está en [`docs/datos.md`](../../docs/datos.md).
