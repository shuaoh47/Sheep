# Sheep Counting Game Boilerplate Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create a 3D sheep counting game boilerplate with Three.js, a night scene (moon, stars, ground), and basic UI.

**Architecture:** Single-file `index.html` containing HTML, CSS, and Three.js logic. Uses a CDN for Three.js.

**Tech Stack:** HTML5, CSS3, Three.js (via CDN).

---

### Task 1: HTML/CSS Shell

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create index.html with basic shell and CSS**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sheep Counter 3D</title>
    <style>
        body { margin: 0; overflow: hidden; background: #050510; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        #ui { position: absolute; top: 20px; width: 100%; text-align: center; color: white; pointer-events: none; }
        #counter { font-size: 48px; font-weight: bold; text-shadow: 2px 2px 4px rgba(0,0,0,0.5); }
        #instructions { font-size: 18px; margin-top: 10px; opacity: 0.8; }
        #controls { position: absolute; bottom: 30px; width: 100%; text-align: center; }
        button { 
            padding: 12px 24px; font-size: 18px; cursor: pointer; pointer-events: auto;
            background: rgba(255, 255, 255, 0.1); border: 1px solid rgba(255, 255, 255, 0.3);
            color: white; border-radius: 8px; backdrop-filter: blur(5px); transition: all 0.3s;
        }
        button:hover { background: rgba(255, 255, 255, 0.2); }
    </style>
</head>
<body>
    <div id="ui">
        <div id="counter">0</div>
        <div id="instructions">Wait for sheep to jump, then count!</div>
    </div>
    <div id="controls">
        <button id="resetBtn">Reset Count</button>
    </div>
    <script type="importmap">
        {
            "imports": {
                "three": "https://unpkg.com/three@0.160.0/build/three.module.js"
            }
        }
    </script>
    <script type="module">
        import * as THREE from 'three';
        // Logic will be added here
    </script>
</body>
</html>
```

- [ ] **Step 2: Commit initial shell**

```bash
git add index.html
git commit -m "feat: initial html/css shell"
```

### Task 2: Three.js Scene Setup

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Initialize Scene, Camera, and Renderer**

```javascript
// Inside <script type="module">
let scene, camera, renderer, stars;
let count = 0;

function init() {
    scene = new THREE.Scene();
    scene.background = new THREE.Color(0x050510);

    camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
    camera.position.set(0, 5, 15);
    camera.lookAt(0, 2, 0);

    renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(window.devicePixelRatio);
    document.body.appendChild(renderer.domElement);

    window.addEventListener('resize', onWindowResize, false);
}

function onWindowResize() {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
}

function animate() {
    requestAnimationFrame(animate);
    render();
}

function render() {
    renderer.render(scene, camera);
}

init();
animate();
```

- [ ] **Step 2: Validate boilerplate runs without errors**

Check browser console (if possible) or verify Three.js import.

### Task 3: Night Scene Elements

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add Moon and Ground**

```javascript
// Inside init()
function addEnvironment() {
    // Ground
    const groundGeometry = new THREE.PlaneGeometry(100, 100);
    const groundMaterial = new THREE.MeshPhongMaterial({ color: 0x1a2b1a });
    const ground = new THREE.Mesh(groundGeometry, groundMaterial);
    ground.rotation.x = -Math.PI / 2;
    scene.add(ground);

    // Moon
    const moonGeometry = new THREE.SphereGeometry(2, 32, 32);
    const moonMaterial = new THREE.MeshBasicMaterial({ color: 0xffffd0 });
    const moon = new THREE.Mesh(moonGeometry, moonMaterial);
    moon.position.set(-10, 15, -10);
    scene.add(moon);

    // Lights
    const ambientLight = new THREE.AmbientLight(0x404040, 0.5);
    scene.add(ambientLight);

    const moonLight = new THREE.DirectionalLight(0xffffff, 0.8);
    moonLight.position.set(-10, 15, -10);
    scene.add(moonLight);
}
addEnvironment();
```

### Task 4: Sparkling Stars

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Create Stars**

```javascript
// Inside init()
function addStars() {
    const starGeometry = new THREE.BufferGeometry();
    const starMaterial = new THREE.PointsMaterial({ color: 0xffffff, size: 0.1 });

    const starVertices = [];
    for (let i = 0; i < 2000; i++) {
        const x = (Math.random() - 0.5) * 200;
        const y = Math.random() * 100;
        const z = (Math.random() - 0.5) * 200;
        starVertices.push(x, y, z);
    }

    starGeometry.setAttribute('position', new THREE.Float32BufferAttribute(starVertices, 3));
    stars = new THREE.Points(starGeometry, starMaterial);
    scene.add(stars);
}
addStars();
```

- [ ] **Step 2: Add Twinkling Animation**

```javascript
// Inside render()
if (stars) {
    stars.rotation.y += 0.0005;
}
```

- [ ] **Step 3: Final Validation**

Verify scene has ground, moon, and stars.
