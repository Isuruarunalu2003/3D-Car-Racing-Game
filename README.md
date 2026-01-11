# Neon Racer 3D

![Neon Racer 3D Banner](banner.png)

**Neon Racer 3D** is an adrenaline-pumping endless runner game built using [Three.js](https://threejs.org/). Navigate your Ferrari through a procedurally generated urban landscape, dodge traffic, collect coins, and use nitro boosts to achieve the highest score.

## 🎮 Features

*   **Immersive 3D Graphics:** Built with Three.js, featuring realistic lighting, shadows, and HDRI environment maps.
*   **Endless Gameplay:** Procedurally generated roads, buildings, and obstacles ensure no two runs are the same.
*   **Responsive Controls:** Optimized for both desktop (keyboard) and mobile (touch) devices.
*   **Progression System:** Level up as you score higher, increasing the game speed and difficulty.
*   **Audio:** Integrated sound effects for coin collection and collisions using the Web Audio API.

## 🕹️ Controls

### Desktop
*   **Move Left:** `Left Arrow` or `A`
*   **Move Right:** `Right Arrow` or `D`
*   **Nitro Boost:** `Spacebar` or `Shift`

### Mobile
*   **Steer:** Use the on-screen **Left** and **Right** arrow buttons.
*   **Nitro:** Tap the **Rocket** button.

## 🚀 How to Run

Since this project uses ES Modules and loads external 3D assets (GLTF/GLB), you need to run it through a local web server to avoid CORS errors.

1.  **Clone or Download** the repository.
2.  **Open a terminal** in the project folder.
3.  **Start a local server**:
    *   If you have Python installed: `python -m http.server`
    *   If you have Node.js: `npx http-server`
    *   Or use the **Live Server** extension in VS Code.
4.  Open your browser and navigate to `http://localhost:8000`.

## 💻 Code Overview

The game logic is contained within a single `index.html` file using modular JavaScript. Here is a snippet showing how the game loop handles animation and updates:

```javascript
function animate() {
    requestAnimationFrame(animate); // Continuous game loop

    if (isGameOver) {
        renderer.render(scene, camera);
        return;
    }

    // Calculate speed based on nitro status
    const currentDriveSpeed = baseDriveSpeed * speedMultiplier * (isNitro ? 2.5 : 1.0);
    const deltaZ = currentDriveSpeed;

    // Move scenery (illusion of forward movement)
    roadLines.forEach(line => {
        line.position.z -= deltaZ;
        if (line.position.z < -sceneryRecycleDistance) {
            line.position.z += roadLength * 1.5; // Recycle line
        }
    });

    renderer.render(scene, camera);
}
```

## 🛠️ Technologies Used

*   **HTML5 & CSS3**
*   **JavaScript (ES6+)**
*   **Three.js** (WebGL Library)
*   **GLTFLoader & DRACOLoader** (3D Model Loading)