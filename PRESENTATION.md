# Portfolio Presentation Notes
**Assignment**: CS Portfolio Website
**Live site**: https://johnscarrow.github.io/
**GitHub repo**: https://github.com/JohnScarrow/johnscarrow.github.io

---

## Assignment Requirements — Quick Checklist

| Requirement | Status | Notes |
|---|---|---|
| HTML used | ✅ | `index.html` — all page structure |
| CSS used | ✅ | `styles.css` — all styling |
| JavaScript used | ✅ | `script.js` — two features (see below) |
| Responsive design (mobile + desktop) | ✅ | Media queries at 560px & 700px; hamburger menu on mobile |
| Info about you | ✅ | Hero + About sections |
| ~3 projects with images + descriptions + repo links | ✅ | 5 projects: Battleship-ML (live demo + image), Bounty of Juan (screenshot), Wild West Shootout (screenshot), AutoDetect-Wildlife (image pending), Project Insight Hub |
| Projects in public repos | ✅ | All linked to github.com/JohnScarrow |

---

## Presentation Outline (~6 min)
Cover the assignment first, then save the live demo for the end as a bonus.

### 1. Intro (30 sec)
- "This is my portfolio site. It's built with plain HTML, CSS and JavaScript and hosted on GitHub Pages."
- Open the live site. Point at the spinning icon in the browser tab and say you'll explain how it works later.

### 2. Assignment requirements (1 min)
- **About me:** the Hero and About sections.
- **Projects:** five project cards, each with a description, a screenshot where there is one, and a GitHub link.
- **Responsive:** make the browser window narrow while talking:
  - At about 700px the project grid goes from 2 columns to 1.
  - At 560px the nav links turn into a hamburger menu.
- **Hosting:** a repo named `<username>.github.io` gets published automatically. No server or build step.

### 3. How it's built (2 min)
- **Separation of concerns:** `index.html` = structure, `styles.css` = appearance, `script.js` = behavior. The site was split into these three files partway through (see git history).
- **CSS:**
  - Colors are CSS variables in `:root`, so changing one value re-themes the whole site.
  - Flexbox lays out the nav, Grid lays out the projects.
  - `@media` queries handle the responsive layout.
- **JavaScript.** Same pattern everywhere: listen for an event, then change the DOM or toggle a CSS class.
  - **Hamburger:** a `click` listener toggles the `.open` class; CSS does the showing and hiding.
  - **Animated favicon:** an off-page `<canvas>` is redrawn each frame with `requestAnimationFrame`, converted with `toDataURL()`, and set as the tab icon. Wrapped in an IIFE so its variables don't leak.
  - **WarGames easter egg:** click `?`, type `help`, then `global thermonuclear war`. Input is looked up in a JavaScript object, which works like a hash map.

### 4. Bonus: the live demo (2 min)
Say up front that this goes beyond the assignment.
- "Battleship-ML is a C++ game with an AI opponent. I compiled it to WebAssembly with Emscripten, so the same C++ code runs in your browser with no server."
- The AI builds a probability heatmap of where your ships probably are. The desktop version can use the GPU through CUDA.
- **Lazy loading:** the `<iframe>` isn't created until someone clicks, so a normal visit doesn't download the whole game. This ties the bonus back to the assignment's JavaScript.
- Click **Load Live Demo** and let the heatmap run for a few seconds.

### 5. What I learned (30 sec)
- Listed Wild West Shootout as x86 Assembly by mistake; it's actually LC-3, so I fixed it everywhere.
- Removed a skill (AWS) that no project actually uses, because the portfolio should only claim what I can show.
- Loading the demo straight away made the page heavy, so I switched to lazy loading.

### Tips
- **Backup plan:** if the Wi-Fi or demo fails, the screenshot is already on the card. Say "here's what it looks like" and move on.
- **Rehearse the resize:** dragging the window narrow is the quickest proof the site is responsive.
- **Short on time:** cut section 3 down to the JavaScript part.

---

## How the Site is Built — Explain This Clearly

### Three-File Structure
The site is split into three files, one job each:

**`index.html`** — the skeleton
Defines every section using standard HTML elements: `<nav>`, `<section id="hero">`, `<section id="about">`, `<section id="projects">`, `<section id="contact">`, `<footer>`. Links to the other two files in the `<head>`:
```html
<link rel="stylesheet" href="/styles.css" />
<script src="/script.js"></script>
```

**`styles.css`** — the appearance
- CSS variables in `:root` define the color scheme once (`--bg`, `--accent`, `--card-bg`, etc.) — change one value, it updates everywhere
- Flexbox for the nav and hero buttons
- CSS Grid for the 2-column project layout (`grid-template-columns: repeat(2, 1fr)`)
- `@media (max-width: 700px)` switches the grid to 1 column on mobile
- `@media (max-width: 560px)` hides the nav links and shows the hamburger button
- CSS animations: `@keyframes pulse-dot` (the green live indicator), `@keyframes blink` (WarGames cursor)

**`script.js`** — the behavior
Three separate features (good to explain each one):

1. **Hamburger menu** — toggles `.open` class on the nav list and button when clicked. Also closes when any nav link is clicked.

2. **Lazy-load demo** — clicking "Load Live Demo" creates an `<iframe>` on the fly using `document.createElement('iframe')` and injects it into the page. The iframe doesn't exist until you click — this means the Battleship-ML game doesn't start downloading on every page load.

3. **WarGames modal** — clicking the `?` button adds the `.open` class to the modal backdrop (makes it visible via CSS). Typed commands are matched against a lookup object (`wgResponses`) and the response is written to the DOM. The Easter egg closes on Escape key, clicking outside, or the X button.

4. **Animated favicon** — a hidden `<canvas>` (64×64px, never added to the page) is drawn to every frame using `requestAnimationFrame`. Draws: dark background circle, rotating cyan arc (angle increments 0.04 radians per frame), "JS" text. Converted to a PNG data URL with `canvas.toDataURL()` and swapped into the favicon `<link>` tag's `href` each frame. Wrapped in an IIFE so the variables don't pollute global scope.

### How GitHub Pages Serves It
- The repo is named exactly `johnscarrow.github.io` — GitHub's special rule: a repo named `<username>.github.io` is automatically published at that URL
- GitHub reads `index.html` from the `main` branch
- No server, no backend, no build step — purely static files

---

## Technology Audit — Every Tech, Where It's Used

This was verified by reading actual source files. You can answer "where do you use X?" for all of these.

---

### C++17
**Projects**: Battleship-ML, Bounty of Juan
**Where**:
- `battleship-ml/build.sh` line 9: `-std=c++17` compiler flag
- `battleship-ml/src/battleship.cpp`, `MLforAI.cpp`, `Tournament.cpp`
- `Bounty_of_Juan/source/main.cpp` and all `.cpp` files in `source/`
**What to say**: "C++17 is the version of C++ I compiled against. I used it in both Battleship-ML for the game engine and AI, and in Bounty of Juan for the game's object-oriented architecture."

---

### LC-3 Assembly
**Project**: Wild West Shootout: High Noon
**Where**: `projects/school/cs-155/LC-3/WIld-West-Shootout-High_Noon/`
**What to say**: "LC-3 is an educational instruction set architecture used in CS-155. I wrote the entire game in LC-3 assembly — no C runtime, no standard library. Everything is manual: stack frames, register allocation, I/O."

---

### Python
**Project**: AutoDetect-Wildlife (CS-280 Robotics Final)
**Where**:
- `cs-280/RoboticsFinal/train_wildlife.py` — trains the YOLOv11 model
- `cs-280/RoboticsFinal/detect_wildlife.py` — runs inference with ONNX Runtime
- `cs-280/RoboticsFinal/train_rpi.py` — exports and quantizes model for Raspberry Pi
**What to say**: "Python is the main language for ML work. I used it to train the model, run inference, and export a quantized version for the Raspberry Pi."

---

### TypeScript
**Project**: Project Insight Hub
**Where**:
- `Project-Insight-Hub/server/src/index.ts` line 1: `import Fastify from 'fastify'`
- All route files in `server/src/routes/` — `auth.ts`, etc.
- Frontend React components
**What to say**: "TypeScript is JavaScript with types — it catches bugs before the code runs. I used it for both the frontend React app and the Fastify backend in Project Insight Hub."

---

### JavaScript
**Projects**: Battleship-ML (browser), Portfolio site
**Where**:
- `battleship-ml/wargames.js` — Easter egg (WarGames overlay)
- `battleship-ml/fallback_ai.js` — Fallback Battleship game without WASM
- `battleship-ml/tunerWorker.js` — WebWorker that loads the WASM module
- `johnscarrow.github.io/script.js` — hamburger, lazy-load, WarGames modal, animated favicon
**What to say**: "I used plain JavaScript for the browser-side logic — the portfolio site's interactive features, and the Battleship-ML browser UI including the WebWorker that loads the WASM module."

---

### CUDA
**Project**: Battleship-ML
**Where**:
- `battleship-ml/src/mc_cuda.cu` — GPU kernel; line 2: `#include <curand_kernel.h>`
- `battleship-ml/src/mc_cuda.h` — function declarations
- `battleship-ml/src/mc_cuda_link.cpp`, `mc_cuda_host.cpp` — CPU/GPU bridge
**What to say**: "CUDA is NVIDIA's framework for running code on the GPU. In Battleship-ML the Monte Carlo sampler uses a custom CUDA kernel — it launches hundreds of ship placement simulations in parallel on the GPU to build the probability heatmap. It falls back to CPU automatically if no NVIDIA GPU is present."

---

### YOLOv11
**Project**: AutoDetect-Wildlife
**Where**:
- `train_wildlife.py` line 108: `model = YOLO('premadePT/yolo11s.pt')`
- `train_rpi.py` line 62: `model = YOLO('premadePT/yolo11n.pt')` (smaller model for RPi)
- `requirements.txt`: `ultralytics>=8.4.37`
**What to say**: "YOLOv11 is the latest version of the YOLO object detection family from Ultralytics. I used the 's' (small) variant — it's fast enough for 60-80 FPS on a laptop. I trained it on a custom dataset combining Roboflow and LILA.science wildlife images."

---

### OpenCV
**Project**: AutoDetect-Wildlife
**Where**:
- `detect_wildlife.py` line 20: `import cv2`
- Used for frame resizing (`cv2.resize`), color conversion (`cv2.cvtColor`), border padding (`cv2.copyMakeBorder`)
**What to say**: "OpenCV is the standard computer vision library. I used it to preprocess each frame before running it through the model — resizing, color space conversion from BGR to RGB, and letterbox padding to avoid distortion."

---

### ONNX Runtime
**Project**: AutoDetect-Wildlife
**Where**:
- `detect_wildlife.py` line 22: `import onnxruntime as ort`
- Loads `best_int8.onnx` — the quantized model file
- `train_rpi.py`: `from onnxruntime.quantization import quantize_dynamic, QuantType`
**What to say**: "ONNX Runtime is an inference engine that can run models without the original training framework. I exported the trained YOLOv11 model to ONNX format, then quantized it to INT8, so the Raspberry Pi can run inference using ONNX Runtime without needing PyTorch installed."

---

### WebAssembly + Emscripten
**Project**: Battleship-ML
**Where**:
- `build.sh` line 4: `emcc` (Emscripten compiler)
- `build.sh` line 10: `-s WASM=1`
- `src/wasm_exports.cpp` — functions exported to the browser
- `dist/battleship.wasm` — the compiled binary
**What to say**: "WebAssembly is a binary format that runs near-native speed in the browser. Emscripten is the compiler that converts C++ into WebAssembly. I used it to compile the entire C++ Battleship game engine so it can run as the live demo in the browser — no server needed."

---

### React
**Project**: Project Insight Hub
**Where**:
- `package.json`: `"react": "^18.3.1"`, `"react-dom": "^18.3.1"`, `"react-router-dom": "^6.30.1"`
- Frontend component structure with hooks
**What to say**: "React is a JavaScript library for building UIs out of components. I used it for the Project Insight Hub frontend — each view (projects list, task board, user management) is a React component. react-router-dom handles navigation between pages without full page reloads."

---

### Fastify
**Project**: Project Insight Hub
**Where**:
- `server/src/index.ts` line 21: `const server = Fastify({ logger: true })`
- Route files in `server/src/routes/` registered as Fastify plugins
**What to say**: "Fastify is a fast Node.js web framework — similar to Express but with better performance and built-in TypeScript support. It handles all the API routes for the Project Insight Hub backend: authentication, projects, tasks, users."

---

### PostgreSQL
**Project**: Project Insight Hub
**Where**:
- `server/prisma/schema.prisma` line 6: `provider = "postgresql"`
- Schema defines tables: User, Project, Task, Notes, Docs, AuditLogs, RBAC roles
**What to say**: "PostgreSQL is the relational database. All the project data, users, tasks, time logs, and audit records are stored there. The schema is defined in a Prisma schema file which maps TypeScript models to database tables."

---

### GitHub Actions
**Project**: Project Insight Hub
**Where**:
- `.github/workflows/ci-cd.yml`
- Runs on push to main: builds frontend (Vite), builds backend (TypeScript compile + Prisma generate), triggers Vercel/Railway deployments
**What to say**: "GitHub Actions is a CI/CD tool built into GitHub. Every time I push to main on Project Insight Hub, it automatically builds both the frontend and backend and triggers deployment. If the build fails, the deployment doesn't happen."

---

### SFML
**Project**: Bounty of Juan
**Where**:
- `source/main.cpp` line 9: `#include <SFML/Graphics.hpp>`
- Line 15: `sf::RenderWindow window(sf::VideoMode(1000, 800), "Bounty of Juan")`
- All game state classes use SFML for rendering sprites, handling events, playing audio
**What to say**: "SFML is a C++ multimedia library — it handles the window, graphics, keyboard/mouse input, and audio. Every sprite, texture, and animation in Bounty of Juan goes through SFML."

---

### Raspberry Pi / INT8 Quantization
**Project**: AutoDetect-Wildlife
**Where**:
- `train_rpi.py` line 51: `quantize_dynamic(str(int8_path), QuantType.QUInt8)`
- `detect_wildlife.py` line 51: `sess_opts.intra_op_num_threads = 4  # use all 4 RPi5 cores`
**What to say**: "INT8 quantization reduces model weights from 32-bit floats to 8-bit integers — about 4× smaller and roughly 2× faster on ARM CPUs. This was necessary to get the model running on the Raspberry Pi 5, which has no GPU. The tradeoff is a small accuracy drop, which was acceptable for this use case."

---

## ⚠️ Things to Be Careful About

### AWS
**Status**: Removed from the site (`index.html`), `resume.html` and `resume.md` because no project uses AWS. `resume.pdf` still lists AWS (left as is on purpose).

---

## Project Talking Points

### Battleship-ML (Featured — Live Demo)
- Start here, it has the live demo — open it and show the probability heatmap updating in real time
- Key angle: "Same C++ code runs on the desktop with CUDA and in the browser as WebAssembly"
- Four signals: global heatmap (learned from games), ship-placement map, Monte Carlo sampling, tactical bonuses
- CUDA kernel runs hundreds of simulations in parallel on the GPU

### AutoDetect-Wildlife (CS-280)
- 60-80 FPS on a laptop, ~3 FPS on Raspberry Pi with no GPU
- INT8 quantization is the interesting technical detail — explain the size/speed tradeoff
- Two deployment targets from one training pipeline

### Bounty of Juan (CS-151)
- 4-person team project
- Polymorphic `Character` base class — player and all enemy types share the same interface
- Show the screenshot — it looks good

### Wild West Shootout (CS-155)
- Hardest to explain technically but most impressive to non-programmers
- "No C runtime, no standard library — every instruction is hand-written"
- Show the ASCII art screenshot — it's visually memorable
- LC-3 is a teaching ISA, not x86 — be clear about this if asked

### Project Insight Hub
- Rebuilt a non-functional codebase into a working product — good story about debugging and architectural recovery
- Role-based access control: Admin / Editor / Viewer
- Full audit logging of all actions

---

## One-Liner Answers for Common Questions

**"What is WebAssembly?"**
A binary format that runs near-native speed in the browser. Emscripten compiles C++ into it.

**"What is CUDA?"**
NVIDIA's framework for running code on the GPU in parallel. Used for the Monte Carlo sampler in Battleship-ML.

**"What is YOLOv11?"**
A real-time object detection model. You give it a frame, it returns bounding boxes and labels.

**"What is Fastify?"**
A Node.js web framework for building APIs. Similar to Express but faster and TypeScript-first.

**"What is ONNX Runtime?"**
An inference engine that runs ML models without the training framework — lets you deploy to a Raspberry Pi without installing PyTorch.

**"Why LC-3 and not x86?"**
LC-3 is an educational ISA used in CS-155. It has fewer instructions which makes it easier to learn assembly concepts, but you still have to manage everything manually.

**"What does responsive design mean?"**
The site adapts its layout to the screen size. On mobile the project grid switches from 2 columns to 1, and the nav bar becomes a hamburger menu.
