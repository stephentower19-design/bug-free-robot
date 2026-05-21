# OMKACDRAFT — Minecraft-Style Browser Game

Save this as `index.html` and open it in a browser.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>OMKACDRAFT</title>
<style>
  body {
    margin: 0;
    overflow: hidden;
    background: #87ceeb;
    font-family: Arial, sans-serif;
  }

  canvas {
    display: block;
  }

  #ui {
    position: absolute;
    top: 10px;
    left: 10px;
    color: white;
    background: rgba(0,0,0,0.5);
    padding: 10px;
    border-radius: 10px;
    z-index: 10;
  }

  #crosshair {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    color: white;
    font-size: 30px;
    z-index: 10;
    user-select: none;
  }
</style>
</head>
<body>

<div id="ui">
  <h2>OMKACDRAFT</h2>
  <p>WASD = Move</p>
  <p>Space = Jump</p>
  <p>Left Click = Remove Block</p>
  <p>Right Click = Place Block</p>
</div>

<div id="crosshair">+</div>

<script type="module">
import * as THREE from 'https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js';
import { PointerLockControls } from 'https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/controls/PointerLockControls.js';

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x87ceeb);

const camera = new THREE.PerspectiveCamera(
  75,
  window.innerWidth / window.innerHeight,
  0.1,
  1000
);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

const light = new THREE.DirectionalLight(0xffffff, 1);
light.position.set(50, 100, 50);
scene.add(light);

scene.add(new THREE.AmbientLight(0xffffff, 0.4));

const controls = new PointerLockControls(camera, document.body);

document.body.addEventListener('click', () => {
  controls.lock();
});

scene.add(controls.getObject());

const textureLoader = new THREE.TextureLoader();

const grassTexture = textureLoader.load(
  'https://threejs.org/examples/textures/terrain/grasslight-big.jpg'
);
grassTexture.wrapS = THREE.RepeatWrapping;
grassTexture.wrapT = THREE.RepeatWrapping;
grassTexture.repeat.set(1,1);

const blockMaterial = new THREE.MeshLambertMaterial({
  map: grassTexture
});

const blocks = [];

function createBlock(x, y, z) {
  const geometry = new THREE.BoxGeometry(1, 1, 1);
  const block = new THREE.Mesh(geometry, blockMaterial);
  block.position.set(x, y, z);
  scene.add(block);
  blocks.push(block);
}

for (let x = -20; x < 20; x++) {
  for (let z = -20; z < 20; z++) {
    createBlock(x, 0, z);
  }
}

for (let i = 0; i < 30; i++) {
  const x = Math.floor(Math.random() * 20 - 10);
  const z = Math.floor(Math.random() * 20 - 10);
  const h = Math.floor(Math.random() * 4 + 1);

  for (let y = 1; y < h; y++) {
    createBlock(x, y, z);
  }
}

camera.position.y = 3;

const move = {
  forward: false,
  backward: false,
  left: false,
  right: false,
  jump: false
};

let velocityY = 0;
let canJump = false;

document.addEventListener('keydown', (e) => {
  switch (e.code) {
    case 'KeyW': move.forward = true; break;
    case 'KeyS': move.backward = true; break;
    case 'KeyA': move.left = true; break;
    case 'KeyD': move.right = true; break;
    case 'Space':
      if (canJump) {
        velocityY = 0.18;
        canJump = false;
      }
      break;
  }
});

document.addEventListener('keyup', (e) => {
  switch (e.code) {
    case 'KeyW': move.forward = false; break;
    case 'KeyS': move.backward = false; break;
    case 'KeyA': move.left = false; break;
    case 'KeyD': move.right = false; break;
  }
});

const raycaster = new THREE.Raycaster();

function updateRaycaster() {
  raycaster.setFromCamera(new THREE.Vector2(0, 0), camera);
}

window.addEventListener('mousedown', (event) => {
  updateRaycaster();

  const intersects = raycaster.intersectObjects(blocks);

  if (intersects.length > 0) {
    const hit = intersects[0];

    if (event.button === 0) {
      scene.remove(hit.object);
      blocks.splice(blocks.indexOf(hit.object), 1);
    }

    if (event.button === 2) {
      const pos = hit.object.position.clone();
      pos.add(hit.face.normal);
      createBlock(pos.x, pos.y, pos.z);
    }
  }
});

window.addEventListener('contextmenu', (e) => e.preventDefault());

function animate() {
  requestAnimationFrame(animate);

  const speed = 0.1;

  if (move.forward) controls.moveForward(speed);
  if (move.backward) controls.moveForward(-speed);
  if (move.left) controls.moveRight(-speed);
  if (move.right) controls.moveRight(speed);

  velocityY -= 0.01;
  camera.position.y += velocityY;

  if (camera.position.y < 3) {
    camera.position.y = 3;
    velocityY = 0;
    canJump = true;
  }

  renderer.render(scene, camera);
}

animate();

window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});
</script>

</body>
</html>
```

## How to Run

1. Create a folder called `omkacdraft`
2. Create a file called `index.html`
3. Paste all the code into it
4. Open the file in Chrome or Edge

## Features

- 3D blocks
- Place blocks
- Break blocks
- First-person camera
- Jumping
- Random terrain
- Minecraft-style gameplay

