# MorphDrive 3D

<p align="center">
  <img src="assets/morphdrive-banner.png" alt="MorphDrive 3D — Interactive gesture-controlled virtual vehicle engineering" width="100%">
</p>

<p align="center">
  <strong>CONTROL · EXPLORE · DISASSEMBLE · MANIPULATE · REASSEMBLE</strong>
</p>

<p align="center">
  An interactive computer vision system for controlling, exploring, disassembling, and manipulating 3D vehicles through real-time hand gestures.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-Active%20Development-0878D1?style=for-the-badge" alt="Active Development">
  <img src="https://img.shields.io/badge/JavaScript-ES6%2B-yellow?style=for-the-badge&logo=javascript" alt="JavaScript">
  <img src="https://img.shields.io/badge/Three.js-3D%20Rendering-black?style=for-the-badge&logo=threedotjs" alt="Three.js">
  <img src="https://img.shields.io/badge/MediaPipe-Computer%20Vision-blue?style=for-the-badge" alt="MediaPipe">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License">
</p>

<p align="center">
  <a href="https://github.com/Faniel-7/morphdrive-3d">GitHub Repository</a> ·
  <a href="https://github.com/Faniel-7">GitHub Profile</a> ·
  <a href="https://www.linkedin.com/in/faniel-negasi/">LinkedIn</a>
</p>

---

## 🚀 About MorphDrive 3D

What if you could explore a vehicle, take it apart, inspect its internal components, and eventually put it back together using nothing but your hands?

**MorphDrive 3D** is an experimental computer vision and interactive 3D visualization project that explores this possibility.

It combines real-time hand tracking, Three.js-powered 3D environments, and gesture-based interaction to create a more natural way of interacting with virtual vehicles.

Instead of treating a 3D model as something you can only rotate and observe, MorphDrive aims to turn it into an interactive environment where users can explore vehicle structures, separate components, manipulate individual parts, and eventually reassemble complete models.

### A small disclaimer about the development hardware 😂

This project is being developed on an HP laptop with a 5th-generation Intel Core i3, 8 GB RAM, and Intel HD Graphics 5500.

Let's just say the laptop and Three.js have had some serious negotiations.

Sometimes rendering a complex 3D vehicle feels like asking a calculator to launch a spaceship. If the frame rate occasionally needs a coffee break, please understand. The laptop is doing its best. 😂

But that's part of the challenge. Building something ambitious with limited hardware makes performance optimization an important part of the project.

**The hardware might be old, but the ambition isn't.**

MorphDrive is still evolving. Some systems are implemented, others are experimental, and several ambitious ideas are waiting for their turn.

This is only the beginning.

---

## 📑 Table of Contents

- [About MorphDrive 3D](#-about-morphdrive-3d)
- [The Story Behind the Project](#-the-story-behind-the-project)
- [Features](#-features)
- [Vehicle Showroom](#-vehicle-showroom)
- [Vehicle Component Exploration](#-vehicle-component-exploration)
- [Technology Stack](#-technology-stack)
- [Project Architecture](#-project-architecture)
- [Getting Started](#-getting-started)
- [Running the Application](#-running-the-application)
- [Development and Testing Environments](#-development-and-testing-environments)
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

The project began with vehicle exploration and component disassembly. As development progressed, it grew into a broader combination of:

- Computer vision and hand landmark detection.
- Real-time gesture interaction experiments.
- 3D anatomical hand visualization.
- Vehicle model exploration.
- Vehicle component and mesh analysis.
- Spatial geometry inspection.
- Experimental cockpit environments.
- Component separation and restoration systems.

The long-term objective is to move beyond conventional 3D vehicle viewing and explore a more intuitive approach to virtual engineering.

---

## ✨ Features

### 1. 🖐️ Real-Time Hand Tracking

MorphDrive uses **MediaPipe Tasks Vision** to detect and track hands through a webcam.

The hand-tracking system works with detected hand landmarks and provides information that can be used to drive virtual hand movement and interaction.

Current implementation and development include:

- Webcam-based hand detection.
- MediaPipe hand landmark detection.
- 21 landmarks per detected hand.
- Left and right hand classification.
- Hand position and orientation estimation.
- Landmark visualization.
- Dedicated hand-tracking test environment.
- Integration with the Three.js environment.

Further work is being done to improve:

- Simultaneous two-hand tracking.
- Left/right identity consistency.
- Hand orientation and inclination.
- Tracking stability.
- Landmark-to-3D coordinate mapping.
- Responsiveness and processing performance.

### 2. 🔷 Holographic 3D Hand Visualization

MorphDrive goes beyond displaying tracking points.

It includes a rigged 3D anatomical hand model designed to represent detected hands as virtual structures.

The hand visualization system includes:

- GLB-based rigged hand model.
- Anatomical skeletal structure.
- Finger and joint bone mapping.
- 21-landmark hand tracking integration.
- Three.js-based 3D rendering.
- Holographic polygon-style visualization.
- Hand positioning and orientation experiments.

The project uses a blue holographic visual style to make the virtual hand feel like an interactive engineering interface rather than a conventional tracking demonstration.

The long-term goal is to make virtual hands behave as natural extensions of the user's real hands.

### 3. 🚗 Interactive 3D Vehicle Showroom

MorphDrive includes a multi-category vehicle showroom powered by Three.js.

The showroom provides a central environment for selecting and exploring different 3D vehicle models.

Current capabilities include:

- Category-based vehicle selection.
- GLB model loading.
- Interactive 3D vehicle viewing.
- Vehicle management.
- Camera navigation.
- Vehicle-specific configuration.
- Vehicle appearance customization.
- Wireframe visualization.
- Model inspection tools.
- Experimental component interaction.

The catalog contains vehicles from multiple engineering categories.

| Category | Vehicle models |
|---|---|
| Cars | Sedan, Lamborghini Urus Performante, Ford F-150 Raptor, Lamborghini Centenario, Polestar 3, Skoda Elroq |
| Motorcycles | BMW S1000 RR, Honda CBR650R, Kawasaki Ninja H2, Sports Bike |
| Aircraft | Airbus A320, Boeing 787, Sukhoi Su-57 |
| Helicopters | AH-64E Apache Guardian, Realistic Helicopter |
| Trucks | MAN TGX |

The catalog is designed to grow as additional models and component configurations are introduced.

### 4. ⚙️ Vehicle Component Analysis and Disassembly

One of the central parts of MorphDrive is its vehicle component system.

A vehicle model is not simply one object. It can contain many meshes, materials, groups, and nested components.

MorphDrive explores how these structures can be identified, inspected, and manipulated.

Current development includes:

- Vehicle mesh inspection.
- Component hierarchy analysis.
- Named component identification.
- Mesh and material counting.
- Geometry inspection.
- Component spatial-position analysis.
- Vehicle-specific explosion configurations.
- Component separation experiments.
- Original-position preservation.
- Component restoration.
- Vehicle-specific configuration management.

The project also contains diagnostic and research utilities for examining vehicle models and identifying potential component structures.

Different models have different levels of organization. Some contain meaningful named components, while others contain merged or poorly named meshes.

Consequently, the explosion system requires model-specific analysis and configuration.

**Important:** Component separation is not equally complete across all vehicle models. Some configurations are experimental, and universal component detection and reliable reassembly remain development goals.

### 5. 🏎️ Vehicle-Specific Animation Experiments

MorphDrive also includes a separate Polestar 3 experimental environment.

This environment is used to investigate model-specific animation and component interaction.

Development experiments include:

- Loading the vehicle model.
- Inspecting available animation clips.
- Testing vehicle component anchors.
- Door animation experiments.
- Boot animation experiments.
- Restoring the original vehicle arrangement.

This is a separate testing environment rather than a complete feature integrated into every showroom vehicle.

### 6. 🛩️ Cockpit Exploration and Geometry Inspection

Vehicle exploration is not limited to external vehicle components.

MorphDrive also includes experimental cockpit-related development.

This area investigates how users could explore internal vehicle environments and understand their spatial structures.

Development work includes:

- Cockpit geometry inspection.
- World-space bounding-box analysis.
- Candidate cockpit component identification.
- Camera positioning experiments.
- Driving-view and front-seat positioning experiments.
- Cockpit inspection reports.
- Vehicle-specific geometry diagnostics.

These experiments provide a foundation for more advanced internal vehicle exploration.

### 7. 🧰 Development and Diagnostic Utilities

MorphDrive includes supporting utilities for examining and understanding complex 3D vehicle models.

These tools help identify problems that are difficult to see through the rendered model alone.

Examples include:

- Component report generation.
- Vehicle model inventory.
- Spatial geometry reports.
- Cockpit geometry inspection.
- Model hierarchy analysis.
- Vehicle-specific research reports.
- Python-based model analysis utilities.

Reports are organized under `docs/reports/` into component reports, diagnostics, and research.

These utilities are important because reliable component interaction depends on understanding the structure of the underlying 3D models.

---

## 🚘 Vehicle Showroom

MorphDrive is designed around multiple vehicle categories rather than a single vehicle model.

The current catalog includes:

- 🚗 Cars.
- 🏍️ Motorcycles.
- ✈️ Aircraft.
- 🚁 Helicopters.
- 🚛 Trucks.

Each model may require its own component configuration, geometry inspection, and interaction logic.

The long-term goal is to develop a reusable architecture that supports different mechanical structures without relying on a single fixed vehicle hierarchy.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| JavaScript (ES6+) | Main application logic |
| Three.js | 3D rendering and interaction |
| MediaPipe Tasks Vision | Real-time hand landmark detection |
| HTML5 | Application structure |
| CSS3 | Interface styling |
| Vite | Frontend development and build tooling |
| Python | Supporting model-analysis utilities |
| GLB / glTF | 3D vehicle and hand assets |
| Git | Version control |
| GitHub | Collaboration and project hosting |

The main browser application is built with JavaScript, Three.js, and MediaPipe. Python utilities support development and model analysis rather than serving as a required backend for the main application.

---

## 🏗️ Project Architecture

MorphDrive is organized into separate modules to keep the application maintainable as it grows.

The main frontend entry point coordinates the vehicle manager, hand controller, showroom, and vehicle catalog.

The project also separates vehicle-specific systems such as component explosion, scanning, and cockpit experimentation.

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
│   │       └── hand/
│   │
│   ├── scripts/
│   │   └── python/
│   │
│   ├── src/
│   │   ├── showroom/
│   │   │   ├── showroom.js
│   │   │   ├── showroom.css
│   │   │   └── vehicle-catalog.js
│   │   │
│   │   ├── vehicle-explosion/
│   │   │   ├── explosion-config.js
│   │   │   └── explosion-manager.js
│   │   │
│   │   ├── cockpit-mode/
│   │   │
│   │   ├── main.js
│   │   ├── style.css
│   │   └── vehicle-manager.js
│   │
│   ├── index.html
│   ├── hand-preview.html
│   ├── hand-test.html
│   ├── polestar-test.html
│   ├── package.json
│   └── package-lock.json
│
├── LICENSE
├── .gitignore
└── README.md
```

*This is a simplified architectural overview. Individual modules contain additional files, configurations, model assets, and testing utilities. The repository structure may evolve during development.*

---

## ⚡ Getting Started

### Prerequisites

Before running MorphDrive, make sure you have:

- Node.js.
- npm.
- Git.
- A modern browser with WebGL support.
- A webcam for hand tracking.

A dedicated GPU is not mandatory for the prototype, although performance depends on CPU, graphics hardware, available memory, and model complexity.

### 1. Clone the Repository

```bash
git clone https://github.com/Faniel-7/morphdrive-3d.git
```

### 2. Enter the Project Directory

```bash
cd morphdrive-3d/frontend
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Development Server

```bash
npm run dev
```

### 5. Open MorphDrive

Open the local address printed in your terminal.

Vite commonly uses:

```text
http://localhost:5173/
```

Allow webcam access when the browser requests permission.

For webcam functionality, use localhost or a secure HTTPS connection.

### Production Build

To generate the production build:

```bash
npm run build
```

Vite generates the production files in the configured output directory.

---

## 🧪 Development and Testing Environments

MorphDrive contains separate pages for testing individual systems.

| Page | URL | Purpose |
|---|---|---|
| Main application | `/` | Main showroom and vehicle environment |
| Hand preview | `/hand-preview.html` | 3D anatomical hand visualization |
| Hand tracking test | `/hand-test.html` | Webcam and landmark detection experiments |
| Polestar test | `/polestar-test.html` | Vehicle animation and component experiments |

These environments help develop and test individual systems without requiring every experimental feature to be integrated into the main showroom.

---

## 🖐️ How It Works

At a high level, MorphDrive combines computer vision, movement interpretation, and real-time 3D rendering.

### 1. Computer Vision

The webcam captures the user's hand movements.

MediaPipe detects hand landmarks and provides information about the position and structure of the detected hands.

### 2. Landmark Processing

The application processes detected landmarks and uses them to estimate hand position and orientation.

This information can be mapped to the virtual hand representation and experimental interaction systems.

### 3. 3D Hand Representation

The detected hand information is connected to the rigged 3D hand model.

The virtual hand is rendered inside the Three.js environment.

### 4. Vehicle Interaction

The vehicle environment loads and manages 3D models.

Vehicle-specific configurations and component systems provide the foundation for separation, inspection, and restoration.

The long-term interaction pipeline is:

```text
       Real Hand Movement
               |
               v
          Webcam Input
               |
               v
       MediaPipe Detection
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
       Vehicle / Component
          Manipulation
```

Some stages are already implemented, while others remain under development.

---

## 🗺️ Roadmap

MorphDrive is an evolving project. This roadmap describes the intended direction of development rather than claiming every capability is already available.

### Phase 1 — Foundation

- [x] Three.js application foundation.
- [x] Vehicle model loading.
- [x] Multi-category vehicle showroom.
- [x] MediaPipe hand landmark detection.
- [x] 3D rigged anatomical hand model.
- [x] Initial holographic hand visualization.
- [x] Dedicated hand testing environments.
- [x] Vehicle inspection utilities.
- [x] Vehicle component analysis.
- [x] Vehicle-specific explosion configuration experiments.
- [x] Cockpit geometry inspection experiments.
- [x] Separate vehicle animation testing environment.

### Phase 2 — Better Hand Interaction

- [ ] More reliable simultaneous two-hand tracking.
- [ ] Better left/right hand identity consistency.
- [ ] Improved hand orientation and inclination.
- [ ] Reduced tracking jitter.
- [ ] Better responsiveness.
- [ ] More reliable gesture recognition.
- [ ] Gesture-based object selection.
- [ ] More accurate hand-to-object interaction.

### Phase 3 — Advanced Vehicle Interaction

- [ ] Improved component separation across vehicle models.
- [ ] More reliable individual component identification.
- [ ] Independent component selection.
- [ ] Independent component movement.
- [ ] Independent component rotation.
- [ ] Gesture-controlled component manipulation.
- [ ] More reliable vehicle reassembly.
- [ ] Better component hierarchy handling.
- [ ] Improved support for complex mechanical assemblies.

### Phase 4 — Virtual Engineering Experiments

- [ ] Interactive mechanical assembly.
- [ ] Component alignment and fitting assistance.
- [ ] Collision detection between components.
- [ ] More advanced spatial manipulation.
- [ ] Experimental assembly validation.
- [ ] Interactive mechanical system exploration.
- [ ] Physics-based interaction experiments.

### Phase 5 — Performance and Expansion

- [ ] Additional vehicle models.
- [ ] Better model loading and memory management.
- [ ] Optimized 3D rendering.
- [ ] Efficient computer vision processing.
- [ ] Improved performance on computers without dedicated GPUs.
- [ ] More comprehensive documentation.
- [ ] Expanded testing and validation.

---

## 🤖 Beyond Vehicles: The Future of Virtual Engineering

### From Exploring Vehicles to Designing New Machines

This is where the idea becomes much bigger.

Imagine designing a new vehicle, aircraft, robot, or mechanical device inside a virtual environment before building it in the real world.

Instead of immediately manufacturing a physical prototype, an engineer could first explore the design in an interactive 3D environment.

Think about the holographic engineering interfaces seen in science-fiction movies such as Iron Man.

A user could:

1. Load or create a 3D mechanical design.
2. Explore its structure in a virtual environment.
3. Separate it into individual components.
4. Move, rotate, and reposition parts using natural hand gestures.
5. Experiment with alternative configurations.
6. Inspect how different components fit together.
7. Detect potential collisions and mechanical interference.
8. Reassemble the virtual design.
9. Use engineering simulation tools to investigate the design before physical prototyping.

### Is this actually possible?

Yes. Many parts of this vision are technically achievable using existing technologies.

| Capability | Feasibility |
|---|---|
| Holographic-style 3D interface on a display | Achievable |
| Gesture-controlled component manipulation | Achievable |
| Virtual mechanical assembly | Achievable |
| Collision and interference detection | Achievable |
| Mechanical movement simulation | Achievable with suitable physics models |
| Structural stress analysis | Achievable with specialized simulation software |
| Engineering design validation | Requires accurate models, data, and testing |
| Movie-style free-floating holograms | Limited by current display technology |

This direction connects to several established engineering fields:

- **Virtual Prototyping:** Testing a design digitally before manufacturing.
- **Digital Twins:** Virtual representations of physical systems.
- **Computer-Aided Design (CAD):** Creating and modifying engineering models.
- **Engineering Simulation:** Studying mechanical behavior computationally.
- **Human-Computer Interaction:** Creating more natural ways to control complex systems.
- **Robotics:** Connecting human movements with virtual and physical machines.

However, a model looking correctly assembled in 3D does not prove that the real machine will work.

Real engineering validation requires accurate dimensions, material properties, tolerances, physical constraints, structural analysis, and often physical testing.

A complete engineering environment would require specialized tools and considerably more development.

**This is a long-term vision for MorphDrive, not a feature currently implemented.**

The ambition is to gradually move from simply viewing 3D vehicles toward interacting with, modifying, and experimenting with virtual engineering designs.

---

## 🎓 Who Can Benefit from MorphDrive?

MorphDrive is being developed with potential applications across several technical and educational fields.

| Field | Potential application |
|---|---|
| Mechanical Engineering | Understanding mechanical structures, assemblies, and component relationships |
| Automotive Engineering | Exploring vehicle components and mechanical configurations |
| Aviation and Aerospace | Visualizing aircraft structures and internal components |
| Robotics | Understanding mechanical structures and natural human-machine interaction |
| Computer Science | Computer vision, gesture recognition, and 3D interaction |
| Engineering Education | Interactive demonstrations of complex mechanical systems |
| Industrial Design | Exploring 3D structures and virtual prototypes |
| STEM Education | Making complex technical concepts more interactive and visual |

The project is not currently a certified engineering simulation or professional training platform. These are potential applications and directions for further development.

---

## ⚠️ Known Limitations

MorphDrive is an experimental project, and several challenges remain:

- Hand tracking can be affected by lighting, camera quality, and hand positioning.
- Simultaneous two-hand tracking and hand identity consistency need improvement.
- Hand orientation may not always match the real hand perfectly.
- Different vehicle models have different internal mesh hierarchies.
- Some models contain merged or poorly named components.
- Component separation is not equally developed for every vehicle.
- Reassembly and independent manipulation are not yet standardized across all models.
- Large 3D models can affect loading times and frame rates.
- Performance depends on the available CPU, GPU, and memory.
- Some development environments are experimental.

These limitations define important areas for continued development.

---

## ⚡ Hardware and Performance

MorphDrive combines real-time computer vision with 3D rendering, so performance optimization is an important part of the project.

The project is being developed on relatively limited hardware:

- HP laptop.
- Intel Core i3, 5th generation.
- 8 GB RAM.
- Intel HD Graphics 5500.
- Ubuntu 24.04.

Let's be honest: this laptop was probably not designed with real-time computer vision and complex 3D vehicle rendering in mind.

But it is doing its best. 😂

Developing under these constraints encourages careful attention to:

- Lightweight rendering.
- Efficient model loading.
- Memory management.
- Reduced unnecessary calculations.
- Computer vision optimization.
- Performance-conscious architecture.

The goal is not only to make MorphDrive work on powerful computers, but also to explore ways of making the experience accessible on more modest hardware.

If your PC is better than mine, congratulations. You've already got a head start!

---

## 🤝 Contributing

MorphDrive is an evolving open-source project, and contributions are welcome.

Whether you are interested in computer vision, 3D development, mechanical engineering, aviation, robotics, or interactive technologies, there are many ways to contribute.

Possible contribution areas include:

- Improving hand tracking and gesture recognition.
- Improving simultaneous two-hand interaction.
- Developing better 3D interaction systems.
- Improving vehicle component identification.
- Creating vehicle-specific component configurations.
- Improving component separation and reassembly.
- Adding and testing 3D vehicle models.
- Optimizing rendering and performance.
- Improving the user interface.
- Testing different vehicle models.
- Improving documentation.
- Suggesting new engineering applications.

### How to Contribute

1. Fork the repository.
2. Create a new branch for your changes.
3. Implement your improvements.
4. Test your changes.
5. Commit your work with a clear commit message.
6. Open a Pull Request explaining your contribution.

You can also open an issue to report bugs, suggest improvements, or discuss new ideas.

This project is still growing, and constructive feedback is always appreciated.

I hope your PC is doing better than mine. Development might be considerably less dramatic that way. 😂

Every contribution, whether large or small, can help make MorphDrive better.

---

## 👨‍💻 About the Developer

**Developed by Faniel Negasi**

I'm a Computer Science student at Mekelle University interested in:

- Computer Vision.
- Artificial Intelligence.
- 3D Development.
- Robotics.
- Embedded Systems.
- Interactive Engineering Technologies.

MorphDrive is an opportunity to bring several of these interests together in one practical project.

My goal is not simply to create another 3D vehicle viewer, but to experiment with more natural ways for people to interact with complex virtual systems.

I'm particularly interested in the intersection of software engineering and real-world applications, especially in automotive, mechanical, aviation, aerospace, and robotics-related fields.

- GitHub: [Faniel-7](https://github.com/Faniel-7)
- LinkedIn: [Faniel Negasi](https://www.linkedin.com/in/faniel-negasi/)

---

## 📜 License

MorphDrive 3D is released under the **MIT License**.

You are free to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software, subject to the conditions of the MIT License.

See the [LICENSE](LICENSE) file for the complete license text.

---

<p align="center">
  <strong>Built with curiosity, code, and a laptop that refuses to retire.</strong>
</p>

<p align="center">
  <em>MorphDrive 3D — This is only the beginning. Let's build something bigger.</em>
</p>