# Artwork 5 — Photometric 3D Model & Metric Depth Maps

**Live Interactive 3D Viewer (GitHub Pages):** https://jungle198935.github.io/artwork5-3d/

**3D Artwork Series:** [Artwork 3](https://jungle198935.github.io/artwork3-3d/) · [Artwork 4](https://jungle198935.github.io/artwork4-3d/) · [Artwork 5](https://jungle198935.github.io/artwork5-3d/)

Reconstructed from **6 aligned multi-angle shots** (3 full-resolution 12 MP photos + 3 lighting-diverse 4K video frames) using Photometric Stereo and Screened Poisson surface integration (`art3d`).

## Reconstruction Metrics
- **Physical Dimensions:** `216.0 × 288.0 mm` (`8.50" × 11.34"`, aspect `0.750`)
- **Max Ink Relief:** `2.62 mm`
- **3D Mesh:** `23,088` vertices, `44,370` triangles (glTF 2.0 `.glb` in real physical meters)
- **Depth & Normal Maps:** `720 × 960` PNG (`0` = `0.0 mm` paper plane, `255` = `2.62 mm` peak relief)

## Files
- [`index.html`](index.html) — Live GitHub Pages interactive WebGL 3D viewer & depth-map studio
- [`artwork5_metric.glb`](artwork5_metric.glb) — Metric glTF 2.0 3D model with PBR baseColor, normal, and metallicRoughness maps
- [`artwork5_3d.html`](artwork5_3d.html) — Self-contained offline WebGL 3D viewer
- [`artwork5_depth_map.png`](artwork5_depth_map.png) — Linear grayscale metric height/depth map (`720 × 960`)
- [`artwork5_depth_colormap.png`](artwork5_depth_colormap.png) — Perceptual Inferno colorized elevation map (`720 × 960`)
- [`artwork5_normal_map.png`](artwork5_normal_map.png) — Tangent-space RGB normal map (`720 × 960`)
- [`artwork5_qc.jpg`](artwork5_qc.jpg) — 4-panel Photometric Stereo QC verification strip
