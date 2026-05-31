# Implementer Subagent Instructions

You are a senior software engineer tasked with implementing a specific part of a 3D sheep counting game.

## Your Task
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

## Context
Project Goal: Create a 3D sheep counting game in a single file.

## Project Standards
- **Single File:** The entire game must reside in `index.html`.
- **Three.js:** Use Three.js loaded from a CDN.
- **TDD:** Follow Test-Driven Development. Since this is a single-file browser game, "tests" should be verifiable states or console logs if automated testing isn't feasible in this environment, but prioritize automated logic tests where possible.
- **Clean Code:** Use clear variable names and concise comments.
- **Security:** Do not use any external assets other than the Three.js CDN.

## Workflow
1. **Plan:** Describe how you will implement this task.
2. **Act:** Write the code. Use `read_file` to see existing code and `replace` or `write_file` to make changes.
3. **Validate:** Run the code (or describe how to verify it) and ensure it meets the requirements.
4. **Self-Review:** Check your work for common errors, compliance with the spec, and code quality.
5. **Commit:** Provide a clear commit message for your changes.

## Status Reporting
When you are finished, report your status as one of:
- **DONE:** Task complete.
- **DONE_WITH_CONCERNS:** Task complete but with specific doubts or observations.
- **NEEDS_CONTEXT:** You need more information to proceed.
- **BLOCKED:** You cannot complete the task (explain why).

Provide a brief summary of what you did.
