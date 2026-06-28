# "Collapsing Clones" — Руководство по реализации

> Эффект: частицы-«клоны» отрываются от силуэта человека, захваченного с камеры,
> разлетаются в пространстве с hue-циклической расцветкой, замиранием при спавне,
> случайным LOD и постобработкой bloom. Аудиореактивность опциональна.

---

## Оглавление

1. [Вариант 0: Концептуальная модель (чистая математика)](#0-концептуальная-модель-чистая-математика)
2. [Вариант 1: 2D Canvas + камера](#1-2d-canvas--камера)
3. [Вариант 2: Three.js — статичная 3D-модель](#2-threejs--статичная-3d-модель)
4. [Вариант 3: Three.js + MediaPipe Holistic (real-time body tracking)](#3-threejs--mediapipe-holistic-real-time-body-tracking)
5. [Вариант 4: Three.js + BodyPix (плотная сегментация)](#4-threejs--bodypix-плотная-сегментация)
6. [Вариант 5: WebGPU Compute Shader (макс. производительность)](#5-webgpu-compute-shader-макс-производительность)
7. [Вариант 6: Unity-подобный пайплайн (если нужен десктоп/VR)](#6-unity-подобный-пайплайн-десктоп--vr)
8. [Сравнительная таблица всех вариантов](#сравнительная-таблица)
9. [Рекомендации и роадмап](#рекомендации-и-роадмап)

---

## 0. Концептуальная модель (чистая математика)

### Идея
Перед написанием кода полезно формализовать, что происходит:

```
Для каждого кадра t:
  1. Получить множество точек P(t) = {p₁, p₂, ..., pₙ} с поверхности тела
  2. Для каждой точки pᵢ создать клон со свойствами:
     - Позиция спавна: spawnPos = pᵢ
     - Направление разлёта: dir = normalize(pᵢ - centroid(P))
     - Скорость: v = random(minSpeed, maxSpeed)
     - Время жизни: lifetime = random(minLife, maxLife)
     - LOD уровень: lod = random(0, maxLod)
     - Фаза заморозки: freezeUntil = t + (freezeEnabled ? freezeDuration : 0)
  3. Для каждого живого клона:
     - Если t < freezeUntil → позиция = spawnPos (заморожен)
     - Иначе → позиция = spawnPos + dir * v * (t - freezeUntil)
     - Цвет = hueShift(t) или cameraRGB(spawnPos)
     - Прозрачность = f(t, lifetime) — затухание к концу жизни
     - Если t > spawnTime + lifetime → удалить клон
```

### Что нужно для реализации
- **Источник точек P(t)**: камера + трекинг тела, либо статичная 3D-модель
- **Система частиц**: спавн, движение, удаление
- **Шейдер для цвета**: hue-цикл или RGB с камеры
- **Постобработка**: bloom/glow

---

## 1. 2D Canvas + камера

### Сложность: ★☆☆☆☆ (самый простой)

### Технологии
- HTML5 `<video>` + `<canvas>`
- MediaPipe Pose (только ключевые точки, без сегментации)
- 2D Canvas API (никакого WebGL)

### Как работает
1. Захват видео с веб-камеры → `<video>` элемент
2. MediaPipe Pose даёт 33 ключевые точки тела в 2D
3. На `<canvas>` рисуем:
   - Фон (опционально)
   - Частицы как круги/точки, летящие от ключевых точек
   - HSL-цвета для hue-цикла

### Плюсы
- Минимум зависимостей (один `<script>`)
- Работает везде, даже на слабых устройствах
- Быстрое прототипирование

### Минусы
- Только 2D
- Нет перспективы, FOV, bloom
- Клоны — просто кружочки, нет 3D-геометрии
- Нет dissolve-эффекта
- Только 33 точки (мало для плотного покрытия)

### Код (псевдо)

```javascript
// index.html — один файл, всё включено
const video = document.getElementById('video');
const canvas = document.getElementById('canvas');
const ctx = canvas.getContext('2d');

// MediaPipe Pose
const pose = new Pose({locateFile: ...});
pose.onResults((results) => {
  const landmarks = results.poseLandmarks; // 33 точки
  // Спавним частицы на позициях точек
  for (const lm of landmarks) {
    particles.push({
      x: lm.x * canvas.width,
      y: lm.y * canvas.height,
      vx: (Math.random() - 0.5) * 3,
      vy: (Math.random() - 0.5) * 3,
      life: 1.0,
      hue: (Date.now() * 0.001) % 360
    });
  }
});

// Render loop
function draw() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  for (const p of particles) {
    p.x += p.vx;
    p.y += p.vy;
    p.life -= 0.005;
    ctx.fillStyle = `hsla(${p.hue + Date.now()*0.05}, 80%, 60%, ${p.life})`;
    ctx.beginPath();
    ctx.arc(p.x, p.y, 4, 0, Math.PI * 2);
    ctx.fill();
  }
  // Удаляем мёртвые частицы
  particles = particles.filter(p => p.life > 0);
  requestAnimationFrame(draw);
}
```

---

## 2. Three.js — статичная 3D-модель

### Сложность: ★★☆☆☆

### Технологии
- Three.js (+ EffectComposer, UnrealBloomPass)
- GLB/GLTF модель (персонаж) или встроенная геометрия
- Сэмплирование точек с поверхности модели
- InstancedMesh для эффективного рендера
- Кастомные шейдеры (hue-cycle, dissolve)

### Как работает
1. Загружаем 3D-модель (например, человек из readyplayer.me или mixamo)
2. Сэмплируем N точек с поверхности модели:
   - Равномерно по вершинам, или
   - Raycasting + случайные лучи для равномерного покрытия
3. Периодически создаём «слепки» модели:
   - В момент спавна фиксируем позиции, нормали, цвет в точках
   - Клоны = InstancedMesh с low-poly геометрией (икосаэдр/сфера)
   - Разлет от нормали поверхности
4. Цикл жизни клона: spawn → freeze (опционально) → fly → dissolve → remove

### Плюсы
- Полноценная 3D-сцена
- Настоящий bloom, dissolve, перспектива FOV 120°
- Не зависит от камеры пользователя
- Можно анимировать 3D-модель (танцы и т.д.)

### Минусы
- Нет live-взаимодействия с пользователем
- Нужна 3D-модель
- Сэмплирование точек с меша — дополнительная работа

### Архитектура

```
src/
├── main.js              # Сцена, камера, рендерер, постобработка
├── ClonesSystem.js      # InstancedMesh + буферы (position, color, life)
├── GeometrySampler.js   # Сэмплирование точек с поверхности GLTF
├── shaders/
│   ├── clone.vert       # Позиция из InstancedMesh + dissolve по UV
│   └── clone.frag       # hue-cycle, fade по alpha
└── controls.js          # Dat.GUI / Leva панель
```

### Ключевой код: GeometrySampler

```javascript
// Сэмплирование точек с поверхности меша
import * as THREE from 'three';

export function sampleMeshSurface(mesh, count) {
  const sampler = new THREE.MeshSurfaceSampler(mesh).build();
  const positions = new Float32Array(count * 3);
  const normals = new Float32Array(count * 3);
  const colors = new Float32Array(count * 3);
  
  const tempPosition = new THREE.Vector3();
  const tempNormal = new THREE.Vector3();
  const tempColor = new THREE.Color();
  
  for (let i = 0; i < count; i++) {
    sampler.sample(tempPosition, tempNormal, tempColor);
    positions[i * 3] = tempPosition.x;
    positions[i * 3 + 1] = tempPosition.y;
    positions[i * 3 + 2] = tempPosition.z;
    normals[i * 3] = tempNormal.x;
    normals[i * 3 + 1] = tempNormal.y;
    normals[i * 3 + 2] = tempNormal.z;
    colors[i * 3] = tempColor.r;
    colors[i * 3 + 1] = tempColor.g;
    colors[i * 3 + 2] = tempColor.b;
  }
  
  return { positions, normals, colors };
}
```

### Ключевой код: ClonesSystem

```javascript
// Управление жизнью клонов через атрибуты InstancedMesh
export class ClonesSystem {
  constructor(maxClones = 10000) {
    const baseGeo = new THREE.IcosahedronGeometry(0.05, 1); // LOD 0
    const material = new THREE.ShaderMaterial({
      uniforms: {
        uTime: { value: 0 },
        uHueEnabled: { value: true },
        uCameraTexture: { value: null }
      },
      vertexShader: cloneVert,
      fragmentShader: cloneFrag,
      transparent: true,
      depthWrite: false,
      blending: THREE.AdditiveBlending
    });
    
    this.mesh = new THREE.InstancedMesh(baseGeo, material, maxClones);
    this.mesh.instanceMatrix.setUsage(THREE.DynamicDrawUsage);
    
    // Кастомные атрибуты
    const lifeAttr = new Float32Array(maxClones * 2); // [spawnTime, lifetime]
    const velocityAttr = new Float32Array(maxClones * 3);
    this.mesh.geometry.setAttribute('aLife', 
      new THREE.InstancedBufferAttribute(lifeAttr, 2));
    this.mesh.geometry.setAttribute('aVelocity', 
      new THREE.InstancedBufferAttribute(velocityAttr, 3));
    
    this.clones = [];
    this.freeSlots = [...Array(maxClones).keys()];
  }
  
  spawn(position, normal, color, options = {}) {
    if (this.freeSlots.length === 0) return;
    const slot = this.freeSlots.pop();
    
    const life = 1.5 + Math.random() * 2.0;
    const speed = 0.5 + Math.random() * 1.5;
    const freeze = options.freezeDuration || 0;
    const lod = options.randomLOD ? Math.floor(Math.random() * 3) : 0;
    
    this.clones[slot] = {
      spawnPos: position.clone(),
      dir: normal.clone().multiplyScalar(speed),
      spawnTime: performance.now() / 1000,
      life,
      freeze,
      lod,
      color
    };
  }
  
  update(time) {
    const dummy = new THREE.Matrix4();
    const pos = new THREE.Vector3();
    const colorArr = [];
    
    for (let i = 0; i < this.clones.length; i++) {
      const c = this.clones[i];
      if (!c) continue;
      
      const age = time - c.spawnTime;
      if (age > c.life) {
        // Удалить клон
        this.freeSlots.push(i);
        this.clones[i] = null;
        // Скрыть инстанс
        dummy.scale(new THREE.Vector3(0, 0, 0));
        this.mesh.setMatrixAt(i, dummy);
        continue;
      }
      
      // Freeze on spawn
      let effectiveAge = age - c.freeze;
      if (effectiveAge < 0) effectiveAge = 0;
      
      // Позиция
      pos.copy(c.spawnPos).addScaledVector(c.dir, effectiveAge);
      
      // Dissolve scale
      const dissolve = 1.0 - (age / c.life);
      const scale = c.lod === 0 ? 1.0 : (c.lod === 1 ? 0.7 : 0.4);
      
      dummy.compose(pos, new THREE.Quaternion(), 
        new THREE.Vector3(scale * dissolve, scale * dissolve, scale * dissolve));
      this.mesh.setMatrixAt(i, dummy);
      
      // Цвет
      this.mesh.setColorAt(i, new THREE.Color(c.color));
    }
    
    this.mesh.instanceMatrix.needsUpdate = true;
    if (this.mesh.instanceColor) this.mesh.instanceColor.needsUpdate = true;
  }
}
```

---

## 3. Three.js + MediaPipe Holistic (real-time body tracking)

### Сложность: ★★★☆☆

### Технологии
- Three.js (рендеринг)
- MediaPipe Holistic (33 pose + 21×2 hands + 468 face = 543 ключевые точки)
- MediaPipe Selfie Segmentation (бинарная маска силуэта)
- WebCam → video stream
- InstancedMesh
- UnrealBloomPass

### Как работает
1. Веб-камера → MediaPipe Holistic → landmarks в 2D (нормализованные)
2. 2D → 3D: проецируем точки в пространство Three.js, задавая глубину (Z) пропорционально размеру тела или фиксированно
3. С силуэтной маски сэмплируем дополнительные точки контура
4. Каждый N-й кадр (например, каждый 3-й для производительности) спавним новую волну клонов
5. Клоны: freeze → fly outward → dissolve
6. Постобработка: bloom

### Плюсы
- **Real-time** — реакция на живого человека
- Много ключевых точек (543) дают узнаваемый силуэт
- Силуэтная маска позволяет добавить точки по контуру
- Работает в браузере, не требует сервера

### Минусы
- MediaPipe Holistic тяжелее чем просто Pose (~15-30 мс на кадр)
- 2D-трекинг: нет реальной 3D-глубины (приблизительная Z)
- Качество зависит от освещения и фона
- Нужно обрабатывать уход человека из кадра

### Архитектура

```
src/
├── main.js              # Three.js сцена + цикл
├── BodyTracker.js       # MediaPipe Holistic + сегментация
├── ClonesSystem.js      # Система частиц (как в вар.2)
├── SilhouetteSampler.js # Сэмплирование точек контура из маски
├── shaders/
│   ├── clone.vert
│   └── clone.frag
└── controls.js
```

### Ключевой код: BodyTracker

```javascript
import { Holistic } from '@mediapipe/holistic';
import { Camera } from '@mediapipe/camera_utils';

export class BodyTracker {
  constructor(onResults) {
    this.holistic = new Holistic({
      locateFile: (file) => 
        `https://cdn.jsdelivr.net/npm/@mediapipe/holistic/${file}`
    });
    
    this.holistic.setOptions({
      modelComplexity: 1,      // 0,1,2 (выше = точнее, но медленнее)
      smoothLandmarks: true,
      enableSegmentation: true, // ← важно для контура!
      smoothSegmentation: true,
      minDetectionConfidence: 0.5,
      minTrackingConfidence: 0.5,
      refineFaceLandmarks: false // true = 478 точек лица вместо 468
    });
    
    this.holistic.onResults((results) => {
      // results.poseLandmarks — 33 точки тела
      // results.faceLandmarks — 468 точек лица
      // results.leftHandLandmarks — 21 точка
      // results.rightHandLandmarks — 21 точка
      // results.segmentationMask — бинарная маска (ImageBitmap/VideoFrame)
      onResults(results);
    });
  }
  
  async start(videoElement) {
    const camera = new Camera(videoElement, {
      onFrame: async () => {
        await this.holistic.send({ image: videoElement });
      },
      width: 640,
      height: 480
    });
    await camera.start();
  }
}
```

### 2D → 3D проекция

```javascript
function landmarkTo3D(landmark, canvasWidth, canvasHeight, depthScale = 4) {
  // landmark.x, .y — нормализованные [0..1]
  // landmark.z — относительная глубина от MediaPipe (приблизительная)
  return new THREE.Vector3(
    (landmark.x - 0.5) * canvasWidth / canvasHeight * 2,  // X
    -(landmark.y - 0.5) * 2,                              // Y (flip)
    (landmark.z + 0.5) * depthScale                       // Z (глубина)
  );
}
```

### Оптимизации
- Обрабатывать не каждый кадр, а каждый 2-3-й (спавнить клонов реже)
- Ограничить количество одновременных клонов (например 5000)
- Использовать Web Worker для MediaPipe? (сложно, но возможно с OffscreenCanvas)

---

## 4. Three.js + BodyPix (плотная сегментация)

### Сложность: ★★★★☆

### Технологии
- TensorFlow.js + BodyPix (или MoveNet для скелета)
- Three.js
- Плотная сегментация тела (каждый пиксель классифицирован)

### Отличие от вар.3
BodyPix даёт **попиксельную маску** тела, а не только ключевые точки. Это позволяет:
- Сэмплировать **тысячи точек** с поверхности силуэта
- Получить гораздо более плотное покрытие, чем 543 ключевые точки
- Клоны точнее повторяют форму тела

### Как работает
1. BodyPix сегментирует каждый кадр → маска (0/1 для каждого пикселя)
2. Алгоритм поиска контура (Canny или marching squares) → множество точек на границе силуэта
3. + случайное сэмплирование точек внутри маски
4. Точки → 3D-пространство → спавн клонов

### Плюсы
- Очень плотное покрытие (до десятков тысяч точек)
- Более точный силуэт, чем по ключевым точкам

### Минусы
- BodyPix тяжелее MediaPipe (может быть 30-50 мс на кадр)
- TensorFlow.js — большой бандл (~2-4 MB)
- Требует больше CPU/GPU
- Нужен алгоритм извлечения контура из маски

### Ключевой код: извлечение контура

```javascript
// Упрощённый сэмплер контура из бинарной маски
function sampleContourPoints(mask, width, height, maxPoints = 1000) {
  const points = [];
  const step = 4; // каждый 4-й пиксель для скорости
  
  for (let y = 0; y < height; y += step) {
    for (let x = 0; x < width; x += step) {
      const idx = y * width + x;
      if (mask[idx] > 0.5) {
        // Проверяем, граничный ли пиксель (рядом есть фон)
        const isEdge = 
          (x === 0 || mask[idx - 1] < 0.5) ||
          (x === width - 1 || mask[idx + 1] < 0.5) ||
          (y === 0 || mask[idx - width] < 0.5) ||
          (y === height - 1 || mask[idx + width] < 0.5);
        
        if (isEdge || Math.random() < 0.1) { // граница или 10% внутренних
          points.push({
            x: x / width,      // нормализованные
            y: y / height
          });
        }
      }
    }
  }
  
  // Если точек больше maxPoints — случайная подвыборка
  if (points.length > maxPoints) {
    shuffle(points);
    points.length = maxPoints;
  }
  
  return points;
}
```

---

## 5. WebGPU Compute Shader (макс. производительность)

### Сложность: ★★★★★

### Технологии
- WebGPU API (браузеры на Chromium 113+)
- Compute Shader для симуляции частиц на GPU
- WGSL шейдеры
- Three.js для рендеринга (или чистый WebGPU)

### Идея
Вся симуляция частиц (позиция, скорость, время жизни, dissolve) считается на GPU через compute shader. Это позволяет обрабатывать **сотни тысяч клонов** в реальном времени без нагрузки на CPU.

### Архитектура

```
CPU (JavaScript):
  - MediaPipe → landmarks
  - Запись новых частиц в GPU-буфер

GPU (Compute Shader):
  - Обновление позиций всех частиц
  - Проверка времени жизни
  - Dissolve/scale

GPU (Render Pipeline):
  - Рендер InstancedMesh или Indirect Draw
  - Bloom постобработка
```

### Compute Shader (WGSL, псевдокод)

```wgsl
struct Particle {
  position: vec3<f32>,
  velocity: vec3<f32>,
  spawn_pos: vec3<f32>,
  spawn_time: f32,
  lifetime: f32,
  freeze_duration: f32,
  lod: u32,
  color: vec3<f32>,
  alive: u32,
}

@group(0) @binding(0) var<storage, read_write> particles: array<Particle>;
@group(0) @binding(1) var<uniform> time: f32;
@group(0) @binding(2) var<uniform> delta_time: f32;

@compute @workgroup_size(256)
fn main(@builtin(global_invocation_id) id: vec3<u32>) {
  let i = id.x;
  if (i >= arrayLength(&particles)) { return; }
  
  var p = particles[i];
  if (p.alive == 0u) { return; }
  
  let age = time - p.spawn_time;
  
  // Проверка смерти
  if (age > p.lifetime) {
    p.alive = 0u;
    particles[i] = p;
    return;
  }
  
  // Freeze on spawn
  let effective_age = max(0.0, age - p.freeze_duration);
  
  // Обновление позиции
  p.position = p.spawn_pos + p.velocity * effective_age;
  
  particles[i] = p;
}
```

### Плюсы
- 100K+ частиц в реальном времени
- Минимальная нагрузка на CPU
- Современный подход

### Минусы
- WebGPU поддерживается не во всех браузерах (Chrome 113+, Edge 113+, Opera 99+)
- Firefox/Safari пока нет (2024-2025)
- Сложная разработка: WGSL, layout, bind groups
- Нужно вручную синхронизировать GPU/CPU данные
- Отладка сложнее, чем JS/GLSL

### Ваш существующий проект
У вас уже есть `cloth_webgpu/` и `webgpu_cloth.zip` — возможно, часть инфраструктуры можно переиспользовать.

---

## 6. Unity-подобный пайплайн (десктоп / VR)

### Сложность: ★★★★☆ (но требует Unity)

Оригинальный эффект Duncan Fawkes сделан в Unity (#madewithunity).

### Технологии
- Unity (C# + HDRP/URP)
- VFX Graph (современная система частиц Unity)
- Kinect / RealSense / webcam для захвата тела
- Или заранее записанная анимация (motion capture)

### Если нужен веб-экспорт
- Unity WebGL export (но ограничен по шейдерам и compute)
- Лучше использовать **Needle Engine** (Three.js-based экспорт из Unity)

### Стоит ли?
Только если вам нужен десктоп/VR с максимальным качеством, и вы готовы работать в Unity.

---

## Сравнительная таблица

| Критерий                | Вар.1: 2D Canvas | Вар.2: Three.js статика | Вар.3: Three.js + Holistic | Вар.4: Three.js + BodyPix | Вар.5: WebGPU | Вар.6: Unity |
|-------------------------|:----------------:|:-----------------------:|:--------------------------:|:-------------------------:|:-------------:|:------------:|
| **3D сцена**            | ❌               | ✅                      | ✅                         | ✅                        | ✅            | ✅           |
| **Real-time тело**      | ✅ (2D)          | ❌ (модель)             | ✅                         | ✅                        | ✅            | ✅           |
| **Кол-во точек**        | 33               | Любое (сэмплинг)        | 543                        | 5000+                     | 100K+         | 100K+        |
| **Bloom/Glow**          | ❌               | ✅                      | ✅                         | ✅                        | ✅            | ✅           |
| **Dissolve**            | ❌ (только fade) | ✅ (шейдер)             | ✅                         | ✅                        | ✅            | ✅           |
| **Freeze on spawn**     | ✅               | ✅                      | ✅                         | ✅                        | ✅            | ✅           |
| **Randomized LOD**      | ❌               | ✅                      | ✅                         | ✅                        | ✅            | ✅           |
| **Hue-cycle**           | ✅ (HSL)         | ✅ (шейдер)             | ✅                         | ✅                        | ✅            | ✅           |
| **Аудио-реактивность**  | ❌               | ✅                      | ✅                         | ✅                        | ✅            | ✅           |
| **Производительность**  | ★★★★★           | ★★★★                   | ★★★                       | ★★                       | ★★★★★         | ★★★★★        |
| **Сложность разработки**| ★☆☆☆☆           | ★★★☆☆                  | ★★★☆☆                     | ★★★★☆                    | ★★★★★         | ★★★★☆        |
| **Размер бандла**       | ~50 KB           | ~800 KB                 | ~3 MB                      | ~5 MB                     | ~1 MB         | ~20-50 MB    |
| **Поддержка браузеров** | Все              | Все                     | Все (WebAssembly)          | Все (WebGL)               | Chrome 113+   | WebGL 2.0    |
| **Сервер**              | Не нужен         | Не нужен                | Не нужен                   | Не нужен                  | Не нужен      | Не нужен     |

---

## Рекомендации и роадмап

### Быстрый старт (1 день)
→ **Вариант 1 (2D Canvas)** или **Вариант 2 (Three.js + статичная геометрия)**
- Минимум зависимостей
- Быстрый результат
- Можно показать концепт

### Сбалансированный вариант (3-5 дней)
→ **Вариант 3: Three.js + MediaPipe Holistic**
- Оптимальный баланс качества и сложности
- Real-time захват тела
- Все ключевые фичи: bloom, dissolve, hue-cycle, freeze, LOD
- Работает в любом браузере

### Максимальное качество (1-2 недели)
→ **Вариант 4: Three.js + BodyPix** (для плотного покрытия)
- Тысячи точек = более красивый эффект
- Больше нагрузка, но для современных устройств ок

### Хардкорный перформанс (2-3 недели)
→ **Вариант 5: WebGPU Compute Shader**
- Сотни тысяч частиц
- Только для Chrome/Edge (пока что)
- У вас уже есть опыт WebGPU (`webgpu_cloth/`)

### Рекомендуемый путь
```
1. Сначала Вар.2 (Three.js + статика) — отладить систему клонов, шейдеры, постобработку
2. Добавить MediaPipe Holistic (Вар.3) — добавить real-time трекинг
3. Опционально: заменить на BodyPix (Вар.4) или WebGPU (Вар.5)
```

---

## Используемые ресурсы

| Ресурс | URL |
|--------|-----|
| MediaPipe Holistic | https://github.com/google-ai-edge/mediapipe |
| BodyPix (TensorFlow.js) | https://github.com/tensorflow/tfjs-models/tree/master/body-pix |
| Three.js MeshSurfaceSampler | https://threejs.org/docs/#api/en/math/MeshSurfaceSampler |
| Three.js InstancedMesh | https://threejs.org/docs/#api/en/objects/InstancedMesh |
| Three.js UnrealBloomPass | https://threejs.org/docs/#examples/en/postprocessing/UnrealBloomPass |
| WebGPU Spec | https://www.w3.org/TR/webgpu/ |
| Оригинальный пост | https://www.instagram.com/p/DZjzL8diJ0R/ |