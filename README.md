<p align="center">
  <img src="docs/readme/banner.jpg" alt="Oddity: exploración lunar en 3D y planificación de misiones" width="100%">
</p>

# Oddity

**La Luna en 3D, las misiones Apolo y la planificación de aterrizajes en una sola experiencia.** Interfaz web para explorar el terreno lunar, revisar las seis expediciones Apolo y evaluar sitios, fechas y visibilidad con datos de NASA.

![Estado](https://img.shields.io/badge/estado-demo%20p%C3%BAblica-brightgreen)
![React](https://img.shields.io/badge/React-18-61DAFB)
![Vite](https://img.shields.io/badge/Vite-6-646CFF)
![Three.js](https://img.shields.io/badge/Three.js-0.187-000000)
![Cesium](https://img.shields.io/badge/Cesium-1.147-2E8B57)
![Tailwind](https://img.shields.io/badge/Tailwind-4-06B6D4)
![Python](https://img.shields.io/badge/Python-3.11-3776AB)

> **Demo pública y evaluación preliminar.** El saldo de créditos y el plan son simulados. Los cálculos de terreno, iluminación y visibilidad sirven para explorar escenarios, no para certificar la seguridad de un aterrizaje.

Oddity combina un globo lunar interactivo con teselas de NASA Trek, un archivo de las misiones Apolo y un planificador de misiones. La vista de primera persona usa CesiumJS con imagery LRO LROC y elevación LOLA del PDS; la API local en Python calcula posiciones del Sol y la Tierra con JPL Horizons y las cruza con el horizonte del terreno. El explorador **MOON** se publica como una segunda página en `/moon/`.

## Capturas

| Inicio | Home |
| :---: | :---: |
| [![Inicio](docs/readme/01-inicio.jpg)](docs/readme/01-inicio.jpg) | [![Home](docs/readme/02-home.jpg)](docs/readme/02-home.jpg) |
| Entrada inmersiva sobre el campo de estrellas: «Press any key to explore». | La Luna en 3D con los seis sitios Apolo y el lema «One small step. A world to discover.». |

| Misiones | Misión |
| :---: | :---: |
| [![Misiones](docs/readme/03-misiones.jpg)](docs/readme/03-misiones.jpg) | [![Misión](docs/readme/04-mision.jpg)](docs/readme/04-mision.jpg) |
| Archivo de las seis expediciones Apolo, con estado FAVORABLE y saldo de créditos. | Apollo 11 en el Mar de la Tranquilidad: tripulación, propósito y condiciones de aterrizaje. |

| Línea de tiempo | Planificación |
| :---: | :---: |
| [![Línea de tiempo](docs/readme/05-linea-tiempo.jpg)](docs/readme/05-linea-tiempo.jpg) | [![Planificación](docs/readme/06-planificacion.jpg)](docs/readme/06-planificacion.jpg) |
| La misión contada como una secuencia tipográfica, del despegue al regreso. | «Trip planning»: tipo de misión, sitio, fecha, visibilidad y resumen del plan. |

| Visibilidad | Superficie |
| :---: | :---: |
| [![Visibilidad](docs/readme/07-visibilidad.jpg)](docs/readme/07-visibilidad.jpg) | [![Superficie](docs/readme/08-superficie.jpg)](docs/readme/08-superficie.jpg) |
| «Environment and visibility»: Sol y Tierra sobre el horizonte del terreno, con margen y serie diaria. | Primera persona: imagery LRO LROC, relieve LOLA, tour, demo de aterrizaje y ajustes de imagen. |

<p align="center">
  <a href="docs/readme/09-atlas.jpg"><img src="docs/readme/09-atlas.jpg" alt="Explorador MOON con globo lunar y capas de NASA Trek" width="82%"></a><br>
  <em>Explorador MOON independiente: globo WMTS, capas LRO WAC y LOLA DEM, y sitios con imagery NAC.</em>
</p>

Las capturas se tomaron a 1440 × 900 px en la demo pública. El saldo de créditos y el plan son simulados; los datos de terreno y visibilidad dependen de la cobertura de LOLA y de las consultas disponibles en JPL Horizons.

## Qué incluye

- **Luna interactiva:** globo 3D con teselas de NASA Trek, marcadores de misión y selección de puntos por coordenadas.
- **Archivo Apolo:** las seis misiones que alunizaron, con tripulación, vehículo, propósito, fechas y sitio histórico.
- **Ficha de misión:** carrusel, propósito, condiciones de aterrizaje, pendiente máxima y posición del Sol y la Tierra.
- **Línea de tiempo:** despegue, alunizaje, primeros pasos y regreso, con ilustraciones del archivo de NASA.
- **Planificación de misión:** nombre, tipo de misión (robótica, tripulada corta o larga), sitio de aterrizaje, fecha y hora, visibilidad ambiental y resumen.
- **Evaluación del sitio:** pendiente, horizonte del terreno, iluminación solar y línea de vista directa a la Tierra.
- **Primera persona:** CesiumJS con imagery LRO LROC de hasta ~0.65 m/píxel, elevación LOLA de 16 bits, tour, demo de aterrizaje y controles WASD.
- **Ajustes de imagen:** contraste, exageración vertical y detalle sintético calibrado con la rugosidad real de LOLA.
- **Cielo lunar:** 5.044 estrellas del catálogo Yale Bright Star hasta magnitud 6, orientadas con la rotación IAU de la Luna.
- **Explorador MOON:** página independiente en `/moon/` con cinco niveles de calidad, teselas WMTS, sitios NAC y primera persona.
- **Exportación:** plan de misión en PDF con jsPDF cuando el saldo de créditos lo permite.
- **Herramientas CLI:** catálogo, comparación de sitios y comparación de periodos desde la terminal.
- **Créditos simulados:** el saldo inicial es de 100 créditos y algunos pasos avanzados aparecen bloqueados en el plan gratuito.

## Cómo funciona

1. **La interfaz elige un punto.** El globo de Oddity usa 256 teselas de NASA Trek (128 de imagen LRO WAC y 128 de relieve LOLA); el GLB queda como respaldo mientras se descargan.
2. **La ficha evalúa el sitio.** `POST /api/scene` devuelve pendiente, horizonte del terreno y posiciones del Sol y la Tierra para la fecha calculada.
3. **La planificación cruza fecha y terreno.** `POST /api/visibility-day` calcula la visibilidad a lo largo del día y `POST /api/alternatives` busca sitios cercanos.
4. **Los datos llegan de NASA.** JPL Horizons aporta efemérides; el PDS entrega la elevación LOLA de 16 bits a través del proxy `/pds`, que debe conservar la cabecera `Range`.
5. **La primera persona renderiza el terreno.** CesiumJS usa el elipsoide lunar, imagery LRO LROC y el modelo LOLA; por debajo de la resolución del DEM se añade detalle sintético calibrado.
6. **La API cachea para no repetir consultas.** Horizons se guarda en `.cache/horizons.sqlite3` y las ventanas LOLA en `.cache/lola`.
7. **MOON se compila aparte.** Vite genera dos páginas (`index.html` y `moon/index.html`) y copia los recursos de Cesium a `/cesium`.

La API en Python usa solo la biblioteca estándar. Las consultas nuevas a Horizons están limitadas a su cobertura histórica y hasta 75 días en el futuro; las escenas precalculadas de `data/apollo_scenes.json` se pueden ver sin volver a calcularlas.

## Stack tecnológico

| Capa | Tecnología | Uso |
| --- | --- | --- |
| Interfaz | React 18.3 · Vite 6 · Tailwind CSS 4 | Pantallas, paneles, estado y build. |
| 3D | three 0.187 · @react-three/fiber · @react-three/drei | Globo lunar, teselas y marcadores. |
| Superficie | CesiumJS 1.147 | Primera persona, terreno LOLA e imagery LRO. |
| Movimiento | framer-motion 11 · lucide-react | Transiciones, paneles e iconos. |
| Documentos | jsPDF 4.2 | Exportación del plan de misión. |
| API local | Python 3.10+ (solo stdlib) | Escenas, alternativas, visibilidad y caché. |
| Datos | NASA Trek · LOLA PDS · JPL Horizons · Yale Bright Star | Imagery, elevación, efemérides y cielo. |
| Despliegue | Vercel · Render | Dos páginas estáticas y servicio Python. |

## Requisitos

- **Node.js 18 o superior** y npm.
- **Python 3.10 o superior** para la API local y las herramientas CLI.
- Conexión a internet para consultas nuevas a Horizons, teselas de NASA Trek y datos LOLA. Las escenas históricas precalculadas funcionan sin recalcular.
- En producción, un proxy equivalente para `/pds` hacia `https://pds-geosciences.wustl.edu` que reenvíe `Range`, y Cesium servido bajo `/cesium`.

## Desarrollo local

Instala las dependencias del frontend:

```powershell
npm install
```

Inicia la API lunar en una terminal:

```powershell
python lunar_api.py
```

Inicia Vite en otra:

```powershell
npm run dev
```

Abre <http://localhost:5173>. El proxy de desarrollo envía `/api` a `http://127.0.0.1:8000` y `/pds` al servicio de datos planetarios de NASA. El explorador MOON está en <http://localhost:5173/moon/>.

## Build y despliegue

```powershell
npm run build
npm run preview
```

El build genera las páginas de Oddity y MOON en `dist/`. Para desplegar en otro servidor, configura el proxy de `/pds` y conserva la cabecera `Range`; sin ella no se puede leer la elevación LOLA. Cesium se sirve desde `/cesium`.

El sitio público vive en <https://oddity-nasa.vercel.app/>. `render.yaml` define el servicio Python `lunar-navigator-api` con `pip install -r requirements.txt` y `python lunar_api.py`; la API no necesita dependencias externas.

## Herramientas de línea de comandos

Lista el catálogo histórico:

```powershell
python lunar_navigator.py catalog list
```

Consulta una misión:

```powershell
python lunar_navigator.py catalog show apollo-11
```

Compara dos sitios con los datos de ejemplo:

```powershell
python lunar_navigator.py compare-sites --csv data/muestras_ejemplo.csv --site-a polar-a --site-b polar-b --start 2025-01-01T00:00:00Z --end 2025-01-01T00:02:00Z
```

Para comparar dos periodos en el mismo sitio, usa `compare-periods` con `--site`, `--start-a`, `--end-a`, `--start-b` y `--end-b`. Las fechas deben incluir la zona UTC en formato ISO 8601.

## Datos y caché

- `data/apollo_scenes.json`: evaluaciones precalculadas de los sitios Apolo.
- `data/apollo_sites.json` y `data/missions.json`: catálogos de sitios y misiones.
- `.cache/lola`: parches locales de elevación LOLA, descargados según se necesiten.
- `.cache/horizons.sqlite3`: caché local de las consultas a Horizons.

Si LOLA no cubre una ubicación, la aplicación puede mostrar ángulos relativos al horizonte geométrico y marcar la visibilidad basada en terreno como indeterminada.

## Estructura

```text
.
├── src/                     interfaz Oddity
│   ├── componentes/         inicio, misiones, planificación, superficie y luna
│   ├── data/missions.js     catálogo de las seis misiones Apolo
│   └── estilos/             tokens y estilos por pantalla
├── moon/                    explorador MOON independiente (/moon/)
├── data/                    catálogos, muestras y escenas precalculadas
├── scripts/                 preparación de datos y utilidades
├── lunar_api.py             API local de escenas y visibilidad
├── lunar_navigator.py       herramientas de línea de comandos
├── lunar_terrain.py         lectura y evaluación de terreno LOLA
├── docs/readme/             banner y capturas del README
├── render.yaml              servicio Python en Render
└── vite.config.js           proxy /api y /pds, dos páginas y Cesium
```

## Alcance y limitaciones

- Las evaluaciones son un cribado preliminar, no una certificación de seguridad de aterrizaje.
- La resolución del modelo LOLA no representa rocas, cráteres pequeños, estabilidad de las patas ni todas las condiciones de una ventana de descenso.
- El detalle por debajo de ~10–30 m en primera persona es sintético y está calibrado con la rugosidad real de LOLA; hay un ajuste para atenuarlo.
- El saldo de créditos y el plan gratuito son parte de la demo, no un sistema de pago real.
- Las consultas nuevas a Horizons están limitadas a su cobertura histórica y hasta 75 días en el futuro.

## Documentación y enlaces

- **Demo:** <https://oddity-nasa.vercel.app/>
- **Explorador MOON:** [`moon/README.md`](moon/README.md)
- **Escenas Apolo:** `data/apollo_scenes.json`
- **Datos de elevación:** NASA PDS Geosciences, modelo LOLA.
- **Efemérides:** JPL Horizons.
- **Imagery:** NASA Trek, mosaicos LRO WAC y LROC.

No hay scripts de test o lint configurados en el frontend; la verificación actual es `npm run build`. Los tests del explorador MOON se ejecutan con `node moon/src/surface/microRelief.test.mjs` y `node moon/src/surface/lunarOrientation.test.mjs`.

## Licencia

Proyecto personal de demostración. No hay una licencia comercial definida.
