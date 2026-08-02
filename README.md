# GeoFlight Planner

Planificador de vuelos fotogramétricos para drones DJI Mini 4 Pro y Mini 5 Pro.
Dibujas un área en el mapa, ajustas dos o tres parámetros y te llevas un `.kmz`
listo para importar en DJI Fly.

**Corre entero en el navegador.** No hay servidor, no hay que instalar Python, y
ni el polígono ni la misión salen de tu máquina.

---

## Objetivo

Que alguien sin formación en fotogrametría pueda planificar una misión decente:

1. Dibujar el área de interés en el mapa
2. Ajustar resolución y solapamiento
3. Descargar el KMZ y volar

---

## Arquitectura

Todo el cálculo pesado vive en un **Web Worker**, para que la interfaz no se
congele mientras se generan cientos de waypoints.

```mermaid
flowchart LR
    subgraph UI["Hilo principal — React"]
        MAP["MapView (ArcGIS)"]
        CONFIG["ConfigPanel"]
        HOOK["useMission"]
        CLIENT["workerClient"]
    end

    subgraph WORKER["Web Worker"]
        PATTERNS["patterns/ — grid, doubleGrid, corridor, orbit"]
        TRANSF["coordinateTransformer (proj4)"]
        SIMPL["waypointSimplifier"]
        WPML["wpmlBuilder"]
        KMZ["kmzPackager (jszip)"]
    end

    MAP --> HOOK
    CONFIG --> HOOK
    HOOK --> CLIENT
    CLIENT -->|postMessage| PATTERNS
    PATTERNS --> TRANSF --> SIMPL --> WPML --> KMZ
    KMZ -->|Blob| CLIENT
    CLIENT --> DL["Descarga .kmz"]
    DL --> DJI["DJI Fly"] --> DRONE["Drone"]
```

`workerClient.ts` envuelve el `postMessage` en una API de promesas, así que desde
React se llama como si fuera una función normal.

---

## Estructura

```
geoflight/
├── docs/
│   └── DJI_KMZ_FORMAT.md          # El formato, documentado
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── Map/MapView.tsx     # Mapa y dibujo del área
    │   │   ├── ConfigPanel/        # Controles
    │   │   ├── Preview/
    │   │   └── Export/
    │   ├── hooks/useMission.ts     # Estado y validaciones
    │   ├── services/
    │   │   ├── calculator.ts       # Cálculos fotogramétricos
    │   │   └── workerClient.ts     # Puente con el worker
    │   ├── worker/
    │   │   ├── mission.worker.ts   # Punto de entrada del worker
    │   │   ├── patterns/           # grid · doubleGrid · corridor · orbit
    │   │   └── services/           # coordinateTransformer · waypointSimplifier
    │   │                           # wpmlBuilder · kmzPackager
    │   └── types/index.ts          # CAMERA_PRESETS y tipos
    ├── package.json
    └── tsconfig.json
```

No hay carpeta `backend/`. Los cálculos que antes vivían en Python se migraron a
TypeScript y corren en el worker — así lo dice el propio `calculator.ts`.

---

## Ponerlo a andar

```bash
cd geoflight/frontend
npm install
npm run dev          # http://localhost:5173
```

Eso es todo. No hay un segundo proceso que levantar.

**Build de producción:**

```bash
npm run build        # queda en dist/
```

`dist/` es estático: sirve desde donde quieras (Vercel, Netlify, Pages, un nginx
cualquiera). No necesita runtime.

---

## Tests

```bash
cd geoflight/frontend
npm run test         # Vitest en modo watch
npm run test:run     # una pasada, para CI
npm run lint
```

Hay pruebas sobre lo que más duele si se rompe: los patrones `grid` y
`doubleGrid`, el `coordinateTransformer`, el `waypointSimplifier`, el
`wpmlBuilder` y el `kmzPackager`.

---

## Patrones de vuelo

| Patrón | Uso | Descripción |
|--------|-----|-------------|
| **Grid** | Ortomosaicos, agricultura | Líneas paralelas en zigzag |
| **Double Grid** | Modelos 3D, reconstrucción | Dos pasadas perpendiculares |
| **Corridor** | Carreteras, ríos, tuberías | Líneas paralelas al eje largo |
| **Orbit** | Torres, edificios, monumentos | Círculos concéntricos |

---

## Parámetros

| Parámetro | Rango | Default | Descripción |
|-----------|-------|---------|-------------|
| GSD | 0,5–5,0 cm/px | 2,0 | Resolución en el terreno |
| Solapamiento frontal | 50–90 % | 75 % | Entre fotos de una misma línea |
| Solapamiento lateral | 50–90 % | 65 % | Entre líneas |
| Ángulo | 0–359° | 0° | Dirección de vuelo |

**Avanzados:** override de altitud (recalcula el GSD), override de velocidad,
gimbal pitch (−90° es nadir) y acción final (RTH, aterrizar, hover).

La cadena de cálculo, que está en `services/calculator.ts`:

```mermaid
flowchart LR
    GSD["GSD cm/px"] -->|altitud = GSD × focal × ancho_px / ancho_sensor × 100| ALT["Altitud m"]
    ALT --> FOOT["Footprint m²"]
    FOOT --> SPACING["Separación entre fotos"]
    FOOT --> LINES["Separación entre líneas"]
    SPACING --> SPEED["Velocidad máxima"]
```

---

## Cómo modificar

### Agregar un dron

Todo en un solo archivo: `frontend/src/types/index.ts`.

```typescript
// 1. Amplía el tipo
export type DroneModel = 'mini_4_pro' | 'mini_5_pro' | 'nuevo_drone';

// 2. Agrega su ficha a CAMERA_PRESETS
nuevo_drone: {
  name: 'DJI Nuevo Drone',
  sensor_width_mm: 9.59,
  sensor_height_mm: 7.19,
  focal_length_mm: 6.72,
  image_width_px: 8064,
  image_height_px: 6048,
  drone_enum_value: 0,      // ID interno de DJI
  payload_enum_value: 0,    // ID de la cámara
  min_interval_12mp: 2.0,
  min_interval_48mp: 5.0,
},
```

### Agregar un patrón

1. Crear `frontend/src/worker/patterns/nuevoPatron.ts`
2. Partir de `basePattern.ts`
3. Registrarlo en `mission.worker.ts`
4. Agregar el botón en `ConfigPanel.tsx`
5. Escribirle una prueba, como tienen `gridPattern` y `doubleGridPattern`

### Tocar los cálculos

`frontend/src/services/calculator.ts` — de GSD a altitud, footprint y
separaciones.

### Tocar el mapa

`frontend/src/components/Map/MapView.tsx` — widgets de ArcGIS (Sketch, Home,
Locate, BasemapGallery, ScaleBar) y las capas gráficas.

---

## Formato KMZ

```
mission.kmz (ZIP)
└── wpmz/
    ├── template.kml    # Metadatos de la misión
    └── waylines.wpml   # Waypoints ejecutables
```

Detalle completo en [`geoflight/docs/DJI_KMZ_FORMAT.md`](geoflight/docs/DJI_KMZ_FORMAT.md).

**Instalarlo en el dron:**

1. Descargar el `.kmz`
2. Copiarlo a `/Android/data/dji.go.v5/files/waypoint/`
3. DJI Fly → Waypoint → Importar

---

## Límites

| Restricción | Valor | Nota |
|-------------|-------|------|
| Máx. waypoints | 99 | Límite de DJI Fly |
| Intervalo mínimo 12 MP | 2 s | Fijo |
| Intervalo mínimo 48/50 MP | 5 s | Fijo |
| Altitud recomendada | ≤ 120 m | Regulación en la mayoría de países |

---

## Drones soportados

Valores tomados de `CAMERA_PRESETS` en `frontend/src/types/index.ts`:

| Modelo | Sensor | Resolución | `drone_enum_value` | `payload_enum_value` |
|--------|--------|-----------|--------------------|----------------------|
| DJI Mini 4 Pro | 1/1.3″ · 9,59 × 7,19 mm | 8064 × 6048 (48 MP) | 91 | 68 |
| DJI Mini 5 Pro | 1″ · 13,20 × 8,80 mm | 8192 × 6144 (50 MP) | 100 | 80 |

> **Ojo con esos dos últimos números.** En el código están marcados como
> `estimated`. Son los identificadores con los que DJI reconoce el dron y la
> cámara dentro del KMZ, así que si no coinciden con los que espera tu firmware,
> la misión puede no importar. Si tienes uno de estos drones y los confirmas —o
> los desmientes— es la contribución más útil que le puedes hacer a este repo.

---

## Stack

- **React 18 + TypeScript 5**, empaquetado con **Vite 5**
- **@arcgis/core 4.34** — mapa, dibujo del área y widgets
- **proj4** — transformación de coordenadas
- **jszip** — empaqueta el KMZ en el navegador
- **Vitest** — pruebas
- **Web Worker** — todo el cálculo, fuera del hilo de la interfaz

Salida: **DJI WPML/KMZ**.

---

## Licencia

MIT
