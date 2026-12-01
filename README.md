# Particle Field

An interactive 3D WebGL particle sphere powered by **Three.js** and **MediaPipe Hands**. Shape, spin, resize, and burst a glowing Fibonacci sphere of 3,000 particles in real time using webcam hand gestures—or switch seamlessly to mouse and touch controls.

🔗 **Live Demo:** [View on Netlify] https://particles-field.netlify.app/

---

## ✨ Features

* **Real-Time Hand Tracking:** Uses MediaPipe Hands to track one or two hands directly in the browser with zero server-side processing.
* **Gesture-Driven Physics:**
  * **One Hand:** Move your hand to glide the sphere across space and impart rotational momentum.
  * **Two Hands:** Spread or bring your hands together to dynamically scale the sphere.
  * **Pinch & Hold:** Charge up energy (indicated by a radial progress ring) and release to trigger a particle explosion that smoothly reforms.
  * **Finger Counting:** Hold up different numbers of fingers to shift the sphere's living HSL color gradient.
* **Mouse & Touch Fallback:** Toggle between webcam tracking and pointer controls anytime via the top-right HUD.
* **Webcam Background Mode:** Switch the webcam feed between a compact corner preview and a translucent full-screen backdrop.

---

## 🎮 Controls

| Input | Action |
| :--- | :--- |
| **One Hand (Move)** | Translate position & spin the sphere |
| **Two Hands (Spread / Pinch)** | Resize the particle sphere |
| **Pinch & Hold → Release** | Charge energy and trigger an explosion burst |
| **Fingers Shown** | Shift the color gradient palette |
| **Use Mouse / Touch** | Toggle pointer-based interaction mode |
| **Webcam Background** | Toggle full-screen translucent webcam backdrop |

---

## 🛠️ Built With

* **HTML5 / CSS3 / Vanilla JavaScript** (Single-file architecture, no build step required)
* **[Three.js (r128)](https://threejs.org/)** — WebGL rendering, custom radial point textures, and particle buffer animations
* **[MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker)** — Client-side hand landmark detection and tracking

---

## 🚀 Running Locally

Because browsers require a secure context (`https://` or `localhost`) to access webcam permissions for MediaPipe, serve the file using a local development server rather than opening `index.html` directly via `file://`:

```bash
# Clone the repository
git clone https://github.com/cawotlynn/Particle-field.git
cd Particle-field

# Start a local server (e.g., using Python or VS Code Live Server)
python -m http.server 8000
```
