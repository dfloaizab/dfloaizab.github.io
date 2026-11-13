# Introducción a WebXR con Three.js: de la teoría al despliegue en gafas Meta Quest

Guía práctica, continuación de la guía de Three.js. Explica qué es XR y cómo se ubica en el continuo de la virtualidad de Milgram, qué es WebXR y qué permite hacer, qué instalar en el proyecto Node.js, los conceptos básicos de una sesión XR y cómo integrarlo en el mismo proyecto para probarlo en gafas de Meta u otros dispositivos similares.

> **Prerrequisito:** haber completado la guía de Three.js (proyecto con Vite, escena, cámara, renderer, `setAnimationLoop` y modelos glTF). Todo el código de este documento continúa sobre ese mismo proyecto.

---

## Tabla de contenido

1. [Qué es XR](#1-qué-es-xr)
2. [El continuo de la virtualidad de Milgram](#2-el-continuo-de-la-virtualidad-de-milgram)
3. [Qué es WebXR](#3-qué-es-webxr)
4. [Qué permite hacer WebXR](#4-qué-permite-hacer-webxr)
5. [Librerías e instalación en el proyecto Node.js](#5-librerías-e-instalación-en-el-proyecto-nodejs)
6. [Conceptos básicos de WebXR](#6-conceptos-básicos-de-webxr)
7. [Incorporar WebXR al proyecto existente](#7-incorporar-webxr-al-proyecto-existente)
8. [Desplegar y probar en gafas Meta Quest (o similares)](#8-desplegar-y-probar-en-gafas-meta-quest-o-similares)
9. [Puntos de partida para locomoción, menús y teletransporte](#9-puntos-de-partida-para-locomoción-menús-y-teletransporte)
10. [Solución de problemas](#10-solución-de-problemas)
11. [Ejercicios propuestos](#11-ejercicios-propuestos)
12. [Recursos](#12-recursos)

---

## 1. Qué es XR

**XR** (*Extended Reality*, realidad extendida) es el término "paraguas" que agrupa todas las tecnologías que combinan el mundo físico con contenido digital, o que sustituyen el mundo físico por uno digital. La "X" funciona como variable: representa cualquier modalidad presente o futura.

| Sigla | Nombre | Descripción | Ejemplo |
|---|---|---|---|
| **VR** | Realidad virtual | El usuario queda inmerso en un entorno completamente digital; el mundo real se oculta. | Recorrer un laboratorio virtual con un casco. |
| **AR** | Realidad aumentada | Contenido digital superpuesto al mundo real, anclado a él. | Colocar un modelo 3D sobre tu escritorio con el celular. |
| **MR** | Realidad mixta | Los objetos digitales *interactúan* con el entorno físico (oclusión, colisión con superficies reales, anclajes persistentes). | Una pelota virtual que rebota en tu mesa real, vista con *passthrough*. |
| **XR** | Realidad extendida | Término que abarca todas las anteriores. | — |

> **Nota sobre la terminología:** en la práctica, los límites entre AR y MR son difusos y varían según el fabricante. En WebXR, ambos se acceden mediante el modo de sesión `immersive-ar`.

---

## 2. El continuo de la virtualidad de Milgram

En 1994, **Paul Milgram y Fumio Kishino** publicaron *"A Taxonomy of Mixed Reality Visual Displays"* (IEICE Transactions on Information and Systems). Propusieron que lo real y lo virtual no son categorías opuestas e independientes, sino los **extremos de un continuo**:

```
 Entorno real                       REALIDAD MIXTA (MR)                        Entorno virtual
┌─────────────┐        ┌──────────────────────┬──────────────────────┐        ┌─────────────┐
│             │        │                      │                      │        │             │
│   Mundo     │───────▶│  Realidad aumentada  │ Virtualidad aumentada│───────▶│    Mundo    │
│   físico    │        │         (AR)         │         (AV)         │        │   digital   │
│             │        │                      │                      │        │    (VR)     │
└─────────────┘        └──────────────────────┴──────────────────────┘        └─────────────┘
 Predomina lo real      Mundo real + objetos      Mundo virtual + elementos       Todo es virtual
                        virtuales                 del mundo real
```

| Zona del continuo | Qué predomina | Ejemplo |
|---|---|---|
| **Entorno real** | Todo es físico. | Mirar una sala sin dispositivos. |
| **Realidad aumentada (AR)** | Lo real, con objetos virtuales superpuestos. | Muebles virtuales vistos con la cámara del celular. |
| **Virtualidad aumentada (AV)** | Lo virtual, con elementos reales incorporados. | Un entorno virtual que muestra tu mano real capturada por cámara. |
| **Entorno virtual (VR)** | Todo es digital. | Un videojuego VR de inmersión total. |

**Aspectos clave de la propuesta:**

- La **realidad mixta (MR)** es todo lo que está *entre* los dos extremos, no un punto concreto.
- Milgram y Kishino propusieron tres dimensiones para clasificar los sistemas: **extensión del conocimiento del mundo** (cuánto sabe el sistema del entorno físico), **fidelidad de reproducción** (calidad visual de lo mostrado) y **extensión de la metáfora de presencia** (cuánto se siente el usuario "dentro" de la escena).
- Los cascos modernos con *passthrough* (como Meta Quest 3) permiten **moverse a lo largo del continuo con la misma aplicación**: una experiencia puede empezar en MR y pasar a VR completa.

---

## 3. Qué es WebXR

**WebXR Device API** es un conjunto de estándares del W3C (grupo *Immersive Web*) que permite a las páginas web acceder a dispositivos de realidad virtual y aumentada: cascos, gafas y celulares con AR. Reemplaza a la antigua *WebVR*.

**Características clave:**

- **Sin instalación:** el usuario abre una URL en el navegador del casco (por ejemplo, Meta Quest Browser).
- **Multiplataforma:** el mismo código sirve, en principio, para distintos dispositivos compatibles.
- **Basado en estándares web:** JavaScript, HTTPS y WebGL/WebGPU.
- **Distribución simple:** se publica como cualquier sitio web; no pasa por tiendas de aplicaciones.

**Qué hace WebXR y qué no hace:**

| WebXR hace | WebXR **no** hace |
|---|---|
| Gestiona sesiones inmersivas, pose de la cabeza y de los mandos. | No dibuja gráficos: eso lo hace WebGL/WebGPU. |
| Entrega a cada frame las vistas (una por ojo) y sus matrices. | No ofrece un motor de escenas: por eso se usa Three.js, Babylon.js o A-Frame. |
| Informa de la entrada: mandos, manos, mirada. | No trae locomoción ni menús listos: se programan encima. |

### La relación entre las capas

```
Tu aplicación (lógica, escena, interacción)
        │
        ▼
     Three.js  ──── abstrae ───▶  WebXR Device API  ──▶  Navegador  ──▶  Runtime del casco (OpenXR / Meta)
        │
        ▼
 WebGL / WebGPU  (dibujo en la GPU)
```

### Compatibilidad (a verificar siempre)

- **Meta Quest Browser** (Quest 2, 3, 3S, Pro): soporte completo de VR; AR/passthrough en los modelos que lo permiten.
- **Chrome / Edge** en escritorio con cascos PC (SteamVR, Quest Link / Air Link): soportado.
- **Chrome en Android**: `immersive-ar` en celulares compatibles (ARCore).
- **Safari en visionOS** (Apple Vision Pro): soporte de sesiones inmersivas en versiones recientes.
- **iOS Safari**: sin soporte de sesiones inmersivas.

> La compatibilidad cambia con rapidez. Consulta <https://immersiveweb.dev/> y las notas de versión del navegador del dispositivo antes de planificar.

---

## 4. Qué permite hacer WebXR

### Modos de sesión

| Modo | Para qué sirve |
|---|---|
| `immersive-vr` | VR completa: la pantalla del casco la controla tu aplicación. |
| `immersive-ar` | AR/MR: la escena se mezcla con el mundo real (*passthrough* en cascos, cámara en celulares). |
| `inline` | Contenido XR dentro de la página (sin casco), útil para vistas previas. |

### Capacidades (*features*)

Cada una se solicita al iniciar la sesión como `requiredFeatures` (la sesión falla si no existe) u `optionalFeatures` (se usa si está disponible).

| Feature | Qué permite | Uso típico |
|---|---|---|
| `local-floor` | Origen en el suelo bajo el usuario. | Casi cualquier experiencia de pie o sentado. |
| `bounded-floor` | Suelo con límites (área de juego definida). | Experiencias a escala de habitación. |
| `hand-tracking` | Seguimiento de manos (25 articulaciones por mano). | Interacción sin mandos. |
| `hit-test` | Lanzar rayos contra el mundo real. | Colocar objetos sobre superficies en AR. |
| `anchors` | Anclar objetos a puntos del mundo real. | Contenido persistente en MR. |
| `plane-detection` / `mesh-detection` | Detectar planos y mallas del entorno. | Física y oclusión con paredes y mesas reales. |
| `depth-sensing` | Mapa de profundidad del entorno. | Oclusión realista. |
| `layers` | Capas de composición nativas. | Video o UI nítidos en el casco. |
| `dom-overlay` | Superponer HTML a la sesión (principalmente AR en celular). | Interfaz 2D sencilla. |

> Ni todos los navegadores ni todos los dispositivos implementan todas las capacidades. Diseña con `optionalFeatures` y prevé alternativas.

---

## 5. Librerías e instalación en el proyecto Node.js

La buena noticia: **Three.js ya incluye soporte WebXR**. No necesitas instalar un paquete "de XR" aparte; los ayudantes están en `three/addons/webxr/`.

### 5.1 Lo imprescindible

```bash
# Ya instalado en la guía anterior:
npm install three

# Servidor HTTPS para desarrollo (WebXR exige contexto seguro):
npm install -D @vitejs/plugin-basic-ssl
```

| Paquete | Rol | ¿Obligatorio? |
|---|---|---|
| `three` | Motor 3D con integración WebXR (`renderer.xr`) y ayudantes en `three/addons/webxr/`. | Sí |
| `@vitejs/plugin-basic-ssl` | Certificado HTTPS autofirmado para el servidor de desarrollo de Vite. | Sí, para probar en el casco por red local |

### 5.2 Ayudantes incluidos en Three.js (no requieren instalación)

| Módulo (`three/addons/webxr/...`) | Función |
|---|---|
| `VRButton.js` | Botón "ENTER VR" que inicia una sesión `immersive-vr`. |
| `ARButton.js` | Botón "START AR" para `immersive-ar`. |
| `XRButton.js` | Botón genérico que elige el modo automáticamente. |
| `XRControllerModelFactory.js` | Carga el modelo 3D real de cada mando (Quest, Vive, etc.). |
| `XRHandModelFactory.js` | Dibuja las manos (esferas, cajas o malla). |
| `OculusHandModel.js`, `OculusHandPointerModel.js` | Manos con puntero y gestos tipo pellizco. |
| `XRPlanes.js`, `XREstimatedLight.js` | Planos detectados y estimación de luz (AR). |

> **Atención con `XRButton`:** elige el modo de forma automática y, en versiones recientes, puede priorizar AR cuando el dispositivo lo soporta. En un casco con *passthrough* (Quest 3) podrías ver "START AR" cuando quieres VR. Para controlar el modo, usa `VRButton` o `ARButton` explícitamente.

### 5.3 Opcionales (útiles pronto)

```bash
# Si usas TypeScript: tipos de la API WebXR
npm install -D @types/webxr

# Menús y paneles 3D con texto (útil para la guía de menús)
npm install three-mesh-ui

# Emulador de dispositivo XR como código (alternativa a la extensión del navegador)
npm install -D iwer @iwer/devui
```

- **`three-mesh-ui`**: paneles con texto, botones y estados *hover/selected* dentro de la escena 3D.
- **Immersive Web Emulator** (extensión de Chrome/Edge, de Meta): simula un casco y mandos en el escritorio, sin instalar paquetes. Es la opción más simple para empezar.
- **`iwer` + `@iwer/devui`**: el mismo concepto de emulación pero integrado en el proyecto (se puede activar solo en desarrollo).

### 5.4 Alternativas a Three.js (por si las necesitas más adelante)

| Biblioteca | Enfoque |
|---|---|
| **A-Frame** | Declarativo (HTML), rápido para prototipos; usa Three.js por debajo. |
| **Babylon.js** | Motor completo con su propio sistema XR. |
| **React Three Fiber + `@react-three/xr`** | Si tu proyecto es en React. |
| **WebXR "puro"** | Sin motor: máximo control, mucho más código. |

---

## 6. Conceptos básicos de WebXR

### 6.1 La API "pura" (lo que Three.js abstrae)

Para entender qué hace Three.js por ti, esto es WebXR sin bibliotecas:

```js
// 1. ¿Hay soporte?
if (navigator.xr) {
  const soportado = await navigator.xr.isSessionSupported('immersive-vr');
  console.log('VR soportada:', soportado);
}

// 2. Solicitar sesión (¡solo desde un gesto del usuario, como un clic!)
const session = await navigator.xr.requestSession('immersive-vr', {
  optionalFeatures: ['local-floor', 'hand-tracking'],
});

// 3. Espacio de referencia y bucle de frames
const refSpace = await session.requestReferenceSpace('local-floor');

session.requestAnimationFrame(function onFrame(time, frame) {
  const pose = frame.getViewerPose(refSpace);
  if (pose) {
    for (const view of pose.views) {
      // una vista por ojo: view.transform, view.projectionMatrix...
    }
  }
  session.requestAnimationFrame(onFrame);
});
```

Con Three.js, todo eso se reduce a `renderer.xr.enabled = true` y un botón.

### 6.2 Glosario esencial

| Concepto | Qué es |
|---|---|
| **`navigator.xr` (XRSystem)** | Punto de entrada: consulta soporte y solicita sesiones. |
| **XRSession** | La sesión activa. Existe desde que el usuario entra hasta que sale. |
| **XRFrame** | Una "fotografía" del estado XR en un instante: poses, entradas, vistas. Se recibe en cada frame. |
| **XRView** | Una vista de render: en un casco hay **dos** (ojo izquierdo y derecho), con matrices de proyección propias. |
| **XRViewerPose** | Posición y orientación de la cabeza del usuario, más sus vistas. |
| **XRInputSource** | Un dispositivo de entrada: mando, mano o mirada. |
| **XRRigidTransform** | Transformación (posición + orientación) usada para desplazar espacios. |
| **XRWebGLLayer / XRProjectionLayer** | Superficie de dibujo donde se renderizan las vistas. |

### 6.3 Espacios de referencia (*reference spaces*)

Definen **dónde está el origen (0, 0, 0)** y cómo se interpretan las poses.

| Tipo | Origen | Uso |
|---|---|---|
| `viewer` | La cabeza del usuario. | Contenido pegado a la cabeza (HUD). |
| `local` | Posición inicial del usuario (a la altura de la cabeza). | Experiencias sentadas. |
| `local-floor` | **En el suelo**, bajo el usuario. | **El más recomendado** para experiencias de pie. |
| `bounded-floor` | Suelo + polígono con los límites del área de juego. | Experiencias a escala de habitación. |
| `unbounded` | Sin límites; el sistema sigue al usuario por grandes áreas. | AR a gran escala. |

En Three.js se elige con `renderer.xr.setReferenceSpaceType('local-floor')`.

### 6.4 Tipos de entrada

| Entrada | Cómo se accede en Three.js | Notas |
|---|---|---|
| **Mandos** (*controllers*) | `renderer.xr.getController(i)` y `getControllerGrip(i)` | `getController`: espacio del **rayo/puntero**. `getControllerGrip`: espacio del **agarre** (donde va el modelo 3D). |
| **Manos** (*hand tracking*) | `renderer.xr.getHand(i)` | Requiere `hand-tracking`. 25 articulaciones por mano. |
| **Mirada** (*gaze*) | `targetRayMode: 'gaze'` | Dispositivos sin mandos. |
| **Pantalla táctil** | `targetRayMode: 'screen'` | AR en celular. |

**Eventos principales** (en cada controlador): `connected`, `disconnected`, `selectstart`, `select`, `selectend` (gatillo principal) y `squeezestart`, `squeeze`, `squeezeend` (botón de agarre).

**Joysticks y botones:** se leen del `Gamepad` del `inputSource`. Con el mapeo estándar `xr-standard`: `axes[2]` y `axes[3]` son el joystick (eje X e Y), y `buttons[0]` es el gatillo. (Se usarán en la guía de locomoción.)

### 6.5 Reglas de oro del desarrollo XR

1. **Una unidad = un metro.** Una escala incorrecta se percibe de inmediato (un objeto "de 1 m" que mide 10 se siente enorme).
2. **Nunca muevas la cámara directamente.** La cabeza del usuario la controla el dispositivo. Para desplazar al usuario, mueve un **rig** (`Group`) que contiene la cámara.
3. **Mantén 72–90 FPS estables.** Las caídas de frames provocan mareo (*cybersickness*).
4. **Una sesión solo se inicia con un gesto del usuario** (clic o pulsación): no se puede forzar automáticamente.
5. **HTTPS obligatorio** (excepto `localhost`).
6. **Confort:** evita aceleraciones bruscas, rotaciones continuas rápidas y cámaras forzadas.
7. **Piensa en la interacción desde cero:** no hay ratón; todo debe poder hacerse con un rayo, un gatillo o las manos.

---

## 7. Incorporar WebXR al proyecto existente

Parte del `src/main.js` de la guía anterior (escena, cámara, renderer, luces, cubo, suelo, OrbitControls). Estos son los cambios, paso a paso.

### Paso 1: Configuración HTTPS en Vite

Crea o edita `vite.config.js` en la raíz del proyecto:

```js
import { defineConfig } from 'vite';
import basicSsl from '@vitejs/plugin-basic-ssl';

export default defineConfig({
  plugins: [basicSsl()],
  server: {
    host: true,   // expone el servidor en tu red local (0.0.0.0)
    port: 5173,
  },
});
```

### Paso 2: Importaciones adicionales

```js
import { VRButton } from 'three/addons/webxr/VRButton.js';
import { XRControllerModelFactory } from 'three/addons/webxr/XRControllerModelFactory.js';
import { XRHandModelFactory } from 'three/addons/webxr/XRHandModelFactory.js';
```

### Paso 3: Activar XR en el renderer y añadir el botón

```js
renderer.xr.enabled = true;
renderer.xr.setReferenceSpaceType('local-floor'); // origen en el suelo

document.body.appendChild(
  VRButton.createButton(renderer, {
    optionalFeatures: ['local-floor', 'bounded-floor', 'hand-tracking'],
  })
);
```

### Paso 4: Crear el *rig* del usuario

La cámara pasa a ser hija de un grupo. Todo desplazamiento del usuario (caminata, teletransporte) se hará moviendo el rig.

```js
const rig = new THREE.Group();
rig.name = 'rig';
rig.add(camera);
scene.add(rig);

// Posición inicial del usuario al entrar en XR (en metros, sobre el suelo)
rig.position.set(0, 0, 3);
```

> Fuera de XR la cámara sigue funcionando con `OrbitControls`. Dentro de XR, la posición/orientación de la cámara dentro del rig la fija el casco en cada frame.

### Paso 5: Mandos y manos

```js
const controllerModelFactory = new XRControllerModelFactory();
const handModelFactory = new XRHandModelFactory();
const controllers = [];

function buildRay() {
  const geometry = new THREE.BufferGeometry().setFromPoints([
    new THREE.Vector3(0, 0, 0),
    new THREE.Vector3(0, 0, -1),
  ]);
  const line = new THREE.Line(geometry, new THREE.LineBasicMaterial({ color: 0xffffff }));
  line.name = 'ray';
  line.scale.z = 4; // largo visual del rayo (m)
  return line;
}

for (let i = 0; i < 2; i++) {
  // Espacio del rayo/puntero
  const controller = renderer.xr.getController(i);
  controller.addEventListener('connected', (event) => {
    controller.userData.inputSource = event.data;
    if (event.data.targetRayMode === 'tracked-pointer') {
      controller.add(buildRay());
    }
  });
  controller.addEventListener('disconnected', () => {
    controller.remove(controller.getObjectByName('ray'));
    controller.userData.inputSource = null;
  });
  controller.addEventListener('selectstart', onSelectStart);
  controller.addEventListener('selectend', onSelectEnd);
  rig.add(controller);
  controllers.push(controller);

  // Modelo 3D del mando (en el espacio de agarre)
  const grip = renderer.xr.getControllerGrip(i);
  grip.add(controllerModelFactory.createControllerModel(grip));
  rig.add(grip);

  // Manos (se muestran si el usuario deja los mandos y usa sus manos)
  const hand = renderer.xr.getHand(i);
  hand.add(handModelFactory.createHandModel(hand, 'mesh'));
  rig.add(hand);
}
```

> Los controladores, grips y manos deben ser **hijos del rig** para que se muevan con él cuando el usuario se desplace.
>
> `XRControllerModelFactory` descarga los modelos de los mandos desde una CDN, así que el casco necesita conexión a Internet para verlos.

### Paso 6: Interacción con rayo (reutiliza el *Raycaster*)

```js
const raycaster = new THREE.Raycaster();
const tempMatrix = new THREE.Matrix4();
const interactables = [cube]; // objetos con los que se puede interactuar

function getIntersections(controller) {
  tempMatrix.identity().extractRotation(controller.matrixWorld);
  raycaster.ray.origin.setFromMatrixPosition(controller.matrixWorld);
  raycaster.ray.direction.set(0, 0, -1).applyMatrix4(tempMatrix);
  return raycaster.intersectObjects(interactables, false);
}

function onSelectStart(event) {
  const controller = event.target;
  const hits = getIntersections(controller);
  if (hits.length > 0) {
    hits[0].object.material.color.setHex(Math.random() * 0xffffff);
  }
}

function onSelectEnd() {
  // se usará más adelante (por ejemplo, para soltar un objeto agarrado)
}
```

### Paso 7: Ajustar el bucle y los controles de órbita

`OrbitControls` no debe competir con el casco. Se desactivan al entrar en XR:

```js
renderer.xr.addEventListener('sessionstart', () => {
  controls.enabled = false;
});
renderer.xr.addEventListener('sessionend', () => {
  controls.enabled = true;
});

function animate() {
  const delta = clock.getDelta();
  cube.rotation.y += delta;

  if (!renderer.xr.isPresenting) controls.update(); // solo fuera de XR
  renderer.render(scene, camera);
}
renderer.setAnimationLoop(animate);
```

### Paso 8 (opcional): Ajustes de rendimiento específicos de XR

```js
// Renderizado con foveación (reduce la calidad en la periferia; ahorra GPU en Quest)
renderer.xr.setFoveation(1); // 0 = sin foveación, 1 = máxima

// Resolución interna de render (1 = nativa; <1 baja calidad y sube FPS)
renderer.xr.setFramebufferScaleFactor(1.0);
```

Ajusta el *framebuffer scale* **antes** de iniciar la sesión.

### Estructura de proyecto recomendada

Con la llegada de locomoción, menús y teletransporte, conviene separar el código en módulos:

```
src/
├── main.js            ← escena, renderer, bucle
├── xr/
│   ├── setup.js       ← activación XR, botón, rig
│   ├── controllers.js ← mandos, manos, eventos
│   └── interaction.js ← raycast, selección
├── world/
│   └── environment.js ← suelo, luces, modelos
└── style.css
```

---

## 8. Desplegar y probar en gafas Meta Quest (o similares)

### 8.1 Preparación

- **Quest 2, 3, 3S o Pro** con el navegador integrado actualizado.
- PC y casco en la **misma red Wi-Fi** (sin "aislamiento de clientes" en el router; en redes institucionales a veces está activado y bloquea la conexión).
- Permitir el puerto `5173` en el firewall del PC si es necesario.

### 8.2 Opción A: servidor de desarrollo por red local (HTTPS)

1. Inicia el servidor: `npm run dev`. Vite mostrará la URL de red, por ejemplo `https://192.168.1.25:5173/`.
2. Si no aparece, averigua la IP de tu PC (`ipconfig` en Windows, `ip a` o `ifconfig` en Linux/macOS).
3. En el casco, abre el **navegador**, escribe esa URL y acepta la advertencia del certificado autofirmado (*Avanzado → Continuar*).
4. Pulsa **ENTER VR**.

### 8.3 Opción B: `adb reverse` por cable (sin HTTPS)

`localhost` se considera contexto seguro, así que se puede evitar el certificado:

1. Activa el **modo desarrollador** del casco (desde la app móvil de Meta Horizon, en la configuración del dispositivo).
2. Conecta el casco por USB al PC y acepta la depuración USB.
3. Ejecuta:

   ```bash
   adb devices
   adb reverse tcp:5173 tcp:5173
   ```
4. En el navegador del casco abre `http://localhost:5173`.

### 8.4 Depuración remota

Con el modo desarrollador y el casco conectado por `adb`:

1. En Chrome del PC abre `chrome://inspect/#devices`.
2. Localiza la pestaña abierta en el casco y pulsa **inspect**.
3. Tendrás consola, red y rendimiento del casco en tu PC.

### 8.5 Opción C: probar sin casco (emulador)

Instala la extensión **Immersive Web Emulator** en Chrome/Edge: simula un casco Meta Quest con mandos virtuales en el escritorio. Es ideal para el desarrollo diario; se debe validar en el dispositivo real antes de dar una entrega por buena.

### 8.6 Opción D: publicar en un hosting con HTTPS

Útil para compartir con estudiantes o colegas: basta abrir una URL en cualquier casco.

```bash
npm run build      # genera la carpeta dist/
```

Sube `dist/` a un servicio estático con HTTPS (Netlify, Vercel, GitHub Pages, Cloudflare Pages). En GitHub Pages, define la ruta base en `vite.config.js`:

```js
export default defineConfig({
  base: '/nombre-del-repositorio/',
});
```

### 8.7 Cascos PC (SteamVR, Quest Link / Air Link)

Con un casco conectado al PC, abre `https://localhost:5173` en Chrome o Edge de escritorio: el botón **ENTER VR** aparecerá si el runtime (SteamVR o el de Meta) está activo y configurado como OpenXR por defecto.

### 8.8 Lista de verificación antes de entrar al casco

- [ ] `npm run dev` funciona y muestra una URL de red HTTPS.
- [ ] El casco y el PC están en la misma red.
- [ ] El botón ENTER VR aparece (si dice "VR NOT SUPPORTED", revisa HTTPS y navegador).
- [ ] La escena se ve a escala real y el suelo está en `y = 0`.
- [ ] Los FPS son estables (usa la medición de `stats.js` o las herramientas del casco).

---

## 9. Puntos de partida para locomoción, menús y teletransporte

Esta sección no implementa nada; sirve como mapa para la siguiente etapa, apoyándose en lo que ya existe en el proyecto.

### Locomoción (caminata y giro)

- **Base:** mover el `rig`, nunca la cámara.
- **Entrada:** leer `inputSource.gamepad.axes` del controlador (joystick: `axes[2]`, `axes[3]`). Aplicar una zona muerta (*deadzone*, por ejemplo 0.1).
- **Dirección:** calcular el avance relativo a hacia dónde mira la cabeza (orientación de la cámara en el mundo, proyectada sobre el plano horizontal).
- **Velocidad:** multiplicar por `delta` para que sea independiente de los FPS.
- **Giro:** el giro por pasos (*snap turn*, 30°–45°) suele ser más cómodo que el giro continuo.
- **Confort:** considera una viñeta al moverse y evita aceleraciones bruscas.

### Teletransporte

- **Rayo desde el mando** hacia el suelo (un `Raycaster` contra los objetos "teletransportables").
- **Marcador visual** en el punto de impacto (un anillo).
- **Confirmar al soltar** el gatillo o el joystick: mover el `rig` al punto, compensando la posición de la cabeza dentro del área de juego.
- **Alternativa avanzada:** desplazar el espacio de referencia con `getOffsetReferenceSpace(new XRRigidTransform(...))`.

### Menús

- **Paneles en el espacio 3D** (*world-space UI*): planos con texto, con `three-mesh-ui` o con una textura generada desde un `<canvas>`.
- **Interacción:** el mismo rayo del controlador + `Raycaster`, con estados *hover*, *pressed* y *selected*.
- **Ergonomía:** a ~1–2 m del usuario, ligeramente por debajo de la línea de visión, con texto grande y alto contraste.
- **DOM Overlay** (HTML sobre la sesión) sirve principalmente en AR en celular; no es la vía para menús en cascos VR.

---

## 10. Solución de problemas

| Síntoma | Causa probable | Solución |
|---|---|---|
| No aparece el botón ENTER VR | Sin HTTPS, navegador sin soporte o dispositivo no detectado. | Usa HTTPS o `adb reverse`, revisa el navegador del casco y la consola. |
| Dice "VR NOT SUPPORTED" | Contexto no seguro o `immersive-vr` no disponible. | Verifica la URL (`https://`) y que estés en un navegador compatible. |
| El casco no abre la URL | Red distinta o aislamiento de clientes. | Misma red, otro router, o usa `adb reverse`. |
| Advertencia de certificado | Certificado autofirmado. | Acepta la excepción en el navegador del casco (*Avanzado → Continuar*). |
| Aparezco a ras de suelo o en el techo | Tipo de espacio de referencia. | Usa `local-floor` y suelo en `y = 0`. |
| Aparezco dentro de un objeto | Origen del rig en un punto ocupado. | Ajusta `rig.position` inicial. |
| Los mandos no se ven | Falta cargar los modelos o conexión a Internet. | Verifica `XRControllerModelFactory`, que los controladores sean hijos del rig y que haya Internet. |
| Todo se ve enorme o diminuto | Escala del modelo. | Trabaja en metros y revisa `scale`. |
| Imagen borrosa o FPS bajos | Demasiada carga gráfica. | Baja polígonos y sombras, usa `setFoveation`, reduce `framebufferScaleFactor`. |
| Doble imagen o desfase | Cámara movida directamente. | Mueve el rig, no la cámara. |
| `OrbitControls` "pelea" con el casco | Controles activos en XR. | Desactívalos en `sessionstart` (Paso 7). |
| Solo ves el botón "START AR" | Uso de `XRButton` en un dispositivo con AR. | Usa `VRButton` para VR o `ARButton` para AR. |

---

## 11. Ejercicios propuestos

1. **Emulador:** instala Immersive Web Emulator, entra en VR desde el escritorio y mueve el casco virtual.
2. **Primer salto a VR real:** despliega por red local (Opción A) y entra con el casco.
3. **Mandos visibles:** muestra los modelos reales de los mandos y el rayo.
4. **Selección:** haz que el gatillo cambie el color del cubo al apuntarlo.
5. **Escala real:** coloca una mesa de 0.75 m y una puerta de 2 m; comprueba en el casco que se sienten correctas.
6. **Modelo glTF en VR:** carga el modelo de la guía anterior y verifica su escala y rendimiento.
7. **Manos:** activa `hand-tracking`, deja los mandos y comprueba cómo se muestran las manos.
8. **Medición:** compara los FPS con y sin sombras, y con `setFoveation` en 0 y 1.

---

## 12. Recursos

**Estándares y documentación**
- WebXR Device API (MDN): <https://developer.mozilla.org/es/docs/Web/API/WebXR_Device_API>
- Immersive Web (W3C): <https://immersive-web.github.io/webxr/>
- Portal de la comunidad: <https://immersiveweb.dev/>

**Three.js y WebXR**
- Guía oficial de WebXR en Three.js: <https://threejs.org/docs/#manual/en/introduction/How-to-create-VR-content>
- Ejemplos oficiales: <https://threejs.org/examples/?q=webxr>

**Meta Quest y desarrollo web**
- Documentación de Meta para desarrolladores web: <https://developers.meta.com/horizon/develop/web/>
- Immersive Web Emulator: <https://developers.meta.com/horizon/documentation/web/immersive-web-emulator/>
- Depuración remota en Chrome: <https://developer.chrome.com/docs/devtools/remote-debugging>

**Teoría**
- Milgram, P. y Kishino, F. (1994). *A Taxonomy of Mixed Reality Visual Displays*. IEICE Transactions on Information and Systems, E77-D(12), 1321–1329.

**Diseño y confort en VR**
- Guías de diseño y confort de Meta Horizon para desarrolladores.

---

## Licencia y créditos

Material educativo de libre uso para fines de enseñanza. Three.js y Vite son proyectos de código abierto bajo licencia MIT. Verifica siempre las versiones y la compatibilidad de las APIs de WebXR, que evolucionan con rapidez.
