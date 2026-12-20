# GeoFlight Planner

Planificador de vuelos fotogramétricos para **DJI Mini 4 Pro** y **Mini 5 Pro**, gratis y en el navegador: dibujas
el área, eliges la resolución que necesitas y descargas un KMZ de waypoints para DJI Fly. Sin cuenta, sin
suscripción y sin servidor: todo se calcula en tu navegador.

**Pruébalo:** https://waypoints-dji.vercel.app

Es para quien tiene un Mini y quiere sacar un ortomosaico o un modelo 3D sin pagar una app de mapeo: la app
convierte «quiero 2 cm por píxel con 75 % de traslape» en altura, velocidad, separación entre líneas y la ruta.

## Cómo se usa

1. Dibuja el área con el polígono o el rectángulo (arriba a la derecha del mapa).
2. Elige el drone, el patrón y el GSD; ajusta el traslape frontal y lateral si hace falta.
3. **Generar misión**: verás la ruta y los parámetros calculados (altura, velocidad, fotos, tiempo).
4. **Descargar KMZ**.

### Cargarla en DJI Fly

DJI Fly no tiene un botón para importar rutas, así que se reemplaza una misión guardada:

1. En DJI Fly crea una misión de waypoints cualquiera (dos puntos basta) y guárdala.
2. En el control o el teléfono abre `Android/data/dji.go.v5/files/waypoint/`: la misión nueva es la carpeta más
   reciente, con un `.kmz` adentro.
3. Reemplaza ese `.kmz` por el que descargaste, con el mismo nombre de archivo.
4. Abre la misión en DJI Fly y revisa la ruta en el mapa antes de despegar.

Es el mismo procedimiento que documentan Litchi y el Drone Tasking Manager de HOT. Una actualización de DJI Fly
puede romperlo.

## Patrones

| Patrón | Para qué | Cómo vuela |
|--------|----------|------------|
| **Grid** | Ortomosaico, agricultura | Líneas paralelas en zigzag |
| **Doble** | Modelos 3D | Dos pasadas perpendiculares |
| **Corredor** | Vías, ríos, tuberías | Líneas paralelas al eje largo |
| **Órbita** | Torres, edificios, monumentos | Círculos alrededor del objeto |

## Lo que calcula

Del GSD sale la altura (con el sensor y la focal de cada drone); de la altura, la huella de cada foto; de la huella
y el traslape, la separación entre fotos y entre líneas; y de la separación y el intervalo mínimo de disparo
(2 s a 12 MP, 5 s a 48 MP), la velocidad máxima. En opciones avanzadas puedes fijar la altura o la velocidad a mano,
el ángulo del gimbal y qué hace el drone al terminar.

## Límites, dichos de frente

- **DJI Fly no dispara por distancia ni por intervalo desde la ruta.** El KMZ toma la primera foto en el primer
  waypoint; para el resto, activa el disparo por intervalo de la cámara (el modo temporizador de la app ajusta la
  velocidad a ese intervalo).
- **Máximo 99 waypoints** por misión en DJI Fly: en áreas grandes, la app simplifica la ruta o hay que partirla.
- **El identificador del drone en el KMZ** es el que DJI Fly usa para todos sus drones (68, sin `payloadInfo`),
  como lo hace el Drone Tasking Manager de HOT, probado en Mini 4 Pro y Mini 5 Pro. Si tu DJI Fly rechaza la
  misión, abre un issue con el modelo y la versión de la app.
- Las alturas son relativas al punto de despegue: en terreno con pendiente, la resolución cambia a lo largo del
  área. Respeta la altura máxima y las zonas restringidas de tu país (en Colombia, Aerocivil, RAC 100).

## Desarrollo

```bash
cd geoflight/frontend
npm install
npm run dev        # http://localhost:5173
npm run test:run   # 67 pruebas (patrones, transformación de coordenadas, WPML, KMZ)
npm run build
```

React 18 + TypeScript + Vite, mapa con el ArcGIS Maps SDK for JavaScript, y un Web Worker que genera los
patrones, reproyecta (proj4) y empaqueta el KMZ (JSZip) sin bloquear la interfaz. La estructura del código está en
[`geoflight/frontend/README.md`](geoflight/frontend/README.md) y el formato KMZ/WPML, etiqueta por etiqueta, en
[`geoflight/docs/DJI_KMZ_FORMAT.md`](geoflight/docs/DJI_KMZ_FORMAT.md).

Antes había un backend en FastAPI; desde enero de 2026 todo corre en el cliente y el backend se borró.

## Licencia

Código bajo [Apache-2.0](LICENSE). Hecho por [GeoAI LATAM](https://geoailatam.terrnova.com).
