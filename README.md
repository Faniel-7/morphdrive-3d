# MorphDrive 3D

<p align="center">
  <img src="assets/morphdrive-banner.png" alt="MorphDrive 3D — Interactive gesture-controlled virtual vehicle engineering" width="100%">
</p>

<p align="center">
  <strong>An interactive computer vision system for exploring, controlling, disassembling, manipulating, and reassembling 3D vehicles using natural hand gestures.</strong>
</p>

<p align="center">
  <a href="https://github.com/Faniel-7/morphdrive-3d">Repository</a> •
  <a href="#features">Features</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#roadmap">Roadmap</a> •
  <a href="#contributing">Contributing</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-Active%20Development-0878D1" alt="Active Development">
  <img src="https://img.shields.io/badge/JavaScript-ES6%2B-yellow" alt="JavaScript">
  <img src="https://img.shields.io/badge/Three.js-3D%20Rendering-black" alt="Three.js">
  <img src="https://img.shields.io/badge/MediaPipe-Computer%20Vision-blue" alt="MediaPipe">
  <img src="https://img.shields.io/badge/Platform-Web-brightgreen" alt="Web">
</p>

---

## 🚀 About MorphDrive 3D

What if you could explore a vehicle, take it apart, inspect its components, and put it back together without touching a mouse or keyboard?

**MorphDrive 3D** is an experimental computer vision and interactive 3D visualization project that explores this possibility.

The project combines real-time hand tracking, Three.js-powered 3D environments, and gesture-based interaction to create a more natural way of interacting with virtual vehicles.

Rather than treating a 3D model as something you can only rotate and observe, MorphDrive aims to make it an interactive environment where users can explore vehicle structures, separate components, manipulate individual parts, and eventually reassemble complete models using natural hand movements.

The project is currently in its prototype stage, with several systems already implemented and others actively being developed.

### The idea

- 👋 Use natural hand movements to interact with a virtual environment.
- 🚗 Explore different 3D vehicles.
- 🔧 Separate vehicles into their components.
- 🔍 Inspect mechanical structures and assemblies.
- 🧩 Manipulate individual components in 3D space.
- 🔄 Reassemble vehicles through interactive controls.

The long-term goal is to move beyond conventional 3D vehicle viewing and explore a more intuitive approach to virtual engineering.

---

## 📑 Table of Contents

- [About MorphDrive 3D](#-about-morphdrive-3d)
- [The Story Behind the Project](#-the-story-behind-the-project)
- [Features](#-features)
- [Supported Vehicle Categories](#-supported-vehicle-categories)
- [Technology Stack](#-technology-stack)
- [Project Architecture](#-project-architecture)
- [Getting Started](#-getting-started)
- [Running the Application](#-running-the-application)
- [Development and Testing Pages](#-development-and-testing-pages)
- [How It Works](#-how-it-works)
- [Roadmap](#-roadmap)
- [Beyond Vehicles: The Future of Virtual Engineering](#-beyond-vehicles-the-future-of-virtual-engineering)
- [Known Limitations](#-known-limitations)
- [Hardware and Performance](#-hardware-and-performance)
- [Contributing](#-contributing)
- [About the Developer](#-about-the-developer)
- [License](#-license)

---

## 📖 The Story Behind the Project

The idea behind MorphDrive comes from a simple question:

**Can we make interacting with complex 3D mechanical systems feel more natural?**

Traditional 3D applications commonly depend on a mouse, keyboard, or specialized controllers. These tools are useful, but they are not the only possible way to interact with virtual objects.

MorphDrive explores an alternative: using computer vision to understand human hand movements and connect them to a 3D environment.

The project started with vehicle exploration and component disassembly. As development progressed, it grew into a broader combination of:

- Computer vision.
- Hand landmark detection.
- 3D anatomical hand visualization.
- Real-time 3D rendering.
- Vehicle model analysis.
- Component hierarchy exploration.
- Experimental vehicle disassembly and reassembly.

This is still an evolving project. Some systems are more mature than others, and the complete gesture-controlled engineering experience is a long-term goal.

---

## ✨ Features

### 1. Real-Time Hand Tracking

MorphDrive uses **MediaPipe Tasks Vision** to detect and track hands through a webcam.

Current implementation includes:

- Webcam-based hand detection.
- MediaPipe hand landmark detection.
- 21 landmarks per detected hand.
- Left and right hand identification.
- Hand position and orientation information.
- Camera preview with hand landmark visualization.
- Integration with the Three.js environment.

**Development status:** Implemented, with ongoing improvements to tracking stability, hand identity consistency, orientation, and simultaneous two-hand detection.

### 2. 3D Anatomical Hand Visualization

The project includes a rigged 3D hand model that connects detected hand landmarks to a virtual anatomical hand.

Current implementation includes:

- GLB-based rigged hand model.
- Skeletal hand structure.
- Finger-bone mapping.
- Three.js-based hand rendering.
- Holographic-style polygon visualization.
- Hand movement and orientation mapping.

The goal is to make the virtual hand feel like a natural extension of the user's real hand.

### 3. Interactive 3D Vehicle Showroom

MorphDrive includes a multi-category vehicle showroom powered by Three.js.

The current catalog contains 16 vehicle models:

| Category | Models |
|---|---|
| Cars | Sedan, Lamborghini Urus Performante, Ford F-150 Raptor, Lamborghini Centenario, Polestar 3, Skoda Elroq |
| Motorcycles | BMW S1000 RR, Honda CBR650R, Kawasaki Ninja H2, Sports Bike |
| Aircraft | Airbus A320, Boeing 787, Sukhoi Su-57 |
| Helicopters | AH-64E Apache Guardian, Realistic Helicopter |
| Trucks | MAN TGX |

Current showroom capabilities include:

- Category-based vehicle selection.
- GLB model loading.
- Interactive 3D vehicle viewing.
- Vehicle appearance customization.
- Wireframe visualization.
- Vehicle inspection and management tools.
- Application help panel and controls guide.

The amount of component-level interaction available depends on the structure and organization of each vehicle model.

### 4. Vehicle Component Analysis and Disassembly

One of the central parts of MorphDrive is its experimental vehicle component system.

The system is being developed to understand vehicle model hierarchies and separate meaningful mechanical assemblies.

Current development includes:

- Vehicle-specific explosion configurations.
- Component hierarchy inspection.
- Named component and assembly identification.
- Renderable mesh analysis.
- Component position preservation.
- Experimental component separation.
- Restoration of original component positions.
- A specialized explosion workflow for the Sedan.
- Hierarchy-based component configuration for the Kawasaki Ninja H2.

Not every vehicle currently has a complete or verified component configuration.

**Important:** Full independent gesture-controlled component selection, rotation, and manipulation are still development goals rather than finished features.

### 5. Experimental Polestar 3 Environment

A separate Polestar 3 development page is available for experimenting with a model containing named component anchors and animation clips.

The environment explores:

- Opening and closing vehicle doors.
- Opening and closing the boot.
- Playing available animation clips.
- Testing component-anchor movement.
- Restoring the original vehicle arrangement.

This page is a separate testing environment, not a fully integrated feature of the main showroom.

---

## 🚘 Supported Vehicle Categories

MorphDrive is designed around a flexible vehicle catalog rather than a single vehicle.

The current models span:

- 🚗 Cars
- 🏍️ Motorcycles
- ✈️ Aircraft
- 🚁 Helicopters
- 🚛 Trucks

More vehicle types and models can be added as development continues.

The long-term intention is to make the component interaction system adaptable to different mechanical structures instead of relying on one fixed vehicle hierarchy.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| JavaScript | Main application logic |
| Three.js | 3D rendering and interaction |
| MediaPipe Tasks Vision | Real-time hand tracking |
| HTML5 | Application structure |
| CSS3 | Interface styling |
| Vite | Frontend development server |
| Python | Supporting computer vision and model utilities |
| GLB / glTF | 3D model and rigged hand assets |
| Git and GitHub | Version control and collaboration |

---

## 🏗️ Project Architecture

MorphDrive is organized into separate areas to make the project easier to maintain and expand.

```text
morphdrive-3d/
│
├── assets/
│   └── morphdrive-banner.png
│
├── docs/
│   └── reports/
│       ├── component-reports/
│       ├── diagnostics/
│       └── research/
│
├── frontend/
│   ├── public/
│   │   └── models/
│   │       ├── cars/
│   │       ├── motorcycles/
│   │       ├── aircraft/
│   │       ├── helicopters/
│   │       └── hand/
│   │
│   ├── scripts/
│   │   └── python/
│   │
│   ├── src/
│   │   ├── hand-tracking/
│   │   ├── showroom/
│   │   ├── vehicle/
│   │   ├── vehicle-explosion/
│   │   ├── vehicle-scanning/
│   │   ├── cockpit-mode/
│   │   ├── testing/
│   │   ├── main.js
│   │   └── style.css
│   │
│   ├── index.html
│   ├── hand-preview.html
│   ├── hand-test.html
│   ├── polestar-test.html
│   ├── package.json
│   └── package-lock.json
│
├── backend/
├── tests/
├── .gitignore
└── README.md
```

*This is a simplified architectural overview. Some directories contain additional modules, utilities, model assets, and configuration files. The project structure may evolve as development continues.*

---

## 💻 Getting Started

### Requirements

Before running MorphDrive, make sure you have:

- Node.js.
- npm.
- Git.
- A modern browser with WebGL support.
- A webcam for hand tracking.

A dedicated GPU is not mandatory for the prototype, although performance depends on your CPU, graphics hardware, model complexity, and available memory.

### 1. Clone the repository

```bash
git clone https://github.com/Faniel-7/morphdrive-3d.git
```

### 2. Enter the project directory

```bash
cd morphdrive-3d
```

### 3. Enter the frontend directory

```bash
cd frontend
```

### 4. Install dependencies

```bash
npm install
```

---

## ▶️ Running the Application

Start the Vite development server:

```bash
npm run dev
```

Open the local address displayed in your terminal.

Usually, Vite provides:

```text
http://localhost:5173/
```

Allow webcam access when your browser requests permission.

### Production Build

To create a production build:

```bash
npm run build
```

Vite will generate the production files in the configured build output directory.

---

## 🧪 Development and Testing Pages

MorphDrive includes separate pages for testing specific systems.

| Page | URL | Purpose |
|---|---|---|
| Main Application | `/` | Main showroom and vehicle environment |
| Hand Preview | `/hand-preview.html` | 3D anatomical hand visualization |
| Hand Tracking Test | `/hand-test.html` | Webcam and hand landmark testing |
| Polestar Test | `/polestar-test.html` | Experimental vehicle animation and component testing |

Start the development server before opening these pages.

These environments help develop and test individual systems without requiring every experimental feature to be integrated into the main application.

---

## 🖐️ How It Works

At a high level, MorphDrive combines three main systems:

### 1. Computer Vision

The webcam captures the user's hand movements.

MediaPipe detects hand landmarks and provides information about the hand's position and structure.

### 2. Movement Interpretation

The application processes the detected landmarks and uses them to drive the virtual hand representation and experimental interaction systems.

### 3. 3D Environment

Three.js renders the virtual environment, vehicle models, hand representation, and component systems.

The long-term objective is to connect these systems into a complete interaction loop:

```text
Real Hand Movement
        |
        v
Webcam Input
        |
        v
MediaPipe Hand Detection
        |
        v
Landmark Processing
        |
        v
Gesture Recognition
        |
        v
3D Interaction System
        |
        v
Vehicle / Component Manipulation
```

Some stages of this pipeline are implemented, while others remain under development.

---

## 🗺️ Roadmap

MorphDrive is a work in progress. The roadmap describes where development is heading, not a claim that every feature is already available.

### Phase 1 — Foundation

- [x] Three.js-based application foundation.
- [x] Multi-vehicle showroom.
- [x] GLB vehicle loading.
- [x] MediaPipe hand landmark detection.
- [x] Rigged 3D anatomical hand model.
- [x] Initial hand visualization.
- [x] Separate hand testing environments.
- [x] Vehicle inspection and analysis utilities.
- [x] Experimental vehicle component explosion system.

### Phase 2 — Better Hand Interaction

- [ ] More reliable simultaneous two-hand tracking.
- [ ] Improved left/right hand identity consistency.
- [ ] More accurate hand orientation.
- [ ] Smoother movement and reduced tracking jitter.
- [ ] More reliable gesture recognition.
- [ ] Gesture-based object selection.
- [ ] Better hand-to-object interaction.

### Phase 3 — Advanced Vehicle Interaction

- [ ] More reliable component separation across vehicle models.
- [ ] Individual component selection.
- [ ] Independent component movement.
- [ ] Independent component rotation.
- [ ] Gesture-controlled component manipulation.
- [ ] Interactive vehicle reassembly.
- [ ] Improved component hierarchy handling.
- [ ] Better support for complex vehicle structures.

### Phase 4 — Virtual Engineering Experiments

- [ ] Interactive mechanical assembly.
- [ ] Component alignment and fitting assistance.
- [ ] Collision detection between components.
- [ ] More advanced spatial manipulation.
- [ ] Experimental assembly validation.
- [ ] Interactive mechanical system exploration.

### Phase 5 — Performance and Expansion

- [ ] More vehicle models.
- [ ] Improved model loading.
- [ ] Optimized rendering.
- [ ] Efficient computer vision processing.
- [ ] Lower CPU and memory usage.
- [ ] Better performance on computers without dedicated GPUs.
- [ ] Improved documentation and testing.

---

## 🤖 Beyond Vehicles: The Future of Virtual Engineering

This is where the idea becomes much bigger.

Imagine designing a new vehicle, aircraft, robot, or mechanical device inside a virtual environment before building it in the real world.

Instead of immediately manufacturing a physical prototype, an engineer could first explore the design in an interactive 3D environment.

Think of the holographic engineering interfaces seen in science-fiction movies such as Iron Man.

A user could:

1. Load or create a 3D mechanical design.
2. Separate it into individual components.
3. Move, rotate, and position parts using natural hand gestures.
4. Assemble components in a virtual environment.
5. Inspect how different parts fit together.
6. Identify potential collisions or mechanical interference.
7. Experiment with alternative configurations.
8. Use engineering simulation tools to investigate the design before physical prototyping.

This vision connects to several real engineering fields:

- **Virtual Prototyping:** Testing a design digitally before manufacturing.
- **Digital Twins:** Virtual representations of physical systems.
- **Computer-Aided Design (CAD):** Designing and modifying engineering models.
- **Engineering Simulation:** Studying mechanical behavior using computational models.
- **Human-Computer Interaction:** Making complex systems easier to control and explore.

### Is it actually possible?

Yes, parts of this vision are already achievable using existing technologies.

| Idea | Technical feasibility |
|---|---|
| Holographic-style 3D interfaces | Feasible using conventional displays and 3D rendering |
| Gesture-controlled assembly | Feasible |
| Virtual component placement | Feasible |
| Collision and interference detection | Feasible |
| Mechanical movement simulation | Feasible with appropriate physics models |
| Structural stress analysis | Feasible using specialized engineering simulation tools |
| Real-world design validation | Requires accurate engineering data and physical testing |
| Movie-style free-floating holograms | Still limited by current display technology |

There is an important distinction: a vehicle that looks correctly assembled in a 3D environment is not automatically a vehicle that will work in reality.

Real engineering validation requires accurate dimensions, material properties, tolerances, physics models, and often physical testing.

**This is a long-term research and development direction for MorphDrive, not a currently implemented capability.**

The ambition is to explore how interactive computer vision and 3D environments could eventually become useful tools for mechanical, automotive, aviation, aerospace, and robotics engineering.

---

## ⚠️ Known Limitations

MorphDrive is an evolving prototype, and there are several limitations to be aware of.

- Hand tracking can be affected by lighting, camera quality, and hand positioning.
- Simultaneous two-hand tracking and hand identity consistency still need improvement.
- Some hand movements and orientations may not yet match the real hand perfectly.
- Different vehicle models have different internal mesh hierarchies.
- Not every vehicle has a complete component configuration.
- Vehicle disassembly and reassembly are not yet fully standardized across all models.
- Full gesture-controlled component manipulation is still under development.
- Performance depends on available CPU, GPU, memory, and model complexity.

These limitations are part of the development process and help define the next engineering challenges.

---

## ⚡ Hardware and Performance

MorphDrive combines real-time computer vision with 3D rendering, so performance optimization matters.

The project is being developed with relatively limited hardware resources.

And yes, here's the honest part:

**My development laptop is an HP with a 5th-generation Intel Core i3, 8 GB RAM, and Intel HD Graphics 5500.**

Let's just say the laptop and Three.js have had some serious negotiations. 😂

Sometimes rendering a vehicle feels like asking a calculator to launch a spaceship.

But that's also part of the challenge.

Developing on limited hardware encourages us to think carefully about:

- Lightweight rendering.
- Efficient model loading.
- Memory management.
- Computer vision optimization.
- Reduced unnecessary calculations.
- Performance-conscious application design.

The project is not perfect, and there are still many things to improve. This is only the beginning.

If your computer is better than mine, congratulations — you've already got a head start. 😂

---

## 🤝 Contributing

MorphDrive is an evolving project, and contributions are welcome.

Whether you're interested in computer vision, 3D development, mechanical engineering, aviation, robotics, or user interaction, there are many ways to contribute.

Possible areas include:

- Improving hand tracking and gesture recognition.
- Developing better 3D interaction systems.
- Improving vehicle component detection.
- Creating vehicle-specific component configurations.
- Improving component separation and reassembly.
- Optimizing performance.
- Improving the user interface.
- Testing different vehicle models.
- Improving documentation.
- Suggesting new engineering applications.

### How to contribute

1. Fork the repository.
2. Create a new branch for your changes.
3. Make your improvements.
4. Test your changes.
5. Commit your work with a clear commit message.
6. Open a Pull Request describing what you changed.

If you have an idea, improvement, or suggestion, feel free to open an issue.

Every contribution, whether large or small, can help the project grow.

And please remember: this project is still being built. Constructive feedback and new ideas are always appreciated.

---

## 👨‍💻 About the Developer

**Developed by Faniel-7**

I'm a Computer Science student interested in computer vision, artificial intelligence, 3D environments, embedded systems, and interactive technologies.

MorphDrive is an opportunity to bring several of these interests together in one practical project.

My goal is not just to create another 3D viewer, but to experiment with more natural ways for people to interact with complex virtual systems.

I'm particularly interested in the intersection of software engineering and real-world applications, especially in automotive, mechanical, aviation, aerospace, and robotics-related fields.

- GitHub: [Faniel-7](https://github.com/Faniel-7)

---

## 📜 License

No license has been selected for this project yet.

Until a license is added to the repository, the project should not be assumed to grant permission for unrestricted reuse, modification, or redistribution.

---

<p align="center">
  <strong>MorphDrive 3D</strong>
  <br>
  Exploring a more natural way to interact with the virtual engineering world.
  <br><br>
  <em>This is only the beginning. Let's build something bigger.</em>
</p>