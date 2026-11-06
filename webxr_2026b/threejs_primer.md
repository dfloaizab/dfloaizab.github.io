# Introducción a Three.js: de cero a un entorno 3D listo para WebXR

Guía práctica para empezar con Three.js: fundamentos de WebGL, instalación, escena y cámara, importación de modelos glTF y los elementos esenciales de un entorno 3D. Al final se explican los pocos cambios necesarios para llevar todo a WebXR.

> **Versión de referencia:** Three.js reciente (r160 o superior). Las rutas `three/addons/...` funcionan desde r148. Revisa siempre la [documentación oficial](https://threejs.org/docs/) para detalles de tu versión.

---

## Tabla de contenido

1. [Fundamentos: qué es WebGL y qué aporta Three.js](#1-fundamentos-qué-es-webgl-y-qué-aporta-threejs)
2. [Requisitos previos](#2-requisitos-previos)
3. [Instalación](#3-instalación)
4. [Estructura del proyecto](#4-estructura-del-proyecto)
5. [Anatomía mínima: escena, cámara y renderer](#5-anatomía-mínima-escena-cámara-y-renderer)
6. [Cámaras en detalle](#6-cámaras-en-detalle)
7. [Elementos esenciales de un entorno 3D](#7-elementos-esenciales-de-un-entorno-3d)
8. [Importar modelos glTF/GLB](#8-importar-modelos-gltfglb)
9. [Ajustes de calidad visual](#9-ajustes-de-calidad-visual)
10. [Depuración y herramientas útiles](#10-depuración-y-herramientas-útiles)
11. [Puente hacia WebXR](#11-puente-hacia-webxr)
12. [Ejercicios propuestos](#12-ejercicios-propuestos)
13. [Recursos](#13-recursos)

---

## 1. Fundamentos: qué es WebGL y qué aporta Three.js

### WebGL en pocas palabras

**WebGL** es una API del navegador (basada en OpenGL ES) que permite dibujar gráficos 2D/3D acelerados por la GPU sobre un elemento `<canvas>`. Es de muy bajo nivel: para dibujar un solo triángulo hay que escribir código considerable.

El flujo básico de renderizado (*pipeline*) es:

```
Datos (vértices, colores, UV)  →  Vertex Shader  →  Rasterización  →  Fragment Shader  →  Píxeles en pantalla
        (buffers en GPU)          (posición final)   (triángulos →      (color de cada
                                                       fragmentos)        fragmento)
```

| Concepto | Descripción |
|---|---|
| **Buffer** | Memoria en la GPU con datos de vértices (posiciones, normales, UV). |
| **Vertex shader** | Programa en GLSL que calcula la posición final de cada vértice en pantalla. |
| **Fragment shader** | Programa en GLSL que calcula el color de cada píxel/fragmento. |
| **Uniform** | Variable global enviada a los shaders (matrices, tiempo, color). |
| **Texture** | Imagen almacenada en la GPU que los shaders pueden muestrear. |
| **Matrices** | *Model* (objeto → mundo), *View* (mundo → cámara), *Projection* (cámara → pantalla). |

### Qué resuelve Three.js

Three.js es una biblioteca de JavaScript que **abstrae WebGL** (y, de forma experimental, WebGPU). Te da objetos de alto nivel: escenas, cámaras, mallas, materiales, luces, cargadores de modelos, animación, y soporte para WebXR, sin escribir shaders a mano (aunque puedes hacerlo cuando lo necesites).

### El modelo mental de Three.js

```
Scene  ← contiene →  Objetos (Mesh, Group, Light, Camera...)
  │
  └── Renderer.render(scene, camera)  →  <canvas>
```

- **Scene**: el "mundo"; un grafo de objetos en jerarquía.
- **Camera**: el punto de vista desde el que se renderiza.
- **Renderer**: dibuja la escena vista por la cámara en un canvas.
- **Mesh** = **Geometry** (forma) + **Material** (apariencia).

---

## 2. Requisitos previos

- **Node.js** 18 o superior y **npm** (`node -v`, `npm -v`).
- Editor de código (VS Code recomendado).
- Navegador moderno con WebGL2 (Chrome, Edge, Firefox).
- Conocimientos básicos de JavaScript moderno (módulos ES, `const/let`, funciones flecha, `async/await`).

---

## 3. Instalación

### Opción A (recomendada): Vite + npm

[Vite](https://vitejs.dev/) ofrece servidor de desarrollo con recarga instantánea y empaquetado listo para producción.

```bash
# 1. Crear el proyecto
npm create vite@latest mi-proyecto-three -- --template vanilla
cd mi-proyecto-three

# 2. Instalar Three.js
npm install three

# 3. Iniciar el servidor de desarrollo
npm run dev
```

El sitio quedará disponible en `http://localhost:5173`.

### Opción B: sin herramientas de compilación (CDN + import map)

Útil para pruebas rápidas o clases. Necesitas servir los archivos por HTTP (no abrir con `file://`), por ejemplo con `npx serve` o la extensión *Live Server* de VS Code.

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <title>Three.js sin build</title>
  <style> body { margin: 0; overflow: hidden; } </style>
  <script type="importmap">
    {
      "imports": {
        "three": "https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js",
        "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/"
      }
    }
  </script>
</head>
<body>
  <script type="module" src="./main.js"></script>
</body>
</html>
```

> Fija siempre una versión concreta en la URL del CDN para que tu proyecto no se rompa con actualizaciones.

---

## 4. Estructura del proyecto

```
mi-proyecto-three/
├── index.html
├── package.json
├── public/
│   └── models/
│       └── mi-modelo.glb     ← los modelos van en /public
└── src/
    ├── main.js               ← punto de entrada
    └── style.css
```

**`index.html`**

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mi primer entorno 3D</title>
</head>
<body>
  <script type="module" src="/src/main.js"></script>
</body>
</html>
```

**`src/style.css`**

```css
html, body { margin: 0; height: 100%; overflow: hidden; background: #111; }
canvas { display: block; }
```

---

## 5. Anatomía mínima: escena, cámara y renderer

Reemplaza el contenido de `src/main.js`:

```js
import './style.css';
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

// 1. ESCENA
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x202030);

// 2. CÁMARA
const camera = new THREE.PerspectiveCamera(
  60,                                     // FOV vertical (grados)
  window.innerWidth / window.innerHeight, // relación de aspecto
  0.1,                                    // near
  100                                     // far
);
camera.position.set(2, 2, 4);

// 3. RENDERER
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
document.body.appendChild(renderer.domElement);

// 4. OBJETO: un cubo
const cube = new THREE.Mesh(
  new THREE.BoxGeometry(1, 1, 1),
  new THREE.MeshStandardMaterial({ color: 0x44aa88 })
);
cube.position.y = 0.5;
scene.add(cube);

// 5. SUELO
const floor = new THREE.Mesh(
  new THREE.PlaneGeometry(10, 10),
  new THREE.MeshStandardMaterial({ color: 0x555555 })
);
floor.rotation.x = -Math.PI / 2; // el plano nace vertical; lo acostamos
scene.add(floor);

// 6. LUCES (MeshStandardMaterial necesita luz para verse)
scene.add(new THREE.AmbientLight(0xffffff, 0.4));
const sun = new THREE.DirectionalLight(0xffffff, 2);
sun.position.set(3, 5, 2);
scene.add(sun);

// 7. CONTROLES DE ÓRBITA (ratón / táctil)
const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;
controls.target.set(0, 0.5, 0);

// 8. REDIMENSIONAR
window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix(); // ¡obligatorio tras cambiar parámetros!
  renderer.setSize(window.innerWidth, window.innerHeight);
});

// 9. BUCLE DE ANIMACIÓN
const clock = new THREE.Clock();

function animate() {
  const delta = clock.getDelta(); // segundos desde el último frame
  cube.rotation.y += delta;       // animación independiente de los FPS
  controls.update();
  renderer.render(scene, camera);
}
renderer.setAnimationLoop(animate);
```

> **Importante:** usa `renderer.setAnimationLoop(animate)` en lugar de `requestAnimationFrame`. Es equivalente en web normal y **es obligatorio en WebXR**, así que conviene acostumbrarse desde ya.

### Sistema de coordenadas

- Three.js usa un sistema **de mano derecha**: **X** a la derecha, **Y** hacia arriba, **Z** hacia el observador.
- **1 unidad = 1 metro** por convención. Respetarlo facilita enormemente el trabajo posterior en WebXR.
- Las rotaciones están en **radianes** (`THREE.MathUtils.degToRad(90)`).

---

## 6. Cámaras en detalle

### `PerspectiveCamera` (la más usada)

Simula la visión humana: los objetos lejanos se ven más pequeños.

```js
new THREE.PerspectiveCamera(fov, aspect, near, far);
```

| Parámetro | Qué hace | Consejo |
|---|---|---|
| `fov` | Campo de visión vertical en grados. | 45–75 para web; en XR lo controla el dispositivo. |
| `aspect` | Ancho / alto del canvas. | Actualizar en cada `resize`. |
| `near` | Plano de recorte cercano. | No uses 0; valores como `0.1` son seguros. |
| `far` | Plano de recorte lejano. | Mantén `far/near` lo más pequeño posible para evitar *z-fighting*. |

### `OrthographicCamera`

Sin perspectiva: el tamaño no depende de la distancia. Útil para vistas técnicas, 2D o isométricas.

```js
const aspect = window.innerWidth / window.innerHeight;
const size = 5;
const ortho = new THREE.OrthographicCamera(
  -size * aspect, size * aspect, size, -size, 0.1, 100
);
```

### Orientar la cámara

```js
camera.position.set(0, 1.6, 3);
camera.lookAt(0, 1, 0); // mirar hacia un punto
```

Si usas `OrbitControls`, el control manda sobre `lookAt`: define el punto de interés con `controls.target`.

---

## 7. Elementos esenciales de un entorno 3D

### 7.1 `Object3D`: la clase base

Todo lo que vive en la escena (mallas, luces, cámaras, grupos) hereda de `Object3D` y tiene `position`, `rotation`, `scale`, `parent` y `children`.

```js
const grupo = new THREE.Group();
grupo.add(cubo, esfera);   // los hijos heredan la transformación del padre
grupo.position.x = 2;
scene.add(grupo);
```

### 7.2 Geometrías (la forma)

Primitivas incluidas: `BoxGeometry`, `SphereGeometry`, `PlaneGeometry`, `CylinderGeometry`, `ConeGeometry`, `TorusGeometry`, `CapsuleGeometry`, entre otras. También puedes crear una `BufferGeometry` propia con atributos (`position`, `normal`, `uv`), que es justamente lo que WebGL envía a la GPU.

### 7.3 Materiales (la apariencia)

| Material | Reacciona a luz | Uso típico |
|---|---|---|
| `MeshBasicMaterial` | No | Prototipos, UI, elementos "sin sombreado". |
| `MeshLambertMaterial` | Sí (simple) | Rendimiento alto, aspecto mate. |
| `MeshPhongMaterial` | Sí | Brillos especulares simples. |
| `MeshStandardMaterial` | Sí (PBR) | **Estándar recomendado**; es el que usa glTF. |
| `MeshPhysicalMaterial` | Sí (PBR+) | Vidrio, barniz, tela (clearcoat, transmission). |
| `ShaderMaterial` | Tú decides | Shaders GLSL personalizados. |

### 7.4 Texturas

```js
const loader = new THREE.TextureLoader();
const color = loader.load('/textures/ladrillo_color.jpg');
color.colorSpace = THREE.SRGBColorSpace; // solo para texturas de COLOR

const material = new THREE.MeshStandardMaterial({ map: color });
```

> Las texturas de color van en `SRGBColorSpace`; las de datos (normal, roughness, metalness, AO) se dejan en el espacio lineal por defecto.

### 7.5 Luces

| Luz | Descripción | ¿Sombras? |
|---|---|---|
| `AmbientLight` | Iluminación uniforme sin dirección. | No |
| `HemisphereLight` | Luz de cielo + luz de suelo; muy natural. | No |
| `DirectionalLight` | Rayos paralelos (el sol). | Sí |
| `PointLight` | Foco que irradia en todas direcciones (bombilla). | Sí |
| `SpotLight` | Cono de luz (linterna). | Sí |

Activar sombras requiere tres pasos:

```js
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;

sun.castShadow = true;           // la luz proyecta
cube.castShadow = true;          // el objeto proyecta
floor.receiveShadow = true;      // el suelo recibe

sun.shadow.mapSize.set(2048, 2048);
```

### 7.6 Helpers (ayudas visuales para depurar)

```js
scene.add(new THREE.AxesHelper(2));        // ejes X (rojo), Y (verde), Z (azul)
scene.add(new THREE.GridHelper(10, 10));   // rejilla en el suelo
scene.add(new THREE.DirectionalLightHelper(sun, 0.5));
scene.add(new THREE.CameraHelper(sun.shadow.camera));
```

### 7.7 Controles

`OrbitControls` es el más común para web. Otros útiles: `PointerLockControls` (primera persona), `TransformControls` (mover objetos con gizmos), `DragControls`. **En WebXR los controles los reemplaza el casco y los mandos** (ver sección 11).

### 7.8 Entorno y fondo

```js
scene.background = new THREE.Color(0x87ceeb);
scene.fog = new THREE.Fog(0x87ceeb, 10, 50); // niebla: da profundidad
```

### 7.9 Raycasting (interacción)

Para saber qué objeto está bajo el ratón (y, más adelante, bajo el puntero de un mando XR):

```js
const raycaster = new THREE.Raycaster();
const pointer = new THREE.Vector2();

window.addEventListener('pointerdown', (e) => {
  pointer.x =  (e.clientX / window.innerWidth)  * 2 - 1;
  pointer.y = -(e.clientY / window.innerHeight) * 2 + 1;
  raycaster.setFromCamera(pointer, camera);

  const hits = raycaster.intersectObjects(scene.children, true);
  if (hits.length) console.log('Tocaste:', hits[0].object.name);
});
```

### 7.10 Liberar memoria

Three.js no libera memoria de GPU automáticamente. Al eliminar objetos:

```js
mesh.geometry.dispose();
mesh.material.dispose();       // y sus texturas: material.map?.dispose()
scene.remove(mesh);
```

---

## 8. Importar modelos glTF/GLB

**glTF** es "el JPEG del 3D": formato abierto, eficiente y pensado para la web. Tiene dos variantes:

- **`.glb`**: un único archivo binario (más cómodo; recomendado).
- **`.gltf`**: JSON + archivos externos (`.bin`, texturas).

### 8.1 Preparar el archivo

1. Coloca el modelo en `public/models/mi-modelo.glb`.
2. Si lo exportas desde **Blender**: `File → Export → glTF 2.0 (.glb)`. Revisa que estén aplicadas las transformaciones (`Ctrl+A → All Transforms`), activa *+Y Up* (es el valor por defecto) y, si quieres un archivo ligero, activa compresión Draco.
3. Usa materiales **Principled BSDF**, que se traducen bien al PBR de glTF.

### 8.2 Cargar el modelo

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

const gltfLoader = new GLTFLoader();

gltfLoader.load(
  '/models/mi-modelo.glb',
  (gltf) => {
    const model = gltf.scene;           // THREE.Group con todo el contenido
    model.position.set(0, 0, 0);
    model.scale.setScalar(1);           // ajusta si el modelo se ve gigante o minúsculo

    // Habilitar sombras en todas las mallas del modelo
    model.traverse((obj) => {
      if (obj.isMesh) {
        obj.castShadow = true;
        obj.receiveShadow = true;
      }
    });

    scene.add(model);
  },
  (xhr) => console.log(`Cargando: ${(xhr.loaded / xhr.total * 100).toFixed(0)}%`),
  (error) => console.error('Error al cargar el modelo:', error)
);
```

También puedes usar la versión con promesas, más legible:

```js
const gltf = await gltfLoader.loadAsync('/models/mi-modelo.glb');
scene.add(gltf.scene);
```

### 8.3 Modelos comprimidos con Draco

Si el modelo se exportó con compresión Draco, configura el decodificador:

```js
import { DRACOLoader } from 'three/addons/loaders/DRACOLoader.js';

const draco = new DRACOLoader();
draco.setDecoderPath('https://www.gstatic.com/draco/versioned/decoders/1.5.7/');
gltfLoader.setDRACOLoader(draco);
```

### 8.4 Animaciones incluidas en el modelo

```js
let mixer;

gltfLoader.load('/models/personaje.glb', (gltf) => {
  scene.add(gltf.scene);

  mixer = new THREE.AnimationMixer(gltf.scene);
  const action = mixer.clipAction(gltf.animations[0]); // primer clip
  action.play();
});

// En el bucle de animación:
function animate() {
  const delta = clock.getDelta();
  if (mixer) mixer.update(delta);
  // ...
  renderer.render(scene, camera);
}
```

### 8.5 Centrar y ajustar la escala automáticamente

Si no conoces el tamaño del modelo:

```js
const box = new THREE.Box3().setFromObject(model);
const size = box.getSize(new THREE.Vector3());
const center = box.getCenter(new THREE.Vector3());

model.position.sub(center);            // centra en el origen
const factor = 2 / Math.max(size.x, size.y, size.z); // ocupar ~2 m
model.scale.multiplyScalar(factor);
```

### 8.6 Problemas frecuentes

| Síntoma | Causa probable | Solución |
|---|---|---|
| Modelo negro | No hay luces o falta *environment map*. | Añade luces o un entorno (sección 9). |
| Modelo gigante/diminuto | Unidades distintas al exportar. | Ajusta `scale` o exporta en metros. |
| Error 404 al cargar | Ruta incorrecta. | Los archivos de `public/` se sirven desde `/` (sin escribir "public"). |
| Texturas desaparecidas en `.gltf` | Falta algún archivo externo. | Usa `.glb` o mantén `.bin` y texturas junto al `.gltf`. |
| Colores apagados o lavados | Espacio de color. | Mantén los valores por defecto de `renderer` en versiones recientes. |

---

## 9. Ajustes de calidad visual

### Entorno de iluminación (IBL) para materiales PBR

Los materiales PBR (los de glTF) lucen mucho mejor con un mapa de entorno. La forma más rápida de obtener uno sin descargar archivos:

```js
import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';

const pmrem = new THREE.PMREMGenerator(renderer);
scene.environment = pmrem.fromScene(new RoomEnvironment(), 0.04).texture;
```

Para entornos HDR reales, usa `RGBELoader` con una imagen `.hdr` y `EquirectangularReflectionMapping`.

### Tone mapping

```js
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.0;
```

### Rendimiento

- Limita el `pixelRatio` a 2 (ya incluido arriba).
- Reutiliza geometrías y materiales entre mallas.
- Usa `InstancedMesh` para muchos objetos iguales.
- Comprime modelos (Draco / Meshopt) y texturas (KTX2).
- En XR apunta a **72–90 FPS estables**: menos polígonos, pocas luces, sombras moderadas.

---

## 10. Depuración y herramientas útiles

```bash
npm install lil-gui stats.js
```

```js
import GUI from 'lil-gui';
import Stats from 'three/addons/libs/stats.module.js';

const stats = new Stats();
document.body.appendChild(stats.dom);   // FPS en pantalla; llama stats.update() en el bucle

const gui = new GUI();
gui.add(cube.position, 'x', -3, 3, 0.01);
gui.add(sun, 'intensity', 0, 5, 0.1);
gui.addColor({ color: '#44aa88' }, 'color').onChange((v) => cube.material.color.set(v));
```

Otras herramientas:

- **[Three.js Editor](https://threejs.org/editor/)**: editor en el navegador; sirve para inspeccionar y probar modelos glTF.
- **[glTF Viewer](https://gltf-viewer.donmccurdy.com/)**: valida y visualiza archivos glTF.
- **[gltf.report](https://gltf.report/)**: inspección y optimización de modelos.
- **Spector.js** (extensión de navegador): inspecciona las llamadas WebGL de un frame.
- **Three.js Developer Tools** (extensión): inspecciona la escena en vivo.

---

## 11. Puente hacia WebXR

**WebXR Device API** permite renderizar en cascos de realidad virtual y dispositivos de realidad aumentada desde el navegador. Three.js lo integra directamente en el renderer. La buena noticia: **casi todo lo que aprendiste arriba se reutiliza tal cual**.

### 11.1 Cambios mínimos para activar VR

```js
import { VRButton } from 'three/addons/webxr/VRButton.js';

renderer.xr.enabled = true;                         // 1. activar XR
document.body.appendChild(VRButton.createButton(renderer)); // 2. botón "Enter VR"
renderer.setAnimationLoop(animate);                 // 3. bucle XR-compatible (ya lo usamos)
```

Para realidad aumentada, usa `ARButton` (o `XRButton`, que detecta el modo disponible) en lugar de `VRButton`.

### 11.2 Qué cambia respecto a la web normal

| Aspecto | Web 3D | WebXR |
|---|---|---|
| Cámara | La controlas tú (`OrbitControls`). | **La controla el casco**; el usuario mueve la cabeza. |
| Mover al usuario | Mover `camera`. | Mover un **rig** (`Group` que contiene la cámara). |
| Entrada | Ratón / teclado / táctil. | Mandos (`getController`), manos (`getHand`), mirada. |
| Escala | Libre. | **1 unidad = 1 metro**; la escala incorrecta se siente muy mal. |
| FPS | 30–60 aceptable. | 72–90 FPS estables o habrá mareo. |
| Contexto | `http://localhost` basta. | **HTTPS obligatorio** (salvo `localhost`). |

### 11.3 Rig de usuario (para desplazarse)

```js
const rig = new THREE.Group();
rig.add(camera);
scene.add(rig);

// Para teletransportar al usuario:
rig.position.set(2, 0, -3);
```

### 11.4 Controladores (mandos)

```js
import { XRControllerModelFactory } from 'three/addons/webxr/XRControllerModelFactory.js';

const modelFactory = new XRControllerModelFactory();

for (let i = 0; i < 2; i++) {
  const controller = renderer.xr.getController(i);       // espacio del puntero
  controller.addEventListener('selectstart', () => console.log('Gatillo', i));
  rig.add(controller);

  const grip = renderer.xr.getControllerGrip(i);         // modelo 3D del mando
  grip.add(modelFactory.createControllerModel(grip));
  rig.add(grip);
}
```

El `Raycaster` de la sección 7.9 se reutiliza: en vez de `setFromCamera`, orígenes y dirección salen de la posición/orientación del controlador.

### 11.5 Servir con HTTPS en desarrollo y probar en el casco

```bash
npm install -D @vitejs/plugin-basic-ssl
```

`vite.config.js`:

```js
import { defineConfig } from 'vite';
import basicSsl from '@vitejs/plugin-basic-ssl';

export default defineConfig({
  plugins: [basicSsl()],
  server: { host: true }, // expone el servidor en tu red local
});
```

Luego abre `https://TU-IP-LOCAL:5173` desde el navegador del casco (acepta la advertencia del certificado autofirmado).

Para probar **sin casco**, instala la extensión **Immersive Web Emulator** (Meta), que simula un dispositivo XR en el navegador de escritorio.

### 11.6 Lista de verificación antes de pasar a XR

- [ ] El proyecto usa `renderer.setAnimationLoop`.
- [ ] Las escenas y modelos están a **escala real (metros)**.
- [ ] El suelo está en `y = 0` (el origen de XR suele ser el suelo en modo `local-floor`).
- [ ] Los modelos están optimizados (pocos polígonos, texturas comprimidas).
- [ ] Hay iluminación simple (preferible *baked* + una luz direccional + entorno).
- [ ] Hay un plan de interacción con mandos o manos (no con ratón).

---

## 12. Ejercicios propuestos

1. **Cubo giratorio:** reproduce el ejemplo de la sección 5 y añade un `GridHelper` y un `AxesHelper`.
2. **Mini sala:** crea un suelo, tres paredes y varios objetos (esferas, cilindros) con sombras y distintos materiales.
3. **Cargar un modelo:** descarga un `.glb` gratuito (por ejemplo de [Sketchfab](https://sketchfab.com/) con licencia libre, o los [modelos de ejemplo de Khronos](https://github.com/KhronosGroup/glTF-Sample-Assets)), cárgalo, centra su escala y habilita sombras.
4. **Modelo propio:** modela algo sencillo en Blender, expórtalo como `.glb` y visualízalo en tu escena.
5. **Interacción:** usa `Raycaster` para cambiar el color de un objeto al hacer clic.
6. **Primer salto a XR:** añade `VRButton`, `rig` y un controlador, y pruébalo con el emulador o con un casco.

---

## 13. Recursos

**Oficiales**
- Documentación: <https://threejs.org/docs/>
- Ejemplos: <https://threejs.org/examples/>
- Manual (fundamentos): <https://threejs.org/manual/>
- Ejemplos WebXR: <https://threejs.org/examples/?q=webxr>

**WebGL / fundamentos**
- WebGL2 Fundamentals: <https://webgl2fundamentals.org/>
- The Book of Shaders: <https://thebookofshaders.com/>
- MDN WebGL API: <https://developer.mozilla.org/es/docs/Web/API/WebGL_API>

**WebXR**
- Especificación y guías: <https://immersive-web.github.io/>
- MDN WebXR Device API: <https://developer.mozilla.org/es/docs/Web/API/WebXR_Device_API>

**glTF**
- Especificación: <https://www.khronos.org/gltf/>
- Modelos de ejemplo: <https://github.com/KhronosGroup/glTF-Sample-Assets>

**Cursos**
- Three.js Journey (Bruno Simon, de pago): <https://threejs-journey.com/>
- Discoverthreejs.com (gratuito): <https://discoverthreejs.com/>

---

## Licencia y créditos

Material educativo de libre uso para fines de enseñanza. Three.js es un proyecto de código abierto bajo licencia MIT.
