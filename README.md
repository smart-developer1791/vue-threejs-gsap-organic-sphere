# 🔮 Interactive 3D Organic Sphere

[![Vue](https://img.shields.io/badge/Vue-3.4-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white)](https://vuejs.org/)
[![Three.js](https://img.shields.io/badge/Three.js-r162-000000?style=for-the-badge&logo=three.js&logoColor=white)](https://threejs.org/)
[![GSAP](https://img.shields.io/badge/GSAP-3.12-88CE02?style=for-the-badge&logo=greensock&logoColor=white)](https://greensock.com/gsap/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Vite](https://img.shields.io/badge/Vite-5.2-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
![Netlify](https://img.shields.io/badge/Netlify-Ready-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)

An interactive 3D morphing sphere with procedural noise displacement, real-time mouse tracking, and beautiful glassmorphism UI.

## ✨ Features

- 🌀 **Procedural Displacement** — Simplex noise-driven mesh morphing
- 🖱️ **Mouse Interaction** — Smooth sphere rotation following cursor
- 🎨 **Real-time Controls** — Adjust colors, speed, and material properties
- 💎 **Glassmorphism UI** — Modern frosted glass interface design
- 📱 **Responsive** — Touch support for mobile devices
- ⚡ **Performance** — Optimized rendering with FPS counter

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Vue 3 | Reactive UI framework |
| Three.js | 3D graphics rendering |
| GSAP | Smooth animations |
| simplex-noise | Procedural noise generation |
| lil-gui | Debug controls panel |
| Tailwind CSS | Utility-first styling |
| Vite | Fast build tooling |

## 🚀 Quick Start

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

```bash
# Clone repository
git clone https://github.com/smart-developer1791/vue-threejs-gsap-organic-sphere

# Navigate to project
cd vue-threejs-gsap-organic-sphere

# Install dependencies
npm install

# Start development server
npm run dev
```

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## 📁 Project Structure

```text
vue-threejs-gsap-organic-sphere/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   └── ThreeScene.vue    # 3D scene component
│   ├── App.vue               # Main application
│   ├── main.js               # Entry point
│   └── style.css             # Global styles
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── netlify.toml
└── README.md
```

## 🎮 Controls

| Control | Action |
|---------|--------|
| Mouse Move | Rotate sphere |
| Control Panel | Adjust parameters |
| Wireframe Button | Toggle wireframe mode |
| Randomize Button | Generate random colors |

### GUI Parameters

- **Noise Speed** — Animation speed (0.05 - 1.0)
- **Noise Amplitude** — Displacement intensity (0.1 - 1.0)
- **Primary Color** — Main sphere color
- **Secondary Color** — Emissive/accent color
- **Metalness** — Material metallic property
- **Roughness** — Material roughness property
- **Wireframe** — Toggle wireframe rendering

## 🎨 Customization

### Colors

Edit default colors in `App.vue`:

```javascript
const sphereConfig = reactive({
  colorA: '#8b5cf6',  // Primary color
  colorB: '#ec4899',  // Secondary color
  // ...
})
```

### Geometry Detail

Adjust sphere segments for performance/quality:

```javascript
const sphereConfig = reactive({
  segments: 128,  // Lower = better performance
  // ...
})
```

## 📊 Performance Tips

- Reduce `segments` value on low-end devices
- Lower `noiseAmplitude` for less computation
- Disable wireframe mode for better FPS

## 🙏 Acknowledgments

- [Three.js](https://threejs.org/) — 3D library
- [GSAP](https://greensock.com/gsap/) — Animation library
- [Vue.js](https://vuejs.org/) — Progressive framework
- [Tailwind CSS](https://tailwindcss.com/) — CSS framework
