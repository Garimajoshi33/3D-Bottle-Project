# Project Overview

This project was built to satisfy all the requirements of the assignment while emphasizing performance, responsiveness, and an engaging user experience.

## ✨ Features

### 🧴 Interactive 3D Product

The landing page showcases a custom shampoo bottle rendered as a 3D STL model using WebGL. Physically Based Rendering (PBR) materials are applied to achieve realistic reflections, surface roughness, clear coat effects, and optical properties.

### 🖱️ Smooth User Interaction

Users can freely rotate and inspect the product using mouse controls on desktop or touch gestures on mobile devices, creating an intuitive interactive experience across platforms.

### 💡 Realistic Lighting Setup

A multi-source lighting environment, including key, fill, rim, and ambient lights combined with a PMREM environment map, enhances the model with natural-looking highlights, reflections, and depth.

### 📱 Fully Responsive Design

The interface adapts seamlessly across different screen sizes.

* **Desktop & Tablet:** The 3D model is layered over the page using an absolute-positioned layout to create a modern depth effect.
* **Mobile:** The layout automatically switches to a vertical arrangement, with responsive typography and spacing using `clamp()` to ensure readability on screens as small as 320px without overflow.

### 🎨 Design Accuracy

The page closely follows the provided reference design, matching its overall layout, spacing, typography, color palette, and UI elements to deliver a visually consistent experience.

### ⚙️ WordPress & Elementor Compatibility

The implementation is modular and can be easily integrated into a WordPress website using an Elementor HTML widget without affecting the surrounding page structure.

---

# 🚀 Getting Started

To run the project on your local machine, make sure Node.js is installed, then execute the following commands:

```bash
# Clone the repository
git clone <https://github.com/Garimajoshi33/3D-Bottle-Project/>

# Open the project folder
cd <3D-Bottle-Project>

# Install required packages
npm install

# Launch the development server
npm run dev
```

After the server starts, open the local URL displayed in the terminal (typically `http://localhost:5173`) in your browser.

---

# 🛠️ Technologies Used

### Three.js

Handles rendering of the 3D STL model, material creation, scene setup, lighting, and animations using WebGL.

### Camera & Interaction

A `PerspectiveCamera` provides the viewing perspective, while `OrbitControls` enable smooth object rotation with damping for a natural interaction experience.

### Vite

Used as the development environment and build tool, offering fast startup times, Hot Module Replacement (HMR), and optimized production builds.

### CSS

The interface is styled with vanilla CSS, leveraging CSS variables, Flexbox, media queries, and responsive typography. This lightweight approach avoids external CSS frameworks while maintaining excellent performance.
