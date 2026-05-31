# 3D Sheep Counting Game Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single-file HTML game where sheep walk across a moonlit night scene and players count them.

**Architecture:** A single `index.html` file using Three.js for 3D rendering. A `Sheep` class manages the 3D components and movement, while a simple state object tracks the score and input.

**Tech Stack:** HTML5, CSS3, JavaScript (ES6+), Three.js (via CDN).

---

### Task 1: Basic HTML/CSS Shell & Three.js Boilerplate

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create the basic HTML structure with CDN import**
Create a skeleton `index.html` with basic CSS for full-screen layout and a script tag for Three.js.

- [ ] **Step 2: Add CSS for UI elements**
Add styles for the counter, reset button, and instruction text.

- [ ] **Step 3: Initialize Three.js Scene**
Implement `init()` to set up the Scene, Perspective Camera, and WebGLRenderer.

- [ ] **Step 4: Add Night Scene Visuals**
Add a dark blue background, a centered 3D moon (SphereGeometry), and a 3D ground plane.

- [ ] **Step 5: Add Sparkling Stars**
Create ~200 small Points or individual small spheres at random positions in the upper sky with a simple twinkling animation in the loop.

### Task 2: Sheep Model & Movement Logic

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Create the Sheep Class**
Implement a `Sheep` class that constructs the model using `BoxGeometry`:
  - Body: Large white box
  - Head: Small gray box
  - Legs: Four thin dark boxes

- [ ] **Step 2: Implement Spawn & Despawn Logic**
Add methods to position the sheep off-screen left and move it across to the right.

- [ ] **Step 3: Add Walking Animation**
Add simple bobbing (up/down) and leg rotation (swinging) to the sheep in the `update()` method.

- [ ] **Step 4: Integrate Sheep into the Animation Loop**
Ensure one sheep is always active and moving.

### Task 3: Game Mechanics & Win Effect

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Implement Input Handling**
Add event listeners for `keydown` (Spacebar) and `mousedown`/`touchstart`.

- [ ] **Step 2: Implement Counting Logic**
Check if the sheep is currently "countable" (within visible screen bounds) when input is received. Increment score and mark sheep as counted.

- [ ] **Step 3: Create Win Effect (Sparkles)**
Create a simple particle system or a few "✨" 2D sprites that pop up above the sheep when counted.

- [ ] **Step 4: Implement Reset Functionality**
Connect the "Reset" button to clear the score and restart the sheep sequence.

### Task 4: Final Polishing & Verification

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Polish Lighting & Materials**
Adjust Ambient and Directional light to create the "Moonlit" look. Add `MeshStandardMaterial` for better box shading.

- [ ] **Step 2: Add Screen Resize Handling**
Ensure the game scales correctly if the browser window is resized.

- [ ] **Step 3: Manual Verification**
Open the file in a browser, count 5 sheep, reset, and verify everything works as expected.
