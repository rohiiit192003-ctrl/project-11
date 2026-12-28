# project-11
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Floating flower garden · @jenish_thakuree</title>
<style>
  html, body {
    margin: 0;
    height: 100%;
    background: #02030a;
    overflow: hidden;
    font-family: system-ui, -apple-system, sans-serif;
  }
  #ui {
    position: fixed;
    left: 12px;
    top: 12px;
    z-index: 2;
    display: flex;
    gap: 8px;
  }
  button {
    background: #1b0f1f;
    color: #ffc6e6;
    border: 1px solid #5a2b52;
    border-radius: 10px;
    padding: 8px 14px;
    font-size: 13px;
    font-weight: 500;
    cursor: pointer;
    box-shadow: 0 4px 14px rgba(0, 0, 0, 0.45);
    transition: background 0.2s, transform 0.15s;
  }
  button:hover {
    background: #2c1733;
  }
  button:active {
    transform: scale(0.96);
  }
  #credit {
    position: fixed;
    right: 12px;
    bottom: 10px;
    color: #f3dcea;
    font-size: 12px;
    opacity: 0.55;
    pointer-events: none;
  }
</style>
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
<!-- UI: Only Play again button and credit -->
<div id="ui">
  <button id="replay">🌸 Play again</button>
</div>
<div id="credit">made by @jenish_thakuree</div>

<script type="module">
// Floating flower garden: a heart-shaped meadow under a night sky. Every flower blinks like a fairy light,
// butterflies fly above them, the camera spirals down from the sky, and then the flowers lift off and
// float together into a single crystal-clear permanent picture. by @jenish_thakuree
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';
import { OutputPass } from 'three/addons/postprocessing/OutputPass.js';

// ---------------------------------------------------------------- settings
const FLOWERS = 3500;                 // flowers inside the heart
const MEADOW = 2500;                  // flowers around the heart
const HEART_SIZE = 5;                 // how big the heart is
const BLINK_SPEED = 3;                // fairy-light blinks per second
const BUTTERFLIES = 70;
const FLOWER_COLOURS = ['#ff4f8b', '#ffb03a', '#b45cff', '#4f8bff', '#ff7ad9', '#fff2c4'];
const RIM_COLOUR = '#ffffff';         // the flowers on the heart's border
const SPIRAL_TIME = 7;                // seconds for the camera to come down
const PHOTO_RES = 360;                // high-resolution grid width
const PHOTO_URL = 'C:\Users\Rohit\OneDrive\Desktop\doraemon.png';

// ---------------------------------------------------------------- scene & renderer
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.setSize(innerWidth, innerHeight);
renderer.toneMapping = THREE.ACESFilmicToneMapping;
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x02030a);
scene.fog = new THREE.FogExp2(0x02030a, 0.035);

const camera = new THREE.PerspectiveCamera(45, innerWidth / innerHeight, 0.05, 300);
const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;
controls.enabled = false;

const composer = new EffectComposer(renderer);
composer.addPass(new RenderPass(scene, camera));
composer.addPass(new UnrealBloomPass(new THREE.Vector2(innerWidth, innerHeight), 0.45, 0.4, 0.75));
composer.addPass(new OutputPass());

// ---------------------------------------------------------------- ground + stars + moon
const ground = new THREE.Mesh(
  new THREE.CircleGeometry(60, 64),
  new THREE.MeshBasicMaterial({ color: 0x030805 })
);
ground.rotation.x = -Math.PI / 2;
scene.add(ground);

{
  const p = [];
  for (let i = 0; i < 3000; i++) {
    const v = new THREE.Vector3().randomDirection().multiplyScalar(120);
    v.y = Math.abs(v.y) + 5;
    p.push(v.x, v.y, v.z);
  }
  const g = new THREE.BufferGeometry();
  g.setAttribute('position', new THREE.Float32BufferAttribute(p, 3));
  scene.add(new THREE.Points(g, new THREE.PointsMaterial({ color: 0xffffff, size: 0.35, fog: false })));

  const moon = new THREE.Mesh(
    new THREE.CircleGeometry(4, 48),
    new THREE.MeshBasicMaterial({ color: 0xfff6e0, fog: false })
  );
  moon.position.set(30, 28, -90);
  moon.lookAt(0, 0, 0);
  scene.add(moon);
}

// ---------------------------------------------------------------- textures drawn with canvas
function flowerTexture() {
  // 4 white flower shapes in a 2x2 atlas (tinted later)
  const c = document.createElement('canvas');
  c.width = c.height = 256;
  const x = c.getContext('2d');
  const shapes = [[5, 0.42], [12, 0.2], [8, 0.3], [6, 0.38]];
  shapes.forEach(([n, w], i) => {
    const cx = (i % 2) * 128 + 64;
    const cy = Math.floor(i / 2) * 128 + 64;
    for (let k = 0; k < n; k++) {
      x.save();
      x.translate(cx, cy);
      x.rotate((k / n) * Math.PI * 2);
      const g = x.createLinearGradient(0, 0, 0, -56);
      g.addColorStop(0, '#fff');
      g.addColorStop(1, 'rgba(255,255,255,0.55)');
      x.fillStyle = g;
      x.beginPath();
      x.ellipse(0, -30, 56 * w, 28, 0, 0, Math.PI * 2);
      x.fill();
      x.restore();
    }
    x.fillStyle = '#ffd36b';
    x.beginPath();
    x.arc(cx, cy, 9, 0, Math.PI * 2);
    x.fill();
  });
  return new THREE.CanvasTexture(c);
}

function butterflyTexture() {
  const c = document.createElement('canvas');
  c.width = c.height = 128;
  const x = c.getContext('2d');
  const g = x.createRadialGradient(64, 64, 4, 64, 64, 60);
  g.addColorStop(0, '#fff');
  g.addColorStop(1, 'rgba(255,255,255,0.3)');
  x.fillStyle = g;
  for (const s of [-1, 1]) {
    x.beginPath();
    x.ellipse(64 + s * 28, 46, 26, 30, s * 0.5, 0, Math.PI * 2);
    x.fill();
    x.beginPath();
    x.ellipse(64 + s * 22, 86, 18, 22, -s * 0.4, 0, Math.PI * 2);
    x.fill();
  }
  x.fillStyle = '#222';
  x.fillRect(61, 36, 6, 60);
  return new THREE.CanvasTexture(c);
}

// ---------------------------------------------------------------- the heart garden
const heart = (t) => [
  16 * Math.sin(t) ** 3,
  -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t))
];

const RIM = [];
for (let i = 0; i < 200; i++) {
  const [hx, hz] = heart((i / 200) * Math.PI * 2);
  RIM.push([(hx * HEART_SIZE) / 16, (hz * HEART_SIZE) / 16]);
}

function inHeart(x, z) {
  let inside = false;
  for (let i = 0, j = RIM.length - 1; i < RIM.length; j = i++) {
    const [xi, zi] = RIM[i];
    const [xj, zj] = RIM[j];
    if ((zi > z) !== (zj > z) && x < ((xj - xi) * (z - zi)) / (zj - zi) + xi) {
      inside = !inside;
    }
  }
  return inside;
}

const pos = [], col = [], dat = [];
function addFlower(x, y, z, colour, size, rim) {
  const c = new THREE.Color(colour);
  pos.push(x, y, z);
  col.push(c.r, c.g, c.b);
  dat.push(size, Math.floor(Math.random() * 4), Math.random(), rim);
}

// 420 white rim flowers along the heart border
for (let i = 0; i < 420; i++) {
  const [hx, hz] = heart((i / 420) * Math.PI * 2);
  const s = HEART_SIZE / 16;
  addFlower(
    hx * s + (Math.random() - 0.5) * 0.2,
    0.3,
    hz * s + (Math.random() - 0.5) * 0.2,
    RIM_COLOUR,
    0.5,
    1
  );
}

// colourful flowers inside the heart
for (let n = 0; n < FLOWERS; ) {
  const x = (Math.random() - 0.5) * HEART_SIZE * 2.2;
  const z = (Math.random() - 0.5) * HEART_SIZE * 2.2;
  if (!inHeart(x, z)) continue;
  n++;
  addFlower(
    x,
    0.15 + Math.random() * 0.3,
    z,
    FLOWER_COLOURS[n % FLOWER_COLOURS.length],
    0.3 + Math.random() * 0.2,
    0
  );
}

// dimmer meadow flowers outside the heart
for (let n = 0; n < MEADOW; ) {
  const a = Math.random() * Math.PI * 2;
  const r = HEART_SIZE * 1.3 + Math.random() * 20;
  const x = Math.cos(a) * r;
  const z = Math.sin(a) * r;
  if (inHeart(x, z)) continue;
  n++;
  addFlower(
    x,
    0.15 + Math.random() * 0.2,
    z,
    FLOWER_COLOURS[n % FLOWER_COLOURS.length],
    0.3 + Math.random() * 0.15,
    -1
  );
}

const U = {
  uTime: { value: 0 },
  uTex: { value: flowerTexture() },
  uScale: { value: innerHeight * 1.2 * renderer.getPixelRatio() }
};

const fg = new THREE.BufferGeometry();
fg.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
fg.setAttribute('color', new THREE.Float32BufferAttribute(col, 3));
fg.setAttribute('aDat', new THREE.Float32BufferAttribute(dat, 4));

const flowers = new THREE.Points(
  fg,
  new THREE.ShaderMaterial({
    uniforms: U,
    vertexColors: true,
    transparent: true,
    depthWrite: false,
    vertexShader: `
      attribute vec4 aDat;
      uniform float uTime, uScale;
      varying vec3 vCol;
      varying vec2 vCell;
      varying float vB;
      float hash(float n) { return fract(sin(n) * 43758.5453); }
      void main() {
        vec4 mv = modelViewMatrix * vec4(position, 1.);
        gl_Position = projectionMatrix * mv;
        gl_PointSize = min(aDat.x * uScale / -mv.z, 70.);
        // fairy-light blinking: every flower switches on/off at its own random moments
        float slot = floor(uTime * ${BLINK_SPEED.toFixed(1)} * (0.7 + aDat.z) + aDat.z * 50.);
        float on = step(0.45, hash(slot * 13.1 + aDat.z * 91.7));
        float rim = step(0.5, aDat.w);
        vB = mix(0.05 + 0.85 * on, 0.9 + 0.15 * sin(uTime * 3. + aDat.z * 20.), rim) * (aDat.w < -0.5 ? 0.6 : 1.);
        vCol = color;
        vCell = vec2(mod(aDat.y, 2.), floor(aDat.y / 2.));
      }
    `,
    fragmentShader: `
      uniform sampler2D uTex;
      varying vec3 vCol;
      varying vec2 vCell;
      varying float vB;
      void main() {
        vec2 uv = (vCell + vec2(gl_PointCoord.x, 1. - gl_PointCoord.y)) / 2.;
        vec4 t = texture2D(uTex, uv);
        if (t.a < 0.05) discard;
        gl_FragColor = vec4(vCol * t.rgb * vB, t.a);
      }
    `
  })
);
scene.add(flowers);

// ---------------------------------------------------------------- butterflies
const bf = [];
const bTex = butterflyTexture();
for (let i = 0; i < BUTTERFLIES; i++) {
  const m = new THREE.Sprite(
    new THREE.SpriteMaterial({
      map: bTex,
      color: FLOWER_COLOURS[i % FLOWER_COLOURS.length],
      blending: THREE.AdditiveBlending,
      depthWrite: false
    })
  );
  m.userData = {
    r: 1 + Math.random() * HEART_SIZE,
    a: Math.random() * Math.PI * 2,
    h: 1.3 + Math.random() * 1.2,
    sp: 0.2 + Math.random() * 0.4,
    f: 12 + Math.random() * 8
  };
  scene.add(m);
  bf.push(m);
}

// ---------------------------------------------------------------- permanent high-quality photo
let petals = null;
let fallbackPlane = null;
let fallbackLoaded = false;

function clearPhoto() {
  if (petals) {
    scene.remove(petals);
    petals.geometry.dispose();
    petals.material.dispose();
    petals = null;
  }
  if (fallbackPlane) {
    scene.remove(fallbackPlane);
    fallbackPlane.geometry.dispose();
    fallbackPlane.material.dispose();
    fallbackPlane = null;
  }
}

// Fallback floating plane using THREE.TextureLoader if CORS / getImageData fails
function buildFallbackPlane(url) {
  if (fallbackLoaded || petals) return;
  fallbackLoaded = true;
  clearPhoto();

  const loader = new THREE.TextureLoader();
  loader.setCrossOrigin('anonymous');
  loader.load(
    url,
    (tex) => {
      tex.colorSpace = THREE.SRGBColorSpace;
      const aspect = tex.image && tex.image.height ? tex.image.width / tex.image.height : 0.75;
      const PIC_H = 6;
      const PIC_W = PIC_H * aspect;
      const geo = new THREE.PlaneGeometry(PIC_W, PIC_H, 48, 48);
      const mat = new THREE.ShaderMaterial({
        uniforms: {
          uMap: { value: tex },
          uTime: U.uTime,
          uGo: { value: 0 }
        },
        transparent: true,
        side: THREE.DoubleSide,
        vertexShader: `
          uniform float uTime, uGo;
          varying vec2 vUv;
          void main() {
            vUv = uv;
            float w = smoothstep(0.0, 1.0, uGo);
            vec3 P = position;
            P.z += sin(P.x * 1.2 - uTime * 2.) * 0.25 * w;
            gl_Position = projectionMatrix * modelViewMatrix * vec4(P, 1.0);
          }
        `,
        fragmentShader: `
          uniform sampler2D uMap;
          uniform float uGo;
          varying vec2 vUv;
          void main() {
            vec4 texel = texture2D(uMap, vUv);
            float alpha = smoothstep(0.0, 0.85, uGo) * texel.a;
            gl_FragColor = vec4(texel.rgb, alpha);
          }
        `
      });
      fallbackPlane = new THREE.Mesh(geo, mat);
      fallbackPlane.position.set(0, 4, 0);
      scene.add(fallbackPlane);
    },
    undefined,
    () => {
      // Retry cleanly without anonymous crossOrigin if the server rejects CORS headers
      const retryLoader = new THREE.TextureLoader();
      retryLoader.load(url, (tex) => {
        tex.colorSpace = THREE.SRGBColorSpace;
        const aspect = tex.image && tex.image.height ? tex.image.width / tex.image.height : 0.75;
        const PIC_H = 6;
        const geo = new THREE.PlaneGeometry(PIC_H * aspect, PIC_H, 24, 24);
        const mat = new THREE.MeshBasicMaterial({
          map: tex,
          transparent: true,
          opacity: 0,
          side: THREE.DoubleSide
        });
        fallbackPlane = new THREE.Mesh(geo, mat);
        fallbackPlane.position.set(0, 4, 0);
        fallbackPlane.userData.isBasic = true;
        scene.add(fallbackPlane);
      });
    }
  );
}

// High-resolution crisp dot-grid photo reconstruction
function buildPicture(img) {
  let px;
  const W = PHOTO_RES;
  const H = Math.max(1, Math.round((PHOTO_RES * img.height) / img.width));
  const PIC_H = 6;
  const PIC_W = (PIC_H * W) / H;

  try {
    const c = document.createElement('canvas');
    c.width = W;
    c.height = H;
    const x = c.getContext('2d');
    x.drawImage(img, 0, 0, W, H);
    px = x.getImageData(0, 0, W, H).data;
  } catch (e) {
    buildFallbackPlane(PHOTO_URL);
    return;
  }

  clearPhoto();

  const uPointSize = (PIC_H / H) * 1.18;
  const tmpColor = new THREE.Color();
  const p = [], from = [], cl = [], d = [];

  for (let row = 0; row < H; row++) {
    for (let colIdx = 0; colIdx < W; colIdx++) {
      const i = (row * W + colIdx) * 4;
      const r = px[i];
      const g = px[i + 1];
      const b = px[i + 2];
      const a = px[i + 3] / 255;
      const brightness = (r + g + b) / (3 * 255);

      // Skip only very dark/transparent pixels to keep hair & clothing detail
      if (a < 0.1 || brightness < 0.02) continue;

      const u = (colIdx + 0.5) / W;
      const v = (row + 0.5) / H;

      p.push((u - 0.5) * PIC_W, 1 + (1 - v) * PIC_H, 0);
      from.push(
        (Math.random() - 0.5) * HEART_SIZE * 2,
        0.3,
        (Math.random() - 0.5) * HEART_SIZE * 2
      );

      // Accurate sRGB -> linear color conversion for Three.js OutputPass
      tmpColor.setRGB(r / 255, g / 255, b / 255, THREE.SRGBColorSpace);
      cl.push(tmpColor.r, tmpColor.g, tmpColor.b);
      d.push(uPointSize, Math.random());
    }
  }

  const g = new THREE.BufferGeometry();
  g.setAttribute('position', new THREE.Float32BufferAttribute(p, 3));
  g.setAttribute('aFrom', new THREE.Float32BufferAttribute(from, 3));
  g.setAttribute('color', new THREE.Float32BufferAttribute(cl, 3));
  g.setAttribute('aDat', new THREE.Float32BufferAttribute(d, 2));

  petals = new THREE.Points(
    g,
    new THREE.ShaderMaterial({
      uniforms: {
        uTime: U.uTime,
        uScale: U.uScale,
        uGo: { value: 0 }
      },
      vertexColors: true,
      transparent: true,
      depthWrite: false,
      vertexShader: `
        attribute vec3 aFrom;
        attribute vec2 aDat;
        uniform float uTime, uScale, uGo;
        varying vec3 vCol;
        void main() {
          float w = smoothstep(aDat.y * 0.45, aDat.y * 0.45 + 0.55, uGo);
          vec3 P = mix(aFrom + vec3(0., w * 4., 0.), position, w * w);
          P.z += sin(position.x * 1.2 - uTime * 2.) * 0.25 * w;
          vec4 mv = modelViewMatrix * vec4(P, 1.);
          gl_Position = projectionMatrix * mv;
          gl_PointSize = clamp(aDat.x * uScale / -mv.z, 1.5, 22.);
          vCol = color;
        }
      `,
      fragmentShader: `
        varying vec3 vCol;
        void main() {
          float dist = length(gl_PointCoord - 0.5);
          if (dist > 0.5) discard;
          float alpha = smoothstep(0.5, 0.35, dist);
          gl_FragColor = vec4(vCol, alpha);
        }
      `
    })
  );

  scene.add(petals);
}

// Load permanent photo on startup with CORS & retry fallback
function loadPermanentPhoto() {
  const img = new Image();
  img.crossOrigin = 'anonymous';
  img.onload = () => buildPicture(img);
  img.onerror = () => {
    // Clean retry once before falling back to TextureLoader plane
    const retry = new Image();
    retry.crossOrigin = 'anonymous';
    retry.onload = () => buildPicture(retry);
    retry.onerror = () => buildFallbackPlane(PHOTO_URL);
    retry.src = PHOTO_URL + (PHOTO_URL.includes('?') ? '&' : '?') + 't=' + Date.now();
  };
  img.src = PHOTO_URL;
}
const photoInput = document.createElement('input');
photoInput.type = 'file';
photoInput.accept = 'image/*';
photoInput.style.position = 'fixed';
photoInput.style.top = '12px';
photoInput.style.left = '150px';
photoInput.style.zIndex = '10';
document.body.appendChild(photoInput);

photoInput.addEventListener('change', (event) => {
    const file = event.target.files[0];
    if (!file) return;

    const img = new Image();

    img.onload = () => {
        buildPicture(img);
        URL.revokeObjectURL(img.src);
    };

    img.src = URL.createObjectURL(file);
});

// ---------------------------------------------------------------- camera: spiral down from the sky
let start = performance.now();
document.getElementById('replay').onclick = () => {
  start = performance.now();
  controls.enabled = false;
};

function cameraAt(t) {
  const k = Math.min(t / SPIRAL_TIME, 1);
  const e = 1 - (1 - k) ** 2.2;
  const a = -Math.PI * 2 * (1 - e);
  const r = 1 + 9 * e;
  const h = 1.2 + 34 * (1 - e) ** 1.5;
  camera.position.set(Math.sin(a) * r, h, Math.cos(a) * r);
  camera.lookAt(0, 0.4 * e, 0);
}

addEventListener('resize', () => {
  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
  composer.setSize(innerWidth, innerHeight);
  U.uScale.value = innerHeight * 1.2 * renderer.getPixelRatio();
});

// ---------------------------------------------------------------- animation loop
renderer.setAnimationLoop(() => {
  const t = (performance.now() - start) / 1000;
  const T = performance.now() / 1000;
  U.uTime.value = T;

  const hasPhoto = Boolean(petals || fallbackPlane);
  const END = SPIRAL_TIME + (hasPhoto ? 3 : 0);

  if (t < SPIRAL_TIME) {
    cameraAt(t);
  } else if (t < END) {
    // rise up smoothly to look at the floating picture
    cameraAt(SPIRAL_TIME);
    const k = (t - SPIRAL_TIME) / 3;
    const e = k * k * (3 - 2 * k);
    camera.position.lerp(new THREE.Vector3(0, 4, 12), e);
    camera.lookAt(0, 0.4 + 3.6 * e, 0);
  } else if (!controls.enabled) {
    if (hasPhoto) {
      camera.position.set(0, 4, 12);
      controls.target.set(0, 4, 0);
    } else {
      controls.target.set(0, 0.4, 0);
    }
    controls.enabled = true;
  }

  const go = Math.max(0, (t - SPIRAL_TIME) / 3);
  if (petals) {
    petals.material.uniforms.uGo.value = go;
  }
  if (fallbackPlane) {
    if (fallbackPlane.userData.isBasic) {
      fallbackPlane.material.opacity = Math.min(1, go);
    } else {
      fallbackPlane.material.uniforms.uGo.value = go;
    }
  }

  // flutter butterflies in circles above the garden
  for (const b of bf) {
    const u = b.userData;
    const a = u.a + T * u.sp;
    b.position.set(
      Math.cos(a) * u.r,
      u.h + Math.sin(T * 1.3 + u.a) * 0.2,
      Math.sin(a) * u.r
    );
    const flap = 0.35 + 0.65 * Math.abs(Math.sin(T * u.f));
    b.scale.set(0.35 * flap, 0.3, 1);
  }

  controls.update();
  composer.render();
});
</script>
</body>
</html>
