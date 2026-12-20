# Cambios

## v2026.12.3 — 2026-12-20

Corrección del corte por obras entre Xàtiva y Alcoi. Misma instantánea de OSM (1/11/2026).

- `regions/levante/history.json`: el cierre `corte-xativa-alcoi-renovacion` (desde el 24/3/2025)
  ya no incluye los 5 tramos (442 m) entre la estación de Xàtiva y la aguja de la línea de Alcoi,
  que también usa la línea València–Xàtiva. Con ellos cerrados, esa línea quedaba cortada por error
  hasta septiembre de 2027.
- Un cierre temporal ya no cierra la vía de cabecera que comparte con otra línea en servicio. Ningún
  otro evento cambia.
- El resto de ficheros y `national/` no cambian byte a byte.

## v2026.12.2 — 2026-12-20

Conexión ibérica de Alicante con Murcia del Carmen y Águilas en 2020. Misma instantánea de OSM
(1/11/2026).

- `regions/levante/`: cuatro conectores cierran huecos de mapeo de 200, 41, 30 y 249 m junto a
  Murcia y Águilas, donde la vía de ancho ibérico está en OSM a los dos lados. Con ellos vuelven a
  existir las rutas Alicante–Murcia del Carmen (C-1) y Murcia del Carmen–Águilas (C-2) que estaban
  en servicio el 14/12/2020. La construcción falla si se pierde alguna de las dos.
- `network.json`: 4 tramos nuevos (0,5 km); ningún id de tramo, nudo o estación desaparece ni
  cambia.
- `stations.json`: Murcia del Carmen pertenece ahora a la red convencional, además de a la de alta
  velocidad.
- `tracks.geojson`: cambia el reparto entre tramos o la fecha de 9 vías junto a Murcia. En 6 de
  ellas, un cambio fechado el 19/12/2022 pasa a tener fecha aproximada (la de la instantánea).
- `history.json`, `id_equivalences.json` y `national/` no cambian byte a byte.

## v2026.12.1 — 2026-12-07

Número de vías conocido en todos los tramos. Misma instantánea de OSM (1/11/2026).

- `network.json`: ningún tramo lleva ya `tracks` en `unknown`. En OSM cada vía física es una vía
  de OSM y la etiqueta `tracks` solo se usa cuando varias se dibujan con una línea: un tramo cuyo
  corredor tiene una sola vía sin etiqueta tiene una vía, y las agujas también. El valor de
  `tracks` no cambia en ningún tramo; solo deja de marcarse como desconocido. `regions/levante/`:
  337 tramos (505 km); `national/`: 3404 tramos (5708 km).
- `report.json` gana `tracks_by_source` (tramos y km según el origen del número de vías: `tag`,
  `counted`, `single_way` o `connector`), descrito en `schemas/report.schema.json`.
- Los ids de tramos y estaciones no cambian. `history.json`, `stations.json` y `tracks.geojson`
  no cambian byte a byte.

## v2026.12.0 — 2026-12-07

Nueva capa de vías de OSM (`tracks.geojson`, opcional). Misma instantánea de OSM (1/11/2026).

- Nuevo fichero `tracks.geojson` en `regions/levante/` y `national/`, con su esquema
  `schemas/tracks.schema.json`: cada vía de OpenStreetMap (generales, apartaderos, playas de vías,
  ramales y escapes, también las de uso industrial, militar, turístico o de pruebas), con sus
  atributos de OSM, el intervalo de fechas en que existe y su reparto entre los tramos de
  `network.json` (o ninguno, si la vía no forma parte de la red). Descrito en el README.
- `regions/levante/`: 4526 versiones de vías (2054 iguales en 2020 y ahora, 860 solo de 2020 y
  1612 solo actuales); el 99,9 % de los km de vías generales queda ligado a un tramo. 1,85 MB.
- `national/`: 42.851 vías actuales; el 99,5 % de los km de vías generales, ligado. 18,3 MB.
- `report.json` gana la sección `tracks` (km por clase, vías generales sin tramo, fechas).
  El resto de ficheros no cambia byte a byte.

## v2026.11.4 — 2026-11-24

Estaciones del dataset nacional que no llegaban a ninguna otra. Misma instantánea de OSM (1/11/2026).

- `national/`: de diez estaciones sin camino a ninguna otra queda solo Luchon (Francia, su línea
  sale del recorte de la península). Vuelven a enlazar Granada, Bilbao La Concordia, Monforte de
  Lemos, Huércal-Viator, Cortes de la Frontera, Santo Estevo do Sil, Estivella - Albalat dels
  Tarongers, Manresa-Viladordis y Ossès-St Martin d'Arrossa: se cosen los cortes de mapeo de
  hasta 400 m (como en las regiones), los tramos de pocos centímetros ya no parten la red y se
  conservan las vías de paso de FGC que OSM etiqueta como apartado. Aparecen Igualada,
  Salou-Port Aventura y Sant Vicenç | Castellgalí: 1.613 estaciones. Se conserva el 99,1 % de los
  ids de tramos y todos los de estaciones.
- `regions/levante/`: en La Encina, un extremo suelto y un nudo a 30 cm pasan a ser un solo nodo
  (2 tramos con id nuevo, en `id_equivalences.json`). Estaciones e historia sin cambios.

## v2026.11.3 — 2026-11-24

Estaciones sin nombre en OSM en el dataset nacional. Misma instantánea de OSM (1/11/2026).

- `national/`: las estaciones que no tienen ningún nombre en OSM lo toman de su parada de
  Cercanías de Renfe (el resto de nombres no cambia). Aparecen Crevillente (con el mismo id que
  en `regions/levante/`), Aguda, Barros y Hernani-Erdia: 1.610 estaciones. La red no cambia.
  `sources.json` registra el GTFS de Cercanías como fuente.
- `regions/levante/`: sin cambios.

## v2026.11.2 — 2026-11-23

Conectividad corregida en el Levante. Misma instantánea de OSM (1/11/2026).

- `regions/levante/`: Xàtiva vuelve a enlazar con la línea hacia València y con el ramal de
  Alcoi (tenía una sola estación vecina). En la red del 14/12/2020, Villena AV llega a Alicante y
  Requena-Utiel a València Joaquín Sorolla: solo quedan sin estaciones vecinas Elche AV y Callosa
  de Segura-Cox, abiertas en 2021. Aparecen algunos tramos de 2020 que antes se perdían junto a
  una línea paralela de otro tipo; los que no tienen evento figuran como huecos en `report.json`.
  Se conserva el 99,8 % de los ids de tramos (los cambiados están en `id_equivalences.json`).
- `national/`: mismas estaciones; ids de tramos casi sin cambios (98,5 %).

## v2026.11.1 — 2026-11-23

Corrección de la historia del Levante. Misma instantánea de OSM (1/11/2026).

- `regions/levante/`: la red a 14/12/2020 vuelve a ser la real. El corredor Valencia–Alicante
  de ancho estándar (2027) ya no oculta la LAV Madrid–Alicante ni el acceso a Joaquín Sorolla; la
  variante Xàtiva–La Encina abre solo su trazado nuevo; la antigua línea 300 por Moixent está en
  servicio en 2020 y cierra el 9/9/2023 (nuevo cambio con fuente). Solo quedan sin tramos en
  servicio al inicio Elche AV y Callosa de Segura-Cox, abiertas en 2021. 116 estaciones (vuelve
  Balsicas-Mar Menor); 396 km de alta velocidad en servicio hoy (la línea 300 está en obras).
- Estaciones mejor ancladas: prefieren la vía en servicio frente a una obra cercana y la
  convencional frente a una LAV paralela, y nunca se anclan a una aguja.
- `national/`: 1.606 estaciones. Vuelven cinco que se perdían ancladas a agujas (Os Peares,
  Barra de Miño, Irauregi-Alonsotegi, Monistrol Enllaç y Can Feu-Gràcia) y dejan de publicarse
  nueve sin nombre en OSM, que salían con su id como nombre.

## v2026.11.0 — 2026-11-23

Primera versión.

- `regions/levante/`: Alicante, Murcia y Valencia. Instantánea de OSM del 1/11/2026 e inicio el
  14/12/2020. 916 km convencional, 421 km de alta velocidad y 20 km de ancho métrico (incluidos
  los tramos de frontera); 115 estaciones en una única red conectada; 8 cambios con fecha.
- `national/`: red peninsular simplificada, unos 16.000 km y 1.610 estaciones.
- `schemas/`: esquemas (versión de esquema 1).
