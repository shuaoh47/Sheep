# 3D Sheep Counting Game Design Specification

**Date:** 2026-05-31
**Topic:** 3D Sheep Counting Game
**Theme:** Moonlit Night

## 1. Overview
A simple, single-file 3D web game where the player counts sheep walking across a moonlit night scene. The goal is to count 10 sheep accurately using the spacebar or mouse clicks.

## 2. Aesthetic & Visuals
- **Scene:** A full-screen 3D environment with a dark blue gradient sky.
- **Moon:** A large, bright centered moon in the sky.
- **Stars:** Approximately 200 sparkling white dots scattered across the upper sky.
- **Ground:** A simple dark-colored platform for the sheep to walk on.
- **Sheep:** A minimalist 3D model constructed from boxes:
    - **Body:** White box.
    - **Head:** Smaller gray/off-white box.
    - **Legs:** Four thin boxes.
- **Win Effect:** A "✨" sparkle particle effect appears briefly above the sheep when successfully counted.
- **UI:** 
    - A counter in the top-left (e.g., "Count: 0").
    - Instruction text at the bottom ("PRESS SPACE OR CLICK TO COUNT").
    - A "Reset" button to clear the score.

## 3. Game Mechanics
- **Spawning:** Sheep spawn one at a time on the far left (off-screen) indefinitely.
- **Movement:** Each sheep walks at a constant speed toward the right.
- **Counting:** 
    - The player must press `SPACE` or `CLICK` while the sheep is on screen.
    - Each sheep can only be counted once.
- **Game Flow:**
    - The game continues indefinitely until the user chooses to reset or close the tab.
    - A "Reset" button is available on screen to restart the counter and sheep sequence.

## 4. Technical Architecture
- **Single File:** Everything (HTML, CSS, JS) contained in `index.html`.
- **Three.js:** Loaded via CDN.
- **Core Components:**
    - **Initialization:** Set up Renderer, Scene, Perspective Camera, and Moonlit lighting (Ambient + Directional).
    - **Sheep Object:** Manages the group of meshes representing the sheep and its horizontal movement.
    - **Game State:** Tracks `score`, `isCurrentSheepCounted`, and handles spawning of new sheep as soon as the previous one leaves the screen.
    - **Animation Loop:** Updates sheep position, handles simple walking bobbing/leg animation, and renders the scene.
    - **Reset Logic:** A function to reset the `score` and reposition the sheep.

## 5. Testing & Validation
- **Input Check:** Verify spacebar and clicks correctly increment the score.
- **Boundary Check:** Ensure sheep spawn and despawn correctly in an infinite loop.
- **Reset Check:** Ensure the "Reset" button correctly clears the score and restarts the game state.
