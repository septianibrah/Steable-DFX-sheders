# Steable-DFX
### Iris Shaders Pack for Minecraft Fabric 1.21.1

A high-quality shader pack featuring realistic water rendering, soft shadows, dynamic lighting, and atmospheric post-processing effects.

![Minecraft Version](https://img.shields.io/badge/Minecraft-1.21.1-green.svg)
![Loader](https://img.shields.io/badge/Loader-Fabric-blue.svg)
![Shader Platform](https://img.shields.io/badge/Shaders-Iris-purple.svg)

---

## ✨ Features

### 🌊 Water System
- **Crystal-Clear Surface**: Ultra-transparent water with `WATER_ALPHA=0.06`
- **Advanced Wave Simulation**: Kuda finite-difference wave algorithm combining noise texture + 6 sine waves
- **Screen-Space Reflections**: Real-time raytraced reflections with sky/sun fallback
- **Underwater Caustics**: Multi-frequency noise interference patterns on submerged surfaces
- **Immersive Underwater**: Kuda fog overlay with dynamic caustic patterns
- **Splash Effects**: Realistic drip animations when entering/exiting water

### 🌑 Shadow System
- **PCSS (Percentage Closer Soft Shadows)**: Dynamic shadow softness based on distance from caster
- **Normal-Offset Bias**: Eliminates peter-panning artifacts for tight geometric accuracy
- **High-Quality Sampling**: 16-sample Vogel disk with Interleaved Gradient Noise rotation
- **Ultra HD Shadow Map**: 4096×4096 resolution with 16-chunk render distance

### 💡 Dynamic Lighting
- **Warm Torch Light**: Amber-orange 4000K color temperature with realistic falloff
- **Held Item Glow**: Torches illuminate when held without needing placement
- **Smooth Transitions**: Fade-in/out effects when placing or removing light sources
- **Moonlit Nights**: Natural blue ambient moonlight (never pitch black)
- **Dynamic Lightning**: Smooth lightning flashes with natural fade effects

### 🎨 Post-Processing
- **God Rays**: 140-step screen-space radial blur for volumetric lighting
- **Bloom Effect**: 2-pass dual-radius Gaussian blur for glowing highlights
- **TAA (Temporal Anti-Aliasing)**: Advanced AA with AABB ghost clamping
- **Biome-Specific Fog**: Unique fog colors per biome (desert, jungle, ocean, taiga)
- **Wet Screen Effect**: Rain droplet distortion with streaks and edge blur
- **Water Splash**: Dynamic drip effects on water interaction

### 🌧️ Weather Effects
- **Rain Wetness**: Screen-wide UV distortion during rainfall
- **Atmospheric Blur**: Edge blurring effects during precipitation
- **Subtle Darkening**: Natural rain atmosphere without excessive fading
- **Interactive Water**: Splash and drip effects on water surface contact

---

## ⚙️ Configuration Options

Access via: `Options → Video Settings → Shader Options`

| Option | Description |
|--------|-------------|
| Shadow Darkness | Adjust shadow intensity |
| Shadow Softness | Control PCSS softness factor |
| Torch Brightness | Modify torch light intensity |
| Bloom Strength | Adjust bloom effect intensity |
| God Ray Strength | Control volumetric light rays |
| Biome Fog Density | Customize fog density per biome |

---

## 📦 Installation

### Requirements
- **Minecraft**: 1.21.1
- **Mod Loader**: Fabric
- **Shader Mod**: Iris Shaders

### Steps
1. Install **Fabric** for Minecraft 1.21.1
2. Download and install **Iris Shaders** mod
3. Download the latest **Steable-DFX** shader pack
4. Place the shader zip file in `.minecraft/shaderpacks/`
5. Launch Minecraft, go to `Options → Video Settings → Shaders`
6. Select **Steable-DFX** from the list

---

## 🖼️ Screenshots

*Add your screenshots here by placing images in a `/screenshots` folder and linking them:*

```markdown
![Screenshot 1](screenshots/water_reflection.png)
![Screenshot 2](screenshots/pcss_shadows.png)
![Screenshot 3](screenshots/god_rays.png)
```

---

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs or visual glitches
- Suggest new features or improvements
- Submit pull requests with fixes

---

## 📄 License

This shader pack is provided as-is for personal use. Please check individual component licenses if redistributing.

---

## 💬 Support

For issues, questions, or suggestions:
- Open an issue on this repository
- Join our community Discord (link coming soon)

---

**Enjoy your enhanced Minecraft experience with Steable-DFX!** 🎮✨
